# Unit5: 統合サービス設計・拡張機能・設計検証

## CLIOrchestrator 統合サービス設計

### メインオーケストレーター
```python
import sys
import asyncio
import logging
from typing import Optional, List
from .data_structures import CLIConfig, ExecutionResult, CommandLineArgs
from .argument_parser import ArgumentParser
from .execution_controller import ExecutionController
from .progress_reporter import IntegratedProgressManager
from .error_handler import IntegratedErrorHandler
from .help_formatter import IntegratedHelpService
from .batch_processor import IntegratedBatchService

class CLIOrchestrator:
    """CLI統合オーケストレーター - メイン実行制御"""
    
    def __init__(self):
        self.logger = None  # 後で初期化
        self.config: Optional[CLIConfig] = None
        self.error_handler: Optional[IntegratedErrorHandler] = None
        self.progress_manager: Optional[IntegratedProgressManager] = None
        self.help_service = IntegratedHelpService()
    
    async def main(self, args: Optional[List[str]] = None) -> int:
        """メイン実行エントリーポイント"""
        try:
            # コマンドライン引数を解析
            cli_args = self._parse_arguments(args)
            
            # ヘルプ・バージョン表示の処理
            if cli_args.help:
                self.help_service.handle_help_request("main")
                return 0
            
            if cli_args.version:
                self.help_service.handle_help_request("version")
                return 0
            
            # 基本的な引数検証
            validation_errors = cli_args.validate_basic()
            if validation_errors:
                print("❌ 引数エラー:", file=sys.stderr)
                for error in validation_errors:
                    print(f"  • {error}", file=sys.stderr)
                print(f"\n💡 ヘルプを表示: aidlc --help", file=sys.stderr)
                return 1
            
            # CLI設定を作成
            self.config = cli_args.to_cli_config()
            
            # サービスを初期化
            self._initialize_services()
            
            # 初回実行時ヘルプ
            if self.help_service.should_show_first_time_help():
                self.help_service.handle_help_request("first-time")
            
            # 設定を検証
            config_errors = self.config.validate()
            if config_errors:
                return self.error_handler.handle_validation_errors(config_errors)
            
            # 実行開始
            self.progress_manager.start_execution()
            
            # メイン実行
            execution_result = await self._execute_main_pipeline()
            
            # 実行完了
            self.progress_manager.finish_execution(execution_result)
            
            # 完了時ヘルプ
            if execution_result.success:
                self.help_service.handle_help_request("completion", execution_result=execution_result)
            
            # 最終的な終了コードを決定
            return self.error_handler.get_final_exit_code(execution_result)
            
        except KeyboardInterrupt:
            print("\n⚠️  実行が中断されました", file=sys.stderr)
            return 130
        except Exception as e:
            # 予期しないエラー
            if self.error_handler:
                return self.error_handler.handle_exception(e, "main")
            else:
                print(f"❌ 予期しないエラー: {str(e)}", file=sys.stderr)
                return 3
    
    def _parse_arguments(self, args: Optional[List[str]]) -> CommandLineArgs:
        """コマンドライン引数を解析"""
        parser = ArgumentParser()
        return parser.parse_arguments(args)
    
    def _initialize_services(self):
        """サービスを初期化"""
        # エラーハンドラーを初期化
        self.error_handler = IntegratedErrorHandler(self.config)
        
        # 進捗管理を初期化
        self.progress_manager = IntegratedProgressManager(self.config)
        
        # ログを初期化
        self.logger = logging.getLogger(__name__)
        
        # クリーンアップ関数を登録
        self.error_handler.register_cleanup(self._cleanup_resources)
    
    async def _execute_main_pipeline(self) -> ExecutionResult:
        """メインパイプラインを実行"""
        try:
            # 実行制御を初期化
            controller = ExecutionController(self.config)
            
            # 進捗コールバックを設定
            controller.set_progress_callback(self.progress_manager.update_progress)
            
            # パイプラインを実行
            with self.error_handler.error_context("main_pipeline"):
                execution_result = await controller.execute_full_pipeline()
            
            return execution_result
            
        except Exception as e:
            self.logger.error(f"メインパイプライン実行エラー: {str(e)}")
            
            # エラー用の実行結果を作成
            error_result = ExecutionResult(
                success=False,
                exit_code=2,
                execution_time_seconds=0.0,
                executed_units=[],
                completed_units=[],
                failed_units=[]
            )
            error_result.add_error(f"メインパイプライン実行エラー: {str(e)}")
            error_result.finalize()
            
            return error_result
    
    def _cleanup_resources(self):
        """リソースクリーンアップ"""
        try:
            if self.progress_manager:
                self.progress_manager.progress_reporter.stop_spinner()
            
            self.logger.debug("リソースクリーンアップ完了")
        except Exception as e:
            print(f"クリーンアップエラー: {e}", file=sys.stderr)
```

