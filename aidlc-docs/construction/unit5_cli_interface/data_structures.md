# Unit5: CLI・インターフェースサービス - データ構造設計

## 概要
Unit5のCLIインターフェースサービスで使用するデータ構造を定義します。
MVPスコープに絞り、シンプルで拡張可能な構造を設計します。

## コアデータ構造

### CLIConfig
```python
from dataclasses import dataclass
from typing import List, Optional
from enum import Enum

class OutputFormat(Enum):
    MARKDOWN = "markdown"
    JSON = "json"  # 将来拡張用

class LogLevel(Enum):
    ERROR = "error"
    WARNING = "warning"
    INFO = "info"
    DEBUG = "debug"

@dataclass
class CLIConfig:
    """CLI実行設定を管理するデータクラス"""
    
    # 必須設定
    project_path: str
    
    # オプション設定
    selected_pillars: List[str] = None  # None = 全柱選択
    output_format: OutputFormat = OutputFormat.MARKDOWN
    output_path: Optional[str] = None  # None = プロジェクトパス/reports/
    verbose: bool = False
    log_level: LogLevel = LogLevel.INFO
    
    # CI/CD統合用
    exit_on_error: bool = True
    quiet_mode: bool = False  # 進捗表示を抑制
    
    def __post_init__(self):
        """設定値の検証と正規化"""
        if self.selected_pillars is None:
            self.selected_pillars = ["security"]  # MVP: セキュリティ柱のみ
        
        if self.output_path is None:
            self.output_path = f"{self.project_path}/reports"
```

### ExecutionResult
```python
from dataclasses import dataclass
from typing import List, Optional, Dict, Any
from datetime import datetime

@dataclass
class ExecutionResult:
    """CLI実行結果を管理するデータクラス"""
    
    # 実行結果
    success: bool
    execution_time: float  # 秒
    start_time: datetime
    end_time: datetime
    
    # 出力情報
    output_files: List[str]
    report_path: Optional[str] = None
    
    # エラー情報
    error_messages: List[str] = None
    warnings: List[str] = None
    
    # 統計情報
    total_files_analyzed: int = 0
    total_issues_found: int = 0
    
    # 詳細情報（デバッグ用）
    execution_details: Dict[str, Any] = None
    
    def __post_init__(self):
        if self.error_messages is None:
            self.error_messages = []
        if self.warnings is None:
            self.warnings = []
        if self.execution_details is None:
            self.execution_details = {}
    
    @property
    def has_errors(self) -> bool:
        return len(self.error_messages) > 0
    
    @property
    def has_warnings(self) -> bool:
        return len(self.warnings) > 0
```

### ProgressInfo
```python
from dataclasses import dataclass
from typing import Optional
from enum import Enum

class ExecutionStep(Enum):
    INITIALIZATION = "initialization"
    PROJECT_DISCOVERY = "project_discovery"
    EVALUATION = "evaluation"
    CDK_MCP_INTEGRATION = "cdk_mcp_integration"
    REPORT_GENERATION = "report_generation"
    FINALIZATION = "finalization"

@dataclass
class ProgressInfo:
    """実行進捗情報を管理するデータクラス"""
    
    current_step: ExecutionStep
    step_name: str
    progress_percentage: float  # 0.0 - 100.0
    estimated_remaining_seconds: Optional[float] = None
    current_file: Optional[str] = None
    
    # ステップ詳細
    step_details: Optional[str] = None
    
    def __str__(self) -> str:
        """進捗表示用文字列"""
        if self.current_file:
            return f"{self.step_name}... ({self.progress_percentage:.0f}%) - {self.current_file}"
        else:
            return f"{self.step_name}... ({self.progress_percentage:.0f}%)"
```

## エラー管理データ構造

### CLIError
```python
from dataclasses import dataclass
from typing import Optional
from enum import Enum

class ErrorType(Enum):
    CONFIGURATION_ERROR = 1  # 設定エラー
    EXECUTION_ERROR = 2      # 実行エラー
    SYSTEM_ERROR = 3         # システムエラー

@dataclass
class CLIError:
    """CLI実行エラーを管理するデータクラス"""
    
    error_type: ErrorType
    message: str
    details: Optional[str] = None
    file_path: Optional[str] = None
    line_number: Optional[int] = None
    
    @property
    def exit_code(self) -> int:
        return self.error_type.value
    
    def __str__(self) -> str:
        if self.file_path:
            return f"[{self.error_type.name}] {self.message} ({self.file_path}:{self.line_number})"
        else:
            return f"[{self.error_type.name}] {self.message}"
```

## 拡張用データ構造

### BatchConfig
```python
@dataclass
class BatchConfig:
    """バッチ処理設定（将来拡張用）"""
    
    project_paths: List[str]
    parallel_execution: bool = False
    max_concurrent_jobs: int = 1
    
    # 将来拡張用フィールド
    config_file_path: Optional[str] = None
    output_directory: Optional[str] = None
```

### InteractiveConfig
```python
@dataclass
class InteractiveConfig:
    """インタラクティブモード設定（将来拡張用）"""
    
    enable_real_time_feedback: bool = True
    enable_step_by_step_confirmation: bool = False
    enable_result_drill_down: bool = True
```

## データ変換ユーティリティ

### ConfigValidator
```python
class ConfigValidator:
    """設定値の検証を行うユーティリティクラス"""
    
    @staticmethod
    def validate_project_path(path: str) -> bool:
        """プロジェクトパスの検証"""
        # 実装は後続ステップで詳細化
        pass
    
    @staticmethod
    def validate_pillars(pillars: List[str]) -> bool:
        """柱選択の検証"""
        # 実装は後続ステップで詳細化
        pass
    
    @staticmethod
    def validate_output_path(path: str) -> bool:
        """出力パスの検証"""
        # 実装は後続ステップで詳細化
        pass
```

## 設計方針

### シンプル性の重視
- MVPに必要な最小限のフィールドのみ定義
- 複雑な継承関係は避け、コンポジションを使用
- データクラスを活用してボイラープレートコードを削減

### 拡張性の確保
- 将来機能追加のためのオプショナルフィールドを用意
- Enumを使用して設定値の型安全性を確保
- 拡張用データ構造を別途定義

### エラーハンドリング
- エラー種別を明確に分類
- CI/CD統合のための適切な終了コード設計
- デバッグ情報の構造化

---
*作成日: 2025年12月13日*
*ステップ1完了: データ構造設計*