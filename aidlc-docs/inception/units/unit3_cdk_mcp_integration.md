# Unit3: CDK-MCP統合サービス

## ユニット概要
**責任範囲**: CDK-MCP Serverとの連携によるCDK専門分析機能  
**ビジネス価値**: 最新のCDKベストプラクティスに準拠した高度な分析  
**技術スタック**: Strands + Python  
**開発優先度**: 高（CDKプロジェクトの高度な分析に必要）

## 含まれるユーザーストーリー

### US-009: CDK Nagルール統合
**ユーザーストーリー**:  
クラウドアーキテクトとして、CDK Nagルールに基づくセキュリティ・ベストプラクティスチェックが自動的に実行され、違反項目と修正方法を知りたい。

**受け入れ基準**:
- [ ] CDK-MCP Serverとの接続確立
- [ ] CDK Nagルールの自動実行
- [ ] ルール違反の詳細レポート
- [ ] 各違反の重要度分類
- [ ] 修正方法の具体的提示
- [ ] 抑制（suppression）の適切性評価

**優先度**: P1  
**見積もり**: 5ポイント

### US-010: AWS Solutions Constructs参照
**ユーザーストーリー**:  
クラウドアーキテクトとして、現在の実装がAWS Solutions Constructsの推奨パターンと比較され、より良いアーキテクチャパターンの提案を受けたい。

**受け入れ基準**:
- [ ] Solutions Constructsパターンとの照合
- [ ] 適用可能なパターンの提案
- [ ] 現在実装との差分分析
- [ ] パターン適用による利点の説明
- [ ] 移行手順の概要提示

**優先度**: P2  
**見積もり**: 3ポイント

## 外部インターフェース

### 提供するインターフェース
```python
# 基本的なデータ構造とメソッド名
def connect_cdk_mcp_server() -> MCPConnection
def run_cdk_nag_analysis(project_info: ProjectInfo) -> NagAnalysisResult
def check_solutions_constructs(project_info: ProjectInfo) -> ConstructsAnalysis
def get_best_practices_recommendations(project_info: ProjectInfo) -> BestPracticesResult
```

### データ構造
```python
class MCPConnection:
    server_status: str
    available_tools: List[str]
    
class NagAnalysisResult:
    violations: List[NagViolation]
    suppressions: List[NagSuppression]
    overall_compliance: float
    
class NagViolation:
    rule_id: str
    severity: str
    description: str
    file_path: str
    line_number: int
    fix_suggestion: str
    
class ConstructsAnalysis:
    applicable_patterns: List[ConstructPattern]
    current_vs_recommended: List[PatternComparison]
```

## 依存関係
**上流依存**: Unit1 (プロジェクト分析・発見エンジン)  
**下流提供先**: Unit2 (Well-Architected評価エンジン)

## 開発上の注意点
- MCP Server接続の安定性とエラーハンドリング
- CDK Nagルールの更新に対する柔軟性
- Solutions Constructsの新しいパターンへの対応