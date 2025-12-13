# Unit2: 評価ルール設計

## AWS Well-Architected Framework セキュリティ柱 - 全11質問項目対応

### セキュリティ柱の11の質問項目
1. **SEC 1**: How do you securely operate your workload? (セキュリティ基盤)
2. **SEC 2**: How do you manage authentication for people and machines? (認証管理)
3. **SEC 3**: How do you manage permissions for people and machines? (権限管理)
4. **SEC 4**: How do you detect and investigate security events? (検知・調査)
5. **SEC 5**: How do you protect your network resources? (ネットワーク保護)
6. **SEC 6**: How do you protect your compute resources? (コンピュート保護)
7. **SEC 7**: How do you classify your data? (データ分類)
8. **SEC 8**: How do you protect your data at rest? (保存時データ保護)
9. **SEC 9**: How do you protect your data in transit? (転送時データ保護)
10. **SEC 10**: How do you anticipate, respond to, and recover from incidents? (インシデント対応)
11. **SEC 11**: How do you incorporate and validate the security properties of applications throughout the design, development, and deployment lifecycle? (アプリケーションセキュリティ)

## 評価ルールアーキテクチャ

### ルール管理システム
```python
class RuleManager:
    """評価ルールの管理クラス"""
    
    def __init__(self, config_path: str):
        self.config_path = config_path
        self.security_rules: List[SecurityRule] = []
        self.reliability_rules: List[ReliabilityRule] = []
        
    def load_rules_from_config(self) -> None:
        """設定ファイルからルールを読み込み"""
        pass
        
    def get_security_rules(self, category: str = None) -> List[SecurityRule]:
        """セキュリティルールを取得"""
        pass
        
    def get_reliability_rules(self, category: str = None) -> List[ReliabilityRule]:
        """信頼性ルールを取得"""
        pass
```

## セキュリティ評価ルール（全11質問項目対応）

### SEC 1: セキュリティ基盤ルール
```python
class SecurityFoundationRules:
    """SEC 1: セキュリティ基盤関連の評価ルール"""
    
    @staticmethod
    def check_multi_account_strategy() -> SecurityRule:
        """マルチアカウント戦略の実装をチェック"""
        return SecurityRule(
            id="SEC-01-001",
            name="マルチアカウント戦略",
            pillar="security",
            category="security_foundations",
            severity="medium",
            description="ワークロードが適切にアカウント分離されているかチェック",
            security_domain="foundations",
            target_resources=["AWS::Organizations::Account"],
            conditions={
                "separate_environments": True,
                "account_governance": True
            }
        )
    
    @staticmethod
    def check_root_user_security() -> SecurityRule:
        """ルートユーザーのセキュリティをチェック"""
        return SecurityRule(
            id="SEC-01-002",
            name="ルートユーザーセキュリティ",
            pillar="security",
            category="security_foundations",
            severity="high",
            description="ルートユーザーのMFA設定と使用制限をチェック",
            security_domain="foundations",
            target_resources=["AWS::IAM::User"],
            conditions={
                "root_mfa_enabled": True,
                "root_access_keys_disabled": True
            }
        )
    
    @staticmethod
    def check_security_automation() -> SecurityRule:
        """セキュリティ自動化の実装をチェック"""
        return SecurityRule(
            id="SEC-01-003",
            name="セキュリティ自動化",
            pillar="security",
            category="security_foundations",
            severity="medium",
            description="標準セキュリティコントロールの自動デプロイをチェック",
            security_domain="foundations",
            target_resources=["AWS::Config::ConfigRule", "AWS::SecurityHub::Standard"],
            conditions={
                "automated_controls": True,
                "config_rules_enabled": True
            }
        )
```

