# Unit2: AWS Well-Architected Framework セキュリティ柱 - 完全評価ルール設計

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

## 評価ルール設計（全11質問項目対応）

### SEC 1: セキュリティ基盤ルール
```python
class SEC01_SecurityFoundationRules:
    """SEC 1: セキュリティ基盤関連の評価ルール"""
    
    @staticmethod
    def check_multi_account_strategy() -> SecurityRule:
        """SEC01-BP01: マルチアカウント戦略の実装をチェック"""
        return SecurityRule(
            id="SEC-01-001",
            name="マルチアカウント戦略",
            pillar="security",
            category="security_foundations",
            severity="medium",
            description="ワークロードが適切にアカウント分離されているかチェック",
            target_resources=["AWS::Organizations::Account"],
            conditions={
                "separate_environments": True,
                "account_governance": True
            }
        )
    
    @staticmethod
    def check_root_user_security() -> SecurityRule:
        """SEC01-BP02: ルートユーザーのセキュリティをチェック"""
        return SecurityRule(
            id="SEC-01-002",
            name="ルートユーザーセキュリティ",
            pillar="security",
            category="security_foundations",
            severity="high",
            description="ルートユーザーのMFA設定と使用制限をチェック",
            target_resources=["AWS::IAM::User"],
            conditions={
                "root_mfa_enabled": True,
                "root_access_keys_disabled": True
            }
        )
    
    @staticmethod
    def check_control_objectives() -> SecurityRule:
        """SEC01-BP03: コントロール目標の特定と検証をチェック"""
        return SecurityRule(
            id="SEC-01-003",
            name="コントロール目標",
            pillar="security",
            category="security_foundations",
            severity="medium",
            description="セキュリティコントロール目標が定義され実装されているかチェック",
            target_resources=["AWS::Config::ConfigRule", "AWS::SecurityHub::Standard"],
            conditions={
                "control_objectives_defined": True,
                "compliance_frameworks": True
            }
        )
    
    @staticmethod
    def check_security_automation() -> SecurityRule:
        """SEC01-BP06: セキュリティ自動化の実装をチェック"""
        return SecurityRule(
            id="SEC-01-004",
            name="セキュリティ自動化",
            pillar="security",
            category="security_foundations",
            severity="medium",
            description="標準セキュリティコントロールの自動デプロイをチェック",
            target_resources=["AWS::Config::ConfigRule", "AWS::SecurityHub::Standard"],
            conditions={
                "automated_controls": True,
                "config_rules_enabled": True
            }
        )
```

### SEC 2: 認証管理ルール
```python
class SEC02_AuthenticationRules:
    """SEC 2: 認証管理関連の評価ルール"""
    
    @staticmethod
    def check_centralized_identity() -> SecurityRule:
        """SEC02-BP01: 一元化されたアイデンティティ管理をチェック"""
        return SecurityRule(
            id="SEC-02-001",
            name="一元化アイデンティティ管理",
            pillar="security",
            category="authentication",
            severity="high",
            description="IAM Identity CenterやAD連携による一元管理をチェック",
            target_resources=["AWS::SSO::InstanceAccessControlAttributeConfiguration"],
            conditions={
                "centralized_identity": True,
                "federation_enabled": True
            }
        )
    
    @staticmethod
    def check_mfa_enforcement() -> SecurityRule:
        """SEC02-BP02: MFA強制をチェック"""
        return SecurityRule(
            id="SEC-02-002",
            name="MFA強制",
            pillar="security",
            category="authentication",
            severity="high",
            description="すべてのユーザーでMFAが強制されているかチェック",
            target_resources=["AWS::IAM::User", "AWS::IAM::Role"],
            conditions={
                "mfa_required": True,
                "conditional_access": True
            }
        )
    
    @staticmethod
    def check_temporary_credentials() -> SecurityRule:
        """SEC02-BP03: 一時的認証情報の使用をチェック"""
        return SecurityRule(
            id="SEC-02-003",
            name="一時的認証情報",
            pillar="security",
            category="authentication",
            severity="medium",
            description="長期的なアクセスキーではなく一時的認証情報を使用しているかチェック",
            target_resources=["AWS::IAM::Role", "AWS::STS::AssumeRole"],
            conditions={
                "temporary_credentials": True,
                "no_long_term_keys": True
            }
        )
    
    @staticmethod
    def check_machine_identity() -> SecurityRule:
        """SEC02-BP04: マシンアイデンティティの管理をチェック"""
        return SecurityRule(
            id="SEC-02-004",
            name="マシンアイデンティティ管理",
            pillar="security",
            category="authentication",
            severity="medium",
            description="EC2インスタンスやLambda関数でIAMロールを使用しているかチェック",
            target_resources=["AWS::EC2::Instance", "AWS::Lambda::Function"],
            conditions={
                "iam_roles_for_machines": True,
                "no_embedded_credentials": True
            }
        )
```

