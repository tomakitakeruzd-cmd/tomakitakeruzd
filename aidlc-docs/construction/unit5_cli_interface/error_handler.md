# Unit5: CLI・インターフェースサービス - エラーハンドリングサービス設計

## 概要
CLI実行時のエラーハンドリング、エラーメッセージ整形、終了コード管理を行うサービスの設計を行います。
ユーザーフレンドリーなエラー表示とCI/CD統合のための適切な終了コード管理を提供します。

## ErrorHandler サービス設計

### 基本クラス構造
```python
import sys
import traceback
from typing import List, Optional, Dict, Any
from .data_structures import CLIError, ErrorType, CLIConfig, LogLevel

class ErrorHandler:
    """エラーハンドリング・メッセージ整形サービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.error_history: List[CLIError] = []
        self.warning_history: List[str] = []
    
    def handle_error(self, error: Exception, context: Optional[str] = None) -> CLIError:
        """例外をCLIErrorに変換して処理"""
        cli_error = self._convert_exception_to_cli_error(error, context)
        self.error_history.append(cli_error)
        
        # エラーログ出力
        self._log_error(cli_error)
        
        return cli_error
    
    def handle_validation_errors(self, errors: List[CLIError]) -> None:
        """検証エラーの処理"""
        for error in errors:
            self.error_history.append(error)
            self._log_error(error)
    
    def add_warning(self, message: str, details: Optional[str] = None) -> None:
        """警告の追加"""
        warning_msg = message
        if details and self.config.verbose:
            warning_msg += f" (詳細: {details})"
        
        self.warning_history.append(warning_msg)
        self._log_warning(warning_msg)
    
    def get_exit_code(self) -> int:
        """適切な終了コードを取得"""
        if not self.error_history:
            return 0  # 成功
        
        # 最も重要なエラーの終了コードを返す
        error_priorities = {
            ErrorType.SYSTEM_ERROR: 3,
            ErrorType.EXECUTION_ERROR: 2,
            ErrorType.CONFIGURATION_ERROR: 1
        }
        
        max_priority = 0
        exit_code = 0
        
        for error in self.error_history:
            priority = error_priorities.get(error.error_type, 1)
            if priority > max_priority:
                max_priority = priority
                exit_code = error.exit_code
        
        return exit_code
    
    def _convert_exception_to_cli_error(self, error: Exception, context: Optional[str] = None) -> CLIError:
        """例外をCLIErrorに変換"""
        # 実装詳細は後述
        pass
    
    def _log_error(self, error: CLIError) -> None:
        """エラーログ出力"""
        # 実装詳細は後述
        pass
    
    def _log_warning(self, message: str) -> None:
        """警告ログ出力"""
        # 実装詳細は後述
        pass
```

### 例外変換機能

#### 例外タイプ別変換
```python
def _convert_exception_to_cli_error(self, error: Exception, context: Optional[str] = None) -> CLIError:
    """例外をCLIErrorに変換"""
    
    # コンテキスト情報の構築
    context_info = f" ({context})" if context else ""
    
    # 例外タイプ別の処理
    if isinstance(error, FileNotFoundError):
        return CLIError(
            error_type=ErrorType.CONFIGURATION_ERROR,
            message=f"ファイルまたはディレクトリが見つかりません{context_info}",
            details=str(error),
            file_path=getattr(error, 'filename', None)
        )
    
    elif isinstance(error, PermissionError):
        return CLIError(
            error_type=ErrorType.CONFIGURATION_ERROR,
            message=f"アクセス権限がありません{context_info}",
            details=str(error),
            file_path=getattr(error, 'filename', None)
        )
    
    elif isinstance(error, ValueError):
        return CLIError(
            error_type=ErrorType.CONFIGURATION_ERROR,
            message=f"設定値が無効です{context_info}",
            details=str(error)
        )
    
    elif isinstance(error, ImportError):
        return CLIError(
            error_type=ErrorType.SYSTEM_ERROR,
            message=f"必要なモジュールが見つかりません{context_info}",
            details=str(error)
        )
    
    elif isinstance(error, TimeoutError):
        return CLIError(
            error_type=ErrorType.EXECUTION_ERROR,
            message=f"処理がタイムアウトしました{context_info}",
            details=str(error)
        )
    
    elif isinstance(error, KeyboardInterrupt):
        return CLIError(
            error_type=ErrorType.EXECUTION_ERROR,
            message="ユーザーによって処理が中断されました",
            details="Ctrl+C が押されました"
        )
    
    else:
        # その他の例外
        return CLIError(
            error_type=ErrorType.EXECUTION_ERROR,
            message=f"予期しないエラーが発生しました{context_info}",
            details=str(error)
        )

def _extract_traceback_info(self, error: Exception) -> Optional[Dict[str, Any]]:
    """トレースバック情報の抽出"""
    if not self.config.verbose:
        return None
    
    tb_info = traceback.extract_tb(error.__traceback__)
    if not tb_info:
        return None
    
    # 最後のフレーム情報を取得
    last_frame = tb_info[-1]
    
    return {
        'file_path': last_frame.filename,
        'line_number': last_frame.lineno,
        'function_name': last_frame.name,
        'code_line': last_frame.line
    }
```

