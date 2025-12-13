# Unit3: MCP接続・統合サービス設計

## MCP接続サービス

### MCPConnector
MCP Server接続を管理するメインクラス
```python
class MCPConnector:
    """MCP Server接続管理サービス"""
    
    def __init__(self, config: MCPIntegrationConfig):
        self.config = config
        self.connections: Dict[str, MCPConnection] = {}
        self.available_tools: Dict[str, List[MCPToolInfo]] = {}
        self.logger = logging.getLogger(__name__)
    
    async def connect_to_servers(self) -> Dict[str, bool]:
        """設定されたMCP Serverに接続"""
        connection_results = {}
        
        for server_name, server_config in self.config.server_configs.items():
            try:
                success = await self._connect_to_server(server_name, server_config)
                connection_results[server_name] = success
                
                if success:
                    await self._discover_tools(server_name)
                    
            except Exception as e:
                self.logger.error(f"Failed to connect to {server_name}: {str(e)}")
                connection_results[server_name] = False
        
        return connection_results
    
    async def _connect_to_server(self, server_name: str, server_config: Dict[str, Any]) -> bool:
        """個別のMCP Serverに接続"""
        try:
            connection = MCPConnection(
                server_name=server_name,
                server_url=server_config.get("url", ""),
                connection_status="connecting",
                last_connected=datetime.now(),
                timeout_seconds=server_config.get("timeout", 600),
                required_tools=server_config.get("required_tools", []),
                optional_tools=server_config.get("optional_tools", [])
            )
            
            # MCP Server接続の実装
            # 実際の実装では、MCPクライアントライブラリを使用
            client = await self._create_mcp_client(server_config)
            
            # 接続テスト
            server_info = await client.get_server_info()
            connection.server_version = server_info.get("version", "unknown")
            connection.connection_status = "connected"
            
            self.connections[server_name] = connection
            self.logger.info(f"Successfully connected to MCP Server: {server_name}")
            
            return True
            
        except Exception as e:
            self.logger.error(f"Connection failed for {server_name}: {str(e)}")
            if server_name in self.connections:
                self.connections[server_name].connection_status = "error"
            return False
    
    async def _create_mcp_client(self, server_config: Dict[str, Any]):
        """MCP Clientを作成"""
        # 実際の実装では、MCPクライアントライブラリを使用
        # ここでは疑似実装
        class MockMCPClient:
            async def get_server_info(self):
                return {"version": "1.0.0", "name": "CDK MCP Server"}
            
            async def list_tools(self):
                return [
                    {"name": "ExplainCDKNagRule", "description": "CDK Nagルールの説明"},
                    {"name": "CheckCDKNagSuppressions", "description": "CDK Nag抑制のチェック"}
                ]
            
            async def call_tool(self, tool_name: str, params: Dict[str, Any]):
                return {"result": f"Mock result for {tool_name}"}
        
        return MockMCPClient()
    
    async def _discover_tools(self, server_name: str) -> None:
        """MCP Serverで利用可能なツールを発見"""
        try:
            client = self._get_client(server_name)
            tools_data = await client.list_tools()
            
            tools = []
            for tool_data in tools_data:
                tool = MCPToolInfo(
                    name=tool_data["name"],
                    description=tool_data.get("description", ""),
                    input_schema=tool_data.get("inputSchema", {}),
                    is_available=True,
                    last_checked=datetime.now()
                )
                tools.append(tool)
            
            self.available_tools[server_name] = tools
            self.logger.info(f"Discovered {len(tools)} tools on {server_name}")
            
        except Exception as e:
            self.logger.error(f"Tool discovery failed for {server_name}: {str(e)}")
            self.available_tools[server_name] = []
    
    def _get_client(self, server_name: str):
        """MCP Clientを取得（実装時に詳細化）"""
        # 実際の実装では、接続済みのクライアントを返す
        pass
    
    def is_server_connected(self, server_name: str) -> bool:
        """MCP Serverの接続状態をチェック"""
        connection = self.connections.get(server_name)
        return connection is not None and connection.is_connected()
    
    def get_available_tools(self, server_name: str) -> List[MCPToolInfo]:
        """利用可能なツール一覧を取得"""
        return self.available_tools.get(server_name, [])
    
    def validate_required_tools(self) -> Dict[str, List[str]]:
        """必須ツールの利用可能性を検証"""
        validation_results = {}
        
        for server_name, connection in self.connections.items():
            missing_tools = []
            available_tool_names = [t.name for t in self.available_tools.get(server_name, [])]
            
            for required_tool in connection.required_tools:
                if required_tool not in available_tool_names:
                    missing_tools.append(required_tool)
            
            if missing_tools:
                validation_results[server_name] = missing_tools
        
        return validation_results
    
    async def disconnect_all(self) -> None:
        """すべてのMCP Server接続を切断"""
        for server_name in list(self.connections.keys()):
            await self._disconnect_server(server_name)
    
    async def _disconnect_server(self, server_name: str) -> None:
        """個別のMCP Server接続を切断"""
        try:
            if server_name in self.connections:
                self.connections[server_name].connection_status = "disconnected"
                # 実際の実装では、クライアント接続を切断
                self.logger.info(f"Disconnected from MCP Server: {server_name}")
        except Exception as e:
            self.logger.error(f"Disconnect error for {server_name}: {str(e)}")
```

