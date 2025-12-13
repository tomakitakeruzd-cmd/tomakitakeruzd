# Unit3: データ構造設計

## 基本データクラス

### MCPConnection
MCP Server接続情報を管理するデータクラス
```python
@dataclass
class MCPConnection:
    """MCP Server接続情報"""
    server_name: str
    server_url: str
    connection_status: str  # "connected", "disconnected", "error"
    last_connected: datetime
    timeout_seconds: int = 600  # 10分
    retry_count: int = 3
    
    # 接続設定
    required_tools: List[str]
    optional_tools: List[str]
    server_version: str = ""
    
    def is_connected(self) -> bool:
        """接続状態をチェック"""
        return self.connection_status == "connected"
    
    def get_connection_info(self) -> Dict[str, Any]:
        """接続情報を辞書で返す"""
        return {
            "server_name": self.server_name,
            "status": self.connection_status,
            "last_connected": self.last_connected.isoformat() if self.last_connected else None,
            "timeout": self.timeout_seconds,
            "required_tools": self.required_tools,
            "optional_tools": self.optional_tools
        }
```

### NagAnalysisResult
CDK Nag分析結果の統合データクラス
```python
@dataclass
class NagAnalysisResult:
    """CDK Nag分析結果"""
    project_name: str
    analysis_timestamp: datetime
    execution_time_seconds: float
    total_violations: int
    violations_by_severity: Dict[str, int]  # {"error": 5, "warning": 10}
    
    # 詳細結果
    violations: List[NagViolation]
    suppressions: List[NagSuppression]
    
    # 統計情報
    rules_checked: int
    files_analyzed: int
    suppressed_violations: int
    
    # 実行情報
    nag_version: str
    execution_command: str
    exit_code: int
    
    def get_violation_summary(self) -> Dict[str, Any]:
        """違反サマリーを取得"""
        return {
            "total": self.total_violations,
            "by_severity": self.violations_by_severity,
            "suppressed": self.suppressed_violations,
            "active": self.total_violations - self.suppressed_violations
        }
    
    def get_top_violations(self, limit: int = 10) -> List[NagViolation]:
        """重要度の高い違反を取得"""
        sorted_violations = sorted(
            self.violations, 
            key=lambda v: self._get_severity_order(v.severity)
        )
        return sorted_violations[:limit]
    
    def _get_severity_order(self, severity: str) -> int:
        """重要度のソート順序"""
        order_map = {"error": 1, "warning": 2, "info": 3}
        return order_map.get(severity.lower(), 4)
```

### NagViolation
CDK Nag違反の詳細情報
```python
@dataclass
class NagViolation:
    """CDK Nag違反情報"""
    rule_id: str  # "AwsSolutions-IAM4"
    rule_name: str
    severity: str  # "error", "warning", "info"
    message: str
    
    # 違反箇所情報
    file_path: str
    line_number: int
    column_number: int = 0
    
    # リソース情報
    resource_type: str  # "AWS::IAM::Role"
    resource_logical_id: str
    resource_physical_id: str = ""
    
    # 修正情報
    fix_suggestion: str = ""
    documentation_url: str = ""
    
    # 抑制情報
    is_suppressed: bool = False
    suppression_reason: str = ""
    
    def get_violation_key(self) -> str:
        """違反の一意キーを生成"""
        return f"{self.rule_id}:{self.resource_logical_id}:{self.file_path}:{self.line_number}"
    
    def get_display_info(self) -> Dict[str, Any]:
        """表示用情報を取得"""
        return {
            "rule": f"{self.rule_id}: {self.rule_name}",
            "severity": self.severity,
            "location": f"{self.file_path}:{self.line_number}",
            "resource": f"{self.resource_type} ({self.resource_logical_id})",
            "message": self.message,
            "suppressed": self.is_suppressed
        }
```

### NagSuppression
CDK Nag抑制情報
```python
@dataclass
class NagSuppression:
    """CDK Nag抑制情報"""
    rule_id: str
    resource_logical_id: str
    reason: str
    
    # 抑制箇所情報
    file_path: str
    line_number: int
    suppression_method: str  # "NagSuppressions.addResourceSuppressions", "cdk_nag.NagSuppressions"
    
    # 適切性評価
    is_appropriate: bool = True
    appropriateness_score: float = 1.0  # 0.0-1.0
    evaluation_reason: str = ""
    
    # パターン検出結果
    detected_patterns: List[str] = field(default_factory=list)  # ["TODO", "temporary", etc.]
    
    # メタデータ
    created_date: Optional[datetime] = None
    last_reviewed: Optional[datetime] = None
    
    def evaluate_appropriateness(self) -> None:
        """抑制の適切性を評価"""
        inappropriate_patterns = [
            "todo", "fixme", "temporary", "temp", "test", "testing",
            "hack", "workaround", "quick fix", "later", "remove"
        ]
        
        reason_lower = self.reason.lower()
        detected = []
        
        for pattern in inappropriate_patterns:
            if pattern in reason_lower:
                detected.append(pattern)
        
        self.detected_patterns = detected
        
        if detected:
            self.is_appropriate = False
            self.appropriateness_score = max(0.0, 1.0 - (len(detected) * 0.3))
            self.evaluation_reason = f"不適切なパターンを検出: {', '.join(detected)}"
        elif len(self.reason.strip()) < 10:
            self.is_appropriate = False
            self.appropriateness_score = 0.3
            self.evaluation_reason = "抑制理由が不十分（10文字未満）"
        elif not self.reason.strip():
            self.is_appropriate = False
            self.appropriateness_score = 0.0
            self.evaluation_reason = "抑制理由が記載されていません"
        else:
            self.is_appropriate = True
            self.appropriateness_score = 1.0
            self.evaluation_reason = "適切な抑制理由が記載されています"
    
    def get_evaluation_summary(self) -> Dict[str, Any]:
        """評価サマリーを取得"""
        return {
            "rule_id": self.rule_id,
            "resource": self.resource_logical_id,
            "is_appropriate": self.is_appropriate,
            "score": self.appropriateness_score,
            "reason": self.evaluation_reason,
            "detected_patterns": self.detected_patterns,
            "suppression_reason": self.reason
        }
```