## 拡張機能設計

### インタラクティブモード拡張ポイント
```python
class InteractiveModeExtension:
    """インタラクティブモード拡張（将来実装）"""
    
    def __init__(self, orchestrator: CLIOrchestrator):
        self.orchestrator = orchestrator
        self.logger = logging.getLogger(__name__)
    
    async def start_interactive_mode(self):
        """インタラクティブモードを開始"""
        print("🤖 AIDLC インタラクティブモード")
        print("終了するには 'quit' または 'exit' を入力してください\n")
        
        while True:
            try:
                command = input("aidlc> ").strip()
                
                if command.lower() in ['quit', 'exit', 'q']:
                    print("インタラクティブモードを終了します。")
                    break
                
                # コマンドを解析して実行
                await self._process_interactive_command(command)
                
            except KeyboardInterrupt:
                print("\nインタラクティブモードを終了します。")
                break
            except EOFError:
                print("\nインタラクティブモードを終了します。")
                break
    
    async def _process_interactive_command(self, command: str):
        """インタラクティブコマンドを処理"""
        # 将来実装: コマンド解析と実行
        pass

class CommandExtensionRegistry:
    """コマンド拡張レジストリ"""
    
    def __init__(self):
        self.extensions = {}
        self.logger = logging.getLogger(__name__)
    
    def register_extension(self, name: str, extension_class):
        """拡張機能を登録"""
        self.extensions[name] = extension_class
        self.logger.info(f"拡張機能を登録: {name}")
    
    def get_extension(self, name: str):
        """拡張機能を取得"""
        return self.extensions.get(name)
    
    def list_extensions(self) -> List[str]:
        """登録済み拡張機能一覧を取得"""
        return list(self.extensions.keys())
```

### CI/CD統合拡張ポイント
```python
class CICDIntegrationExtension:
    """CI/CD統合拡張"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.logger = logging.getLogger(__name__)
    
    def setup_github_actions_integration(self, execution_result: ExecutionResult):
        """GitHub Actions統合を設定"""
        if not os.getenv('GITHUB_ACTIONS'):
            return
        
        # GitHub Actions出力を設定
        self._set_github_outputs(execution_result)
        
        # GitHub Actions サマリーを作成
        self._create_github_summary(execution_result)
        
        # アーティファクトの準備
        self._prepare_artifacts(execution_result)
    
    def _set_github_outputs(self, execution_result: ExecutionResult):
        """GitHub Actions出力を設定"""
        outputs = {
            "success": str(execution_result.success).lower(),
            "exit_code": str(execution_result.exit_code),
            "execution_time": f"{execution_result.execution_time_seconds:.2f}",
            "generated_files_count": str(len(execution_result.generated_files))
        }
        
        # 評価結果の出力
        if execution_result.evaluation_results:
            outputs["overall_score"] = str(execution_result.evaluation_results.get('overall_score', 0))
            outputs["security_score"] = str(execution_result.evaluation_results.get('pillar_scores', {}).get('security', 0))
        
        # GITHUB_OUTPUTファイルに書き込み
        github_output = os.getenv('GITHUB_OUTPUT')
        if github_output:
            with open(github_output, 'a', encoding='utf-8') as f:
                for key, value in outputs.items():
                    f.write(f"{key}={value}\n")
    
    def _create_github_summary(self, execution_result: ExecutionResult):
        """GitHub Actions サマリーを作成"""
        github_step_summary = os.getenv('GITHUB_STEP_SUMMARY')
        if not github_step_summary:
            return
        
        summary = execution_result.get_summary()
        
        markdown_summary = f"""
# 🔍 AIDLC分析結果

## 📊 実行サマリー

| 項目 | 値 |
|------|-----|
| 実行結果 | {'✅ 成功' if execution_result.success else '❌ 失敗'} |
| 実行時間 | {summary['execution_time']} |
| 完了ユニット | {summary['completed_units']} |
| 失敗ユニット | {summary['failed_units']} |
| 生成ファイル | {summary['generated_files']} |

## 📁 生成されたファイル

"""
        
        for file_path in execution_result.generated_files:
            file_name = os.path.basename(file_path)
            markdown_summary += f"- 📄 `{file_name}`\n"
        
        if execution_result.errors:
            markdown_summary += "\n## ❌ エラー\n\n"
            for error in execution_result.errors:
                markdown_summary += f"- {error}\n"
        
        if execution_result.warnings:
            markdown_summary += "\n## ⚠️ 警告\n\n"
            for warning in execution_result.warnings:
                markdown_summary += f"- {warning}\n"
        
        with open(github_step_summary, 'w', encoding='utf-8') as f:
            f.write(markdown_summary)
    
    def _prepare_artifacts(self, execution_result: ExecutionResult):
        """アーティファクトを準備"""
        # 生成されたファイルをアーティファクト用ディレクトリにコピー
        artifact_dir = os.path.join(self.config.output_path, "artifacts")
        os.makedirs(artifact_dir, exist_ok=True)
        
        for file_path in execution_result.generated_files:
            if os.path.exists(file_path):
                import shutil
                file_name = os.path.basename(file_path)
                artifact_path = os.path.join(artifact_dir, file_name)
                shutil.copy2(file_path, artifact_path)
        
        self.logger.info(f"アーティファクトを準備しました: {artifact_dir}")
```

