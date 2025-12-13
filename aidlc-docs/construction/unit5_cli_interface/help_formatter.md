# Unit5: ヘルプ・使用方法表示サービス設計

## HelpFormatter サービス設計

### 基本クラス構造
```python
import sys
from typing import List, Dict, Any
from .data_structures import CLIConfig

class HelpFormatter:
    """ヘルプ・使用方法表示サービス"""
    
    def __init__(self):
        self.app_name = "aidlc"
        self.version = "1.0.0-MVP"
        self.description = "AWS Well-Architected Framework レビューAIエージェント"
    
    def show_help(self):
        """メインヘルプを表示"""
        help_text = self._generate_main_help()
        print(help_text)
    
    def show_version(self):
        """バージョン情報を表示"""
        version_text = self._generate_version_info()
        print(version_text)
    
    def show_examples(self):
        """使用例を表示"""
        examples_text = self._generate_examples()
        print(examples_text)
    
    def show_quick_start(self):
        """クイックスタートガイドを表示"""
        quick_start_text = self._generate_quick_start()
        print(quick_start_text)
    
    def _generate_main_help(self) -> str:
        """メインヘルプテキストを生成"""
        return f"""
{self.app_name} - {self.description}

使用方法:
  {self.app_name} [オプション] <プロジェクトパス>

引数:
  プロジェクトパス          分析対象のCDKプロジェクトディレクトリ

基本オプション:
  -h, --help              このヘルプを表示
  -v, --version           バージョン情報を表示
  -o, --output PATH       レポート出力パス (デフォルト: ./reports)
  -f, --format FORMAT     出力形式 [markdown|json|both] (デフォルト: markdown)
  --verbose               詳細ログを出力
  --quiet                 進捗表示を抑制 (CI/CD用)

実行制御オプション:
  --skip-discovery        プロジェクト発見をスキップ
  --skip-evaluation       評価エンジンをスキップ
  --skip-cdk              CDK統合をスキップ
  --skip-report           レポート生成をスキップ

出力制御オプション:
  --no-action-plan        アクションプランを除外
  --no-technical-details  技術的詳細を除外

パフォーマンスオプション:
  --timeout SECONDS       実行タイムアウト (デフォルト: 600秒)
  --max-tasks NUM         最大並行タスク数 (デフォルト: 4)

ログオプション:
  --log-level LEVEL       ログレベル [DEBUG|INFO|WARNING|ERROR] (デフォルト: INFO)
  --log-file PATH         ログファイル出力パス

基本的な使用例:
  {self.app_name} ./my-cdk-project
  {self.app_name} ./my-cdk-project --output ./reports --verbose
  {self.app_name} ./my-cdk-project --quiet --format json

詳細な使用例: {self.app_name} --examples
クイックスタート: {self.app_name} --quick-start

サポート:
  GitHub: https://github.com/your-org/aidlc
  ドキュメント: https://docs.aidlc.dev
"""
    
    def _generate_version_info(self) -> str:
        """バージョン情報を生成"""
        return f"""
{self.app_name} {self.version}

{self.description}

Copyright (c) 2025 AIDLC Project
License: MIT License

ビルド情報:
  Python: {sys.version.split()[0]}
  プラットフォーム: {sys.platform}

コンポーネント:
  • Unit1: プロジェクト発見サービス
  • Unit2: 評価エンジン (セキュリティ柱)
  • Unit3: CDK MCP統合
  • Unit4: レポート生成・出力
  • Unit5: CLI・インターフェース

MVPバージョンの制限:
  • セキュリティ柱のみサポート
  • Markdownレポート出力のみ
  • 単一プロジェクト処理のみ
"""
    
    def _generate_examples(self) -> str:
        """使用例を生成"""
        return f"""
{self.app_name} - 詳細な使用例

1. 基本的な実行
   {self.app_name} ./my-cdk-project
   
   → セキュリティ柱を評価し、./reports/ にMarkdownレポートを出力

2. 出力パス指定
   {self.app_name} ./my-cdk-project --output ./custom-reports/
   
   → 指定したパスにレポートを出力

3. 詳細ログ付き実行
   {self.app_name} ./my-cdk-project --verbose --log-level DEBUG
   
   → 詳細なログとデバッグ情報を出力

4. CI/CDパイプライン統合
   {self.app_name} ./my-cdk-project --quiet --format json --output ./reports/result.json
   
   → 進捗表示を抑制し、JSON形式で結果を出力
   → 終了コードで成功/失敗を判定可能

5. 部分実行 (デバッグ用)
   {self.app_name} ./my-cdk-project --skip-report --verbose
   
   → レポート生成をスキップして評価のみ実行

6. タイムアウト調整
   {self.app_name} ./large-project --timeout 1200 --max-tasks 2
   
   → 大規模プロジェクト用にタイムアウトを20分に延長
   → 並行タスク数を制限してメモリ使用量を抑制

7. ログファイル出力
   {self.app_name} ./my-cdk-project --log-file ./logs/aidlc.log --log-level DEBUG
   
   → 詳細ログをファイルに出力

8. 最小限の出力
   {self.app_name} ./my-cdk-project --no-action-plan --no-technical-details
   
   → アクションプランと技術詳細を除外したシンプルなレポート

CI/CD統合例:

GitHub Actions:
```yaml
- name: Run AIDLC Analysis
  run: |
    aidlc ./cdk-project --quiet --format json --output ./reports/
    echo "exit_code=$?" >> $GITHUB_OUTPUT
  id: aidlc

