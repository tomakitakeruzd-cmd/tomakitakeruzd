# Unit5: CLI・インターフェースサービス - 進捗表示サービス設計

## 概要
実行進捗の表示、ログ出力制御、ユーザーフィードバック機能を提供するサービスの設計を行います。
MVPでは基本的な進捗表示とログ出力に焦点を当てます。

## ProgressReporter サービス設計

### 基本クラス構造
```python
import sys
from typing import Optional, TextIO
from datetime import datetime
from .data_structures import ProgressInfo, LogLevel, CLIConfig

class ProgressReporter:
    """進捗表示・ログ出力サービス"""
    
    def __init__(self, config: CLIConfig, output_stream: TextIO = sys.stdout):
        self.config = config
        self.output_stream = output_stream
        self.start_time = datetime.now()
        self.last_progress = 0.0
        
        # 静寂モード設定
        self.quiet_mode = config.quiet_mode
        self.verbose_mode = config.verbose
        self.log_level = config.log_level
    
    def report_progress(self, progress: ProgressInfo) -> None:
        """進捗報告"""
        if not self.quiet_mode:
            self._display_progress(progress)
        
        # ログ出力（静寂モードでも重要な情報は出力）
        self._log_progress(progress)
    
    def log_message(self, level: LogLevel, message: str, details: Optional[str] = None) -> None:
        """ログメッセージ出力"""
        if self._should_log(level):
            self._output_log_message(level, message, details)
    
    def _display_progress(self, progress: ProgressInfo) -> None:
        """進捗表示実装"""
        # 実装詳細は後述
        pass
    
    def _log_progress(self, progress: ProgressInfo) -> None:
        """進捗ログ出力"""
        # 実装詳細は後述
        pass
```

### 進捗表示機能

#### 基本進捗表示
```python
def _display_progress(self, progress: ProgressInfo) -> None:
    """基本的な進捗表示"""
    
    # 進捗バーの生成
    progress_bar = self._create_progress_bar(progress.progress_percentage)
    
    # 現在のファイル情報
    file_info = ""
    if progress.current_file and self.verbose_mode:
        file_info = f" - {progress.current_file}"
    
    # 進捗メッセージの構築
    message = f"\r{progress.step_name} {progress_bar} {progress.progress_percentage:.0f}%{file_info}"
    
    # 出力
    self.output_stream.write(message)
    self.output_stream.flush()
    
    # 完了時は改行
    if progress.progress_percentage >= 100.0:
        self.output_stream.write("\n")

def _create_progress_bar(self, percentage: float, width: int = 30) -> str:
    """進捗バーの生成"""
    filled_width = int(width * percentage / 100)
    bar = "█" * filled_width + "░" * (width - filled_width)
    return f"[{bar}]"
```

#### 詳細進捗表示（Verboseモード）
```python
def _display_verbose_progress(self, progress: ProgressInfo) -> None:
    """詳細進捗表示（Verboseモード用）"""
    
    timestamp = datetime.now().strftime("%H:%M:%S")
    elapsed_time = (datetime.now() - self.start_time).total_seconds()
    
    # 詳細情報の構築
    details = []
    details.append(f"時刻: {timestamp}")
    details.append(f"経過時間: {elapsed_time:.1f}秒")
    
    if progress.estimated_remaining_seconds:
        details.append(f"推定残り時間: {progress.estimated_remaining_seconds:.1f}秒")
    
    if progress.step_details:
        details.append(f"詳細: {progress.step_details}")
    
    # 出力
    detail_str = " | ".join(details)
    message = f"\n[{progress.current_step.value.upper()}] {progress.step_name} ({progress.progress_percentage:.1f}%)\n"
    message += f"  {detail_str}\n"
    
    if progress.current_file:
        message += f"  処理中ファイル: {progress.current_file}\n"
    
    self.output_stream.write(message)
    self.output_stream.flush()
```

### ログ出力機能

#### ログレベル判定
```python
def _should_log(self, level: LogLevel) -> bool:
    """ログ出力判定"""
    level_priority = {
        LogLevel.ERROR: 0,
        LogLevel.WARNING: 1,
        LogLevel.INFO: 2,
        LogLevel.DEBUG: 3
    }
    
    return level_priority[level] <= level_priority[self.config.log_level]

def _output_log_message(self, level: LogLevel, message: str, details: Optional[str] = None) -> None:
    """ログメッセージ出力"""
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    
    # ログレベルに応じた出力先決定
    output_stream = sys.stderr if level in [LogLevel.ERROR, LogLevel.WARNING] else sys.stdout
    
    # メッセージ構築
    log_message = f"[{timestamp}] [{level.value.upper()}] {message}"
    
    if details and self.verbose_mode:
        log_message += f"\n  詳細: {details}"
    
    # 出力
    output_stream.write(log_message + "\n")
    output_stream.flush()
```

#### 構造化ログ出力
```python
def _log_progress(self, progress: ProgressInfo) -> None:
    """進捗ログ出力"""
    if self._should_log(LogLevel.DEBUG):
        log_data = {
            "timestamp": datetime.now().isoformat(),
            "step": progress.current_step.value,
            "step_name": progress.step_name,
            "progress": progress.progress_percentage,
            "current_file": progress.current_file
        }
        
        # JSON形式でデバッグログ出力（将来のログ解析用）
        import json
        debug_message = f"PROGRESS: {json.dumps(log_data, ensure_ascii=False)}"
        self._output_log_message(LogLevel.DEBUG, debug_message)
```

## 統計情報表示サービス設計