## 設計検証

### ユーザーストーリー受け入れ基準との整合性確認

#### US-015: コマンドライン実行
**受け入れ基準**:
- [x] 基本的なコマンドライン実行
- [x] 進捗表示機能
- [x] エラーハンドリング
- [x] ヘルプ・使用方法表示
- [x] CI/CD統合対応

**実装確認**:
- ✅ `CLIOrchestrator.main()` でフル機能実装
- ✅ `ArgumentParser` で包括的な引数解析
- ✅ `ProgressReporter` で詳細な進捗表示
- ✅ `IntegratedErrorHandler` で堅牢なエラー処理
- ✅ `IntegratedHelpService` で充実したヘルプ機能
- ✅ `CICDReporter` でCI/CD統合機能

### 全ユニットとのオーケストレーション機能確認

#### Unit間連携の検証
```python
# Unit1 → Unit2 → Unit3 → Unit4 の順次実行
execution_flow = [
    {
        'unit': 'unit1_project_discovery',
        'input': 'project_path',
        'output': 'project_info + file_analysis',
        'next_unit_input': 'project_structure_data'
    },
    {
        'unit': 'unit2_evaluation_engine', 
        'input': 'project_structure_data',
        'output': 'evaluation_results',
        'next_unit_input': 'evaluation_data'
    },
    {
        'unit': 'unit3_cdk_mcp_integration',
        'input': 'project_structure_data',
        'output': 'cdk_nag_results',
        'next_unit_input': 'cdk_analysis_data'
    },
    {
        'unit': 'unit4_report_generation',
        'input': 'evaluation_data + cdk_analysis_data',
        'output': 'generated_reports',
        'next_unit_input': None
    }
]
```

**オーケストレーション確認**:
- ✅ `ExecutionController` で適切な実行順序制御
- ✅ 依存関係に基づく実行計画生成
- ✅ ユニット間データ受け渡しの設計
- ✅ エラー時の処理継続判定
- ✅ 部分実行（スキップ）機能の対応

### CI/CDパイプライン統合要件の確認