## MCP関連データクラス

### MCPToolInfo
MCP Serverで利用可能なツール情報
```python
@dataclass
class MCPToolInfo:
    """MCP Serverツール情報"""
    name: str
    description: str
    input_schema: Dict[str, Any]
    is_available: bool = True
    last_checked: datetime = field(default_factory=datetime.now)
    
    def validate_input(self, input_data: Dict[str, Any]) -> bool:
        """入力データの妥当性をチェック"""
        # 簡易的なスキーマ検証
        required_fields = self.input_schema.get("required", [])
        for field in required_fields:
            if field not in input_data:
                return False
        return True
```

### MCPResponse
MCP Server応答データ
```python
@dataclass
class MCPResponse:
    """MCP Server応答"""
    tool_name: str
    success: bool
    response_data: Dict[str, Any]
    error_message: str = ""
    execution_time_ms: float = 0.0
    timestamp: datetime = field(default_factory=datetime.now)
    
    def get_response_summary(self) -> Dict[str, Any]:
        """応答サマリーを取得"""
        return {
            "tool": self.tool_name,
            "success": self.success,
            "execution_time_ms": self.execution_time_ms,
            "timestamp": self.timestamp.isoformat(),
            "error": self.error_message if not self.success else None
        }
```

## 設定関連データクラス

### MCPIntegrationConfig
MCP統合設定
```python
@dataclass
class MCPIntegrationConfig:
    """MCP統合設定"""
    # MCP Server設定
    server_configs: Dict[str, Dict[str, Any]]
    
    # CDK Nag設定
    nag_timeout_seconds: int = 600
    nag_retry_count: int = 3
    nag_rules_config_path: str = ""
    
    # 抑制評価設定
    suppression_evaluation_enabled: bool = True
    inappropriate_patterns: List[str] = field(default_factory=lambda: [
        "todo", "fixme", "temporary", "test", "hack"
    ])
    min_reason_length: int = 10
    
    # ログ・監視設定
    log_level: str = "INFO"
    metrics_enabled: bool = True
    
    @classmethod
    def from_file(cls, config_path: str) -> 'MCPIntegrationConfig':
        """設定ファイルから読み込み"""
        import yaml
        with open(config_path, 'r', encoding='utf-8') as file:
            config_data = yaml.safe_load(file)
        
        return cls(
            server_configs=config_data.get("mcp_servers", {}),
            nag_timeout_seconds=config_data.get("nag_timeout_seconds", 600),
            nag_retry_count=config_data.get("nag_retry_count", 3),
            nag_rules_config_path=config_data.get("nag_rules_config_path", ""),
            suppression_evaluation_enabled=config_data.get("suppression_evaluation_enabled", True),
            inappropriate_patterns=config_data.get("inappropriate_patterns", [
                "todo", "fixme", "temporary", "test", "hack"
            ]),
            min_reason_length=config_data.get("min_reason_length", 10),
            log_level=config_data.get("log_level", "INFO"),
            metrics_enabled=config_data.get("metrics_enabled", True)
        )
    
    def validate(self) -> List[str]:
        """設定の妥当性をチェック"""
        errors = []
        
        if not self.server_configs:
            errors.append("MCP Server設定が定義されていません")
        
        if self.nag_timeout_seconds <= 0:
            errors.append("CDK Nagタイムアウト時間は正の値である必要があります")
        
        if self.nag_retry_count < 0:
            errors.append("CDK Nagリトライ回数は0以上である必要があります")
        
        return errors
```

## 例外クラス

### MCP統合関連の例外クラス
```python
class MCPIntegrationError(Exception):
    """MCP統合エラーの基底クラス"""
    pass

class MCPConnectionError(MCPIntegrationError):
    """MCP Server接続エラー"""
    def __init__(self, server_name: str, message: str):
        self.server_name = server_name
        super().__init__(f"MCP Server '{server_name}' connection error: {message}")

class MCPToolNotFoundError(MCPIntegrationError):
    """MCP Toolが見つからないエラー"""
    def __init__(self, tool_name: str, server_name: str):
        self.tool_name = tool_name
        self.server_name = server_name
        super().__init__(f"Tool '{tool_name}' not found on server '{server_name}'")

class NagExecutionError(MCPIntegrationError):
    """CDK Nag実行エラー"""
    def __init__(self, command: str, exit_code: int, error_output: str):
        self.command = command
        self.exit_code = exit_code
        self.error_output = error_output
        super().__init__(f"CDK Nag execution failed (exit code {exit_code}): {error_output}")

class NagTimeoutError(MCPIntegrationError):
    """CDK Nag実行タイムアウトエラー"""
    def __init__(self, timeout_seconds: int):
        self.timeout_seconds = timeout_seconds
        super().__init__(f"CDK Nag execution timed out after {timeout_seconds} seconds")
```

---
*作成日: 2025年12月13日*
*Unit3 - ステップ1: データ構造設計*