### エラーメッセージ整形機能

#### ユーザーフレンドリーメッセージ生成
```python
class ErrorMessageFormatter:
    """エラーメッセージ整形サービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
    
    def format_error_message(self, error: CLIError) -> str:
        """エラーメッセージの整形"""
        
        # 基本メッセージ
        message_parts = []
        message_parts.append(f"[{self._get_error_type_name(error.error_type)}] {error.message}")
        
        # ファイル情報
        if error.file_path:
            file_info = error.file_path
            if error.line_number:
                file_info += f":{error.line_number}"
            message_parts.append(f"場所: {file_info}")
        
        # 詳細情報（Verboseモード時）
        if error.details and self.config.verbose:
            message_parts.append(f"詳細: {error.details}")
        
        # 解決策の提案
        suggestion = self._get_error_suggestion(error)
        if suggestion:
            message_parts.append(f"解決策: {suggestion}")
        
        return "\n".join(message_parts)
    
    def _get_error_type_name(self, error_type: ErrorType) -> str:
        """エラータイプの日本語名取得"""
        type_names = {
            ErrorType.CONFIGURATION_ERROR: "設定エラー",
            ErrorType.EXECUTION_ERROR: "実行エラー",
            ErrorType.SYSTEM_ERROR: "システムエラー"
        }
        return type_names.get(error_type, "エラー")
    
    def _get_error_suggestion(self, error: CLIError) -> Optional[str]:
        """エラーに対する解決策提案"""
        
        # エラーメッセージに基づく提案
        message_lower = error.message.lower()
        
        if "ファイルまたはディレクトリが見つかりません" in error.message:
            return "指定されたパスが正しいか確認してください。相対パスの場合は現在のディレクトリからの位置を確認してください。"
        
        elif "アクセス権限がありません" in error.message:
            return "ファイルやディレクトリの読み書き権限を確認してください。管理者権限が必要な場合があります。"
        
        elif "設定値が無効です" in error.message:
            return "コマンドライン引数の値を確認してください。--help オプションで使用方法を確認できます。"
        
        elif "必要なモジュールが見つかりません" in error.message:
            return "必要な依存関係がインストールされているか確認してください。pip install で必要なパッケージをインストールしてください。"
        
        elif "処理がタイムアウトしました" in error.message:
            return "ネットワーク接続やシステムリソースを確認してください。大きなプロジェクトの場合は処理に時間がかかる場合があります。"
        
        elif "mvp" in message_lower or "サポートされていません" in error.message:
            return "この機能はMVPバージョンではサポートされていません。将来のバージョンで対応予定です。"
        
        return None
```

### 終了コード管理機能

#### ExitCodeManager クラス
```python
class ExitCodeManager:
    """終了コード管理サービス"""
    
    # 終了コード定義
    EXIT_SUCCESS = 0
    EXIT_CONFIGURATION_ERROR = 1
    EXIT_EXECUTION_ERROR = 2
    EXIT_SYSTEM_ERROR = 3
    
    def __init__(self):
        self.exit_code = self.EXIT_SUCCESS
        self.exit_reason: Optional[str] = None
    
    def set_exit_code(self, code: int, reason: Optional[str] = None) -> None:
        """終了コード設定"""
        # より重要なエラーコードを優先
        if code > self.exit_code:
            self.exit_code = code
            self.exit_reason = reason
    
    def set_exit_code_from_error(self, error: CLIError) -> None:
        """CLIErrorから終了コード設定"""
        self.set_exit_code(error.exit_code, error.message)
    
    def get_exit_code(self) -> int:
        """終了コード取得"""
        return self.exit_code
    
    def get_exit_reason(self) -> Optional[str]:
        """終了理由取得"""
        return self.exit_reason
    
    def is_success(self) -> bool:
        """成功判定"""
        return self.exit_code == self.EXIT_SUCCESS
```

