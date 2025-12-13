# Unit3: MCP接続サービス設計

## MCP接続管理サービス

### MCPConnector
MCP Server接続を管理するメインクラス
```python
class MCPConnector:
    """MCP Server接続管理サービス"""
    
    def __init__(self, config: MCPConfiguration):
        self.config = config
        self.connections: Dict[str, MCPConnection] = {}
        self.tool_cache: Dict[str, MCPToolInfo] = {}
        self.logger = logging.getLogger(__name__)
        
        # 接続プール管理
        self.connection_pool_size = 5
        self.active_connections = 0
        self.connection_lock = threading.Lock()
    
    async def connect_to_server(self, server_name: str) -> MCPConnection:
        """指定されたMCP Serverに接続"""
        server_config = self.config.get_server_config(server_name)
        if not server_config:
            raise MCPConnectionError(server_name, "サーバー設定が見つかりません")
        
        try:
            # 既存接続をチェック
            if server_name in self.connections:
                connection = self.connections[server_name]
                if connection.is_healthy():
                    return connection
                else:
                    await self._disconnect_server(server_name)
            
            # 新規接続を確立
            connection = await self._establish_connection(server_config)
            self.connections[server_name] = connection
            
            # 利用可能ツールを取得
            await self._discover_tools(server_name, connection)
            
            self.logger.info(f"MCP Server接続成功: {server_name}")
            return connection
            
        except Exception as e:
            self.logger.error(f"MCP Server接続失敗: {server_name} - {str(e)}")
            raise MCPConnectionError(server_name, str(e))
    
    async def _establish_connection(self, server_config: MCPServerConfig) -> MCPConnection:
        """実際の接続確立処理"""
        with self.connection_lock:
            if self.active_connections >= self.connection_pool_size:
                raise MCPConnectionError(server_config.name, "接続プールが満杯です")
            
            # MCP接続の実装（実際のMCPクライアントライブラリを使用）
            # ここでは疑似実装
            connection = MCPConnection(
                server_name=server_config.name,
                server_url=server_config.url,
                connection_status="connected",
                last_connected=datetime.now(),
                timeout_seconds=server_config.timeout_seconds,
                required_tools=server_config.required_tools,
                optional_tools=server_config.optional_tools
            )
            
            self.active_connections += 1
            return connection
    
    async def _discover_tools(self, server_name: str, connection: MCPConnection) -> None:
        """MCP Serverで利用可能なツールを発見"""
        try:
            # MCPサーバーからツール一覧を取得
            tools_response = await self._call_mcp_method(
                server_name, "tools/list", {}, timeout=30
            )
            
            for tool_info in tools_response.get("tools", []):
                tool = MCPToolInfo(
                    name=tool_info["name"],
                    description=tool_info.get("description", ""),
                    input_schema=tool_info.get("inputSchema", {}),
                    is_available=True
                )
                self.tool_cache[f"{server_name}:{tool.name}"] = tool
            
            # 必須ツールの存在確認
            await self._validate_required_tools(server_name, connection)
            
        except Exception as e:
            self.logger.warning(f"ツール発見に失敗: {server_name} - {str(e)}")
    
    async def _validate_required_tools(self, server_name: str, connection: MCPConnection) -> None:
        """必須ツールの存在を確認"""
        missing_tools = []
        
        for required_tool in connection.required_tools:
            tool_key = f"{server_name}:{required_tool}"
            if tool_key not in self.tool_cache:
                missing_tools.append(required_tool)
        
        if missing_tools:
            error_msg = f"必須ツールが見つかりません: {', '.join(missing_tools)}"
            raise MCPConnectionError(server_name, error_msg)
    
    async def call_tool(self, server_name: str, tool_name: str, 
                       parameters: Dict[str, Any], timeout: int = None) -> MCPResponse:
        """MCP Serverのツールを呼び出し"""
        if timeout is None:
            timeout = self.config.default_timeout
        
        # 接続確認
        if server_name not in self.connections:
            await self.connect_to_server(server_name)
        
        connection = self.connections[server_name]
        if not connection.is_healthy():
            await self.connect_to_server(server_name)
            connection = self.connections[server_name]
        
        # ツール存在確認
        tool_key = f"{server_name}:{tool_name}"
        if tool_key not in self.tool_cache:
            raise MCPToolNotFoundError(tool_name, server_name)
        
        # リクエスト作成
        request = MCPRequest(
            request_id=str(uuid.uuid4()),
            tool_name=tool_name,
            parameters=parameters,
            timestamp=datetime.now(),
            timeout_seconds=timeout
        )
        
        # ツール呼び出し実行
        return await self._execute_tool_call(server_name, request)
    
    async def _execute_tool_call(self, server_name: str, request: MCPRequest) -> MCPResponse:
        """ツール呼び出しの実行"""
        start_time = time.time()
        
        try:
            # リトライロジック付きでツール呼び出し
            for attempt in range(request.max_retries + 1):
                try:
                    result = await self._call_mcp_tool(server_name, request)
                    
                    # 成功レスポンス作成
                    response = MCPResponse(
                        request_id=request.request_id,
                        tool_name=request.tool_name,
                        status="success",
                        result=result,
                        execution_time_seconds=time.time() - start_time,
                        timestamp=datetime.now()
                    )
                    
                    # 統計更新
                    self._update_tool_statistics(server_name, request.tool_name, True)
                    return response
                    
                except asyncio.TimeoutError:
                    if attempt == request.max_retries:
                        raise MCPTimeoutError(f"{request.tool_name}", request.timeout_seconds)
                    await asyncio.sleep(2 ** attempt)  # 指数バックオフ
                    
                except Exception as e:
                    if attempt == request.max_retries:
                        raise
                    await asyncio.sleep(2 ** attempt)
        
        except Exception as e:
            # エラーレスポンス作成
            response = MCPResponse(
                request_id=request.request_id,
                tool_name=request.tool_name,
                status="error",
                result={},
                error_message=str(e),
                execution_time_seconds=time.time() - start_time,
                timestamp=datetime.now()
            )
            
            # 統計更新
            self._update_tool_statistics(server_name, request.tool_name, False)
            return response
    
    async def _call_mcp_tool(self, server_name: str, request: MCPRequest) -> Dict[str, Any]:
        """実際のMCPツール呼び出し（実装依存部分）"""
        # 実際のMCPクライアントライブラリを使用した実装
        # ここでは疑似実装
        await asyncio.sleep(0.1)  # 疑似的な処理時間
        
        # タイムアウト処理
        try:
            return await asyncio.wait_for(
                self._mcp_client_call(server_name, request),
                timeout=request.timeout_seconds
            )
        except asyncio.TimeoutError:
            raise MCPTimeoutError(request.tool_name, request.timeout_seconds)
    
    async def _mcp_client_call(self, server_name: str, request: MCPRequest) -> Dict[str, Any]:
        """MCPクライアントライブラリを使用した実際の呼び出し"""
        # 実装時にMCPクライアントライブラリの実際のAPIを使用
        return {"result": "success", "data": {}}
    
    async def _call_mcp_method(self, server_name: str, method: str, 
                              params: Dict[str, Any], timeout: int = 30) -> Dict[str, Any]:
        """MCP Serverのメソッドを直接呼び出し"""
        # 実装時にMCPクライアントライブラリの実際のAPIを使用
        return {"status": "success"}
    
    def _update_tool_statistics(self, server_name: str, tool_name: str, success: bool) -> None:
        """ツール使用統計を更新"""
        tool_key = f"{server_name}:{tool_name}"
        if tool_key in self.tool_cache:
            tool = self.tool_cache[tool_key]
            tool.call_count += 1
            if success:
                tool.success_count += 1
        
        # 接続統計も更新
        if server_name in self.connections:
            connection = self.connections[server_name]
            connection.total_requests += 1
            if not success:
                connection.failed_requests += 1
    
    async def disconnect_all(self) -> None:
        """すべてのMCP Server接続を切断"""
        for server_name in list(self.connections.keys()):
            await self._disconnect_server(server_name)
    
    async def _disconnect_server(self, server_name: str) -> None:
        """指定されたMCP Server接続を切断"""
        if server_name in self.connections:
            connection = self.connections[server_name]
            connection.connection_status = "disconnected"
            del self.connections[server_name]
            
            with self.connection_lock:
                self.active_connections = max(0, self.active_connections - 1)
            
            self.logger.info(f"MCP Server接続切断: {server_name}")
    
    def get_connection_status(self) -> Dict[str, Dict[str, Any]]:
        """すべての接続状態を取得"""
        status = {}
        for server_name, connection in self.connections.items():
            status[server_name] = {
                "status": connection.connection_status,
                "last_connected": connection.last_connected.isoformat(),
                "success_rate": connection.get_success_rate(),
                "total_requests": connection.total_requests,
                "failed_requests": connection.failed_requests
            }
        return status
    
    def get_available_tools(self, server_name: str = None) -> Dict[str, MCPToolInfo]:
        """利用可能なツール一覧を取得"""
        if server_name:
            return {k: v for k, v in self.tool_cache.items() 
                   if k.startswith(f"{server_name}:")}
        return self.tool_cache.copy()
```

