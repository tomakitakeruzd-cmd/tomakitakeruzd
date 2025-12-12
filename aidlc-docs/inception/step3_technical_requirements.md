# ステップ3: 技術要件の定義

## Strandsフレームワークの機能要件

### Strands Agents概要
- **フレームワーク**: Python/TypeScript対応のAIエージェント開発フレームワーク
- **インストール**: `pipx install strands-agents-builder`
- **実行環境**: Python 3.10以上
- **アーキテクチャ**: CLI、API、マルチエージェント対応

### 本プロジェクトでのStrands活用方針

#### 1. **シングルエージェント構成**
```python
# 基本構成
from strands import Agent, Tool

class WellArchitectedReviewAgent(Agent):
    def __init__(self):
        super().__init__(
            name="AWS Well-Architected Reviewer",
            system_prompt="AWS Well-Architected Frameworkに基づいてCDK/CloudFormationコードをレビューする専門エージェント"
        )
        self.add_tools([
            CDKAnalyzerTool(),
            CloudFormationAnalyzerTool(),
            ReportGeneratorTool()
        ])
```

#### 2. **カスタムツール実装**
- **CDK解析ツール**: TypeScript/Pythonソースコード解析（cdk-mcp-server連携必須）
- **CloudFormation解析ツール**: JSONテンプレート解析
- **レポート生成ツール**: Markdownレポート出力
- **スコア算出ツール**: Well-Architected評価
- **CDK-MCP連携ツール**: CDK Nag、Solutions Constructs、GenAI Constructs参照

#### 3. **実行モード**
- **CLIモード**: `strands-wa-review /path/to/cdk/project`
- **インタラクティブモード**: 対話的なレビューセッション
- **バッチモード**: 複数プロジェクトの一括処理

## Pythonライブラリ・依存関係の選定

### 必須ライブラリ

#### Strandsフレームワーク
```python
# requirements.txt
strands-agents-builder>=1.0.0
```

#### CDK/CloudFormation解析
```python
# 静的解析
ast>=3.10.0                    # Python AST解析
esprima>=4.0.1                 # TypeScript/JavaScript解析
pyyaml>=6.0                    # YAML CloudFormationテンプレート
boto3>=1.26.0                  # AWS SDK（リソース情報取得）

# CDK関連（cdk-mcp-server経由でアクセス）
# 注意: CDK関連のタスクは必ずcdk-mcp-serverを参照すること
# - CDK Nag ルール解析
# - AWS Solutions Constructs パターン検索
# - GenAI CDK Constructs 検索
# - CDK ベストプラクティス取得
```

#### レポート生成・出力
```python
# Markdownレポート生成
jinja2>=3.1.0                  # テンプレートエンジン
markdown>=3.4.0                # Markdown処理
rich>=13.0.0                   # CLI出力フォーマット
tabulate>=0.9.0                # テーブル生成
```

#### データ処理・解析
```python
# データ処理
pandas>=2.0.0                  # データ分析
numpy>=1.24.0                  # 数値計算
pydantic>=2.0.0                # データバリデーション
```

### 推奨ライブラリ

#### 開発・テスト
```python
# 開発支援
pytest>=7.0.0                 # テストフレームワーク
black>=23.0.0                  # コードフォーマッター
mypy>=1.0.0                    # 型チェック
pre-commit>=3.0.0              # Git hooks
```

#### ログ・監視
```python
# ログ・デバッグ
loguru>=0.7.0                  # 構造化ログ
structlog>=23.0.0              # ログ構造化
```

## 入力ファイル形式の仕様定義

### 対応ファイル形式

#### 1. **CDK TypeScriptプロジェクト**
```typescript
// 対象ファイル
├── lib/
│   ├── *.ts                   # CDK Stack定義
│   └── constructs/
│       └── *.ts               # カスタムConstruct
├── bin/
│   └── *.ts                   # CDK App定義
├── cdk.json                   # CDK設定
└── package.json               # 依存関係
```

#### 2. **CDK Pythonプロジェクト**
```python
# 対象ファイル
├── app.py                     # CDK App定義
├── stacks/
│   └── *.py                   # CDK Stack定義
├── constructs/
│   └── *.py                   # カスタムConstruct
├── cdk.json                   # CDK設定
└── requirements.txt           # 依存関係
```

#### 3. **CloudFormationテンプレート**
```yaml
# 対象ファイル
├── template.yaml              # SAMテンプレート
├── template.json              # CloudFormationテンプレート
├── nested-stacks/
│   └── *.yaml                 # ネストされたスタック
└── parameters/
    └── *.json                 # パラメータファイル
```

### 解析対象の詳細仕様

#### CDK解析範囲
```python
# 解析対象要素
ANALYSIS_TARGETS = {
    'resources': [
        'AWS::S3::Bucket',
        'AWS::EC2::Instance',
        'AWS::RDS::DBInstance',
        'AWS::Lambda::Function',
        'AWS::IAM::Role',
        'AWS::IAM::Policy',
        # ... 全AWSリソース
    ],
    'constructs': [
        'Bucket',
        'Function',
        'RestApi',
        'DatabaseInstance',
        # ... CDK L2 Constructs
    ],
    'patterns': [
        'multi_az_deployment',
        'encryption_configuration',
        'backup_configuration',
        'monitoring_setup'
    ]
}
```

#### 除外対象
```python
# 解析除外ファイル
EXCLUDE_PATTERNS = [
    'node_modules/**',
    '.git/**',
    'cdk.out/**',
    '**/*.d.ts',
    '**/*.js.map',
    'test/**',
    'tests/**',
    '__pycache__/**'
]
```

## アーキテクチャ設計

