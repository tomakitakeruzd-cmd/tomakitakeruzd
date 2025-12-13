# Unit5: エラーハンドリングサービス設計

## ErrorHandler サービス設計

### 基本クラス構造
```python
import sys
import traceback
import logging
from typing import List, Dict, Any, Optional
from .data_structures import CLIError, ExecutionResult, CLIConfig

class ErrorHandler:
    """エラーハンドリングサービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.logger = logging.getLogger(__name__)
        self.error_history: List[CLIError] = []
    
    def handle_cli_error(self, error: CLIError) -> int:
        """CLIエラーを処理して終了コードを返す"""
        self.error_history.append(error)
        
        # エラーメッセージを表示
        self._display_error(error)
        
        # ログに記録
        self._log_error(error)
        
        return error.get_exit_code()
    
    def handle_exception(self, exception: Exception, context: str = "") -> int:
        """例外を処理してCLIErrorに変換"""
        # 例外の種類に応じてCLIErrorを作成
        cli_error = self._exception_to_cli_error(exception, context)
        
        return self.handle_cli_error(cli_error)
    
    def handle_execution_result(self, execution_result: ExecutionResult) -> int:
        """実行結果からエラーを処理"""
        if execution_result.success:
            return 0
        
        # 実行結果のエラーを処理
        for error_msg in execution_result.errors:
            cli_error = CLIError(
                error_type="execution",
                error_code="EXEC_ERROR",
                message=error_msg,
                timestamp=execution_result.end_time
            )
            self.error_history.append(cli_error)
        
        # エラーサマリーを表示
        self._display_execution_errors(execution_result)
        
        return execution_result.exit_code
    
    def _display_error(self, error: CLIError):
        """エラーを表示"""
        if self.config.quiet:
            return
        
        # エラータイプに応じたアイコン
        error_icons = {
            "config": "⚙️",
            "execution": "💥",
            "system": "🔧",
            "user": "👤"
        }
        
        icon = error_icons.get(error.error_type, "❌")
        
        print(f"\n{icon} エラー [{error.error_code}]", file=sys.stderr)
        print(f"   {error.message}", file=sys.stderr)
        
        if error.details:
            print(f"   詳細: {error.details}", file=sys.stderr)
        
        if error.unit and error.step:
            print(f"   発生場所: {error.unit} - {error.step}", file=sys.stderr)
        elif error.unit:
            print(f"   発生場所: {error.unit}", file=sys.stderr)
        
        if error.suggestion:
            print(f"   💡 解決方法: {error.suggestion}", file=sys.stderr)
        
        if error.documentation_link:
            print(f"   📖 参考: {error.documentation_link}", file=sys.stderr)
    
    def _display_execution_errors(self, execution_result: ExecutionResult):
        """実行エラーサマリーを表示"""
        if self.config.quiet:
            return
        
        print("\n💥 実行エラーサマリー", file=sys.stderr)
        print("=" * 40, file=sys.stderr)
        
        if execution_result.failed_units:
            print("失敗したユニット:", file=sys.stderr)
            for unit in execution_result.failed_units:
                print(f"  ❌ {unit}", file=sys.stderr)
        
        if execution_result.errors:
            print("\nエラー詳細:", file=sys.stderr)
            for i, error in enumerate(execution_result.errors, 1):
                print(f"  {i}. {error}", file=sys.stderr)
        
        if execution_result.warnings:
            print("\n警告:", file=sys.stderr)
            for i, warning in enumerate(execution_result.warnings, 1):
                print(f"  {i}. {warning}", file=sys.stderr)
        
        print("=" * 40, file=sys.stderr)
    
    def _log_error(self, error: CLIError):
        """エラーをログに記録"""
        log_message = f"[{error.error_code}] {error.message}"
        
        if error.details:
            log_message += f" - {error.details}"
        
        if error.unit:
            log_message += f" (Unit: {error.unit}"
            if error.step:
                log_message += f", Step: {error.step}"
            log_message += ")"
        
        # エラータイプに応じてログレベルを決定
        if error.error_type in ["system", "execution"]:
            self.logger.error(log_message)
        else:
            self.logger.warning(log_message)
    
    def _exception_to_cli_error(self, exception: Exception, context: str) -> CLIError:
        """例外をCLIErrorに変換"""
        error_type = "execution"
        error_code = "UNKNOWN_ERROR"
        message = str(exception)
        details = ""
        suggestion = ""
        
        # 例外の種類に応じて詳細を設定
        if isinstance(exception, FileNotFoundError):
            error_type = "config"
            error_code = "FILE_NOT_FOUND"
            suggestion = "ファイルパスを確認してください"
        
        elif isinstance(exception, PermissionError):
            error_type = "system"
            error_code = "PERMISSION_DENIED"
            suggestion = "ファイル・ディレクトリの権限を確認してください"
        
        elif isinstance(exception, TimeoutError):
            error_type = "execution"
            error_code = "TIMEOUT"
            suggestion = f"--timeout オプションで制限時間を延長してください（現在: {self.config.timeout_seconds}秒）"
        
        elif isinstance(exception, ValueError):
            error_type = "config"
            error_code = "INVALID_VALUE"
            suggestion = "設定値を確認してください"
        
        elif isinstance(exception, KeyboardInterrupt):
            error_type = "user"
            error_code = "USER_INTERRUPTED"
            message = "ユーザーによって実行が中断されました"
            suggestion = "実行を完了させるには中断せずにお待ちください"
        
        elif isinstance(exception, MemoryError):
            error_type = "system"
            error_code = "OUT_OF_MEMORY"
            message = "メモリ不足が発生しました"
            suggestion = "より多くのメモリを持つ環境で実行するか、処理対象を分割してください"
        
        # デバッグ情報を追加
        if self.config.verbose:
            details = f"例外タイプ: {type(exception).__name__}"
            if context:
                details += f", コンテキスト: {context}"
        
        return CLIError(
            error_type=error_type,
            error_code=error_code,
            message=message,
            details=details,
            suggestion=suggestion
        )
    
    def get_error_summary(self) -> Dict[str, Any]:
        """エラーサマリーを取得"""
        error_counts = {}
        for error in self.error_history:
            error_counts[error.error_type] = error_counts.get(error.error_type, 0) + 1
        
        return {
            "total_errors": len(self.error_history),
            "error_counts": error_counts,
            "recent_errors": [error.to_dict() for error in self.error_history[-5:]]
        }
```