#### GitHub Actions統合
```yaml
# .github/workflows/aidlc-analysis.yml
name: AIDLC Analysis
on: [push, pull_request]

jobs:
  aidlc-analysis:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'
      
      - name: Install AIDLC
        run: pip install aidlc
      
      - name: Run AIDLC Analysis
        run: |
          aidlc ./cdk-project --quiet --format json --output ./reports/
        id: aidlc
      
      - name: Upload Reports
        uses: actions/upload-artifact@v3
        with:
          name: aidlc-reports
          path: ./reports/
      
      - name: Comment PR
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v6
        with:
          script: |
            const fs = require('fs');
            const report = JSON.parse(fs.readFileSync('./reports/ci_report.json'));
            
            const comment = `## 🔍 AIDLC分析結果
            
            **実行結果**: ${report.status === 'success' ? '✅ 成功' : '❌ 失敗'}
            **実行時間**: ${report.execution_time_seconds}秒
            **総合スコア**: ${report.evaluation?.overall_score || 'N/A'}点
            
            詳細なレポートはArtifactsをご確認ください。`;
            
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: comment
            });
```

#### Jenkins統合
```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('AIDLC Analysis') {
            steps {
                script {
                    def exitCode = sh(
                        script: 'aidlc ./cdk-project --quiet --format json --output ./reports/',
                        returnStatus: true
                    )
                    
                    // レポートをアーカイブ
                    archiveArtifacts artifacts: 'reports/**/*', fingerprint: true
                    
                    // 結果を解析
                    def report = readJSON file: 'reports/ci_report.json'
                    
                    if (exitCode != 0) {
                        error("AIDLC analysis failed with exit code: ${exitCode}")
                    }
                    
                    // スコアに基づく判定
                    if (report.evaluation?.overall_score < 70) {
                        unstable("Security score is below threshold: ${report.evaluation.overall_score}")
                    }
                }
            }
        }
    }
    
    post {
        always {
            publishHTML([
                allowMissing: false,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: 'reports',
                reportFiles: '*.md',
                reportName: 'AIDLC Report'
            ])
        }
    }
}
```

**CI/CD統合確認**:
- ✅ `--quiet` オプションで進捗表示抑制
- ✅ `--format json` でマシン可読な出力
- ✅ 適切な終了コード設定
- ✅ GitHub Actions出力変数の設定
- ✅ アーティファクト用ファイル準備
- ✅ JUnit XML形式レポート生成

## 設計品質の検証

### アーキテクチャ原則の遵守
- ✅ **単一責任原則**: 各サービスが明確な責任を持つ
- ✅ **開放閉鎖原則**: 拡張ポイントを提供し、新機能追加が容易
- ✅ **依存性逆転原則**: インターフェースベースの疎結合設計
- ✅ **関心の分離**: CLI解析、実行制御、進捗表示、エラー処理を分離

### ユーザビリティの確保
- ✅ 直感的なコマンド構造
- ✅ 分かりやすいエラーメッセージ
- ✅ 豊富なヘルプとドキュメント
- ✅ 進捗表示による実行状況の可視化

### 拡張性の確保
- ✅ 新しいコマンドオプションの追加が容易
- ✅ インタラクティブモードの追加準備
- ✅ バッチ処理機能の拡張準備
- ✅ CI/CD統合機能の拡張対応

### パフォーマンス考慮事項
- ✅ 非同期処理による応答性向上
- ✅ 並行処理制御によるリソース管理
- ✅ タイムアウト処理による無限待機防止
- ✅ メモリ使用量監視とクリーンアップ

## 検証結果サマリー

### 完了した設計要素
1. ✅ 包括的なデータ構造設計
2. ✅ コマンドライン解析サービス
3. ✅ 実行制御サービス
4. ✅ 進捗表示サービス
5. ✅ エラーハンドリングサービス
6. ✅ ヘルプ・使用方法表示サービス
7. ✅ バッチ処理サービス（将来拡張用）
8. ✅ 統合オーケストレーションサービス
9. ✅ 拡張機能設計
10. ✅ 設計検証

### 品質確認項目
- ✅ ユーザーストーリーの受け入れ基準を満たす
- ✅ 全ユニットとの適切なオーケストレーション
- ✅ CI/CDパイプライン統合要件を満たす
- ✅ 拡張性と保守性を考慮した設計
- ✅ 適切なエラーハンドリングとユーザビリティ
- ✅ パフォーマンス要件を満たす設計

### 次のステップ
Unit5の設計が完了しました。全ユニット（Unit1-5）の設計が完了し、次は実装フェーズに移行できます。

---
*作成日: 2025年12月13日*
*Unit5 - ステップ8-10: 統合サービス設計・拡張機能・設計検証*