### SEC 2: 認証管理ルール
```python
class AuthenticationRules:
    """SEC 2: 認証管理関連の評価ルール"""
    
    @staticmethod
    def check_centralized_identity() -> SecurityRule:
        """一元化されたアイデンティティ管理をチェック"""
        return SecurityRule(
            id="SEC-02-001",
            name="一元化アイデンティティ管理",
            pillar="security",
            category="authentication",
            severity="high",
            description="IAM Identity CenterやAD連携による一元管理をチェック",
            security_domain="identity",
            target_resources=["AWS::SSO::InstanceAccessControlAttributeConfiguration"],
            conditions={
                "centralized_identity": True,
                "federation_enabled": True
            }
        )
    
    @staticmethod
    def check_mfa_enforcement() -> SecurityRule:
        """MFA強制をチェック"""
        return SecurityRule(
            id="SEC-02-002",
            name="MFA強制",
            pillar="security",
            category="authentication",
            severity="high",
            description="すべてのユーザーでMFAが強制されているかチェック",
            security_domain="identity",
            target_resources=["AWS::IAM::User", "AWS::IAM::Role"],
            conditions={
                "mfa_required": True,
                "conditional_access": True
            }
        )
    
    @staticmethod
    def check_temporary_credentials() -> SecurityRule:
        """一時的認証情報の使用をチェック"""
        return SecurityRule(
            id="SEC-02-003",
            name="一時的認証情報",
            pillar="security",
            category="authentication",
            severity="medium",
            description="長期的なアクセスキーではなく一時的認証情報を使用しているかチェック",
            security_domain="identity",
            target_resources=["AWS::IAM::Role", "AWS::STS::AssumeRole"],
            conditions={
                "temporary_credentials": True,
                "no_long_term_keys": True
            }
        )
```

### SEC 3: 権限管理ルール（IAMセキュリティルール）
```python
class PermissionManagementRules:
    """SEC 3: 権限管理関連の評価ルール"""
    
    @staticmethod
    def check_admin_permissions() -> SecurityRule:
        """管理者権限の過度な付与をチェック"""
        return SecurityRule(
            id="SEC-03-001",
            name="管理者権限の最小化",
            pillar="security",
            category="iam",
            severity="high",
            description="IAMロールやポリシーで管理者権限（*:*）が付与されていないかチェック",
            security_domain="iam",
            check_admin_permissions=True,
            target_resources=["AWS::IAM::Role", "AWS::IAM::Policy"],
            conditions={
                "forbidden_actions": ["*:*", "*"],
                "forbidden_resources": ["*"]
            }
        )
    
    @staticmethod
    def check_wildcard_permissions() -> SecurityRule:
        """ワイルドカード権限の使用をチェック"""
        return SecurityRule(
            id="SEC-IAM-002",
            name="ワイルドカード権限の制限",
            pillar="security",
            category="iam",
            severity="medium",
            description="IAMポリシーでワイルドカード（*）の過度な使用をチェック",
            security_domain="iam",
            check_wildcard_permissions=True,
            target_resources=["AWS::IAM::Policy"],
            conditions={
                "max_wildcard_actions": 3,
                "allowed_wildcard_services": ["logs", "cloudwatch"]
            }
        )
    
    @staticmethod
    def check_cross_account_access() -> SecurityRule:
        """クロスアカウントアクセスの設定をチェック"""
        return SecurityRule(
            id="SEC-IAM-003",
            name="クロスアカウントアクセスの制御",
            pillar="security",
            category="iam",
            severity="high",
            description="IAMロールの信頼関係でクロスアカウントアクセスが適切に制限されているかチェック",
            security_domain="iam",
            check_cross_account_access=True,
            target_resources=["AWS::IAM::Role"],
            conditions={
                "require_external_id": True,
                "require_condition": True
            }
        )
```

### 暗号化セキュリティルール
```python
class EncryptionSecurityRules:
    """暗号化関連のセキュリティ評価ルール"""
    
    @staticmethod
    def check_s3_encryption() -> SecurityRule:
        """S3バケットの暗号化設定をチェック"""
        return SecurityRule(
            id="SEC-ENC-001",
            name="S3バケット暗号化",
            pillar="security",
            category="encryption",
            severity="high",
            description="S3バケットで保存時暗号化が有効になっているかチェック",
            security_domain="encryption",
            check_encryption_at_rest=True,
            target_resources=["AWS::S3::Bucket"],
            conditions={
                "required_encryption": True,
                "allowed_encryption_types": ["SSE-S3", "SSE-KMS"]
            }
        )
    
    @staticmethod
    def check_rds_encryption() -> SecurityRule:
        """RDSインスタンスの暗号化設定をチェック"""
        return SecurityRule(
            id="SEC-ENC-002",
            name="RDS暗号化",
            pillar="security",
            category="encryption",
            severity="high",
            description="RDSインスタンスで保存時暗号化が有効になっているかチェック",
            security_domain="encryption",
            check_encryption_at_rest=True,
            target_resources=["AWS::RDS::DBInstance", "AWS::RDS::DBCluster"],
            conditions={
                "storage_encrypted": True
            }
        )
    
    @staticmethod
    def check_ebs_encryption() -> SecurityRule:
        """EBSボリュームの暗号化設定をチェック"""
        return SecurityRule(
            id="SEC-ENC-003",
            name="EBS暗号化",
            pillar="security",
            category="encryption",
            severity="medium",
            description="EBSボリュームで暗号化が有効になっているかチェック",
            security_domain="encryption",
            check_encryption_at_rest=True,
            target_resources=["AWS::EC2::Volume"],
            conditions={
                "encrypted": True
            }
        )
```