## 終了コード管理サービス

### ExitCodeManager
```python
class ExitCodeManager:
    """終了コード管理サービス"""
    
    # 終了コード定義
    EXIT_SUCCESS = 0
    EXIT_CONFIG_ERROR = 1
    EXIT_EXECUTION_ERROR = 2
    EXIT_SYSTEM_ERROR = 3
    EXIT_USER_INTERRUPTED = 130  # SIGINT
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
    
    def get_exit_code(self, execution_result: ExecutionResult, 
                     error_history: List[CLIError]) -> int:
        """実行結果とエラー履歴から適切な終了コードを決定"""
        
        # 成功の場合
        if execution_result.success and not error_history:
            return self.EXIT_SUCCESS
        
        # エラー履歴から最も重要なエラータイプを特定
        if error_history:
            error_types = [error.error_type for error in error_history]
            
            # 優先度順でチェック
            if "system" in error_types:
                return self.EXIT_SYSTEM_ERROR
            elif "execution" in error_types:
                return self.EXIT_EXECUTION_ERROR
            elif "config" in error_types or "user" in error_types:
                return self.EXIT_CONFIG_ERROR
        
        # 実行結果の終了コードを使用
        if execution_result.exit_code != 0:
            return execution_result.exit_code
        
        # デフォルトは実行エラー
        return self.EXIT_EXECUTION_ERROR
    
    def get_exit_code_description(self, exit_code: int) -> str:
        """終了コードの説明を取得"""
        descriptions = {
            self.EXIT_SUCCESS: "正常終了",
            self.EXIT_CONFIG_ERROR: "設定エラー",
            self.EXIT_EXECUTION_ERROR: "実行エラー", 
            self.EXIT_SYSTEM_ERROR: "システムエラー",
            self.EXIT_USER_INTERRUPTED: "ユーザー中断"
        }
        
        return descriptions.get(exit_code, f"未知のエラー (コード: {exit_code})")
    
    def log_exit_code(self, exit_code: int):
        """終了コードをログに記録"""
        description = self.get_exit_code_description(exit_code)
        
        if exit_code == self.EXIT_SUCCESS:
            self.logger.info(f"プロセス終了: {description} (コード: {exit_code})")
        else:
            self.logger.error(f"プロセス終了: {description} (コード: {exit_code})")
```

## エラーメッセージ整形サービス

