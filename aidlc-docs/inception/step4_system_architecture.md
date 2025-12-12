# ステップ4: システムアーキテクチャ設計

## Strandsエージェントの全体構成設計

### システム全体アーキテクチャ

```
┌─────────────────────────────────────────────────────────────┐
│                    CLI Interface Layer                      │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │ Interactive CLI │  │ Batch Mode CLI  │  │ Config CLI  │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────┐
│                 Strands Agent Core Layer                    │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │         WellArchitectedReviewAgent                      │ │
│  │  - System Prompt Management                             │ │
│  │  - Tool Orchestration                                   │ │
│  │  - Context Management                                   │ │
│  │  - Response Generation                                  │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────┐
│                    Tools Layer                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ CDK Analyzer│  │ CF Analyzer │  │ CDK-MCP Connector   │  │
│  │ Tool        │  │ Tool        │  │ Tool                │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ WA Evaluator│  │ Report Gen  │  │ File Discovery      │  │
│  │ Tool        │  │ Tool        │  │ Tool                │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────┐
│                   Analysis Engine Layer                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ AST Parser  │  │ Pattern     │  │ Score Calculator    │  │
│  │ Engine      │  │ Matcher     │  │ Engine              │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ Rule Engine │  │ Cache       │  │ Configuration       │  │
│  │             │  │ Manager     │  │ Manager             │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────┐
│                External Integration Layer                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ CDK-MCP     │  │ AWS Docs    │  │ File System         │  │
│  │ Server      │  │ MCP Server  │  │ Interface           │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### コンポーネント詳細設計

#### 1. **WellArchitectedReviewAgent（メインエージェント）**

```python
class WellArchitectedReviewAgent(Agent):
    """AWS Well-Architected Framework レビューエージェント"""
    
    def __init__(self, config: WAReviewConfig):
        system_prompt = """
        あなたはAWS Well-Architected Frameworkの専門家です。
        CDKまたはCloudFormationコードを分析し、6つの柱に基づいて評価を行います：
        1. 運用上の優秀性
        2. セキュリティ  
        3. 信頼性
        4. パフォーマンス効率
        5. コスト最適化
        6. 持続可能性
        
        分析結果は定量的スコアと具体的な改善提案を含むレポートとして出力してください。
        CDK関連の分析では必ずcdk-mcp-serverを参照してください。
        """
        
        super().__init__(
            name="WellArchitectedReviewer",
            system_prompt=system_prompt,
            model_provider=config.model_provider,
            model_config=config.model_config
        )
        
        # ツールの登録
        self.add_tools([
            FileDiscoveryTool(config),
            CDKAnalyzerTool(config),
            CloudFormationAnalyzerTool(config),
            CDKMCPConnectorTool(config),
            WellArchitectedEvaluatorTool(config),
            ReportGeneratorTool(config)
        ])
```

#### 2. **ツール層の詳細設計**

##### FileDiscoveryTool
```python
class FileDiscoveryTool(Tool):
    """プロジェクトファイル発見・分類ツール"""
    
    def __init__(self, config: WAReviewConfig):
        super().__init__(
            name="file_discovery",
            description="CDK/CloudFormationプロジェクトのファイルを発見・分類"
        )
        self.config = config
    
    async def execute(self, project_path: str) -> FileDiscoveryResult:
        """
        プロジェクトファイルの発見と分類
        
        Returns:
            FileDiscoveryResult: 発見されたファイルの分類結果
        """
        return FileDiscoveryEngine().discover(project_path, self.config)
```

##### CDKAnalyzerTool
```python
class CDKAnalyzerTool(Tool):
    """CDKソースコード解析ツール"""
    
    def __init__(self, config: WAReviewConfig):
        super().__init__(
            name="cdk_analyzer",
            description="CDK TypeScript/Pythonソースコードの静的解析"
        )
        self.config = config
    
    async def execute(self, files: List[str]) -> CDKAnalysisResult:
        """
        CDKソースコードの解析
        
        Args:
            files: 解析対象ファイルリスト
            
        Returns:
            CDKAnalysisResult: 解析結果（リソース、構成、パターン）
        """
        return CDKAnalysisEngine().analyze(files, self.config)
```

##### CDKMCPConnectorTool
```python
class CDKMCPConnectorTool(Tool):
    """CDK-MCP Server連携ツール"""
    
    def __init__(self, config: WAReviewConfig):
        super().__init__(
            name="cdk_mcp_connector",
            description="CDK-MCP Serverとの連携によるCDK分析"
        )
        self.config = config
    
    async def execute(self, analysis_request: CDKMCPRequest) -> CDKMCPResult:
        """
        CDK-MCP Serverを使用した分析
        
        Args:
            analysis_request: 分析リクエスト（Nag, Solutions Constructs等）
            
        Returns:
            CDKMCPResult: MCP Server分析結果
        """
        return await CDKMCPClient().analyze(analysis_request)
```

##### WellArchitectedEvaluatorTool
```python
class WellArchitectedEvaluatorTool(Tool):
    """Well-Architected Framework評価ツール"""
    
    def __init__(self, config: WAReviewConfig):
        super().__init__(
            name="wa_evaluator",
            description="Well-Architected Frameworkに基づく評価"
        )
        self.config = config
    
    async def execute(self, analysis_data: AnalysisData) -> WAEvaluationResult:
        """
        Well-Architected評価の実行
        
        Args:
            analysis_data: CDK/CF解析データ + MCP分析結果
            
        Returns:
            WAEvaluationResult: 6つの柱の評価結果とスコア
        """
        return WellArchitectedEngine().evaluate(analysis_data, self.config)