### システム構成
```
┌─────────────────────────────────────────┐
│           CLI Interface                 │
├─────────────────────────────────────────┤
│         Strands Agent Core              │
├─────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────────┐   │
│  │ CDK Analyzer│  │ CF Analyzer     │   │
│  │ Tool        │  │ Tool            │   │
│  └─────────────┘  └─────────────────┘   │
├─────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────────┐   │
│  │ WA Evaluator│  │ Report Generator│   │
│  │ Tool        │  │ Tool            │   │
│  └─────────────┘  └─────────────────┘   │
├─────────────────────────────────────────┤
│         Analysis Engine                 │
│  ┌─────────────┐  ┌─────────────────┐   │
│  │ AST Parser  │  │ Pattern Matcher │   │
│  └─────────────┘  └─────────────────┘   │
└─────────────────────────────────────────┘
```

### データフロー
```
Input Files → File Discovery → AST Parsing → 
Pattern Analysis → WA Evaluation → Score Calculation → 
Report Generation → Markdown Output
```

## 設定ファイル仕様

### メイン設定ファイル
```yaml
# wa-review-config.yaml
project:
  name: "My CDK Project"
  type: "cdk-typescript"  # cdk-typescript, cdk-python, cloudformation
  
analysis:
  pillars:
    operational_excellence:
      enabled: true
      weight: 1.0
    security:
      enabled: true
      weight: 1.2  # セキュリティ重視
    reliability:
      enabled: true
      weight: 1.0
    performance_efficiency:
      enabled: true
      weight: 0.8
    cost_optimization:
      enabled: true
      weight: 0.8
    sustainability:
      enabled: true
      weight: 0.6
  
  custom_rules:
    - rule_id: "ORG-SEC-001"
      description: "組織固有のセキュリティルール"
      severity: "critical"
      enabled: true

output:
  format: "markdown"
  template: "default"
  include_recommendations: true
  include_code_examples: true
  
exclude:
  patterns:
    - "test/**"
    - "*.test.ts"
    - "node_modules/**"
```

### カスタムルール定義
```python
# custom_rules.py
from strands_wa_review.rules import Rule, RuleResult

class OrganizationSecurityRule(Rule):
    def __init__(self):
        super().__init__(
            rule_id="ORG-SEC-001",
            name="Organization Security Rule",
            pillar="security",
            severity="critical"
        )
    
    def evaluate(self, resource) -> RuleResult:
        # カスタム評価ロジック
        pass
```

## パフォーマンス要件

### 処理性能目標
```python
PERFORMANCE_TARGETS = {
    'small_project': {
        'files': '< 20',
        'processing_time': '< 30秒',
        'memory_usage': '< 500MB'
    },
    'medium_project': {
        'files': '20-50',
        'processing_time': '< 5分',
        'memory_usage': '< 1GB'
    },
    'large_project': {
        'files': '50-100',
        'processing_time': '< 10分',
        'memory_usage': '< 2GB'
    }
}
```

### 最適化戦略
- **並列処理**: ファイル解析の並列実行
- **キャッシュ**: 解析結果のキャッシュ機能
- **増分解析**: 変更ファイルのみの再解析
- **メモリ管理**: 大規模プロジェクト対応

---
*完了日: 2025年12月12日*

## CDK-MCP Server連携仕様

### 必須連携項目

#### 1. **CDK Nag ルール参照**
```python
# cdk-mcp-server経由でCDK Nagルールを取得
# - AwsSolutions-* ルールの詳細説明
# - セキュリティベストプラクティス
# - 抑制（suppression）の適切性チェック
```

#### 2. **AWS Solutions Constructs パターン検索**
```python
# 推奨アーキテクチャパターンの参照
# - 一般的な構成パターンとの比較
# - ベストプラクティス実装の確認
# - パターン適用の提案
```

#### 3. **GenAI CDK Constructs 参照**
```python
# 生成AI関連のCDK構成要素
# - Bedrock Agent構成
# - Knowledge Base設定
# - Vector Store構成
```

#### 4. **CDK一般ガイダンス取得**
```python
# CDKベストプラクティス
# - 構造化ガイドライン
# - セキュリティ推奨事項
# - パフォーマンス最適化
```

### 実装方針

#### Strandsエージェント内でのMCP連携
```python
class CDKMCPTool(Tool):
    """CDK-MCP Server連携ツール"""
    
    def __init__(self):
        super().__init__(
            name="cdk_mcp_analyzer",
            description="CDK-MCP Serverを使用してCDK関連の分析を実行"
        )
    
    async def execute(self, cdk_code: str, analysis_type: str):
        """
        CDK-MCP Serverを呼び出してCDK分析を実行
        
        Args:
            cdk_code: 解析対象のCDKコード
            analysis_type: 分析タイプ（nag_rules, solutions_constructs, etc.）
        """
        # MCP Server呼び出しロジック
        pass
```

#### 分析フロー統合
```
CDKコード解析 → 
├── 静的解析（AST）
├── CDK-MCP Server連携
│   ├── CDK Nag ルールチェック
│   ├── Solutions Constructs パターン照合
│   └── ベストプラクティス参照
└── Well-Architected評価統合
```

### 重要な注意事項

⚠️ **CDK関連のすべてのタスクにおいて、cdk-mcp-serverの参照は必須要件です**

- CDK Nagルールの解釈・説明
- CDK構成のベストプラクティス確認
- AWS Solutions Constructsとの比較
- CDK関連のセキュリティ・パフォーマンス評価

この連携により、最新のCDKベストプラクティスと業界標準に準拠したレビューが実現されます。

---
*更新日: 2025年12月12日*