- name: Upload Reports
  uses: actions/upload-artifact@v3
  with:
    name: aidlc-reports
    path: ./reports/
```

Jenkins:
```groovy
stage('AIDLC Analysis') {{
    script {{
        def exitCode = sh(
            script: 'aidlc ./cdk-project --quiet --format json',
            returnStatus: true
        )
        
        if (exitCode != 0) {{
            error("AIDLC analysis failed with exit code: ${{exitCode}}")
        }}
    }}
}}
```

終了コード:
  0  - 成功
  1  - 設定エラー
  2  - 実行エラー
  3  - システムエラー
  130 - ユーザー中断 (Ctrl+C)
"""
    
    def _generate_quick_start(self) -> str:
        """クイックスタートガイドを生成"""
        return f"""
{self.app_name} - クイックスタートガイド

🚀 5分で始めるAIDLC

ステップ1: インストール確認
  {self.app_name} --version
  
  → バージョン情報が表示されればインストール完了

ステップ2: 基本実行
  cd /path/to/your/cdk/project
  {self.app_name} .
  
  → 現在のディレクトリを分析してレポートを生成

ステップ3: 結果確認
  ls ./reports/
  
  → 生成されたレポートファイルを確認
  → *.md ファイルがMarkdownレポート
  → *.csv ファイルがアクションプラン

ステップ4: レポート閲覧
  # Markdownビューアーで開く
  code ./reports/your-project_report_*.md
  
  # ブラウザで開く (Markdown対応)
  open ./reports/your-project_report_*.md

📋 レポートの構成

1. プロジェクト概要
   - 基本情報とスコア
   - 発見された問題の概要

2. エグゼクティブサマリー
   - 主要な発見事項
   - 重要な指摘事項
   - 即座に対応すべき項目

3. 詳細評価結果
   - セキュリティ柱の詳細分析
   - 問題と推奨事項

4. 改善アクションプラン
   - 優先度別のアクション
   - 実装手順とロードマップ

5. 技術的付録
   - CDK Nag分析結果
   - 評価基準の説明

🔧 よくある問題と解決方法

問題: "プロジェクトパスが存在しません"
解決: 正しいCDKプロジェクトディレクトリを指定
      ls -la でファイル構成を確認

問題: "権限エラー"
解決: 出力ディレクトリの書き込み権限を確認
      --output オプションで別のパスを指定

問題: "実行がタイムアウト"
解決: --timeout オプションで制限時間を延長
      --max-tasks オプションで並行数を調整

問題: "メモリ不足"
解決: より多くのメモリを持つ環境で実行
      --max-tasks 1 で並行処理を無効化

📖 次のステップ

• 詳細オプション: {self.app_name} --help
• 使用例: {self.app_name} --examples
• CI/CD統合: --quiet --format json オプションを使用
• カスタマイズ: 将来のバージョンで設定ファイル対応予定

🆘 サポート

• GitHub Issues: https://github.com/your-org/aidlc/issues
• ドキュメント: https://docs.aidlc.dev
• FAQ: https://docs.aidlc.dev/faq
"""

    def show_command_help(self, command: str):
        """特定コマンドのヘルプを表示"""
        help_texts = {
            "examples": self._generate_examples(),
            "quick-start": self._generate_quick_start(),
            "version": self._generate_version_info()
        }
        
        if command in help_texts:
            print(help_texts[command])
        else:
            print(f"未知のコマンド: {command}")
            print("利用可能なコマンド: examples, quick-start, version")
```

