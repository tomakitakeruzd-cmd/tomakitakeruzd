# Unit5: CLI・インターフェースサービス - ヘルプ・使用方法表示サービス設計

## 概要
ユーザーがCLIツールを効果的に使用できるよう、分かりやすいヘルプ表示、使用方法説明、コマンド例表示を提供するサービスの設計を行います。

## HelpFormatter サービス設計

### 基本クラス構造
```python
import sys
from typing import List, Dict, Any, Optional
from .data_structures import CLIConfig, OutputFormat, LogLevel

class HelpFormatter:
    """ヘルプ・使用方法表示サービス"""
    
    def __init__(self):
        self.tool_name = "aidlc"
        self.version = "1.0.0-MVP"
        self.description = "AWS Well-Architected Framework レビューAIエージェント"
    
    def show_help(self) -> None:
        """基本ヘルプ表示"""
        help_text = self._generate_help_text()
        print(help_text)
    
    def show_version(self) -> None:
        """バージョン情報表示"""
        version_text = self._generate_version_text()
        print(version_text)
    
    def show_examples(self) -> None:
        """詳細な使用例表示"""
        examples_text = self._generate_examples_text()
        print(examples_text)
    
    def show_quick_start(self) -> None:
        """クイックスタートガイド表示"""
        quick_start_text = self._generate_quick_start_text()
        print(quick_start_text)
    
    def _generate_help_text(self) -> str:
        """ヘルプテキスト生成"""
        # 実装詳細は後述
        pass
    
    def _generate_version_text(self) -> str:
        """バージョンテキスト生成"""
        # 実装詳細は後述
        pass
    
    def _generate_examples_text(self) -> str:
        """使用例テキスト生成"""
        # 実装詳細は後述
        pass
    
    def _generate_quick_start_text(self) -> str:
        """クイックスタートテキスト生成"""
        # 実装詳細は後述
        pass
```

### ヘルプテキスト生成機能

#### 基本ヘルプ表示
```python
def _generate_help_text(self) -> str:
    """基本ヘルプテキスト生成"""
    
    help_sections = []
    
    # ヘッダー
    help_sections.append(self._generate_header())
    
    # 使用方法
    help_sections.append(self._generate_usage_section())
    
    # 説明
    help_sections.append(self._generate_description_section())
    
    # 引数
    help_sections.append(self._generate_arguments_section())
    
    # オプション
    help_sections.append(self._generate_options_section())
    
    # 使用例
    help_sections.append(self._generate_basic_examples_section())
    
    # フッター
    help_sections.append(self._generate_footer())
    
    return "\n\n".join(help_sections)

def _generate_header(self) -> str:
    """ヘッダー生成"""
    return f"""
{self.tool_name} - {self.description}
バージョン: {self.version}
"""

def _generate_usage_section(self) -> str:
    """使用方法セクション生成"""
    return f"""使用方法:
  {self.tool_name} <プロジェクトパス> [オプション]
  {self.tool_name} --help
  {self.tool_name} --version
  {self.tool_name} --examples"""

def _generate_description_section(self) -> str:
    """説明セクション生成"""
    return f"""説明:
  {self.description}
  
  CDKプロジェクトを分析し、AWS Well-Architected Frameworkの
  セキュリティ柱に基づいて評価を行い、改善提案レポートを生成します。
  
  MVPバージョンでは以下の機能を提供します:
  - CDKプロジェクトの自動分析
  - セキュリティ柱の評価（SEC 1,2,3,4,5,8,9）
  - CDK Nag統合による追加分析
  - Markdownレポート生成"""

def _generate_arguments_section(self) -> str:
    """引数セクション生成"""
    return """必須引数:
  プロジェクトパス    分析対象のCDKプロジェクトのパス
                    例: ./my-cdk-project, /path/to/project"""

def _generate_options_section(self) -> str:
    """オプションセクション生成"""
    return """オプション:
  -h, --help           このヘルプメッセージを表示
  --version            バージョン情報を表示
  --examples           詳細な使用例を表示
  
  -p, --pillars PILLAR [PILLAR ...]
                       評価対象の柱を指定 (デフォルト: security)
                       選択可能: security, reliability, performance, cost, operational
                       注意: MVPでは security のみサポート
  
  -o, --output PATH    レポート出力パス (デフォルト: {プロジェクトパス}/reports/)
  
  -f, --format FORMAT  出力形式 (デフォルト: markdown)
                       選択可能: markdown, json
                       注意: MVPでは markdown のみサポート
  
  -v, --verbose        詳細ログを出力
  -q, --quiet          進捗表示を抑制（CI/CD用）
  
  --log-level LEVEL    ログレベル (デフォルト: info)
                       選択可能: error, warning, info, debug"""

def _generate_basic_examples_section(self) -> str:
    """基本使用例セクション生成"""
    return """基本的な使用例:
  # 現在のディレクトリのCDKプロジェクトを分析
  aidlc .
  
  # 指定したプロジェクトを分析
  aidlc ./my-cdk-project
  
  # 出力パスを指定
  aidlc ./my-cdk-project --output ./reports/
  
  # 詳細ログ付きで実行
  aidlc ./my-cdk-project --verbose
  
  詳細な使用例: aidlc --examples"""

def _generate_footer(self) -> str:
    """フッター生成"""
    return """詳細情報:
  詳細な使用例:     aidlc --examples
  クイックスタート: aidlc --quick-start
  
  問題が発生した場合は --verbose オプションを使用して
  詳細なログを確認してください。"""
```