### ErrorMessageFormatter
```python
class ErrorMessageFormatter:
    """エラーメッセージ整形サービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.verbose = config.verbose
    
    def format_validation_errors(self, errors: List[str]) -> str:
        """検証エラーを整形"""
        if not errors:
            return ""
        
        formatted = "⚠️  設定エラーが見つかりました:\n"
        
        for i, error in enumerate(errors, 1):
            formatted += f"  {i}. {error}\n"
        
        formatted += "\n💡 ヘルプを表示するには: aidlc --help"
        
        return formatted
    
    def format_unit_error(self, unit_name: str, error_message: str, 
                         suggestions: List[str] = None) -> str:
        """ユニットエラーを整形"""
        unit_display_names = {
            "unit1_project_discovery": "プロジェクト発見",
            "unit2_evaluation_engine": "評価エンジン",
            "unit3_cdk_mcp_integration": "CDK統合",
            "unit4_report_generation": "レポート生成"
        }
        
        display_name = unit_display_names.get(unit_name, unit_name)
        
        formatted = f"❌ {display_name}でエラーが発生しました:\n"
        formatted += f"   {error_message}\n"
        
        if suggestions:
            formatted += "\n💡 解決方法:\n"
            for suggestion in suggestions:
                formatted += f"   • {suggestion}\n"
        
        return formatted
    
    def format_timeout_error(self, timeout_seconds: int) -> str:
        """タイムアウトエラーを整形"""
        formatted = f"⏰ 実行がタイムアウトしました ({timeout_seconds}秒)\n"
        formatted += "\n💡 解決方法:\n"
        formatted += f"   • --timeout オプションで制限時間を延長: aidlc --timeout {timeout_seconds * 2}\n"
        formatted += "   • プロジェクトサイズを小さくして再実行\n"
        formatted += "   • --verbose オプションで詳細ログを確認\n"
        
        return formatted
    
    def format_permission_error(self, path: str) -> str:
        """権限エラーを整形"""
        formatted = f"🔒 権限エラー: {path}\n"
        formatted += "\n💡 解決方法:\n"
        formatted += "   • ファイル・ディレクトリの権限を確認\n"
        formatted += "   • 管理者権限で実行\n"
        formatted += "   • 別の出力パスを指定: --output /path/to/writable/directory\n"
        
        return formatted
    
    def format_dependency_error(self, missing_dependencies: List[str]) -> str:
        """依存関係エラーを整形"""
        formatted = "📦 依存関係エラー:\n"
        
        for dep in missing_dependencies:
            formatted += f"   • {dep} が見つかりません\n"
        
        formatted += "\n💡 解決方法:\n"
        formatted += "   • 必要なパッケージをインストール\n"
        formatted += "   • 仮想環境が正しく設定されているか確認\n"
        formatted += "   • requirements.txt から依存関係をインストール\n"
        
        return formatted
    
    def format_user_friendly_error(self, error: CLIError) -> str:
        """ユーザーフレンドリーなエラーメッセージを生成"""
        # エラータイプ別の整形
        if error.error_code == "FILE_NOT_FOUND":
            return self._format_file_not_found_error(error)
        elif error.error_code == "PERMISSION_DENIED":
            return self.format_permission_error(error.details or "")
        elif error.error_code == "TIMEOUT":
            return self.format_timeout_error(600)  # デフォルト値
        elif error.error_code == "INVALID_VALUE":
            return self._format_invalid_value_error(error)
        else:
            return self._format_generic_error(error)
    
    def _format_file_not_found_error(self, error: CLIError) -> str:
        """ファイル未発見エラーを整形"""
        formatted = f"📁 ファイルが見つかりません: {error.message}\n"
        formatted += "\n💡 解決方法:\n"
        formatted += "   • ファイルパスが正しいか確認\n"
        formatted += "   • ファイルが存在するか確認\n"
        formatted += "   • 相対パスではなく絶対パスを使用\n"
        
        return formatted
    
    def _format_invalid_value_error(self, error: CLIError) -> str:
        """無効な値エラーを整形"""
        formatted = f"⚠️  無効な設定値: {error.message}\n"
        
        if error.suggestion:
            formatted += f"\n💡 {error.suggestion}\n"
        
        formatted += "\n📖 使用可能な値については --help を参照してください"
        
        return formatted
    
    def _format_generic_error(self, error: CLIError) -> str:
        """汎用エラーを整形"""
        formatted = f"❌ エラー: {error.message}\n"
        
        if error.details and self.verbose:
            formatted += f"   詳細: {error.details}\n"
        
        if error.suggestion:
            formatted += f"\n💡 {error.suggestion}\n"
        
        if error.documentation_link:
            formatted += f"\n📖 参考: {error.documentation_link}\n"
        
        return formatted
```

## 例外キャッチャーサービス