### SEC 3: 権限管理ルール
```python
class SEC03_PermissionManagementRules:
    """SEC 3: 権限管理関連の評価ルール"""
    
    @staticmethod
    def check_least_privilege() -> SecurityRule:
        """SEC03-BP01: 最小権限原則の実装をチェック"""
        return SecurityRule(
            id="SEC-03-001",
            name="最小権限原則",
            pillar="security",
            category="permissions",
            severity="high",
            description="IAMロールやポリシーで最小権限原則が実装されているかチェック",
            target_resources=["AWS::IAM::Role", "AWS::IAM::Policy"],
            conditions={
                "least_privilege": True,
                "no_admin_permissions": True,
                "specific_actions": True
            }
        )
    
    @staticmethod
    def check_permission_boundaries() -> SecurityRule:
        """SEC03-BP02: 権限境界の使用をチェック"""
        return SecurityRule(
            id="SEC-03-002",
            name="権限境界",
            pillar="security",
            category="permissions",
            severity="medium",
            description="IAMユーザーやロールで権限境界が設定されているかチェック",
            target_resources=["AWS::IAM::User", "AWS::IAM::Role"],
            conditions={
                "permission_boundaries": True,
                "delegated_administration": True
            }
        )
    
    @staticmethod
    def check_access_review() -> SecurityRule:
        """SEC03-BP03: アクセス権限の定期レビューをチェック"""
        return SecurityRule(
            id="SEC-03-003",
            name="アクセス権限レビュー",
            pillar="security",
            category="permissions",
            severity="medium",
            description="IAM Access Analyzerやアクセスレビュープロセスが実装されているかチェック",
            target_resources=["AWS::AccessAnalyzer::Analyzer"],
            conditions={
                "access_analyzer_enabled": True,
                "regular_review_process": True
            }
        )
    
    @staticmethod
    def check_resource_based_policies() -> SecurityRule:
        """SEC03-BP04: リソースベースポリシーの適切な使用をチェック"""
        return SecurityRule(
            id="SEC-03-004",
            name="リソースベースポリシー",
            pillar="security",
            category="permissions",
            severity="medium",
            description="S3バケットポリシーなどのリソースベースポリシーが適切に設定されているかチェック",
            target_resources=["AWS::S3::BucketPolicy", "AWS::KMS::Key"],
            conditions={
                "resource_policies_secure": True,
                "cross_account_access_controlled": True
            }
        )
```

