# ステップ8: 詳細設計書作成

## API仕様書作成

### 1. **Strands Agent API仕様**

#### WellArchitectedReviewAgent
```python
class WellArchitectedReviewAgent(Agent):
    """AWS Well-Architected Framework レビューエージェント"""
    
    def __init__(self, config: WAReviewConfig):
        """
        エージェント初期化
        
        Args:
            config: レビュー設定（柱選択、重み付け等）
        """
        
    async def review_project(self, project_path: str) -> ReviewResult:
        """
        プロジェクトレビューの実行
        
        Args:
            project_path: CDK/CloudFormationプロジェクトパス
            
        Returns:
            ReviewResult: 評価結果とレポート
            
        Raises:
            ProjectNotFoundError: プロジェクトパスが無効
            AnalysisError: 解析処理エラー
            CDKMCPConnectionError: MCP Server接続エラー
        """
```

### 2. **Tool API仕様**

#### FileDiscoveryTool
```python
class FileDiscoveryTool(Tool):
    """ファイル発見・分類ツール"""
    
    async def execute(self, project_path: str) -> FileDiscoveryResult:
        """
        プロジェクトファイルの発見と分類
        
        Args:
            project_path: プロジェクトルートパス
            
        Returns:
            FileDiscoveryResult:
                - project_type: "cdk-typescript" | "cdk-python" | "cloudformation"
                - files: List[DiscoveredFile]
                - structure: ProjectStructure
                - metadata: ProjectMetadata
        """

@dataclass
class DiscoveredFile:
    """発見されたファイル情報"""
    path: str
    file_type: str  # "stack", "construct", "app", "template", "config"
    language: str   # "typescript", "python", "yaml", "json"
    size: int
    modified_time: datetime
    
@dataclass
class ProjectStructure:
    """プロジェクト構造情報"""
    root_path: str
    source_dirs: List[str]
    config_files: List[str]
    exclude_patterns: List[str]
```

#### CDKAnalyzerTool
```python
class CDKAnalyzerTool(Tool):
    """CDK解析ツール"""
    
    async def execute(self, files: List[DiscoveredFile]) -> CDKAnalysisResult:
        """
        CDKソースコードの解析
        
        Args:
            files: 解析対象ファイルリスト
            
        Returns:
            CDKAnalysisResult:
                - resources: List[AWSResource]
                - constructs: List[CDKConstruct]  
                - stacks: List[CDKStack]
                - dependencies: List[Dependency]
                - patterns: List[ArchitecturePattern]
        """

@dataclass
class AWSResource:
    """AWSリソース情報"""
    resource_type: str      # "AWS::S3::Bucket"
    logical_id: str         # "MyBucket"
    properties: Dict[str, Any]
    location: FileLocation
    construct_path: str     # CDK construct path
    
@dataclass
class CDKConstruct:
    """CDK Construct情報"""
    construct_type: str     # "Bucket", "Function", "RestApi"
    construct_id: str
    level: str             # "L1", "L2", "L3"
    properties: Dict[str, Any]
    children: List['CDKConstruct']
    
@dataclass
class FileLocation:
    """ファイル内位置情報"""
    file_path: str
    line_number: int
    column_number: int
```

#### CDKMCPConnectorTool
```python
class CDKMCPConnectorTool(Tool):
    """CDK-MCP Server連携ツール"""
    
    async def execute(self, request: CDKMCPRequest) -> CDKMCPResult:
        """
        CDK-MCP Serverを使用した分析
        
        Args:
            request: MCP分析リクエスト
            
        Returns:
            CDKMCPResult:
                - nag_rules: List[NagRuleResult]
                - solutions_constructs: List[SolutionsConstructMatch]
                - best_practices: List[BestPracticeResult]
        """

@dataclass
class CDKMCPRequest:
    """MCP分析リクエスト"""
    analysis_types: List[str]  # ["nag_rules", "solutions_constructs", "best_practices"]
    code_files: List[str]
    project_context: ProjectContext
    
@dataclass
class NagRuleResult:
    """CDK Nagルール結果"""
    rule_id: str           # "AwsSolutions-S1"
    rule_name: str
    severity: str          # "critical", "high", "medium", "low"
    pillar: str           # "security", "reliability", etc.
    description: str
    remediation: str
    location: FileLocation
    suppressed: bool
```