### MCPToolExecutor
MCP Serverのツール実行を管理
```python
class MCPToolExecutor:
    """MCP Serverツール実行サービス"""
    
    def __init__(self, connector: MCPConnector):
        self.connector = connector
        self.logger = logging.getLogger(__name__)
    
    async def execute_tool(self, server_name: str, tool_name: str, 
                          params: Dict[str, Any]) -> MCPResponse:
        """MCP Serverのツールを実行"""
        start_time = time.time()
        
        try:
            # 接続状態チェック
            if not self.connector.is_server_connected(server_name):
                raise MCPConnectionError(server_name, "Server not connected")
            
            # ツール存在チェック
            available_tools = self.connector.get_available_tools(server_name)
            tool_info = next((t for t in available_tools if t.name == tool_name), None)
            
            if not tool_info:
                raise MCPToolNotFoundError(tool_name, server_name)
            
            # 入力パラメータ検証
            if not tool_info.validate_input(params):
                raise ValueError(f"Invalid input parameters for tool {tool_name}")
            
            # ツール実行
            client = self.connector._get_client(server_name)
            result = await client.call_tool(tool_name, params)
            
            execution_time = (time.time() - start_time) * 1000
            
            return MCPResponse(
                tool_name=tool_name,
                success=True,
                response_data=result,
                execution_time_ms=execution_time,
                timestamp=datetime.now()
            )
            
        except Exception as e:
            execution_time = (time.time() - start_time) * 1000
            self.logger.error(f"Tool execution failed: {tool_name} on {server_name}: {str(e)}")
            
            return MCPResponse(
                tool_name=tool_name,
                success=False,
                response_data={},
                error_message=str(e),
                execution_time_ms=execution_time,
                timestamp=datetime.now()
            )
    
    async def execute_with_retry(self, server_name: str, tool_name: str, 
                                params: Dict[str, Any], max_retries: int = 3) -> MCPResponse:
        """リトライ機能付きでツールを実行"""
        last_response = None
        
        for attempt in range(max_retries + 1):
            response = await self.execute_tool(server_name, tool_name, params)
            
            if response.success:
                return response
            
            last_response = response
            
            if attempt < max_retries:
                wait_time = 2 ** attempt  # 指数バックオフ
                self.logger.warning(f"Tool execution failed (attempt {attempt + 1}), retrying in {wait_time}s")
                await asyncio.sleep(wait_time)
        
        return last_response
    
    async def batch_execute(self, requests: List[Dict[str, Any]]) -> List[MCPResponse]:
        """複数のツールを並行実行"""
        tasks = []
        
        for request in requests:
            task = self.execute_tool(
                request["server_name"],
                request["tool_name"],
                request.get("params", {})
            )
            tasks.append(task)
        
        responses = await asyncio.gather(*tasks, return_exceptions=True)
        
        # 例外を適切なレスポンスに変換
        processed_responses = []
        for i, response in enumerate(responses):
            if isinstance(response, Exception):
                processed_responses.append(MCPResponse(
                    tool_name=requests[i]["tool_name"],
                    success=False,
                    response_data={},
                    error_message=str(response),
                    timestamp=datetime.now()
                ))
            else:
                processed_responses.append(response)
        
        return processed_responses
```

## CDK Nag実行サービス