## 対話的ヘルプサービス

### InteractiveHelpService
```python
class InteractiveHelpService:
    """対話的ヘルプサービス（将来拡張用）"""
    
    def __init__(self):
        self.help_formatter = HelpFormatter()
    
    def start_interactive_help(self):
        """対話的ヘルプを開始"""
        print("🤖 AIDLC対話的ヘルプ")
        print("終了するには 'quit' または 'exit' を入力してください\n")
        
        while True:
            try:
                user_input = input("aidlc-help> ").strip().lower()
                
                if user_input in ['quit', 'exit', 'q']:
                    print("ヘルプを終了します。")
                    break
                elif user_input in ['help', 'h']:
                    self._show_interactive_commands()
                elif user_input == 'examples':
                    self.help_formatter.show_examples()
                elif user_input == 'quick-start':
                    self.help_formatter.show_quick_start()
                elif user_input == 'version':
                    self.help_formatter.show_version()
                elif user_input.startswith('search '):
                    query = user_input[7:]
                    self._search_help(query)
                else:
                    print(f"未知のコマンド: {user_input}")
                    self._show_interactive_commands()
                
                print()  # 空行
                
            except KeyboardInterrupt:
                print("\nヘルプを終了します。")
                break
            except EOFError:
                print("\nヘルプを終了します。")
                break
    
    def _show_interactive_commands(self):
        """対話的コマンド一覧を表示"""
        print("""
利用可能なコマンド:
  help, h          - このヘルプを表示
  examples         - 使用例を表示
  quick-start      - クイックスタートガイドを表示
  version          - バージョン情報を表示
  search <query>   - ヘルプ内容を検索
  quit, exit, q    - ヘルプを終了
""")
    
    def _search_help(self, query: str):
        """ヘルプ内容を検索"""
        # 簡易的な検索実装
        search_targets = {
            "examples": self.help_formatter._generate_examples(),
            "quick-start": self.help_formatter._generate_quick_start(),
            "main-help": self.help_formatter._generate_main_help(),
            "version": self.help_formatter._generate_version_info()
        }
        
        results = []
        for section, content in search_targets.items():
            if query.lower() in content.lower():
                results.append(section)
        
        if results:
            print(f"'{query}' が見つかったセクション:")
            for result in results:
                print(f"  • {result}")
            print("\n詳細を見るには該当するコマンドを実行してください")
        else:
            print(f"'{query}' に関する情報が見つかりませんでした")
```

## エラー時ヘルプ表示サービス