#### WellArchitectedEvaluatorTool
```python
class WellArchitectedEvaluatorTool(Tool):
    """Well-Architected評価ツール"""
    
    async def execute(self, analysis_data: AnalysisData) -> WAEvaluationResult:
        """
        Well-Architected評価の実行
        
        Args:
            analysis_data: 統合解析データ
            
        Returns:
            WAEvaluationResult:
                - overall_score: float
                - pillar_scores: Dict[str, PillarScore]
                - recommendations: List[Recommendation]
                - action_items: List[ActionItem]
        """

@dataclass
class PillarScore:
    """柱別スコア"""
    pillar: str
    score: float           # 0-100
    max_score: float       # 100
    weight: float          # 重み付け
    components: Dict[str, ComponentScore]
    issues: List[Issue]
    
@dataclass
class ComponentScore:
    """コンポーネント別スコア"""
    name: str
    score: float
    max_score: float
    checks: List[CheckResult]
    
@dataclass
class CheckResult:
    """個別チェック結果"""
    check_id: str
    name: str
    status: str           # "pass", "fail", "warning", "not_applicable"
    score_impact: float
    description: str
    evidence: List[str]
```

#### ReportGeneratorTool
```python
class ReportGeneratorTool(Tool):
    """レポート生成ツール"""
    
    async def execute(self, evaluation: WAEvaluationResult, config: ReportConfig) -> ReportResult:
        """
        Markdownレポートの生成
        
        Args:
            evaluation: 評価結果
            config: レポート設定
            
        Returns:
            ReportResult:
                - markdown_content: str
                - file_path: str
                - metadata: ReportMetadata
        """

@dataclass
class ReportConfig:
    """レポート設定"""
    template: str          # "default", "executive", "technical"
    language: str          # "ja", "en"
    include_details: bool
    include_code_examples: bool
    output_format: str     # "markdown", "html", "pdf"
    
@dataclass
class ReportMetadata:
    """レポートメタデータ"""
    generated_at: datetime
    project_name: str
    evaluated_pillars: List[str]
    total_issues: int
    report_version: str
```

## データモデル設計書

### 1. **設定データモデル**

#### WAReviewConfig
```python
@dataclass
class WAReviewConfig:
    """Well-Architectedレビュー設定"""
    
    # 基本設定
    project_name: str
    project_type: str      # "cdk-typescript", "cdk-python", "cloudformation"
    
    # 評価設定
    selected_pillars: List[str] = field(default_factory=lambda: [
        "operational_excellence",
        "security", 
        "reliability",
        "performance_efficiency",
        "cost_optimization",
        "sustainability"
    ])
    
    pillar_weights: Dict[str, float] = field(default_factory=lambda: {
        "operational_excellence": 1.0,
        "security": 1.0,
        "reliability": 1.0,
        "performance_efficiency": 1.0,
        "cost_optimization": 1.0,
        "sustainability": 1.0
    })
    
    # 解析設定
    exclude_patterns: List[str] = field(default_factory=lambda: [
        "node_modules/**",
        ".git/**",
        "cdk.out/**",
        "**/*.d.ts",
        "test/**",
        "tests/**"
    ])
    
    # MCP設定
    cdk_mcp_enabled: bool = True
    cdk_mcp_timeout: int = 30
    
    # 出力設定
    output_format: str = "markdown"
    output_path: str = "./wa-review-report.md"
    include_recommendations: bool = True
    include_code_examples: bool = True
    
    # カスタムルール
    custom_rules: List[CustomRule] = field(default_factory=list)

@dataclass
class CustomRule:
    """カスタムルール定義"""
    rule_id: str
    name: str
    pillar: str
    severity: str
    description: str
    check_function: str    # Python関数名
    enabled: bool = True
```

### 2. **解析結果データモデル**