### GlobalExceptionHandler
```python
import signal
import atexit
from contextlib import contextmanager

class GlobalExceptionHandler:
    """グローバル例外ハンドラー"""
    
    def __init__(self, error_handler: ErrorHandler):
        self.error_handler = error_handler
        self.logger = logging.getLogger(__name__)
        self.cleanup_functions: List[Callable] = []
    
    def setup_global_handlers(self):
        """グローバル例外ハンドラーを設定"""
        # 未処理例外ハンドラー
        sys.excepthook = self._handle_unhandled_exception
        
        # シグナルハンドラー
        signal.signal(signal.SIGINT, self._handle_sigint)
        signal.signal(signal.SIGTERM, self._handle_sigterm)
        
        # 終了時クリーンアップ
        atexit.register(self._cleanup_on_exit)
    
    def _handle_unhandled_exception(self, exc_type, exc_value, exc_traceback):
        """未処理例外を処理"""
        if issubclass(exc_type, KeyboardInterrupt):
            # KeyboardInterruptは別途処理
            self._handle_keyboard_interrupt()
            return
        
        # 例外情報をログに記録
        self.logger.error(
            "未処理例外が発生しました",
            exc_info=(exc_type, exc_value, exc_traceback)
        )
        
        # CLIErrorに変換して処理
        cli_error = CLIError(
            error_type="system",
            error_code="UNHANDLED_EXCEPTION",
            message=f"予期しないエラーが発生しました: {exc_value}",
            details=f"例外タイプ: {exc_type.__name__}"
        )
        
        exit_code = self.error_handler.handle_cli_error(cli_error)
        sys.exit(exit_code)
    
    def _handle_sigint(self, signum, frame):
        """SIGINT (Ctrl+C) を処理"""
        self._handle_keyboard_interrupt()
    
    def _handle_sigterm(self, signum, frame):
        """SIGTERM を処理"""
        self.logger.info("SIGTERM を受信しました。プロセスを終了します。")
        self._cleanup_and_exit(ExitCodeManager.EXIT_USER_INTERRUPTED)
    
    def _handle_keyboard_interrupt(self):
        """キーボード割り込みを処理"""
        print("\n\n⚠️  実行が中断されました", file=sys.stderr)
        
        cli_error = CLIError(
            error_type="user",
            error_code="USER_INTERRUPTED",
            message="ユーザーによって実行が中断されました"
        )
        
        exit_code = self.error_handler.handle_cli_error(cli_error)
        self._cleanup_and_exit(exit_code)
    
    def _cleanup_and_exit(self, exit_code: int):
        """クリーンアップして終了"""
        # 登録されたクリーンアップ関数を実行
        for cleanup_func in self.cleanup_functions:
            try:
                cleanup_func()
            except Exception as e:
                self.logger.error(f"クリーンアップエラー: {e}")
        
        sys.exit(exit_code)
    
    def _cleanup_on_exit(self):
        """終了時クリーンアップ"""
        self.logger.debug("プロセス終了時クリーンアップを実行")
    
    def register_cleanup(self, cleanup_func: Callable):
        """クリーンアップ関数を登録"""
        self.cleanup_functions.append(cleanup_func)
    
    @contextmanager
    def error_context(self, context_name: str):
        """エラーコンテキストマネージャー"""
        try:
            yield
        except Exception as e:
            # コンテキスト情報付きでエラーを処理
            exit_code = self.error_handler.handle_exception(e, context_name)
            sys.exit(exit_code)
```

## 統合エラーハンドリングサービス

### IntegratedErrorHandler
```python
class IntegratedErrorHandler:
    """統合エラーハンドリングサービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.error_handler = ErrorHandler(config)
        self.exit_code_manager = ExitCodeManager()
        self.message_formatter = ErrorMessageFormatter(config)
        self.global_handler = GlobalExceptionHandler(self.error_handler)
        
        # グローバルハンドラーを設定
        self.global_handler.setup_global_handlers()
    
    def handle_validation_errors(self, errors: List[str]) -> int:
        """検証エラーを処理"""
        if not errors:
            return 0
        
        # エラーメッセージを整形して表示
        formatted_message = self.message_formatter.format_validation_errors(errors)
        print(formatted_message, file=sys.stderr)
        
        # CLIErrorとして記録
        cli_error = CLIError(
            error_type="config",
            error_code="VALIDATION_ERROR",
            message="設定の検証に失敗しました",
            details="; ".join(errors)
        )
        
        return self.error_handler.handle_cli_error(cli_error)
    
    def handle_execution_failure(self, execution_result: ExecutionResult) -> int:
        """実行失敗を処理"""
        return self.error_handler.handle_execution_result(execution_result)
    
    def get_final_exit_code(self, execution_result: ExecutionResult) -> int:
        """最終的な終了コードを決定"""
        exit_code = self.exit_code_manager.get_exit_code(
            execution_result, 
            self.error_handler.error_history
        )
        
        self.exit_code_manager.log_exit_code(exit_code)
        return exit_code
    
    def register_cleanup(self, cleanup_func: Callable):
        """クリーンアップ関数を登録"""
        self.global_handler.register_cleanup(cleanup_func)
    
    def error_context(self, context_name: str):
        """エラーコンテキストを取得"""
        return self.global_handler.error_context(context_name)
```

---
*作成日: 2025年12月13日*
*Unit5 - ステップ5: エラーハンドリングサービス設計*