### 統合エラーハンドリングサービス

#### IntegratedErrorHandler クラス
```python
class IntegratedErrorHandler:
    """統合エラーハンドリングサービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.error_handler = ErrorHandler(config)
        self.message_formatter = ErrorMessageFormatter(config)
        self.exit_code_manager = ExitCodeManager()
    
    def handle_exception(self, error: Exception, context: Optional[str] = None) -> None:
        """例外の統合処理"""
        # CLIErrorに変換
        cli_error = self.error_handler.handle_error(error, context)
        
        # 終了コード設定
        self.exit_code_manager.set_exit_code_from_error(cli_error)
        
        # エラーメッセージ表示
        formatted_message = self.message_formatter.format_error_message(cli_error)
        self._output_error_message(formatted_message)
    
    def handle_validation_errors(self, errors: List[CLIError]) -> None:
        """検証エラーの統合処理"""
        if not errors:
            return
        
        # エラー処理
        self.error_handler.handle_validation_errors(errors)
        
        # 終了コード設定（最初のエラーを使用）
        self.exit_code_manager.set_exit_code_from_error(errors[0])
        
        # エラーメッセージ表示
        self._output_validation_errors(errors)
    
    def add_warning(self, message: str, details: Optional[str] = None) -> None:
        """警告追加"""
        self.error_handler.add_warning(message, details)
    
    def get_exit_code(self) -> int:
        """終了コード取得"""
        return self.exit_code_manager.get_exit_code()
    
    def has_errors(self) -> bool:
        """エラー有無判定"""
        return len(self.error_handler.error_history) > 0
    
    def has_warnings(self) -> bool:
        """警告有無判定"""
        return len(self.error_handler.warning_history) > 0
    
    def get_error_summary(self) -> Dict[str, Any]:
        """エラーサマリー取得"""
        return {
            'error_count': len(self.error_handler.error_history),
            'warning_count': len(self.error_handler.warning_history),
            'exit_code': self.exit_code_manager.get_exit_code(),
            'exit_reason': self.exit_code_manager.get_exit_reason(),
            'errors': [str(error) for error in self.error_handler.error_history],
            'warnings': self.error_handler.warning_history
        }
    
    def _output_error_message(self, message: str) -> None:
        """エラーメッセージ出力"""
        sys.stderr.write(f"\n{message}\n")
        sys.stderr.flush()
    
    def _output_validation_errors(self, errors: List[CLIError]) -> None:
        """検証エラー出力"""
        sys.stderr.write(f"\n設定に{len(errors)}件のエラーがあります:\n\n")
        
        for i, error in enumerate(errors, 1):
            formatted_message = self.message_formatter.format_error_message(error)
            sys.stderr.write(f"{i}. {formatted_message}\n\n")
        
        sys.stderr.flush()
```

### ログ出力機能

#### エラーログ出力実装
```python
def _log_error(self, error: CLIError) -> None:
    """エラーログ出力"""
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    
    # 基本ログメッセージ
    log_message = f"[{timestamp}] [ERROR] {error.message}"
    
    # 詳細情報（Verboseモード時）
    if self.config.verbose and error.details:
        log_message += f"\n  詳細: {error.details}"
    
    # ファイル情報
    if error.file_path:
        log_message += f"\n  ファイル: {error.file_path}"
        if error.line_number:
            log_message += f":{error.line_number}"
    
    # 標準エラー出力
    sys.stderr.write(log_message + "\n")
    sys.stderr.flush()

def _log_warning(self, message: str) -> None:
    """警告ログ出力"""
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    log_message = f"[{timestamp}] [WARNING] {message}"
    
    # 標準エラー出力（警告レベル）
    sys.stderr.write(log_message + "\n")
    sys.stderr.flush()
```

## 設計方針

### ユーザビリティの重視
- 分かりやすいエラーメッセージ
- 具体的な解決策の提案
- 適切な情報レベルの提供

### CI/CD統合対応
- 明確な終了コード管理
- 構造化されたエラー情報
- 静寂モード対応

### デバッグ支援
- 詳細なトレースバック情報
- コンテキスト情報の保持
- エラー履歴の管理

---
*作成日: 2025年12月13日*
*ステップ5完了: エラーハンドリングサービス設計*