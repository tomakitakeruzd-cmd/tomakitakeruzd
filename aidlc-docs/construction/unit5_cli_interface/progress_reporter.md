# Unit5: 進捗表示サービス設計

## ProgressReporter サービス設計

### 基本クラス構造
```python
import sys
import time
import threading
from typing import Optional, Dict, Any
from .data_structures import ProgressInfo, CLIConfig

class ProgressReporter:
    """進捗表示サービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.logger = logging.getLogger(__name__)
        
        # 表示制御
        self.quiet_mode = config.quiet
        self.verbose_mode = config.verbose
        
        # 進捗バー制御
        self.show_progress_bar = not config.quiet and sys.stdout.isatty()
        self.last_progress_line = ""
        
        # スピナー制御
        self.spinner_active = False
        self.spinner_thread: Optional[threading.Thread] = None
        self.spinner_chars = "⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏"
        self.spinner_index = 0
    
    def report_progress(self, progress: ProgressInfo):
        """進捗を報告"""
        if self.quiet_mode:
            return
        
        if self.verbose_mode:
            self._show_detailed_progress(progress)
        else:
            self._show_simple_progress(progress)
    
    def _show_simple_progress(self, progress: ProgressInfo):
        """シンプルな進捗表示"""
        if not self.show_progress_bar:
            # TTYでない場合はログ出力のみ
            self.logger.info(progress.get_simple_message())
            return
        
        # 進捗バーを表示
        progress_bar = self._create_progress_bar(progress)
        message = f"\r{progress_bar} {progress.get_simple_message()}"
        
        # 前回の行をクリア
        if self.last_progress_line:
            sys.stdout.write("\r" + " " * len(self.last_progress_line) + "\r")
        
        # 新しい進捗を表示
        sys.stdout.write(message)
        sys.stdout.flush()
        
        self.last_progress_line = message
        
        # 完了時は改行
        if progress.overall_progress >= 1.0:
            sys.stdout.write("\n")
            self.last_progress_line = ""
    
    def _show_detailed_progress(self, progress: ProgressInfo):
        """詳細な進捗表示"""
        # 前回の行をクリア
        if self.last_progress_line and self.show_progress_bar:
            sys.stdout.write("\r" + " " * len(self.last_progress_line) + "\r")
        
        # 詳細情報を表示
        details = progress.get_detailed_info()
        
        if self.show_progress_bar:
            # インタラクティブモード
            progress_bar = self._create_progress_bar(progress)
            unit_bar = self._create_unit_progress_bar(progress)
            
            message = f"""
{progress_bar} 全体進捗: {details['progress']['overall_percentage']}%
{unit_bar} {progress.current_unit}: {details['progress']['unit_percentage']}%
現在のステップ: {progress.current_step}
経過時間: {details['timing']['elapsed_seconds']:.1f}秒
推定残り時間: {details['timing']['estimated_remaining_seconds']:.1f}秒
"""
            sys.stdout.write(message)
            sys.stdout.flush()
            self.last_progress_line = message.split('\n')[-2]  # 最後の行
        else:
            # 非インタラクティブモード
            self.logger.info(f"進捗: {details['progress']['overall_percentage']}% - {progress.current_message}")
            if progress.current_step:
                self.logger.info(f"  ステップ: {progress.current_step} ({details['progress']['unit_percentage']}%)")
    
    def _create_progress_bar(self, progress: ProgressInfo, width: int = 30) -> str:
        """進捗バーを作成"""
        filled_width = int(progress.overall_progress * width)
        bar = "█" * filled_width + "░" * (width - filled_width)
        percentage = progress.get_progress_percentage()
        return f"[{bar}] {percentage:3d}%"
    
    def _create_unit_progress_bar(self, progress: ProgressInfo, width: int = 20) -> str:
        """ユニット進捗バーを作成"""
        filled_width = int(progress.unit_progress * width)
        bar = "▓" * filled_width + "░" * (width - filled_width)
        percentage = progress.get_unit_progress_percentage()
        return f"[{bar}] {percentage:3d}%"
    
    def start_spinner(self, message: str = "処理中..."):
        """スピナーを開始"""
        if self.quiet_mode or not self.show_progress_bar:
            return
        
        self.spinner_active = True
        self.spinner_thread = threading.Thread(
            target=self._spinner_worker,
            args=(message,),
            daemon=True
        )
        self.spinner_thread.start()
    
    def stop_spinner(self):
        """スピナーを停止"""
        if self.spinner_active:
            self.spinner_active = False
            if self.spinner_thread:
                self.spinner_thread.join(timeout=1.0)
            
            # スピナー行をクリア
            if self.show_progress_bar:
                sys.stdout.write("\r" + " " * 50 + "\r")
                sys.stdout.flush()
    
    def _spinner_worker(self, message: str):
        """スピナーワーカー"""
        while self.spinner_active:
            char = self.spinner_chars[self.spinner_index % len(self.spinner_chars)]
            sys.stdout.write(f"\r{char} {message}")
            sys.stdout.flush()
            
            self.spinner_index += 1
            time.sleep(0.1)
    
    def show_completion_summary(self, execution_result):
        """完了サマリーを表示"""
        if self.quiet_mode:
            return
        
        summary = execution_result.get_summary()
        
        print("\n" + "="*50)
        print("実行完了サマリー")
        print("="*50)
        
        if execution_result.success:
            print("✅ 実行成功")
        else:
            print("❌ 実行失敗")
        
        print(f"実行時間: {summary['execution_time']}")
        print(f"完了ユニット: {summary['completed_units']}")
        print(f"失敗ユニット: {summary['failed_units']}")
        print(f"生成ファイル: {summary['generated_files']}")
        
        if summary['errors'] > 0:
            print(f"エラー: {summary['errors']}件")
        
        if summary['warnings'] > 0:
            print(f"警告: {summary['warnings']}件")
        
        # 生成されたファイル一覧
        if execution_result.generated_files:
            print("\n生成されたファイル:")
            for file_path in execution_result.generated_files:
                print(f"  📄 {file_path}")
        
        print("="*50)
```