### ContextualHelpService
```python
class ContextualHelpService:
    """コンテキスト依存ヘルプサービス"""
    
    def __init__(self):
        self.help_formatter = HelpFormatter()
    
    def show_error_help(self, error_type: str, error_code: str):
        """エラー時の関連ヘルプを表示"""
        help_text = self._get_error_specific_help(error_type, error_code)
        
        if help_text:
            print("\n📖 関連ヘルプ:")
            print(help_text)
        else:
            print(f"\n💡 詳細なヘルプ: aidlc --help")
    
    def _get_error_specific_help(self, error_type: str, error_code: str) -> str:
        """エラー固有のヘルプを取得"""
        error_help_map = {
            ("config", "FILE_NOT_FOUND"): """
ファイルが見つからない場合:
  • パスが正しいか確認: ls -la /path/to/project
  • 相対パスではなく絶対パスを使用
  • CDKプロジェクトディレクトリを指定しているか確認
  
例: aidlc /absolute/path/to/cdk/project
""",
            ("config", "PERMISSION_DENIED"): """
権限エラーの場合:
  • 出力ディレクトリの権限を確認: ls -ld ./reports
  • 別の出力パスを指定: --output /tmp/aidlc-reports
  • 管理者権限で実行: sudo aidlc ...
  
例: aidlc ./project --output ~/aidlc-reports
""",
            ("execution", "TIMEOUT"): """
タイムアウトエラーの場合:
  • 制限時間を延長: --timeout 1200 (20分)
  • 並行タスク数を削減: --max-tasks 2
  • 詳細ログで進捗確認: --verbose
  
例: aidlc ./large-project --timeout 1800 --max-tasks 1
""",
            ("config", "VALIDATION_ERROR"): """
設定エラーの場合:
  • 基本的な使用方法: aidlc --help
  • 使用例を確認: aidlc --examples
  • クイックスタート: aidlc --quick-start
  
基本形式: aidlc <プロジェクトパス> [オプション]
"""
        }
        
        return error_help_map.get((error_type, error_code), "")
    
    def show_first_time_help(self):
        """初回実行時のヘルプを表示"""
        print("""
🎉 AIDLCへようこそ！

初回実行の場合は、クイックスタートガイドをお読みください:
  aidlc --quick-start

基本的な使用方法:
  aidlc ./your-cdk-project

詳細なヘルプ:
  aidlc --help
""")
    
    def show_completion_help(self, execution_result):
        """実行完了時のヘルプを表示"""
        if not execution_result.success:
            return
        
        print("""
✨ 次のステップ:

1. 生成されたレポートを確認
   📄 Markdownレポート: ./reports/*.md
   📊 アクションプラン: ./reports/*.csv

2. 改善アクションを実行
   レポート内の「改善アクションプラン」セクションを参照

3. 定期的な実行
   CI/CDパイプラインに統合: aidlc --examples

4. フィードバック
   GitHub Issues: https://github.com/your-org/aidlc/issues
""")
```

## 統合ヘルプサービス

### IntegratedHelpService
```python
class IntegratedHelpService:
    """統合ヘルプサービス"""
    
    def __init__(self):
        self.help_formatter = HelpFormatter()
        self.interactive_help = InteractiveHelpService()
        self.contextual_help = ContextualHelpService()
    
    def handle_help_request(self, help_type: str = "main", **kwargs):
        """ヘルプリクエストを処理"""
        if help_type == "main":
            self.help_formatter.show_help()
        elif help_type == "version":
            self.help_formatter.show_version()
        elif help_type == "examples":
            self.help_formatter.show_examples()
        elif help_type == "quick-start":
            self.help_formatter.show_quick_start()
        elif help_type == "interactive":
            self.interactive_help.start_interactive_help()
        elif help_type == "error":
            error_type = kwargs.get("error_type", "")
            error_code = kwargs.get("error_code", "")
            self.contextual_help.show_error_help(error_type, error_code)
        elif help_type == "first-time":
            self.contextual_help.show_first_time_help()
        elif help_type == "completion":
            execution_result = kwargs.get("execution_result")
            self.contextual_help.show_completion_help(execution_result)
        else:
            print(f"未知のヘルプタイプ: {help_type}")
            self.help_formatter.show_help()
    
    def should_show_first_time_help(self) -> bool:
        """初回実行時ヘルプを表示すべきかチェック"""
        # 簡易的な実装（実際は設定ファイルや実行履歴をチェック）
        import os
        config_dir = os.path.expanduser("~/.aidlc")
        first_run_marker = os.path.join(config_dir, ".first_run_complete")
        
        if not os.path.exists(first_run_marker):
            # マーカーファイルを作成
            os.makedirs(config_dir, exist_ok=True)
            with open(first_run_marker, 'w') as f:
                f.write("first_run_complete")
            return True
        
        return False
```

---
*作成日: 2025年12月13日*
*Unit5 - ステップ6: ヘルプ・使用方法表示サービス設計*