#### バージョン情報表示
```python
def _generate_version_text(self) -> str:
    """バージョン情報テキスト生成"""
    
    import platform
    import sys
    
    version_info = []
    
    # 基本情報
    version_info.append(f"{self.tool_name} {self.version}")
    version_info.append(f"")
    
    # システム情報
    version_info.append("システム情報:")
    version_info.append(f"  Python: {sys.version.split()[0]}")
    version_info.append(f"  プラットフォーム: {platform.platform()}")
    version_info.append(f"  アーキテクチャ: {platform.machine()}")
    version_info.append(f"")
    
    # 機能情報
    version_info.append("サポート機能 (MVP):")
    version_info.append("  ✓ CDKプロジェクト分析")
    version_info.append("  ✓ セキュリティ柱評価")
    version_info.append("  ✓ CDK Nag統合")
    version_info.append("  ✓ Markdownレポート生成")
    version_info.append(f"")
    
    # 制限事項
    version_info.append("制限事項 (MVP):")
    version_info.append("  - セキュリティ柱のみサポート")
    version_info.append("  - Markdown出力のみサポート")
    version_info.append("  - 単一プロジェクト処理のみ")
    version_info.append(f"")
    
    # 著作権
    version_info.append("Copyright (c) 2025")
    
    return "\n".join(version_info)
```

### 詳細使用例表示機能