### SEC 4: 検知・調査ルール
```python
class SEC04_DetectionRules:
    """SEC 4: 検知・調査関連の評価ルール"""
    
    @staticmethod
    def check_logging_configuration() -> SecurityRule:
        """SEC04-BP01: サービス・アプリケーションログの設定をチェック"""
        return SecurityRule(
            id="SEC-04-001",
            name="ログ設定",
            pillar="security",
            category="detection",
            severity="high",
            description="CloudTrail、VPC Flow Logs、アプリケーションログが適切に設定されているかチェック",
            target_resources=["AWS::CloudTrail::Trail", "AWS::EC2::FlowLog"],
            conditions={
                "cloudtrail_enabled": True,
                "vpc_flow_logs_enabled": True,
                "application_logging": True
            }
        )
    
    @staticmethod
    def check_centralized_logging() -> SecurityRule:
        """SEC04-BP02: ログの一元化をチェック"""
        return SecurityRule(
            id="SEC-04-002",
            name="ログ一元化",
            pillar="security",
            category="detection",
            severity="medium",
            description="CloudWatchやS3への一元的なログ収集が設定されているかチェック",
            target_resources=["AWS::Logs::LogGroup", "AWS::S3::Bucket"],
            conditions={
                "centralized_logging": True,
                "log_retention_policy": True
            }
        )
    
    @staticmethod
    def check_security_monitoring() -> SecurityRule:
        """SEC04-BP03: セキュリティイベントの監視をチェック"""
        return SecurityRule(
            id="SEC-04-003",
            name="セキュリティ監視",
            pillar="security",
            category="detection",
            severity="high",
            description="GuardDuty、Security Hub、Configによるセキュリティ監視が有効かチェック",
            target_resources=["AWS::GuardDuty::Detector", "AWS::SecurityHub::Hub"],
            conditions={
                "guardduty_enabled": True,
                "security_hub_enabled": True,
                "config_enabled": True
            }
        )
    
    @staticmethod
    def check_automated_response() -> SecurityRule:
        """SEC04-BP04: 自動化された対応をチェック"""
        return SecurityRule(
            id="SEC-04-004",
            name="自動化対応",
            pillar="security",
            category="detection",
            severity="medium",
            description="セキュリティイベントに対する自動化された対応が設定されているかチェック",
            target_resources=["AWS::Events::Rule", "AWS::Lambda::Function"],
            conditions={
                "automated_remediation": True,
                "event_driven_response": True
            }
        )
```

### SEC 5: ネットワーク保護ルール
```python
class SEC05_NetworkProtectionRules:
    """SEC 5: ネットワーク保護関連の評価ルール"""
    
    @staticmethod
    def check_network_segmentation() -> SecurityRule:
        """SEC05-BP01: ネットワークセグメンテーションをチェック"""
        return SecurityRule(
            id="SEC-05-001",
            name="ネットワークセグメンテーション",
            pillar="security",
            category="network_protection",
            severity="high",
            description="VPC、サブネット、セキュリティグループによる適切なネットワーク分離をチェック",
            target_resources=["AWS::EC2::VPC", "AWS::EC2::Subnet", "AWS::EC2::SecurityGroup"],
            conditions={
                "network_segmentation": True,
                "private_subnets": True,
                "security_groups_restrictive": True
            }
        )
    
    @staticmethod
    def check_network_access_control() -> SecurityRule:
        """SEC05-BP02: ネットワークアクセス制御をチェック"""
        return SecurityRule(
            id="SEC-05-002",
            name="ネットワークアクセス制御",
            pillar="security",
            category="network_protection",
            severity="medium",
            description="NACLとセキュリティグループによるアクセス制御をチェック",
            target_resources=["AWS::EC2::NetworkAcl", "AWS::EC2::SecurityGroup"],
            conditions={
                "nacl_configured": True,
                "security_groups_least_privilege": True,
                "no_wide_open_access": True
            }
        )
    
    @staticmethod
    def check_network_monitoring() -> SecurityRule:
        """SEC05-BP03: ネットワーク監視をチェック"""
        return SecurityRule(
            id="SEC-05-003",
            name="ネットワーク監視",
            pillar="security",
            category="network_protection",
            severity="medium",
            description="VPC Flow Logsやネットワーク監視が有効かチェック",
            target_resources=["AWS::EC2::FlowLog", "AWS::GuardDuty::Detector"],
            conditions={
                "vpc_flow_logs": True,
                "network_monitoring": True,
                "dns_logging": True
            }
        )
```