## ログ出力制御サービス

### LoggingController
```python
import logging
import logging.handlers
import sys
from pathlib import Path
from .data_structures import LoggingConfig

class LoggingController:
    """ログ出力制御サービス"""
    
    def __init__(self, config: LoggingConfig):
        self.config = config
        self.logger = None
        self._setup_logging()
    
    def _setup_logging(self):
        """ログ設定を初期化"""
        # ルートロガーを取得
        self.logger = logging.getLogger()
        self.logger.setLevel(getattr(logging, self.config.level))
        
        # 既存のハンドラーをクリア
        for handler in self.logger.handlers[:]:
            self.logger.removeHandler(handler)
        
        # フォーマッターを作成
        formatter = logging.Formatter(self.config.format)
        
        # コンソールハンドラーを設定
        if self.config.console_enabled:
            console_handler = logging.StreamHandler(sys.stdout)
            console_handler.setLevel(getattr(logging, self.config.get_effective_console_level()))
            console_handler.setFormatter(formatter)
            self.logger.addHandler(console_handler)
        
        # ファイルハンドラーを設定
        if self.config.file_enabled:
            self._setup_file_handler(formatter)
    
    def _setup_file_handler(self, formatter):
        """ファイルハンドラーを設定"""
        # ログディレクトリを作成
        log_path = Path(self.config.file_path)
        log_path.parent.mkdir(parents=True, exist_ok=True)
        
        # ローテーティングファイルハンドラーを作成
        file_handler = logging.handlers.RotatingFileHandler(
            filename=self.config.file_path,
            maxBytes=self.config.file_max_size_mb * 1024 * 1024,
            backupCount=self.config.file_backup_count,
            encoding='utf-8'
        )
        
        file_handler.setLevel(getattr(logging, self.config.file_level))
        file_handler.setFormatter(formatter)
        self.logger.addHandler(file_handler)
    
    def log_execution_start(self, config):
        """実行開始ログ"""
        self.logger.info("="*50)
        self.logger.info("AIDLC実行開始")
        self.logger.info("="*50)
        self.logger.info(f"プロジェクトパス: {config.project_path}")
        self.logger.info(f"出力パス: {config.output_path}")
        self.logger.info(f"出力形式: {config.output_format}")
        self.logger.info(f"有効ユニット: {config.get_enabled_units()}")
    
    def log_execution_end(self, execution_result):
        """実行終了ログ"""
        self.logger.info("="*50)
        self.logger.info("AIDLC実行終了")
        self.logger.info("="*50)
        
        summary = execution_result.get_summary()
        self.logger.info(f"実行結果: {'成功' if execution_result.success else '失敗'}")
        self.logger.info(f"実行時間: {summary['execution_time']}")
        self.logger.info(f"完了ユニット: {summary['completed_units']}")
        self.logger.info(f"失敗ユニット: {summary['failed_units']}")
        
        if execution_result.errors:
            self.logger.error("エラー一覧:")
            for error in execution_result.errors:
                self.logger.error(f"  - {error}")
        
        if execution_result.warnings:
            self.logger.warning("警告一覧:")
            for warning in execution_result.warnings:
                self.logger.warning(f"  - {warning}")
    
    def log_unit_start(self, unit_name: str):
        """ユニット開始ログ"""
        self.logger.info(f"--- {unit_name} 開始 ---")
    
    def log_unit_end(self, unit_name: str, success: bool, duration: float):
        """ユニット終了ログ"""
        status = "成功" if success else "失敗"
        self.logger.info(f"--- {unit_name} 終了 ({status}, {duration:.2f}秒) ---")
    
    def get_log_file_info(self) -> Dict[str, Any]:
        """ログファイル情報を取得"""
        if not self.config.file_enabled:
            return {}
        
        log_path = Path(self.config.file_path)
        
        if not log_path.exists():
            return {"exists": False}
        
        stat = log_path.stat()
        
        return {
            "exists": True,
            "path": str(log_path),
            "size_bytes": stat.st_size,
            "size_mb": stat.st_size / 1024 / 1024,
            "modified_time": stat.st_mtime
        }
```