### StatisticsReporter クラス
```python
from .data_structures import ExecutionResult

class StatisticsReporter:
    """統計情報表示サービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
    
    def report_execution_summary(self, result: ExecutionResult) -> None:
        """実行サマリー表示"""
        if self.config.quiet_mode:
            return  # 静寂モードでは表示しない
        
        print("\n" + "="*50)
        print("実行結果サマリー")
        print("="*50)
        
        # 基本情報
        status = "成功" if result.success else "失敗"
        print(f"実行結果: {status}")
        print(f"実行時間: {result.execution_time:.2f}秒")
        print(f"開始時刻: {result.start_time.strftime('%Y-%m-%d %H:%M:%S')}")
        print(f"終了時刻: {result.end_time.strftime('%Y-%m-%d %H:%M:%S')}")
        
        # 統計情報
        if result.total_files_analyzed > 0:
            print(f"分析ファイル数: {result.total_files_analyzed}")
        
        if result.total_issues_found > 0:
            print(f"発見された課題数: {result.total_issues_found}")
        
        # 出力ファイル情報
        if result.output_files:
            print(f"\n出力ファイル:")
            for file_path in result.output_files:
                print(f"  - {file_path}")
        
        # 警告情報
        if result.warnings:
            print(f"\n警告 ({len(result.warnings)}件):")
            for warning in result.warnings:
                print(f"  - {warning}")
        
        # エラー情報
        if result.error_messages:
            print(f"\nエラー ({len(result.error_messages)}件):")
            for error in result.error_messages:
                print(f"  - {error}")
        
        print("="*50)
    
    def report_verbose_statistics(self, result: ExecutionResult) -> None:
        """詳細統計情報表示（Verboseモード用）"""
        if not self.config.verbose or self.config.quiet_mode:
            return
        
        print("\n" + "-"*30)
        print("詳細統計情報")
        print("-"*30)
        
        # 実行詳細情報
        if result.execution_details:
            for key, value in result.execution_details.items():
                if isinstance(value, dict):
                    print(f"{key}:")
                    for sub_key, sub_value in value.items():
                        print(f"  {sub_key}: {sub_value}")
                else:
                    print(f"{key}: {value}")
        
        print("-"*30)
```

## エラー表示サービス設計

### ErrorReporter クラス
```python
from .data_structures import CLIError

class ErrorReporter:
    """エラー表示サービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
    
    def report_error(self, error: CLIError) -> None:
        """エラー報告"""
        # エラーレベルに応じた出力
        error_prefix = self._get_error_prefix(error.error_type)
        
        message = f"{error_prefix} {error.message}"
        
        if error.details and self.config.verbose:
            message += f"\n詳細: {error.details}"
        
        if error.file_path:
            message += f"\nファイル: {error.file_path}"
            if error.line_number:
                message += f":{error.line_number}"
        
        # 標準エラー出力に出力
        sys.stderr.write(message + "\n")
        sys.stderr.flush()
    
    def _get_error_prefix(self, error_type) -> str:
        """エラープレフィックス取得"""
        prefixes = {
            1: "[設定エラー]",  # CONFIGURATION_ERROR
            2: "[実行エラー]",  # EXECUTION_ERROR
            3: "[システムエラー]"  # SYSTEM_ERROR
        }
        return prefixes.get(error_type.value, "[エラー]")
    
    def report_multiple_errors(self, errors: List[CLIError]) -> None:
        """複数エラー報告"""
        if not errors:
            return
        
        sys.stderr.write(f"\n{len(errors)}件のエラーが発生しました:\n")
        
        for i, error in enumerate(errors, 1):
            sys.stderr.write(f"\n{i}. ")
            self.report_error(error)
```

## 統合進捗サービス設計

### IntegratedProgressService クラス
```python
class IntegratedProgressService:
    """統合進捗サービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.progress_reporter = ProgressReporter(config)
        self.statistics_reporter = StatisticsReporter(config)
        self.error_reporter = ErrorReporter(config)
    
    def create_progress_callback(self) -> Callable[[ProgressInfo], None]:
        """進捗コールバック関数生成"""
        def progress_callback(progress: ProgressInfo) -> None:
            self.progress_reporter.report_progress(progress)
        
        return progress_callback
    
    def report_execution_result(self, result: ExecutionResult) -> None:
        """実行結果報告"""
        # 統計情報表示
        self.statistics_reporter.report_execution_summary(result)
        
        if self.config.verbose:
            self.statistics_reporter.report_verbose_statistics(result)
        
        # エラー情報表示
        if result.error_messages:
            errors = [CLIError(ErrorType.EXECUTION_ERROR, msg) for msg in result.error_messages]
            self.error_reporter.report_multiple_errors(errors)
    
    def log_info(self, message: str, details: Optional[str] = None) -> None:
        """情報ログ出力"""
        self.progress_reporter.log_message(LogLevel.INFO, message, details)
    
    def log_warning(self, message: str, details: Optional[str] = None) -> None:
        """警告ログ出力"""
        self.progress_reporter.log_message(LogLevel.WARNING, message, details)
    
    def log_error(self, message: str, details: Optional[str] = None) -> None:
        """エラーログ出力"""
        self.progress_reporter.log_message(LogLevel.ERROR, message, details)
```

## 設計方針

### ユーザビリティの重視
- 分かりやすい進捗表示
- 適切なログレベル管理
- CI/CD統合のための静寂モード

### 拡張性の確保
- カスタム進捗表示の追加準備
- ログ出力先の拡張準備
- 統計情報の詳細化準備

### デバッグ支援
- 詳細なログ出力機能
- 構造化ログ対応
- エラー情報の詳細化

---
*作成日: 2025年12月13日*
*ステップ4完了: 進捗表示サービス設計*