### SEC 6: コンピュート保護ルール
```python
class SEC06_ComputeProtectionRules:
    """SEC 6: コンピュート保護関連の評価ルール"""
    
    @staticmethod
    def check_compute_hardening() -> SecurityRule:
        """SEC06-BP01: コンピュートリソースのハードニングをチェック"""
        return SecurityRule(
            id="SEC-06-001",
            name="コンピュートハードニング",
            pillar="security",
            category="compute_protection",
            severity="high",
            description="EC2インスタンスやコンテナのセキュリティ設定をチェック",
            target_resources=["AWS::EC2::Instance", "AWS::ECS::TaskDefinition"],
            conditions={
                "security_patches": True,
                "minimal_attack_surface": True,
                "secure_configurations": True
            }
        )
    
    @staticmethod
    def check_vulnerability_management() -> SecurityRule:
        """SEC06-BP02: 脆弱性管理をチェック"""
        return SecurityRule(
            id="SEC-06-002",
            name="脆弱性管理",
            pillar="security",
            category="compute_protection",
            severity="high",
            description="Inspector、Systems Managerによる脆弱性管理をチェック",
            target_resources=["AWS::Inspector::AssessmentTarget", "AWS::SSM::PatchBaseline"],
            conditions={
                "vulnerability_scanning": True,
                "patch_management": True,
                "compliance_monitoring": True
            }
        )
    
    @staticmethod
    def check_compute_isolation() -> SecurityRule:
        """SEC06-BP03: コンピュート分離をチェック"""
        return SecurityRule(
            id="SEC-06-003",
            name="コンピュート分離",
            pillar="security",
            category="compute_protection",
            severity="medium",
            description="適切なインスタンス分離とテナンシーが設定されているかチェック",
            target_resources=["AWS::EC2::Instance"],
            conditions={
                "dedicated_tenancy": False,  # 必要に応じて
                "instance_isolation": True,
                "container_isolation": True
            }
        )
```

### SEC 7: データ分類ルール
```python
class SEC07_DataClassificationRules:
    """SEC 7: データ分類関連の評価ルール"""
    
    @staticmethod
    def check_data_classification_scheme() -> SecurityRule:
        """SEC07-BP01: データ分類スキームをチェック"""
        return SecurityRule(
            id="SEC-07-001",
            name="データ分類スキーム",
            pillar="security",
            category="data_classification",
            severity="medium",
            description="データ分類タグやメタデータが適切に設定されているかチェック",
            target_resources=["AWS::S3::Bucket", "AWS::RDS::DBInstance"],
            conditions={
                "data_classification_tags": True,
                "sensitivity_labels": True,
                "retention_policies": True
            }
        )
    
    @staticmethod
    def check_data_discovery() -> SecurityRule:
        """SEC07-BP02: データ発見をチェック"""
        return SecurityRule(
            id="SEC-07-002",
            name="データ発見",
            pillar="security",
            category="data_classification",
            severity="medium",
            description="Macieによる機密データの自動発見が有効かチェック",
            target_resources=["AWS::Macie::Session"],
            conditions={
                "macie_enabled": True,
                "automated_discovery": True,
                "pii_detection": True
            }
        )
```

### SEC 8: 保存時データ保護ルール
```python
class SEC08_DataAtRestRules:
    """SEC 8: 保存時データ保護関連の評価ルール"""
    
    @staticmethod
    def check_encryption_at_rest() -> SecurityRule:
        """SEC08-BP01: 保存時暗号化をチェック"""
        return SecurityRule(
            id="SEC-08-001",
            name="保存時暗号化",
            pillar="security",
            category="data_at_rest",
            severity="high",
            description="S3、RDS、EBSなどで保存時暗号化が有効かチェック",
            target_resources=["AWS::S3::Bucket", "AWS::RDS::DBInstance", "AWS::EC2::Volume"],
            conditions={
                "encryption_enabled": True,
                "kms_encryption": True,
                "encryption_key_management": True
            }
        )
    
    @staticmethod
    def check_key_management() -> SecurityRule:
        """SEC08-BP02: キー管理をチェック"""
        return SecurityRule(
            id="SEC-08-002",
            name="キー管理",
            pillar="security",
            category="data_at_rest",
            severity="high",
            description="KMSキーの適切な管理とローテーションをチェック",
            target_resources=["AWS::KMS::Key"],
            conditions={
                "key_rotation_enabled": True,
                "key_policies_secure": True,
                "separate_keys_per_service": True
            }
        )
    
    @staticmethod
    def check_backup_encryption() -> SecurityRule:
        """SEC08-BP03: バックアップ暗号化をチェック"""
        return SecurityRule(
            id="SEC-08-003",
            name="バックアップ暗号化",
            pillar="security",
            category="data_at_rest",
            severity="medium",
            description="バックアップデータの暗号化をチェック",
            target_resources=["AWS::Backup::BackupVault"],
            conditions={
                "backup_encryption": True,
                "backup_key_management": True
            }
        )
```