#### 使用例テキスト生成
```python
def _generate_examples_text(self) -> str:
    """詳細使用例テキスト生成"""
    
    examples_sections = []
    
    # ヘッダー
    examples_sections.append("詳細な使用例")
    examples_sections.append("=" * 50)
    
    # 基本的な使用例
    examples_sections.append(self._generate_basic_usage_examples())
    
    # 出力制御の例
    examples_sections.append(self._generate_output_control_examples())
    
    # CI/CD統合の例
    examples_sections.append(self._generate_cicd_integration_examples())
    
    # デバッグ・トラブルシューティングの例
    examples_sections.append(self._generate_debugging_examples())
    
    # 実際のプロジェクト例
    examples_sections.append(self._generate_real_project_examples())
    
    return "\n\n".join(examples_sections)

def _generate_basic_usage_examples(self) -> str:
    """基本使用例生成"""
    return """1. 基本的な使用方法
-----------------

# 現在のディレクトリを分析
aidlc .

# 指定したプロジェクトディレクトリを分析
aidlc ./my-cdk-project

# 絶対パスでプロジェクトを指定
aidlc /home/user/projects/my-cdk-app

実行結果:
- プロジェクト分析が実行されます
- セキュリティ柱の評価が行われます
- ./my-cdk-project/reports/ にレポートが生成されます"""

def _generate_output_control_examples(self) -> str:
    """出力制御例生成"""
    return """2. 出力制御
----------

# カスタム出力パスを指定
aidlc ./my-cdk-project --output ./custom-reports/

# 詳細ログ付きで実行
aidlc ./my-cdk-project --verbose

# 静寂モード（進捗表示なし）
aidlc ./my-cdk-project --quiet

# デバッグレベルのログ出力
aidlc ./my-cdk-project --log-level debug --verbose

出力例:
- 通常: 進捗バーとサマリーを表示
- --verbose: 詳細な処理情報を表示
- --quiet: 結果のみを表示（CI/CD用）"""

def _generate_cicd_integration_examples(self) -> str:
    """CI/CD統合例生成"""
    return """3. CI/CDパイプライン統合
----------------------

# GitHub Actions での使用例
aidlc ./cdk-project --quiet --output ./reports/

# 終了コードを確認する例
aidlc ./cdk-project --quiet
echo "終了コード: $?"

# エラー時のみ詳細ログを出力
aidlc ./cdk-project --quiet || aidlc ./cdk-project --verbose

終了コード:
- 0: 成功
- 1: 設定エラー
- 2: 実行エラー  
- 3: システムエラー

CI/CDでの活用:
- 終了コードでビルド成功/失敗を判定
- --quiet でログノイズを削減
- レポートファイルをアーティファクトとして保存"""

def _generate_debugging_examples(self) -> str:
    """デバッグ例生成"""
    return """4. デバッグ・トラブルシューティング
-----------------------------

# 問題発生時の詳細調査
aidlc ./my-cdk-project --verbose --log-level debug

# 特定のエラーの調査
aidlc ./problematic-project --verbose 2> error.log

# ヘルプとバージョン確認
aidlc --help
aidlc --version

よくある問題と解決策:

問題: "ファイルが見つかりません"
解決: パスが正しいか確認、相対パスの場合は現在位置を確認

問題: "アクセス権限がありません"  
解決: ディレクトリの読み書き権限を確認

問題: "MVPでサポートされていません"
解決: セキュリティ柱のみ指定、markdown出力のみ使用"""

def _generate_real_project_examples(self) -> str:
    """実際のプロジェクト例生成"""
    return """5. 実際のプロジェクト例
------------------

# 典型的なCDKプロジェクト構造での実行
my-cdk-project/
├── lib/
│   ├── my-stack.ts
│   └── constructs/
├── bin/
│   └── app.ts
├── cdk.json
└── package.json

実行コマンド:
aidlc ./my-cdk-project --verbose

期待される出力:
- プロジェクト分析: TypeScriptファイルを検出
- セキュリティ評価: 7つのセキュリティ項目を評価
- CDK Nag統合: 抑制設定を分析
- レポート生成: ./my-cdk-project/reports/security-review.md

# 大規模プロジェクトでの実行
aidlc ./large-enterprise-project --output ./security-reports/ --quiet

# 複数環境対応プロジェクトでの実行
aidlc ./multi-env-project --verbose --log-level info"""
```

### クイックスタートガイド機能

#### クイックスタート生成
```python
def _generate_quick_start_text(self) -> str:
    """クイックスタートガイド生成"""
    
    quick_start_sections = []
    
    # ヘッダー
    quick_start_sections.append("AIDLC クイックスタートガイド")
    quick_start_sections.append("=" * 40)
    
    # 前提条件
    quick_start_sections.append(self._generate_prerequisites_section())
    
    # インストール
    quick_start_sections.append(self._generate_installation_section())
    
    # 最初の実行
    quick_start_sections.append(self._generate_first_run_section())
    
    # 結果の確認
    quick_start_sections.append(self._generate_result_check_section())
    
    # 次のステップ
    quick_start_sections.append(self._generate_next_steps_section())
    
    return "\n\n".join(quick_start_sections)

def _generate_prerequisites_section(self) -> str:
    """前提条件セクション生成"""
    return """1. 前提条件
----------

必要な環境:
✓ Python 3.8 以上
✓ CDKプロジェクト（TypeScript/JavaScript）
✓ インターネット接続（MCP Server通信用）

確認コマンド:
python --version
node --version
cdk --version"""

def _generate_installation_section(self) -> str:
    """インストールセクション生成"""
    return """2. インストール
------------

# パッケージのインストール
pip install aidlc

# インストール確認
aidlc --version

期待される出力:
aidlc 1.0.0-MVP"""

def _generate_first_run_section(self) -> str:
    """最初の実行セクション生成"""
    return """3. 最初の実行
------------

# CDKプロジェクトディレクトリに移動
cd /path/to/your/cdk-project

# 基本的な分析を実行
aidlc .

実行中の表示例:
初期化中... [████████████████████████████████] 100%
プロジェクト分析中... [████████████████████████████████] 100%
Well-Architected評価中... [████████████████████████████████] 100%
CDK-MCP統合分析中... [████████████████████████████████] 100%
レポート生成中... [████████████████████████████████] 100%
完了... [████████████████████████████████] 100%"""

def _generate_result_check_section(self) -> str:
    """結果確認セクション生成"""
    return """4. 結果の確認
------------

生成されるファイル:
./reports/
├── security-review.md      # メインレポート
├── executive-summary.md    # エグゼクティブサマリー
└── action-plan.md         # アクションプラン

# レポートの確認
cat ./reports/security-review.md

# ブラウザで確認（Markdownビューアー使用）
# または任意のMarkdownエディタで開く"""

def _generate_next_steps_section(self) -> str:
    """次のステップセクション生成"""
    return """5. 次のステップ
------------

詳細な使用方法:
aidlc --examples

カスタマイズ:
# 出力パスの変更
aidlc . --output ./custom-reports/

# 詳細ログの確認
aidlc . --verbose

# CI/CDでの使用
aidlc . --quiet

トラブルシューティング:
# 問題が発生した場合
aidlc . --verbose --log-level debug

サポート:
- ヘルプ: aidlc --help
- 使用例: aidlc --examples
- バージョン: aidlc --version"""
```

