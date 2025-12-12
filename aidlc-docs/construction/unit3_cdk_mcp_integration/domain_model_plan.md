# Unit3: CDK-MCP統合サービス - ドメインモデル設計計画

## 作業概要
Unit3のユーザーストーリー（US-009）を実装するためのドメインモデル設計を行います。
MVPではCDK Nagルール統合のみを対象とし、MCP Serverとの安定した連携を重視した設計を行います。

## 実装対象ユーザーストーリー（MVP版）
- **US-009**: CDK Nagルール統合

## 設計計画

### ステップ1: ドメイン分析
- [ ] CDK-MCP統合ドメインの責任範囲を分析
- [ ] CDK Nagルールの種類と構造を調査
- [ ] MCP Server通信パターンを分析

### ステップ2: MCP統合エンティティ設計
- [ ] MCPConnection エンティティの設計
- [ ] MCPServerStatus エンティティの設計
- [ ] MCPToolRegistry エンティティの設計

### ステップ3: CDK Nag分析エンティティ設計
- [ ] NagAnalysisResult エンティティの設計
- [ ] NagViolation エンティティの設計
- [ ] NagSuppression エンティティの設計
- [ ] ComplianceReport エンティティの設計

### ステップ4: 値オブジェクト設計
- [ ] RuleId 値オブジェクトの設計
- [ ] Severity 値オブジェクトの設計
- [ ] FilePath 値オブジェクトの設計
- [ ] LineNumber 値オブジェクトの設計
- [ ] FixSuggestion 値オブジェクトの設計

### ステップ5: ドメインサービス設計
- [ ] MCPConnectionService の設計
- [ ] NagAnalysisService の設計
- [ ] ViolationAnalysisService の設計
- [ ] SuppressionValidationService の設計

### ステップ6: MCP通信ドメインサービス設計
- [ ] MCPCommandExecutor の設計
- [ ] MCPResponseParser の設計
- [ ] MCPErrorHandler の設計

### ステップ7: リポジトリインターフェース設計
- [ ] MCPServerRepository インターフェースの設計
- [ ] NagRuleRepository インターフェースの設計
- [ ] AnalysisResultRepository インターフェースの設計

### ステップ8: ドメインイベント設計
- [ ] MCPConnectionEstablished イベントの設計
- [ ] NagAnalysisCompleted イベントの設計
- [ ] CriticalViolationDetected イベントの設計

### ステップ9: 例外設計
- [ ] MCPConnectionException の設計
- [ ] NagAnalysisException の設計
- [ ] RuleExecutionException の設計

### ステップ10: 集約設計
- [ ] CDKNagAnalysis 集約の設計
- [ ] 集約の境界と不変条件の定義

### ステップ11: 将来拡張への対応設計
- [ ] Solutions Constructs統合のための拡張ポイント設計
- [ ] 新しいMCPツール追加のための拡張ポイント設計

### ステップ12: ドメインモデル検証
- [ ] ユーザーストーリーの受け入れ基準との整合性確認
- [ ] Unit1, Unit2との連携インターフェース確認
- [ ] MCP Server障害時の動作確認

## 質問事項

[Question] CDK Nagルールの実行において、どの程度のタイムアウト時間を想定していますか？大規模プロジェクトでの実行時間制限など。
[Answer] 

[Question] MCP Server接続が失敗した場合の代替動作はありますか？（例：ローカルルールでの代替実行、エラー終了など）
[Answer] 

[Question] CDK Nagの抑制（suppression）の適切性評価について、どのような基準で判定する予定ですか？
[Answer] 

[Question] 「修正方法の具体的提示」において、どの程度の詳細度を想定していますか？（例：コード例、設定変更手順など）
[Answer] 

[Question] MCP Server側のツールやルールが更新された場合の対応方法について、どのような仕組みを想定していますか？
[Answer] 

## 承認
この計画をレビューし、承認をお願いいたします。承認後、ステップ1から順次実行いたします。

---
*作成日: 2025年12月13日*
*対象ユニット: Unit3 - CDK-MCP統合サービス*
*実装方針: MVPスコープ（CDK Nagルール統合のみ）に絞った設計*