### SEC 9: 転送時データ保護ルール
```python
class SEC09_DataInTransitRules:
    """SEC 9: 転送時データ保護関連の評価ルール"""
    
    @staticmethod
    def check_encryption_in_transit() -> SecurityRule:
        """SEC09-BP01: 転送時暗号化をチェック"""
        return SecurityRule(
            id="SEC-09-001",
            name="転送時暗号化",
            pillar="security",
            category="data_in_transit",
            severity="high",
            description="HTTPS/TLS、VPN接続による転送時暗号化をチェック",
            target_resources=["AWS::ElasticLoadBalancingV2::LoadBalancer", "AWS::CloudFront::Distribution"],
            conditions={
                "https_enforced": True,
                "tls_version_secure": True,
                "ssl_certificates": True
            }
        )
    
    @staticmethod
    def check_api_encryption() -> SecurityRule:
        """SEC09-BP02: API通信の暗号化をチェック"""
        return SecurityRule(
            id="SEC-09-002",
            name="API通信暗号化",
            pillar="security",
            category="data_in_transit",
            severity="high",
            description="API GatewayやALBでHTTPS通信が強制されているかチェック",
            target_resources=["AWS::ApiGateway::RestApi", "AWS::ApiGatewayV2::Api"],
            conditions={
                "api_https_only": True,
                "certificate_validation": True
            }
        )
```

### SEC 10: インシデント対応ルール
```python
class SEC10_IncidentResponseRules:
    """SEC 10: インシデント対応関連の評価ルール"""
    
    @staticmethod
    def check_incident_response_plan() -> SecurityRule:
        """SEC10-BP01: インシデント対応計画をチェック"""
        return SecurityRule(
            id="SEC-10-001",
            name="インシデント対応計画",
            pillar="security",
            category="incident_response",
            severity="high",
            description="インシデント対応のためのプロセスとツールが準備されているかチェック",
            target_resources=["AWS::Events::Rule", "AWS::SNS::Topic"],
            conditions={
                "incident_response_plan": True,
                "automated_notifications": True,
                "escalation_procedures": True
            }
        )
    
    @staticmethod
    def check_forensic_capabilities() -> SecurityRule:
        """SEC10-BP02: フォレンジック機能をチェック"""
        return SecurityRule(
            id="SEC-10-002",
            name="フォレンジック機能",
            pillar="security",
            category="incident_response",
            severity="medium",
            description="ログ保存、スナップショット、証跡保全機能をチェック",
            target_resources=["AWS::CloudTrail::Trail", "AWS::EC2::Snapshot"],
            conditions={
                "log_preservation": True,
                "snapshot_capabilities": True,
                "audit_trail_integrity": True
            }
        )
    
    @staticmethod
    def check_recovery_procedures() -> SecurityRule:
        """SEC10-BP03: 復旧手順をチェック"""
        return SecurityRule(
            id="SEC-10-003",
            name="復旧手順",
            pillar="security",
            category="incident_response",
            severity="medium",
            description="インシデント後の復旧手順と自動化をチェック",
            target_resources=["AWS::Backup::BackupPlan", "AWS::Lambda::Function"],
            conditions={
                "recovery_automation": True,
                "backup_restoration": True,
                "business_continuity": True
            }
        )
```