## 接続エラーハンドリング

### ConnectionHealthChecker
接続の健全性を監視するクラス
```python
class ConnectionHealthChecker:
    """MCP接続の健全性監視"""
    
    def __init__(self, connector: MCPConnector):
        self.connector = connector
        self.health_check_interval = 300  # 5分
        self.is_monitoring = False
        self.monitor_task = None
    
    async def start_monitoring(self) -> None:
        """健全性監視を開始"""
        if self.is_monitoring:
            return
        
        self.is_monitoring = True
        self.monitor_task = asyncio.create_task(self._monitor_loop())
    
    async def stop_monitoring(self) -> None:
        """健全性監視を停止"""
        self.is_monitoring = False
        if self.monitor_task:
            self.monitor_task.cancel()
            try:
                await self.monitor_task
            except asyncio.CancelledError:
                pass
    
    async def _monitor_loop(self) -> None:
        """監視ループ"""
        while self.is_monitoring:
            try:
                await self._check_all_connections()
                await asyncio.sleep(self.health_check_interval)
            except asyncio.CancelledError:
                break
            except Exception as e:
                logging.error(f"接続監視エラー: {str(e)}")
                await asyncio.sleep(60)  # エラー時は1分待機
    
    async def _check_all_connections(self) -> None:
        """すべての接続をチェック"""
        for server_name, connection in self.connector.connections.items():
            try:
                await self._health_check_connection(server_name, connection)
            except Exception as e:
                logging.warning(f"接続ヘルスチェック失敗: {server_name} - {str(e)}")
                await self._handle_unhealthy_connection(server_name, connection)
    
    async def _health_check_connection(self, server_name: str, connection: MCPConnection) -> None:
        """個別接続のヘルスチェック"""
        # 簡単なpingまたはツール一覧取得でヘルスチェック
        try:
            response = await self.connector._call_mcp_method(
                server_name, "tools/list", {}, timeout=10
            )
            if response.get("status") == "success":
                connection.connection_status = "connected"
            else:
                connection.connection_status = "error"
        except Exception:
            connection.connection_status = "error"
    
    async def _handle_unhealthy_connection(self, server_name: str, connection: MCPConnection) -> None:
        """不健全な接続の処理"""
        logging.warning(f"不健全な接続を検出: {server_name}")
        
        # 再接続を試行
        try:
            await self.connector._disconnect_server(server_name)
            await self.connector.connect_to_server(server_name)
            logging.info(f"接続復旧成功: {server_name}")
        except Exception as e:
            logging.error(f"接続復旧失敗: {server_name} - {str(e)}")
```