#### AnalysisData
```python
@dataclass
class AnalysisData:
    """統合解析データ"""
    
    # プロジェクト情報
    project_info: ProjectInfo
    
    # 解析結果
    static_analysis: StaticAnalysisResult
    mcp_analysis: Optional[CDKMCPResult]
    
    # メタデータ
    analysis_timestamp: datetime
    analysis_duration: float
    config: WAReviewConfig

@dataclass
class ProjectInfo:
    """プロジェクト情報"""
    name: str
    path: str
    type: str
    language: str
    framework_version: str
    file_count: int
    total_size: int
    aws_services: List[str]
```

### 3. **評価結果データモデル**

#### WAEvaluationResult
```python
@dataclass
class WAEvaluationResult:
    """Well-Architected評価結果"""
    
    # 総合評価
    overall_score: float
    max_score: float
    grade: str             # "優秀", "良好", "普通", "要改善"
    
    # 柱別評価
    pillar_scores: Dict[str, PillarScore]
    evaluated_pillars: List[str]
    
    # 改善提案
    recommendations: List[Recommendation]
    action_items: List[ActionItem]
    
    # 統計情報
    total_checks: int
    passed_checks: int
    failed_checks: int
    warning_checks: int
    
    # メタデータ
    evaluation_timestamp: datetime
    evaluation_duration: float

@dataclass
class Recommendation:
    """改善提案"""
    id: str
    pillar: str
    priority: str          # "critical", "high", "medium", "low"
    title: str
    description: str
    impact: str
    effort: str            # "low", "medium", "high"
    implementation_steps: List[str]
    code_examples: List[CodeExample]
    references: List[str]

@dataclass
class ActionItem:
    """アクションアイテム"""
    id: str
    title: str
    description: str
    priority: int          # 1-10
    estimated_effort: str  # "1h", "1d", "1w"
    category: str          # "security", "performance", etc.
    status: str           # "todo", "in_progress", "done"
    assignee: Optional[str]
    due_date: Optional[datetime]

@dataclass
class CodeExample:
    """コード例"""
    title: str
    description: str
    before_code: str
    after_code: str
    language: str
    explanation: str
```

## 設定ファイル仕様書

### 1. **メイン設定ファイル（wa-review-config.yaml）**

```yaml
# AWS Well-Architected Review 設定ファイル
# バージョン: 1.0

project:
  name: "My CDK Project"
  type: "cdk-typescript"  # cdk-typescript | cdk-python | cloudformation
  description: "サンプルCDKプロジェクト"

analysis:
  # 評価対象柱の選択
  pillars:
    operational_excellence:
      enabled: true
      weight: 1.0
    security:
      enabled: true
      weight: 1.2        # セキュリティ重視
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
      enabled: false     # 今回は評価しない
  
  # または簡潔な指定
  # selected_pillars: ["security", "reliability", "operational_excellence"]
  
  # 除外パターン
  exclude_patterns:
    - "node_modules/**"
    - ".git/**"
    - "cdk.out/**"
    - "**/*.test.ts"
    - "test/**"
    - "tests/**"
  
  # CDK-MCP Server設定
  cdk_mcp:
    enabled: true
    timeout: 30
    analysis_types:
      - "nag_rules"
      - "solutions_constructs"
      - "best_practices"

output:
  # レポート設定
  format: "markdown"     # markdown | html | pdf
  path: "./reports/wa-review-{timestamp}.md"
  template: "default"    # default | executive | technical
  language: "ja"         # ja | en
  
  # 出力内容
  include_recommendations: true
  include_code_examples: true
  include_technical_details: true
  include_executive_summary: true

# カスタムルール
custom_rules:
  - rule_id: "ORG-SEC-001"
    name: "組織固有セキュリティルール"
    pillar: "security"
    severity: "critical"
    description: "組織のセキュリティポリシーに準拠"
    enabled: true
  
  - rule_id: "ORG-COST-001"
    name: "コスト管理ルール"
    pillar: "cost_optimization"
    severity: "medium"
    description: "予算制限の遵守"
    enabled: true

# 通知設定（オプション）
notifications:
  slack:
    enabled: false
    webhook_url: "${SLACK_WEBHOOK_URL}"
    channel: "#architecture-review"
  
  email:
    enabled: false
    recipients:
      - "architect@company.com"
      - "team-lead@company.com"

# ログ設定
logging:
  level: "INFO"          # DEBUG | INFO | WARNING | ERROR
  file: "./logs/wa-review.log"
  format: "structured"   # structured | simple
```