### 統合ヘルプサービス

#### IntegratedHelpService クラス
```python
class IntegratedHelpService:
    """統合ヘルプサービス"""
    
    def __init__(self):
        self.help_formatter = HelpFormatter()
    
    def handle_help_request(self, help_type: str) -> None:
        """ヘルプリクエスト処理"""
        
        if help_type == "help" or help_type == "h":
            self.help_formatter.show_help()
        
        elif help_type == "version" or help_type == "v":
            self.help_formatter.show_version()
        
        elif help_type == "examples":
            self.help_formatter.show_examples()
        
        elif help_type == "quick-start":
            self.help_formatter.show_quick_start()
        
        else:
            # 不明なヘルプタイプの場合は基本ヘルプを表示
            self.help_formatter.show_help()
    
    def show_context_help(self, error_context: Optional[str] = None) -> None:
        """コンテキスト依存ヘルプ表示"""
        
        if error_context:
            print(f"\n{error_context} に関するヘルプ:")
            
            if "プロジェクトパス" in error_context:
                self._show_project_path_help()
            elif "柱" in error_context or "pillar" in error_context.lower():
                self._show_pillars_help()
            elif "出力" in error_context or "output" in error_context.lower():
                self._show_output_help()
            else:
                print("詳細なヘルプは 'aidlc --help' を参照してください。")
        else:
            self.help_formatter.show_help()
    
    def _show_project_path_help(self) -> None:
        """プロジェクトパスヘルプ"""
        print("""
プロジェクトパスの指定方法:
- 相対パス: ./my-project, ../other-project
- 絶対パス: /home/user/projects/my-project
- 現在のディレクトリ: . または省略

CDKプロジェクトの要件:
- cdk.json ファイルが存在すること
- lib/ ディレクトリにTypeScript/JavaScriptファイルが存在すること
""")
    
    def _show_pillars_help(self) -> None:
        """柱選択ヘルプ"""
        print("""
Well-Architected Framework の柱:
- security: セキュリティ（MVPでサポート）
- reliability: 信頼性（将来サポート予定）
- performance: パフォーマンス効率性（将来サポート予定）
- cost: コスト最適化（将来サポート予定）
- operational: 運用上の優秀性（将来サポート予定）

使用例:
aidlc . --pillars security
""")
    
    def _show_output_help(self) -> None:
        """出力ヘルプ"""
        print("""
出力オプション:
- デフォルト: {プロジェクトパス}/reports/
- カスタムパス: --output ./custom-reports/
- 形式: --format markdown（MVPではmarkdownのみ）

生成されるファイル:
- security-review.md: メインレポート
- executive-summary.md: エグゼクティブサマリー
- action-plan.md: アクションプラン
""")
```

## 設計方針

### ユーザビリティの重視
- 段階的な情報提供（基本→詳細→専門）
- 実用的な使用例の豊富な提供
- コンテキスト依存ヘルプ

### 学習支援
- クイックスタートガイド
- よくある問題と解決策
- 実際のプロジェクト例

### 保守性の確保
- モジュール化されたヘルプ生成
- 設定可能なヘルプ内容
- 拡張可能な構造

---
*作成日: 2025年12月13日*
*ステップ6完了: ヘルプ・使用方法表示サービス設計*