## 接続設定管理

### MCPConfigurationManager
MCP接続設定を管理するクラス
```python
class MCPConfigurationManager:
    """MCP設定管理"""
    
    def __init__(self, config_path: str = "mcp_config.yaml"):
        self.config_path = config_path
        self.config: MCPConfiguration = None
        self.config_last_modified = None
    
    def load_configuration(self) -> MCPConfiguration:
        """設定ファイルから設定を読み込み"""
        try:
            if not os.path.exists(self.config_path):
                self.config = self._create_default_configuration()
                self.save_configuration()
                return self.config
            
            # ファイル更新チェック
            current_modified = os.path.getmtime(self.config_path)
            if (self.config is None or 
                self.config_last_modified is None or 
                current_modified > self.config_last_modified):
                
                with open(self.config_path, 'r', encoding='utf-8') as file:
                    config_data = yaml.safe_load(file)
                
                self.config = self._parse_configuration(config_data)
                self.config_last_modified = current_modified
            
            return self.config
            
        except Exception as e:
            logging.error(f"設定読み込みエラー: {str(e)}")
            return self._create_default_configuration()
    
    def save_configuration(self) -> None:
        """設定をファイルに保存"""
        try:
            config_data = self._serialize_configuration(self.config)
            with open(self.config_path, 'w', encoding='utf-8') as file:
                yaml.dump(config_data, file, default_flow_style=False, 
                         allow_unicode=True, sort_keys=False)
            
            self.config_last_modified = os.path.getmtime(self.config_path)
            
        except Exception as e:
            logging.error(f"設定保存エラー: {str(e)}")
    
    def _create_default_configuration(self) -> MCPConfiguration:
        """デフォルト設定を作成"""
        return MCPConfiguration(
            servers={
                "aws-cdk": MCPServerConfig(
                    name="aws-cdk",
                    url="stdio://uvx/awslabs.cdk-mcp-server@latest",
                    required_tools=["ExplainCDKNagRule"],
                    optional_tools=["CheckCDKNagSuppressions", "GetAwsSolutionsConstructPattern"],
                    timeout_seconds=30,
                    max_retries=3
                )
            },
            default_timeout=600,
            max_retries=3,
            nag_rules_enabled=[],
            nag_rules_disabled=[],
            suppression_validation_enabled=True,
            fail_on_mcp_error=True,
            log_level="INFO",
            cache_enabled=True,
            cache_ttl_seconds=3600
        )
    
    def _parse_configuration(self, config_data: Dict[str, Any]) -> MCPConfiguration:
        """設定データをパース"""
        servers = {}
        for server_name, server_data in config_data.get("servers", {}).items():
            servers[server_name] = MCPServerConfig(
                name=server_name,
                url=server_data["url"],
                required_tools=server_data.get("required_tools", []),
                optional_tools=server_data.get("optional_tools", []),
                timeout_seconds=server_data.get("timeout_seconds", 30),
                max_retries=server_data.get("max_retries", 3),
                health_check_interval=server_data.get("health_check_interval", 300)
            )
        
        return MCPConfiguration(
            servers=servers,
            default_timeout=config_data.get("default_timeout", 600),
            max_retries=config_data.get("max_retries", 3),
            nag_rules_enabled=config_data.get("nag_rules_enabled", []),
            nag_rules_disabled=config_data.get("nag_rules_disabled", []),
            suppression_validation_enabled=config_data.get("suppression_validation_enabled", True),
            fail_on_mcp_error=config_data.get("fail_on_mcp_error", True),
            log_level=config_data.get("log_level", "INFO"),
            cache_enabled=config_data.get("cache_enabled", True),
            cache_ttl_seconds=config_data.get("cache_ttl_seconds", 3600)
        )
    
    def _serialize_configuration(self, config: MCPConfiguration) -> Dict[str, Any]:
        """設定をシリアライズ"""
        servers_data = {}
        for server_name, server_config in config.servers.items():
            servers_data[server_name] = {
                "url": server_config.url,
                "required_tools": server_config.required_tools,
                "optional_tools": server_config.optional_tools,
                "timeout_seconds": server_config.timeout_seconds,
                "max_retries": server_config.max_retries,
                "health_check_interval": server_config.health_check_interval
            }
        
        return {
            "servers": servers_data,
            "default_timeout": config.default_timeout,
            "max_retries": config.max_retries,
            "nag_rules_enabled": config.nag_rules_enabled,
            "nag_rules_disabled": config.nag_rules_disabled,
            "suppression_validation_enabled": config.suppression_validation_enabled,
            "fail_on_mcp_error": config.fail_on_mcp_error,
            "log_level": config.log_level,
            "cache_enabled": config.cache_enabled,
            "cache_ttl_seconds": config.cache_ttl_seconds
        }
```

---
*作成日: 2025年12月13日*
*Unit3 - ステップ2: MCP接続サービス設計*