## CI/CD統合サービス

### CICDReporter
```python
import json
import os
from typing import Dict, Any

class CICDReporter:
    """CI/CD統合レポートサービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.logger = logging.getLogger(__name__)
    
    def generate_ci_report(self, execution_result) -> Dict[str, Any]:
        """CI/CD用レポートを生成"""
        summary = execution_result.get_summary()
        
        ci_report = {
            "status": "success" if execution_result.success else "failure",
            "exit_code": execution_result.exit_code,
            "execution_time_seconds": execution_result.execution_time_seconds,
            "timestamp": execution_result.start_time.isoformat(),
            "project_path": self.config.project_path,
            "summary": {
                "completed_units": summary['completed_units'],
                "failed_units": summary['failed_units'],
                "generated_files": summary['generated_files'],
                "errors": summary['errors'],
                "warnings": summary['warnings']
            },
            "units": {
                "executed": execution_result.executed_units,
                "completed": execution_result.completed_units,
                "failed": execution_result.failed_units
            },
            "outputs": {
                "generated_files": execution_result.generated_files
            },
            "issues": {
                "errors": execution_result.errors,
                "warnings": execution_result.warnings
            }
        }
        
        # 評価結果の追加
        if execution_result.evaluation_results:
            ci_report["evaluation"] = {
                "overall_score": execution_result.evaluation_results.get('overall_score', 0),
                "pillar_scores": execution_result.evaluation_results.get('pillar_scores', {}),
                "violations_count": execution_result.evaluation_results.get('violations', {}).get('total', 0)
            }
        
        return ci_report
    
    def export_ci_report(self, execution_result, output_path: str = None) -> str:
        """CI/CD用レポートをファイルに出力"""
        ci_report = self.generate_ci_report(execution_result)
        
        # 出力パスを決定
        if output_path is None:
            output_path = os.path.join(self.config.output_path, "ci_report.json")
        
        # ディレクトリを作成
        os.makedirs(os.path.dirname(output_path), exist_ok=True)
        
        # JSONファイルに出力
        with open(output_path, 'w', encoding='utf-8') as f:
            json.dump(ci_report, f, ensure_ascii=False, indent=2)
        
        self.logger.info(f"CI/CDレポートを出力しました: {output_path}")
        return output_path
    
    def set_github_actions_output(self, execution_result):
        """GitHub Actions用の出力を設定"""
        if not os.getenv('GITHUB_ACTIONS'):
            return
        
        summary = execution_result.get_summary()
        
        # GitHub Actions出力
        outputs = {
            "success": str(execution_result.success).lower(),
            "exit_code": str(execution_result.exit_code),
            "execution_time": summary['execution_time'],
            "completed_units": str(summary['completed_units']),
            "failed_units": str(summary['failed_units']),
            "generated_files": str(summary['generated_files'])
        }
        
        # 評価スコアの出力
        if execution_result.evaluation_results:
            outputs["overall_score"] = str(execution_result.evaluation_results.get('overall_score', 0))
        
        # GITHUB_OUTPUTファイルに書き込み
        github_output = os.getenv('GITHUB_OUTPUT')
        if github_output:
            with open(github_output, 'a', encoding='utf-8') as f:
                for key, value in outputs.items():
                    f.write(f"{key}={value}\n")
        
        self.logger.info("GitHub Actions出力を設定しました")
    
    def create_junit_xml(self, execution_result) -> str:
        """JUnit XML形式のレポートを作成"""
        # 簡易的なJUnit XML生成
        xml_content = f"""<?xml version="1.0" encoding="UTF-8"?>
<testsuite name="AIDLC" tests="{len(execution_result.executed_units)}" 
           failures="{len(execution_result.failed_units)}" 
           time="{execution_result.execution_time_seconds:.2f}">
"""
        
        for unit in execution_result.executed_units:
            if unit in execution_result.completed_units:
                xml_content += f'  <testcase name="{unit}" classname="AIDLC" time="0"/>\n'
            else:
                error_msg = next((err for err in execution_result.errors if unit in err), "Unknown error")
                xml_content += f"""  <testcase name="{unit}" classname="AIDLC" time="0">
    <failure message="{error_msg}"/>
  </testcase>
"""
        
        xml_content += "</testsuite>"
        
        # ファイルに出力
        output_path = os.path.join(self.config.output_path, "junit_report.xml")
        os.makedirs(os.path.dirname(output_path), exist_ok=True)
        
        with open(output_path, 'w', encoding='utf-8') as f:
            f.write(xml_content)
        
        self.logger.info(f"JUnit XMLレポートを出力しました: {output_path}")
        return output_path
```