### ネットワークセキュリティルール
```python
class NetworkSecurityRules:
    """ネットワーク関連のセキュリティ評価ルール"""
    
    @staticmethod
    def check_public_access() -> SecurityRule:
        """パブリックアクセスの制限をチェック"""
        return SecurityRule(
            id="SEC-NET-001",
            name="パブリックアクセス制限",
            pillar="security",
            category="network",
            severity="high",
            description="リソースが不必要にパブリックアクセス可能になっていないかチェック",
            security_domain="network",
            check_public_access=True,
            target_resources=["AWS::S3::Bucket", "AWS::RDS::DBInstance", "AWS::EC2::Instance"],
            conditions={
                "block_public_access": True,
                "allowed_public_resources": []
            }
        )
    
    @staticmethod
    def check_security_groups() -> SecurityRule:
        """セキュリティグループの設定をチェック"""
        return SecurityRule(
            id="SEC-NET-002",
            name="セキュリティグループ設定",
            pillar="security",
            category="network",
            severity="medium",
            description="セキュリティグループで過度に開放的なルールが設定されていないかチェック",
            security_domain="network",
            check_security_groups=True,
            target_resources=["AWS::EC2::SecurityGroup"],
            conditions={
                "forbidden_cidr_blocks": ["0.0.0.0/0"],
                "allowed_ports": [80, 443, 22],
                "require_description": True
            }
        )
```

## 信頼性評価ルール

### Multi-AZ信頼性ルール
```python
class MultiAZReliabilityRules:
    """Multi-AZ関連の信頼性評価ルール"""
    
    @staticmethod
    def check_rds_multi_az() -> ReliabilityRule:
        """RDSのMulti-AZ設定をチェック"""
        return ReliabilityRule(
            id="REL-MAZ-001",
            name="RDS Multi-AZ設定",
            pillar="reliability",
            category="multi-az",
            severity="high",
            description="RDSインスタンスでMulti-AZ配置が有効になっているかチェック",
            reliability_domain="multi-az",
            failure_scenarios=["単一AZ障害", "リージョン障害"],
            check_multi_az_deployment=True,
            target_resources=["AWS::RDS::DBInstance"],
            conditions={
                "multi_az": True
            }
        )
    
    @staticmethod
    def check_ec2_multi_az() -> ReliabilityRule:
        """EC2インスタンスのMulti-AZ配置をチェック"""
        return ReliabilityRule(
            id="REL-MAZ-002",
            name="EC2 Multi-AZ配置",
            pillar="reliability",
            category="multi-az",
            severity="medium",
            description="EC2インスタンスが複数のAZに分散配置されているかチェック",
            reliability_domain="multi-az",
            failure_scenarios=["単一AZ障害"],
            check_multi_az_deployment=True,
            target_resources=["AWS::EC2::Instance", "AWS::AutoScaling::AutoScalingGroup"],
            conditions={
                "min_availability_zones": 2
            }
        )
```

### Auto Scaling信頼性ルール
```python
class AutoScalingReliabilityRules:
    """Auto Scaling関連の信頼性評価ルール"""
    
    @staticmethod
    def check_auto_scaling_config() -> ReliabilityRule:
        """Auto Scalingの設定をチェック"""
        return ReliabilityRule(
            id="REL-ASG-001",
            name="Auto Scaling設定",
            pillar="reliability",
            category="auto-scaling",
            severity="medium",
            description="Auto Scalingグループが適切に設定されているかチェック",
            reliability_domain="auto-scaling",
            failure_scenarios=["インスタンス障害", "負荷増大"],
            check_auto_scaling_config=True,
            target_resources=["AWS::AutoScaling::AutoScalingGroup"],
            conditions={
                "min_size": 2,
                "desired_capacity": 2,
                "health_check_type": "ELB"
            }
        )
    
    @staticmethod
    def check_scaling_policies() -> ReliabilityRule:
        """スケーリングポリシーの設定をチェック"""
        return ReliabilityRule(
            id="REL-ASG-002",
            name="スケーリングポリシー設定",
            pillar="reliability",
            category="auto-scaling",
            severity="low",
            description="適切なスケーリングポリシーが設定されているかチェック",
            reliability_domain="auto-scaling",
            failure_scenarios=["負荷増大", "サービス障害"],
            check_scaling_policies=True,
            target_resources=["AWS::AutoScaling::ScalingPolicy"],
            conditions={
                "required_policies": ["scale-up", "scale-down"],
                "cooldown_period": 300
            }
        )
```