### 2. **環境設定ファイル（.env）**

```bash
# AWS Well-Architected Review 環境設定

# AWS設定
AWS_REGION=us-east-1
AWS_PROFILE=default

# Strands設定
STRANDS_SYSTEM_PROMPT="あなたはAWS Well-Architected Frameworkの専門家です"
STRANDS_KNOWLEDGE_BASE_ID=""
STRANDS_MODEL_PROVIDER="bedrock"
STRANDS_MODEL_CONFIG='{"model_id": "anthropic.claude-3-sonnet-20240229-v1:0"}'

# CDK-MCP Server設定
CDK_MCP_SERVER_URL="http://localhost:8080"
CDK_MCP_API_KEY=""

# 出力設定
OUTPUT_DIR="./reports"
TEMP_DIR="./tmp"

# デバッグ設定
DEBUG_MODE=false
VERBOSE_LOGGING=false

# 通知設定
SLACK_WEBHOOK_URL=""
EMAIL_SMTP_SERVER=""
EMAIL_USERNAME=""
EMAIL_PASSWORD=""
```

### 3. **ルールテンプレート（rules/security-rules.yaml）**

```yaml
# セキュリティルールテンプレート
rules:
  - id: "SEC-001"
    name: "S3バケット暗号化"
    pillar: "security"
    severity: "critical"
    description: "S3バケットは保存時暗号化を有効にする必要があります"
    check_type: "resource_property"
    target_resources: ["AWS::S3::Bucket"]
    check_logic:
      property_path: "Properties.BucketEncryption"
      required: true
    remediation: |
      S3バケットに暗号化設定を追加してください：
      ```typescript
      new s3.Bucket(this, 'MyBucket', {
        encryption: s3.BucketEncryption.S3_MANAGED
      });
      ```
  
  - id: "SEC-002"
    name: "IAM最小権限原則"
    pillar: "security"
    severity: "high"
    description: "IAMポリシーは最小権限の原則に従う必要があります"
    check_type: "iam_policy"
    check_logic:
      wildcard_actions: false
      wildcard_resources: false
    remediation: |
      具体的なアクションとリソースを指定してください：
      ```typescript
      new iam.PolicyStatement({
        actions: ['s3:GetObject'],
        resources: ['arn:aws:s3:::my-bucket/*']
      });
      ```
```

### 4. **レポートテンプレート設定（templates/report-config.yaml）**

```yaml
# レポートテンプレート設定
templates:
  default:
    name: "標準レポート"
    description: "包括的な評価レポート"
    sections:
      - "executive_summary"
      - "overall_score"
      - "pillar_details"
      - "recommendations"
      - "action_items"
      - "technical_appendix"
  
  executive:
    name: "エグゼクティブサマリー"
    description: "経営層向け要約レポート"
    sections:
      - "executive_summary"
      - "overall_score"
      - "key_recommendations"
      - "business_impact"
  
  technical:
    name: "技術詳細レポート"
    description: "開発者向け詳細レポート"
    sections:
      - "technical_summary"
      - "detailed_findings"
      - "code_examples"
      - "implementation_guide"
      - "reference_links"

# セクション定義
sections:
  executive_summary:
    title: "エグゼクティブサマリー"
    template: "executive_summary.md.j2"
    required_data: ["overall_score", "key_findings"]
  
  pillar_details:
    title: "柱別詳細評価"
    template: "pillar_details.md.j2"
    required_data: ["pillar_scores", "recommendations"]
  
  recommendations:
    title: "改善提案"
    template: "recommendations.md.j2"
    required_data: ["recommendations", "action_items"]
```

---
*完了日: 2025年12月12日*