## 統合進捗管理サービス

### IntegratedProgressManager
```python
class IntegratedProgressManager:
    """統合進捗管理サービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.progress_reporter = ProgressReporter(config)
        self.logging_controller = LoggingController(config.get_log_config())
        self.cicd_reporter = CICDReporter(config)
        
        self.current_progress: Optional[ProgressInfo] = None
    
    def start_execution(self):
        """実行開始"""
        self.logging_controller.log_execution_start(self.config)
        
        if not self.config.quiet:
            print("🚀 AIDLC実行開始")
            print(f"📁 プロジェクト: {self.config.project_path}")
            print(f"📊 出力先: {self.config.output_path}")
    
    def update_progress(self, progress: ProgressInfo):
        """進捗更新"""
        self.current_progress = progress
        self.progress_reporter.report_progress(progress)
    
    def start_unit(self, unit_name: str):
        """ユニット開始"""
        self.logging_controller.log_unit_start(unit_name)
        
        if not self.config.quiet:
            unit_display_names = {
                "unit1_project_discovery": "📋 プロジェクト発見",
                "unit2_evaluation_engine": "🔍 評価エンジン",
                "unit3_cdk_mcp_integration": "🔧 CDK統合",
                "unit4_report_generation": "📝 レポート生成"
            }
            display_name = unit_display_names.get(unit_name, unit_name)
            print(f"\n{display_name} 開始...")
    
    def end_unit(self, unit_name: str, success: bool, duration: float):
        """ユニット終了"""
        self.logging_controller.log_unit_end(unit_name, success, duration)
        
        if not self.config.quiet:
            status_icon = "✅" if success else "❌"
            print(f"{status_icon} {unit_name} 完了 ({duration:.1f}秒)")
    
    def finish_execution(self, execution_result):
        """実行終了"""
        self.progress_reporter.stop_spinner()
        self.progress_reporter.show_completion_summary(execution_result)
        self.logging_controller.log_execution_end(execution_result)
        
        # CI/CD統合
        if self.config.output_format in ["json", "both"]:
            self.cicd_reporter.export_ci_report(execution_result)
        
        # GitHub Actions統合
        self.cicd_reporter.set_github_actions_output(execution_result)
        
        if not self.config.quiet:
            if execution_result.success:
                print("\n🎉 実行が正常に完了しました！")
            else:
                print("\n💥 実行中にエラーが発生しました。")
```

---
*作成日: 2025年12月13日*
*Unit5 - ステップ4: 進捗表示サービス設計*