### バックアップ信頼性ルール
```python
class BackupReliabilityRules:
    """バックアップ関連の信頼性評価ルール"""
    
    @staticmethod
    def check_rds_backup() -> ReliabilityRule:
        """RDSのバックアップ設定をチェック"""
        return ReliabilityRule(
            id="REL-BAK-001",
            name="RDSバックアップ設定",
            pillar="reliability",
            category="backup",
            severity="high",
            description="RDSインスタンスで自動バックアップが有効になっているかチェック",
            reliability_domain="backup",
            failure_scenarios=["データ損失", "リージョン障害"],
            check_backup_strategy=True,
            target_resources=["AWS::RDS::DBInstance"],
            conditions={
                "backup_retention_period": 7,
                "delete_automated_backups": False
            }
        )
    
    @staticmethod
    def check_s3_versioning() -> ReliabilityRule:
        """S3バケットのバージョニング設定をチェック"""
        return ReliabilityRule(
            id="REL-BAK-002",
            name="S3バージョニング設定",
            pillar="reliability",
            category="backup",
            severity="medium",
            description="S3バケットでバージョニングが有効になっているかチェック",
            reliability_domain="backup",
            failure_scenarios=["データ損失", "誤削除"],
            check_backup_strategy=True,
            target_resources=["AWS::S3::Bucket"],
            conditions={
                "versioning_configuration": "Enabled"
            }
        )
```

## 評価ルール設定ファイル形式

### YAML設定ファイル例
```yaml
# evaluation_rules.yaml
security_rules:
  iam:
    - id: "SEC-IAM-001"
      name: "管理者権限の最小化"
      severity: "high"
      enabled: true
      conditions:
        forbidden_actions: ["*:*", "*"]
        forbidden_resources: ["*"]
    
    - id: "SEC-IAM-002"
      name: "ワイルドカード権限の制限"
      severity: "medium"
      enabled: true
      conditions:
        max_wildcard_actions: 3
        allowed_wildcard_services: ["logs", "cloudwatch"]

  encryption:
    - id: "SEC-ENC-001"
      name: "S3バケット暗号化"
      severity: "high"
      enabled: true
      conditions:
        required_encryption: true
        allowed_encryption_types: ["SSE-S3", "SSE-KMS"]

reliability_rules:
  multi_az:
    - id: "REL-MAZ-001"
      name: "RDS Multi-AZ設定"
      severity: "high"
      enabled: true
      failure_scenarios: ["単一AZ障害", "リージョン障害"]
      conditions:
        multi_az: true
    
  backup:
    - id: "REL-BAK-001"
      name: "RDSバックアップ設定"
      severity: "high"
      enabled: true
      failure_scenarios: ["データ損失", "リージョン障害"]
      conditions:
        backup_retention_period: 7
        delete_automated_backups: false

# スコア重み設定
score_weights:
  security:
    iam: 0.30
    encryption: 0.25
    network: 0.25
    audit: 0.20
  
  reliability:
    multi_az: 0.30
    auto_scaling: 0.25
    backup: 0.25
    health_check: 0.20
  
  pillars:
    security: 0.50
    reliability: 0.50
```

### JSON設定ファイル例
```json
{
  "security_rules": {
    "iam": [
      {
        "id": "SEC-IAM-001",
        "name": "管理者権限の最小化",
        "severity": "high",
        "enabled": true,
        "conditions": {
          "forbidden_actions": ["*:*", "*"],
          "forbidden_resources": ["*"]
        }
      }
    ]
  },
  "reliability_rules": {
    "multi_az": [
      {
        "id": "REL-MAZ-001",
        "name": "RDS Multi-AZ設定",
        "severity": "high",
        "enabled": true,
        "failure_scenarios": ["単一AZ障害", "リージョン障害"],
        "conditions": {
          "multi_az": true
        }
      }
    ]
  },
  "score_weights": {
    "security": {
      "iam": 0.30,
      "encryption": 0.25,
      "network": 0.25,
      "audit": 0.20
    },
    "reliability": {
      "multi_az": 0.30,
      "auto_scaling": 0.25,
      "backup": 0.25,
      "health_check": 0.20
    },
    "pillars": {
      "security": 0.50,
      "reliability": 0.50
    }
  }
}
```

---
*作成日: 2025年12月13日*
*Unit2 - ステップ2: 評価ルール設計*