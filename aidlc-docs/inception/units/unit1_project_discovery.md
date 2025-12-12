# Unit1: プロジェクト分析・発見エンジン

## ユニット概要
**責任範囲**: CDK/CloudFormationプロジェクトの自動発見、構造解析、プロジェクト分類  
**ビジネス価値**: レビュー対象の正確な特定と効率的な分析開始の基盤提供  
**技術スタック**: Strands + Python  
**開発優先度**: 高（他ユニットの基盤となるため）

## 含まれるユーザーストーリー

### US-001: CDKプロジェクト自動発見
**ユーザーストーリー**:  
クラウドアーキテクトとして、CDKプロジェクトディレクトリを指定するだけで、関連するすべてのCDKファイルが自動的に発見・分類されることを望む。これにより、手動でファイルを指定する手間を省き、見落としを防ぎたい。

**受け入れ基準**:
- [ ] TypeScript CDKプロジェクト（.ts ファイル）の自動発見
- [ ] Python CDKプロジェクト（.py ファイル）の自動発見  
- [ ] cdk.json設定ファイルの検出と解析
- [ ] node_modules、.git等の除外ディレクトリの適切な処理
- [ ] 発見されたファイルの種類別分類（Stack、Construct、App）
- [ ] 発見結果のサマリー表示

**優先度**: P1  
**見積もり**: 5ポイント

### US-002: CloudFormationテンプレート発見
**ユーザーストーリー**:  
クラウドアーキテクトとして、CloudFormationプロジェクトのYAML/JSONテンプレートファイルが自動的に発見され、ネストされたスタックも含めて包括的に分析されることを望む。

**受け入れ基準**:
- [ ] YAML形式CloudFormationテンプレートの発見
- [ ] JSON形式CloudFormationテンプレートの発見
- [ ] SAMテンプレート（template.yaml）の検出
- [ ] ネストされたスタックの発見と関係性の把握
- [ ] パラメータファイルの検出と関連付け
- [ ] テンプレートの妥当性検証

**優先度**: P1  
**見積もり**: 3ポイント

### US-003: プロジェクト構造解析
**ユーザーストーリー**:  
クラウドアーキテクトとして、発見されたファイルから全体のアーキテクチャ構造を理解し、分析戦略を自動的に決定してもらいたい。

**受け入れ基準**:
- [ ] プロジェクトタイプの自動判定（CDK TypeScript/Python、CloudFormation）
- [ ] プロジェクト規模の評価（小・中・大規模）
- [ ] 使用されているAWSサービスの一覧化
- [ ] アーキテクチャパターンの初期識別
- [ ] 分析戦略の自動決定と表示
- [ ] 推定処理時間の算出

**優先度**: P1  
**見積もり**: 5ポイント

## 外部インターフェース

### 提供するインターフェース
```python
# 基本的なデータ構造とメソッド名
def discover_project(project_path: str) -> ProjectInfo
def analyze_project_structure(project_info: ProjectInfo) -> StructureAnalysis
def get_analysis_strategy(structure: StructureAnalysis) -> AnalysisStrategy
```

### データ構造
```python
class ProjectInfo:
    project_type: str  # "cdk-typescript", "cdk-python", "cloudformation"
    files: List[ProjectFile]
    config_files: List[str]
    
class StructureAnalysis:
    scale: str  # "small", "medium", "large"
    aws_services: List[str]
    architecture_patterns: List[str]
    
class AnalysisStrategy:
    recommended_pillars: List[str]
    estimated_time: int
    processing_order: List[str]
```

## 依存関係
**上流依存**: なし（エントリーポイント）  
**下流提供先**: Unit2 (Well-Architected評価エンジン), Unit3 (CDK-MCP統合サービス)

## 開発上の注意点
- ファイルシステム操作のエラーハンドリングを重視
- 大規模プロジェクトでのパフォーマンス考慮
- 将来的な新しいプロジェクトタイプへの拡張性を確保