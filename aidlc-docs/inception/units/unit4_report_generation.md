# Unit4: レポート生成・出力サービス

## ユニット概要
**責任範囲**: 評価結果の整形とMarkdownレポートの生成、改善提案の提示  
**ビジネス価値**: 実用的で理解しやすい分析結果の提供  
**技術スタック**: Strands + Python  
**開発優先度**: 高（ユーザーへの最終成果物）

## 含まれるユーザーストーリー

### US-011: 包括的Markdownレポート生成
**ユーザーストーリー**:  
クラウドアーキテクトとして、評価結果が見やすいMarkdown形式でレポート化され、チームメンバーや上司に共有しやすい形で提供されることを望む。

**受け入れ基準**:
- [ ] エグゼクティブサマリーの生成
- [ ] 各柱の詳細評価結果
- [ ] スコアの視覚的表示
- [ ] 改善提案の優先度付きリスト
- [ ] 具体的なアクションアイテム
- [ ] 技術的詳細の付録

**優先度**: P1  
**見積もり**: 5ポイント

### US-012: 改善アクションプラン生成
**ユーザーストーリー**:  
クラウドアーキテクトとして、発見された問題に対する具体的な改善アクションプランが優先度順に提示され、実装の指針を得たい。

**受け入れ基準**:
- [ ] 問題の重要度による優先順位付け
- [ ] 各改善項目の実装工数見積もり
- [ ] 段階的実装計画の提案
- [ ] 改善による効果の定量化
- [ ] 実装時の注意点・リスクの明示

**優先度**: P1  
**見積もり**: 3ポイント

## 外部インターフェース

### 提供するインターフェース
```python
# 基本的なデータ構造とメソッド名
def generate_markdown_report(evaluation_results: EvaluationResults) -> MarkdownReport
def create_action_plan(evaluation_results: EvaluationResults) -> ActionPlan
def export_report(report: MarkdownReport, output_path: str) -> bool
def generate_executive_summary(evaluation_results: EvaluationResults) -> ExecutiveSummary
```

### データ構造
```python
class MarkdownReport:
    executive_summary: str
    pillar_sections: List[PillarSection]
    action_plan: str
    technical_appendix: str
    
class PillarSection:
    pillar_name: str
    score: int
    findings: List[Finding]
    recommendations: List[str]
    
class ActionPlan:
    high_priority_items: List[ActionItem]
    medium_priority_items: List[ActionItem]
    low_priority_items: List[ActionItem]
    
class ActionItem:
    title: str
    description: str
    effort_estimate: str
    expected_impact: str
    implementation_steps: List[str]
```

## 依存関係
**上流依存**: Unit2 (Well-Architected評価エンジン)  
**下流提供先**: Unit5 (CLI・インターフェースサービス)

## 開発上の注意点
- Markdownテンプレートの保守性
- 大量データでのレポート生成パフォーマンス
- 多言語対応の将来的な考慮