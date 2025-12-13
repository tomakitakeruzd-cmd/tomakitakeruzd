# Unit2: Well-Architected評価エンジン

## ユニット概要
**責任範囲**: AWS Well-Architected Framework 6つの柱に基づく定量的評価とスコア算出  
**ビジネス価値**: 客観的で一貫性のある品質評価の提供  
**技術スタック**: Strands + Python  
**開発優先度**: 高（システムの中核機能）

## 含まれるユーザーストーリー

### US-004: セキュリティ柱評価
**ユーザーストーリー**:  
クラウドアーキテクトとして、セキュリティ柱について詳細な評価を受け、IAM設定、暗号化、ネットワークセキュリティの具体的な改善点を知りたい。

**受け入れ基準**:
- [ ] IAM最小権限原則の評価
- [ ] データ暗号化設定（保存時・転送時）の確認
- [ ] ネットワークセキュリティ（VPC、SG、NACL）の評価
- [ ] ログ・監査設定（CloudTrail、Config）の確認
- [ ] セキュリティスコア（0-100点）の算出
- [ ] 具体的な改善提案の生成
- [ ] 重要度別の問題分類

**優先度**: P1  
**見積もり**: 8ポイント

### US-005: 信頼性柱評価
**ユーザーストーリー**:  
クラウドアーキテクトとして、システムの可用性と障害耐性について評価を受け、Multi-AZ設定やバックアップ戦略の改善点を把握したい。

**受け入れ基準**:
- [ ] Multi-AZ配置の評価
- [ ] Auto Scaling設定の確認
- [ ] バックアップ・災害復旧戦略の評価
- [ ] ヘルスチェック設定の確認
- [ ] 信頼性スコア（0-100点）の算出
- [ ] 可用性向上のための具体的提案
- [ ] 障害シナリオに基づく評価

**優先度**: P1  
**見積もり**: 5ポイント

### US-006: パフォーマンス効率柱評価
**ユーザーストーリー**:  
クラウドアーキテクトとして、システムのパフォーマンス効率について評価を受け、リソース選択やキャッシュ戦略の最適化提案を得たい。

**受け入れ基準**:
- [ ] コンピューティングリソース選択の評価
- [ ] ストレージタイプ・設定の最適性確認
- [ ] キャッシュ戦略の評価
- [ ] CDN・地理的分散の確認
- [ ] パフォーマンススコア（0-100点）の算出
- [ ] 性能向上のための具体的提案
- [ ] ボトルネック箇所の特定

**優先度**: P1  
**見積もり**: 3ポイント

### US-007: コスト最適化柱評価
**ユーザーストーリー**:  
クラウドアーキテクトとして、コスト効率について評価を受け、Reserved Instance活用やリソース最適化による削減提案を得たい。

**受け入れ基準**:
- [ ] リソースサイジングの適切性評価
- [ ] Reserved Instance・Savings Plans活用度確認
- [ ] ライフサイクル管理の評価
- [ ] タグ付け戦略の確認
- [ ] コスト最適化スコア（0-100点）の算出
- [ ] 具体的なコスト削減提案
- [ ] ROI改善のための推奨事項

**優先度**: P1  
**見積もり**: 3ポイント

### US-008: 運用上の優秀性柱評価
**ユーザーストーリー**:  
クラウドアーキテクトとして、運用プロセスの自動化度と監視体制について評価を受け、DevOps成熟度向上の提案を得たい。

**受け入れ基準**:
- [ ] IaC実装度の評価
- [ ] CI/CD自動化レベルの確認
- [ ] 監視・ログ設定の評価
- [ ] 運用手順の文書化度確認
- [ ] 運用優秀性スコア（0-100点）の算出
- [ ] 自動化推進のための提案
- [ ] 運用効率向上の推奨事項

**優先度**: P1  
**見積もり**: 2ポイント

## 外部インターフェース

### 提供するインターフェース
```python
# 基本的なデータ構造とメソッド名
def evaluate_security(project_info: ProjectInfo) -> SecurityEvaluation
def evaluate_reliability(project_info: ProjectInfo) -> ReliabilityEvaluation
def evaluate_performance(project_info: ProjectInfo) -> PerformanceEvaluation
def evaluate_cost_optimization(project_info: ProjectInfo) -> CostEvaluation
def evaluate_operational_excellence(project_info: ProjectInfo) -> OperationalEvaluation
def calculate_overall_score(evaluations: List[PillarEvaluation]) -> OverallScore
```

### データ構造
```python
class PillarEvaluation:
    pillar_name: str
    score: int  # 0-100
    issues: List[Issue]
    recommendations: List[Recommendation]
    
class Issue:
    severity: str  # "high", "medium", "low"
    description: str
    affected_resources: List[str]
    
class Recommendation:
    priority: str
    description: str
    implementation_effort: str
```

## 依存関係
**上流依存**: Unit1 (プロジェクト分析・発見エンジン), Unit3 (CDK-MCP統合サービス), Unit6 (カスタマイズ・設定サービス)  
**下流提供先**: Unit4 (レポート生成・出力サービス)

## 開発上の注意点
- 各柱の評価ロジックは独立性を保つ
- スコア算出アルゴリズムの透明性を確保
- 評価基準の設定可能性を考慮した設計