### SEC 11: アプリケーションセキュリティルール
```python
class SEC11_ApplicationSecurityRules:
    """SEC 11: アプリケーションセキュリティ関連の評価ルール"""
    
    @staticmethod
    def check_secure_development() -> SecurityRule:
        """SEC11-BP01: セキュアな開発プロセスをチェック"""
        return SecurityRule(
            id="SEC-11-001",
            name="セキュア開発プロセス",
            pillar="security",
            category="application_security",
            severity="high",
            description="セキュリティトレーニング、コードレビュー、SAST/DASTが実装されているかチェック",
            target_resources=["AWS::CodeBuild::Project", "AWS::CodePipeline::Pipeline"],
            conditions={
                "security_training": True,
                "code_review_process": True,
                "static_analysis": True
            }
        )
    
    @staticmethod
    def check_application_testing() -> SecurityRule:
        """SEC11-BP02: アプリケーションセキュリティテストをチェック"""
        return SecurityRule(
            id="SEC-11-002",
            name="アプリケーションセキュリティテスト",
            pillar="security",
            category="application_security",
            severity="high",
            description="SAST、DAST、依存関係スキャンが実装されているかチェック",
            target_resources=["AWS::CodeBuild::Project"],
            conditions={
                "sast_scanning": True,
                "dast_scanning": True,
                "dependency_scanning": True
            }
        )
    
    @staticmethod
    def check_runtime_protection() -> SecurityRule:
        """SEC11-BP03: ランタイム保護をチェック"""
        return SecurityRule(
            id="SEC-11-003",
            name="ランタイム保護",
            pillar="security",
            category="application_security",
            severity="medium",
            description="WAF、Shield、ランタイムセキュリティ監視をチェック",
            target_resources=["AWS::WAFv2::WebACL", "AWS::Shield::Protection"],
            conditions={
                "waf_enabled": True,
                "ddos_protection": True,
                "runtime_monitoring": True
            }
        )
    
    @staticmethod
    def check_supply_chain_security() -> SecurityRule:
        """SEC11-BP04: サプライチェーンセキュリティをチェック"""
        return SecurityRule(
            id="SEC-11-004",
            name="サプライチェーンセキュリティ",
            pillar="security",
            category="application_security",
            severity="medium",
            description="依存関係管理、コンテナイメージスキャン、署名検証をチェック",
            target_resources=["AWS::ECR::Repository", "AWS::CodeArtifact::Repository"],
            conditions={
                "dependency_management": True,
                "container_scanning": True,
                "artifact_signing": True
            }
        )
```

## 評価ルール設定ファイル形式（全11質問項目対応）