```

## データフロー設計

### 1. **メインフロー**

```
┌─────────────────┐
│ User Input      │
│ (Project Path)  │
└─────────────────┘
          │
          ▼
┌─────────────────┐
│ File Discovery  │
│ - CDK Files     │
│ - CF Templates  │
│ - Config Files  │
└─────────────────┘
          │
          ▼
┌─────────────────┐
│ Static Analysis │
│ - AST Parsing   │
│ - Resource Ext. │
│ - Pattern Match │
└─────────────────┘
          │
          ▼
┌─────────────────┐
│ CDK-MCP Query   │
│ - Nag Rules     │
│ - Solutions     │
│ - Best Practice │
└─────────────────┘
          │
          ▼
┌─────────────────┐
│ WA Evaluation   │
│ - 6 Pillars     │
│ - Score Calc    │
│ - Recommendations│
└─────────────────┘
          │
          ▼
┌─────────────────┐
│ Report Gen      │
│ - Markdown      │
│ - Visualizations│
│ - Action Items  │
└─────────────────┘
```

### 2. **データ構造設計**

#### 解析結果データ構造
```python
@dataclass
class AnalysisData:
    """統合解析データ"""
    project_info: ProjectInfo
    static_analysis: StaticAnalysisResult
    mcp_analysis: CDKMCPResult
    timestamp: datetime

@dataclass
class StaticAnalysisResult:
    """静的解析結果"""
    resources: List[AWSResource]
    constructs: List[CDKConstruct]
    patterns: List[ArchitecturePattern]
    dependencies: List[Dependency]

@dataclass
class CDKMCPResult:
    """CDK-MCP Server分析結果"""
    nag_rules: List[NagRuleResult]
    solutions_constructs: List[SolutionsConstructMatch]
    best_practices: List[BestPracticeResult]
    general_guidance: List[GuidanceItem]

@dataclass
class WAEvaluationResult:
    """Well-Architected評価結果"""
    overall_score: float
    pillar_scores: Dict[str, PillarScore]
    recommendations: List[Recommendation]
    action_items: List[ActionItem]
```

## モジュール構成の定義

### ディレクトリ構造
```
strands-wa-review/
├── src/
│   ├── strands_wa_review/
│   │   ├── __init__.py
│   │   ├── agent/
│   │   │   ├── __init__.py
│   │   │   ├── wa_review_agent.py
│   │   │   └── config.py
│   │   ├── tools/
│   │   │   ├── __init__.py
│   │   │   ├── file_discovery.py
│   │   │   ├── cdk_analyzer.py
│   │   │   ├── cf_analyzer.py
│   │   │   ├── cdk_mcp_connector.py
│   │   │   ├── wa_evaluator.py
│   │   │   └── report_generator.py
│   │   ├── engines/
│   │   │   ├── __init__.py
│   │   │   ├── ast_parser.py
│   │   │   ├── pattern_matcher.py
│   │   │   ├── rule_engine.py
│   │   │   ├── score_calculator.py
│   │   │   └── wa_engine.py
│   │   ├── integrations/
│   │   │   ├── __init__.py
│   │   │   ├── cdk_mcp_client.py
│   │   │   └── aws_docs_client.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── analysis_data.py
│   │   │   ├── evaluation_result.py
│   │   │   └── config_models.py
│   │   ├── rules/
│   │   │   ├── __init__.py
│   │   │   ├── base_rule.py
│   │   │   ├── security_rules.py
│   │   │   ├── reliability_rules.py
│   │   │   ├── performance_rules.py
│   │   │   ├── cost_rules.py
│   │   │   ├── operational_rules.py
│   │   │   └── sustainability_rules.py
│   │   └── utils/
│   │       ├── __init__.py
│   │       ├── file_utils.py
│   │       ├── cache_manager.py
│   │       └── logger.py
│   └── cli/
│       ├── __init__.py
│       ├── main.py
│       ├── interactive.py
│       └── batch.py
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── docs/
├── config/
│   ├── default-config.yaml
│   └── rule-templates/
├── templates/
│   ├── report-templates/
│   └── config-templates/
├── requirements.txt
├── setup.py
├── pyproject.toml
└── README.md
```

### 主要モジュールの責務

#### Agent Layer
- **wa_review_agent.py**: メインエージェント実装
- **config.py**: 設定管理

#### Tools Layer  
- **file_discovery.py**: ファイル発見・分類
- **cdk_analyzer.py**: CDK静的解析
- **cdk_mcp_connector.py**: CDK-MCP Server連携
- **wa_evaluator.py**: Well-Architected評価
- **report_generator.py**: レポート生成

#### Engines Layer
- **ast_parser.py**: AST解析エンジン
- **pattern_matcher.py**: アーキテクチャパターン検出
- **rule_engine.py**: ルール評価エンジン
- **score_calculator.py**: スコア算出エンジン
- **wa_engine.py**: Well-Architected評価エンジン

#### Integration Layer
- **cdk_mcp_client.py**: CDK-MCP Server クライアント
- **aws_docs_client.py**: AWS Documentation クライアント

---
*完了日: 2025年12月12日*