### NagExecutor
CDK Nagの実行を管理するサービス
```python
class NagExecutor:
    """CDK Nag実行サービス"""
    
    def __init__(self, config: MCPIntegrationConfig):
        self.config = config
        self.logger = logging.getLogger(__name__)
    
    async def execute_nag_analysis(self, project_path: str, 
                                  additional_args: List[str] = None) -> NagAnalysisResult:
        """CDK Nagを実行して分析結果を取得"""
        start_time = time.time()
        
        try:
            # CDK Nagコマンドを構築
            command = self._build_nag_command(project_path, additional_args or [])
            
            # タイムアウト付きで実行
            result = await self._execute_with_timeout(command, self.config.nag_timeout_seconds)
            
            # 結果をパース
            analysis_result = await self._parse_nag_output(
                result.stdout, result.stderr, result.returncode, command
            )
            
            analysis_result.execution_time_seconds = time.time() - start_time
            
            return analysis_result
            
        except asyncio.TimeoutError:
            raise NagTimeoutError(self.config.nag_timeout_seconds)
        except Exception as e:
            self.logger.error(f"CDK Nag execution failed: {str(e)}")
            raise NagExecutionError("cdk nag", -1, str(e))
    
    def _build_nag_command(self, project_path: str, additional_args: List[str]) -> List[str]:
        """CDK Nagコマンドを構築"""
        command = ["npx", "cdk", "synth"]
        
        # プロジェクトパスを追加
        if project_path:
            command.extend(["--app", project_path])
        
        # 追加引数を追加
        command.extend(additional_args)
        
        # CDK Nag設定ファイルがある場合は追加
        if self.config.nag_rules_config_path:
            command.extend(["--context", f"@aws-cdk/core:nagRulesConfig={self.config.nag_rules_config_path}"])
        
        return command
    
    async def _execute_with_timeout(self, command: List[str], timeout_seconds: int):
        """タイムアウト付きでコマンドを実行"""
        process = await asyncio.create_subprocess_exec(
            *command,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE,
            cwd=None
        )
        
        try:
            stdout, stderr = await asyncio.wait_for(
                process.communicate(), timeout=timeout_seconds
            )
            
            return type('Result', (), {
                'stdout': stdout.decode('utf-8'),
                'stderr': stderr.decode('utf-8'),
                'returncode': process.returncode
            })()
            
        except asyncio.TimeoutError:
            process.kill()
            await process.wait()
            raise
    
    async def _parse_nag_output(self, stdout: str, stderr: str, exit_code: int, 
                               command: List[str]) -> NagAnalysisResult:
        """CDK Nagの出力をパースして結果を作成"""
        violations = []
        suppressions = []
        
        # CDK Nagの出力をパース（実装時に詳細化）
        # ここでは簡易的な実装
        lines = stderr.split('\n') if stderr else stdout.split('\n')
        
        violations_by_severity = {"error": 0, "warning": 0, "info": 0}
        
        for line in lines:
            if '[ERROR]' in line or '[WARNING]' in line:
                violation = self._parse_violation_line(line)
                if violation:
                    violations.append(violation)
                    severity = violation.severity.lower()
                    if severity in violations_by_severity:
                        violations_by_severity[severity] += 1
        
        # 抑制情報の解析（実装時に詳細化）
        suppressions = self._extract_suppressions_from_code(command)
        
        return NagAnalysisResult(
            project_name=self._extract_project_name(command),
            analysis_timestamp=datetime.now(),
            execution_time_seconds=0.0,  # 後で設定
            total_violations=len(violations),
            violations_by_severity=violations_by_severity,
            violations=violations,
            suppressions=suppressions,
            rules_checked=self._count_rules_checked(stdout, stderr),
            files_analyzed=self._count_files_analyzed(stdout, stderr),
            suppressed_violations=len(suppressions),
            nag_version=self._extract_nag_version(stdout, stderr),
            execution_command=' '.join(command),
            exit_code=exit_code
        )
    
    def _parse_violation_line(self, line: str) -> Optional[NagViolation]:
        """違反行をパースしてNagViolationオブジェクトを作成"""
        # 実装時に詳細化
        # CDK Nagの出力形式に応じてパース
        return None
    
    def _extract_suppressions_from_code(self, command: List[str]) -> List[NagSuppression]:
        """コードから抑制情報を抽出"""
        # 実装時に詳細化
        # プロジェクトファイルをスキャンして抑制情報を抽出
        return []
    
    def _extract_project_name(self, command: List[str]) -> str:
        """コマンドからプロジェクト名を抽出"""
        # 実装時に詳細化
        return "unknown-project"
    
    def _count_rules_checked(self, stdout: str, stderr: str) -> int:
        """チェックされたルール数をカウント"""
        # 実装時に詳細化
        return 0
    
    def _count_files_analyzed(self, stdout: str, stderr: str) -> int:
        """分析されたファイル数をカウント"""
        # 実装時に詳細化
        return 0
    
    def _extract_nag_version(self, stdout: str, stderr: str) -> str:
        """CDK Nagのバージョンを抽出"""
        # 実装時に詳細化
        return "unknown"
```

---
*作成日: 2025年12月13日*
*Unit3 - ステップ2&3: MCP接続サービス・CDK Nag実行サービス設計*