### YAML設定ファイル例
```yaml
# evaluation_rules_complete.yaml
security_rules:
  # SEC 1: セキュリティ基盤
  security_foundations:
    - id: "SEC-01-001"
      name: "マルチアカウント戦略"
      severity: "medium"
      enabled: true
      conditions:
        separate_environments: true
        account_governance: true
    
    - id: "SEC-01-002"
      name: "ルートユーザーセキュリティ"
      severity: "high"
      enabled: true
      conditions:
        root_mfa_enabled: true
        root_access_keys_disabled: true

  # SEC 2: 認証管理
  authentication:
    - id: "SEC-02-001"
      name: "一元化アイデンティティ管理"
      severity: "high"
      enabled: true
      conditions:
        centralized_identity: true
        federation_enabled: true
    
    - id: "SEC-02-002"
      name: "MFA強制"
      severity: "high"
      enabled: true
      conditions:
        mfa_required: true
        conditional_access: true

  # SEC 3: 権限管理
  permissions:
    - id: "SEC-03-001"
      name: "最小権限原則"
      severity: "high"
      enabled: true
      conditions:
        least_privilege: true
        no_admin_permissions: true
        specific_actions: true
    
    - id: "SEC-03-002"
      name: "権限境界"
      severity: "medium"
      enabled: true
      conditions:
        permission_boundaries: true
        delegated_administration: true

  # SEC 4: 検知・調査
  detection:
    - id: "SEC-04-001"
      name: "ログ設定"
      severity: "high"
      enabled: true
      conditions:
        cloudtrail_enabled: true
        vpc_flow_logs_enabled: true
        application_logging: true
    
    - id: "SEC-04-003"
      name: "セキュリティ監視"
      severity: "high"
      enabled: true
      conditions:
        guardduty_enabled: true
        security_hub_enabled: true
        config_enabled: true

  # SEC 5: ネットワーク保護
  network_protection:
    - id: "SEC-05-001"
      name: "ネットワークセグメンテーション"
      severity: "high"
      enabled: true
      conditions:
        network_segmentation: true
        private_subnets: true
        security_groups_restrictive: true

  # SEC 6: コンピュート保護
  compute_protection:
    - id: "SEC-06-001"
      name: "コンピュートハードニング"
      severity: "high"
      enabled: true
      conditions:
        security_patches: true
        minimal_attack_surface: true
        secure_configurations: true
    
    - id: "SEC-06-002"
      name: "脆弱性管理"
      severity: "high"
      enabled: true
      conditions:
        vulnerability_scanning: true
        patch_management: true
        compliance_monitoring: true

  # SEC 7: データ分類
  data_classification:
    - id: "SEC-07-001"
      name: "データ分類スキーム"
      severity: "medium"
      enabled: true
      conditions:
        data_classification_tags: true
        sensitivity_labels: true
        retention_policies: true

  # SEC 8: 保存時データ保護
  data_at_rest:
    - id: "SEC-08-001"
      name: "保存時暗号化"
      severity: "high"
      enabled: true
      conditions:
        encryption_enabled: true
        kms_encryption: true
        encryption_key_management: true
    
    - id: "SEC-08-002"
      name: "キー管理"
      severity: "high"
      enabled: true
      conditions:
        key_rotation_enabled: true
        key_policies_secure: true
        separate_keys_per_service: true

  # SEC 9: 転送時データ保護
  data_in_transit:
    - id: "SEC-09-001"
      name: "転送時暗号化"
      severity: "high"
      enabled: true
      conditions:
        https_enforced: true
        tls_version_secure: true
        ssl_certificates: true
    
    - id: "SEC-09-002"
      name: "API通信暗号化"
      severity: "high"
      enabled: true
      conditions:
        api_https_only: true
        certificate_validation: true

  # SEC 10: インシデント対応
  incident_response:
    - id: "SEC-10-001"
      name: "インシデント対応計画"
      severity: "high"
      enabled: true
      conditions:
        incident_response_plan: true
        automated_notifications: true
        escalation_procedures: true

  # SEC 11: アプリケーションセキュリティ
  application_security:
    - id: "SEC-11-001"
      name: "セキュア開発プロセス"
      severity: "high"
      enabled: true
      conditions:
        security_training: true
        code_review_process: true
        static_analysis: true
    
    - id: "SEC-11-002"
      name: "アプリケーションセキュリティテスト"
      severity: "high"
      enabled: true
      conditions:
        sast_scanning: true
        dast_scanning: true
        dependency_scanning: true

# スコア重み設定（11カテゴリ対応）
score_weights:
  security:
    security_foundations: 0.10      # SEC 1
    authentication: 0.12           # SEC 2
    permissions: 0.12              # SEC 3
    detection: 0.10                # SEC 4
    network_protection: 0.10       # SEC 5
    compute_protection: 0.10       # SEC 6
    data_classification: 0.06      # SEC 7
    data_at_rest: 0.12             # SEC 8
    data_in_transit: 0.08          # SEC 9
    incident_response: 0.06        # SEC 10
    application_security: 0.04     # SEC 11
    # 合計: 1.00

# MVPスコープ設定
mvp_scope:
  enabled_categories:
    - "security_foundations"      # SEC 1
    - "authentication"           # SEC 2  
    - "permissions"              # SEC 3
    - "detection"                # SEC 4
    - "network_protection"       # SEC 5
    - "data_at_rest"            # SEC 8
    - "data_in_transit"         # SEC 9
  
  # 将来実装予定
  future_categories:
    - "compute_protection"       # SEC 6
    - "data_classification"      # SEC 7
    - "incident_response"        # SEC 10
    - "application_security"     # SEC 11
```

---
*作成日: 2025年12月13日*
*Unit2 - AWS Well-Architected Framework セキュリティ柱 全11質問項目対応の完全評価ルール設計*
*MVPスコープ: 7つの主要カテゴリに絞った実装（SEC 1,2,3,4,5,8,9）*