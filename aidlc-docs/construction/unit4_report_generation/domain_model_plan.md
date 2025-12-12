# Unit4: レポート生成・出力サービス - ドメインモデル設計計画

## 作業概要
Unit4のユーザーストーリー（US-011, US-012）を実装するためのドメインモデル設計を行います。
評価結果を実用的で理解しやすいMarkdownレポートに変換し、具体的な改善アクションプランを提供する設計を行います。

## 実装対象ユーザーストーリー（MVP版）
- **US-011**: 包括的Markdownレポート生成
- **US-012**: 改善アクションプラン生成

## 設計計画

### ステップ1: ドメイン分析
- [ ] レポート生成ドメインの責任範囲を分析
- [ ] Markdownレポートの構造と要素を定義
- [ ] アクションプランの構成要素を分析

### ステップ2: レポートエンティティ設計
- [ ] MarkdownReport エンティティの設計
- [ ] ExecutiveSummary エンティティの設計
- [ ] PillarSection エンティティの設計
- [ ] TechnicalAppendix エンティティの設計

### ステップ3: アクションプランエンティティ設計
- [ ] ActionPlan エンティティの設計
- [ ] ActionItem エンティティの設計
- [ ] ImplementationRoadmap エンティティの設計

### ステップ4: レポート構成要素値オブジェクト設計
- [ ] ReportSection 値オブジェクトの設計
- [ ] ScoreVisualization 値オブジェクトの設計
- [ ] Finding 値オブジェクトの設計
- [ ] Priority 値オブジェクトの設計

### ステップ5: アクションプラン構成要素値オブジェクト設計
- [ ] EffortEstimate 値オブジェクトの設計
- [ ] ExpectedImpact 値オブジェクトの設計
- [ ] ImplementationStep 値オブジェクトの設計
- [ ] RiskAssessment 値オブジェクトの設計

### ステップ6: レポート生成ドメインサービス設計
- [ ] ReportGenerationService の設計
- [ ] ExecutiveSummaryGenerator の設計
- [ ] PillarSectionGenerator の設計
- [ ] MarkdownFormatter の設計

### ステップ7: アクションプラン生成ドメインサービス設計
- [ ] ActionPlanGenerator の設計
- [ ] PriorityCalculationService の設計
- [ ] EffortEstimationService の設計
- [ ] ImpactAnalysisService の設計

### ステップ8: テンプレートエンジン設計
- [ ] ReportTemplate 抽象クラスの設計
- [ ] MarkdownTemplate 具象クラスの設計
- [ ] TemplateEngine サービスの設計

### ステップ9: 出力管理設計
- [ ] ReportExporter サービスの設計
- [ ] FileOutputHandler の設計
- [ ] ReportMetadata エンティティの設計

### ステップ10: リポジトリインターフェース設計
- [ ] ReportTemplateRepository インターフェースの設計
- [ ] ReportHistoryRepository インターフェースの設計

### ステップ11: ドメインイベント設計
- [ ] ReportGenerated イベントの設計
- [ ] ActionPlanCreated イベントの設計

### ステップ12: 集約設計
- [ ] WellArchitectedReport 集約の設計
- [ ] 集約の境界と不変条件の定義

### ステップ13: 拡張性設計
- [ ] 新しい出力形式追加のための拡張ポイント設計
- [ ] カスタムテンプレート対応のための拡張ポイント設計

### ステップ14: ドメインモデル検証
- [ ] ユーザーストーリーの受け入れ基準との整合性確認
- [ ] Unit2からの入力データ形式との整合性確認
- [ ] Unit5への出力インターフェース確認

## 質問事項

[Question] Markdownレポートの「スコアの視覚的表示」について、どのような表現方法を想定していますか？（例：プログレスバー、星評価、数値表示など）
[Answer] 

[Question] 「実装工数見積もり」の算出基準について、どのような要素を考慮する予定ですか？（例：開発者スキルレベル、プロジェクト規模など）
[Answer] 

[Question] レポートの多言語対応は将来的に必要ですか？設計時に考慮すべき国際化要件があれば教えてください。
[Answer] 

[Question] 「改善による効果の定量化」について、どのような指標で効果を測定する予定ですか？（例：セキュリティスコア向上、コスト削減見込みなど）
[Answer] 

[Question] レポートのカスタマイズ（企業ロゴ、テンプレート変更など）に対する要件はありますか？
[Answer] 

[Question] 大規模プロジェクトでのレポート生成時間について、パフォーマンス要件はありますか？
[Answer] 

## 承認
この計画をレビューし、承認をお願いいたします。承認後、ステップ1から順次実行いたします。

---
*作成日: 2025年12月13日*
*対象ユニット: Unit4 - レポート生成・出力サービス*
*実装方針: MVPスコープに絞った設計*