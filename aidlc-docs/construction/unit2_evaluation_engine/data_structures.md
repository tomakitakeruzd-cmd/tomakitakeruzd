# Unit2: データ構造設計

## 基本データクラス

### EvaluationResult
評価結果の統合データクラス
```python
@dataclass
class EvaluationResult:
    """Well-Architected評価の統合結果"""
    project_name: str
    evaluation_timestamp: datetime
    security_evaluation: SecurityEvaluation
    reliability_evaluation: ReliabilityEvaluation
    overall_score: int  # 0-100
    total_issues: int
    high_priority_issues: int
    recommendations_count: int
    
    def get_pillar_scores(self) -> Dict[str, int]:
        """各柱のスコアを辞書で返す"""
        return {
            "security": self.security_evaluation.score,
            "reliability": self.reliability_evaluation.score
        }
```

### SecurityEvaluation
セキュリティ柱の評価結果
```python
@dataclass
class SecurityEvaluation:
    """セキュリティ柱の評価結果"""
    score: int  # 0-100
    iam_score: int  # IAM設定スコア
    encryption_score: int  # 暗号化設定スコア
    network_score: int  # ネットワークセキュリティスコア
    audit_score: int  # 監査・ログスコア
    issues: List[Issue]
    recommendations: List[Recommendation]
    
    # 詳細評価結果
    iam_findings: Dict[str, Any]  # IAM関連の発見事項
    encryption_findings: Dict[str, Any]  # 暗号化関連の発見事項
    network_findings: Dict[str, Any]  # ネットワーク関連の発見事項
    audit_findings: Dict[str, Any]  # 監査関連の発見事項
```

### ReliabilityEvaluation
信頼性柱の評価結果
```python
@dataclass
class ReliabilityEvaluation:
    """信頼性柱の評価結果"""
    score: int  # 0-100
    multi_az_score: int  # Multi-AZ設定スコア
    auto_scaling_score: int  # Auto Scaling設定スコア
    backup_score: int  # バックアップ戦略スコア
    health_check_score: int  # ヘルスチェック設定スコア
    issues: List[Issue]
    recommendations: List[Recommendation]
    
    # 詳細評価結果
    multi_az_findings: Dict[str, Any]  # Multi-AZ関連の発見事項
    auto_scaling_findings: Dict[str, Any]  # Auto Scaling関連の発見事項
    backup_findings: Dict[str, Any]  # バックアップ関連の発見事項
    health_check_findings: Dict[str, Any]  # ヘルスチェック関連の発見事項
    failure_scenario_coverage: Dict[str, bool]  # 障害シナリオ対応状況
```

### Issue
発見された問題
```python
@dataclass
class Issue:
    """評価で発見された問題"""
    id: str  # 問題の一意識別子
    pillar: str  # "security" or "reliability"
    category: str  # 問題のカテゴリ（例：iam, encryption, multi-az）
    severity: str  # "high", "medium", "low"
    title: str  # 問題のタイトル
    description: str  # 問題の詳細説明
    affected_resources: List[str]  # 影響を受けるリソース
    rule_id: str  # 適用された評価ルールのID
    
    # 追加情報
    impact: str  # ビジネスへの影響度説明
    effort_to_fix: str  # 修正に必要な工数レベル
```

### Recommendation
改善推奨事項
```python
@dataclass
class Recommendation:
    """改善推奨事項"""
    id: str  # 推奨事項の一意識別子
    related_issue_id: str  # 関連する問題のID
    pillar: str  # "security" or "reliability"
    priority: str  # "high", "medium", "low"
    title: str  # 推奨事項のタイトル
    description: str  # 具体的な改善提案
    implementation_effort: str  # "low", "medium", "high"
    expected_impact: str  # 期待される効果
    
    # 実装ガイダンス
    aws_services: List[str]  # 関連するAWSサービス
    cdk_patterns: List[str]  # 推奨されるCDKパターン
    documentation_links: List[str]  # 参考ドキュメントリンク
```

## 評価ルール関連データクラス

### EvaluationRule
評価ルールの基底クラス
```python
@dataclass
class EvaluationRule:
    """評価ルールの基底クラス"""
    id: str  # ルールの一意識別子
    name: str  # ルール名
    pillar: str  # 対象柱
    category: str  # カテゴリ
    severity: str  # 重要度
    description: str  # ルールの説明
    enabled: bool = True  # ルールの有効/無効
    
    # 評価条件
    target_resources: List[str]  # 対象リソースタイプ
    conditions: Dict[str, Any]  # 評価条件
    
    def evaluate(self, resource_data: Dict[str, Any]) -> bool:
        """リソースデータに対してルールを評価"""
        raise NotImplementedError
```

### SecurityRule
セキュリティ評価ルール
```python
@dataclass
class SecurityRule(EvaluationRule):
    """セキュリティ評価ルール"""
    security_domain: str  # "iam", "encryption", "network", "audit"
    
    # IAM関連の評価条件
    check_admin_permissions: bool = False
    check_wildcard_permissions: bool = False
    check_cross_account_access: bool = False
    
    # 暗号化関連の評価条件
    check_encryption_at_rest: bool = False
    check_encryption_in_transit: bool = False
    check_kms_key_usage: bool = False
    
    # ネットワーク関連の評価条件
    check_public_access: bool = False
    check_security_groups: bool = False
    check_nacl_rules: bool = False
```

### ReliabilityRule
信頼性評価ルール
```python
@dataclass
class ReliabilityRule(EvaluationRule):
    """信頼性評価ルール"""
    reliability_domain: str  # "multi-az", "auto-scaling", "backup", "health-check"
    failure_scenarios: List[str]  # 対象とする障害シナリオ
    
    # Multi-AZ関連の評価条件
    check_multi_az_deployment: bool = False
    check_cross_region_backup: bool = False
    
    # Auto Scaling関連の評価条件
    check_auto_scaling_config: bool = False
    check_scaling_policies: bool = False
    
    # バックアップ関連の評価条件
    check_backup_strategy: bool = False
    check_point_in_time_recovery: bool = False
    
    # ヘルスチェック関連の評価条件
    check_health_checks: bool = False
    check_monitoring_alarms: bool = False
```

## スコア計算関連データクラス

### ScoreWeights
スコア計算の重み設定
```python
@dataclass
class ScoreWeights:
    """スコア計算の重み設定"""
    # セキュリティ柱の重み
    security_iam_weight: float = 0.30
    security_encryption_weight: float = 0.25
    security_network_weight: float = 0.25
    security_audit_weight: float = 0.20
    
    # 信頼性柱の重み
    reliability_multi_az_weight: float = 0.30
    reliability_auto_scaling_weight: float = 0.25
    reliability_backup_weight: float = 0.25
    reliability_health_check_weight: float = 0.20
    
    # 全体スコアの重み
    security_pillar_weight: float = 0.50
    reliability_pillar_weight: float = 0.50
    
    def validate_weights(self) -> bool:
        """重みの合計が1.0になることを確認"""
        security_total = (self.security_iam_weight + self.security_encryption_weight + 
                         self.security_network_weight + self.security_audit_weight)
        reliability_total = (self.reliability_multi_az_weight + self.reliability_auto_scaling_weight + 
                           self.reliability_backup_weight + self.reliability_health_check_weight)
        pillar_total = self.security_pillar_weight + self.reliability_pillar_weight
        
        return (abs(security_total - 1.0) < 0.01 and 
                abs(reliability_total - 1.0) < 0.01 and 
                abs(pillar_total - 1.0) < 0.01)
```

---
*作成日: 2025年12月13日*
*Unit2 - ステップ1: データ構造設計*