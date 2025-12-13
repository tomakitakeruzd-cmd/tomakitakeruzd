# Unit2: 評価サービス設計

## セキュリティ評価サービス

### SecurityEvaluator
セキュリティ柱の評価を統括するメインクラス
```python
class SecurityEvaluator:
    """セキュリティ柱の評価サービス"""
    
    def __init__(self, rule_manager: RuleManager, score_weights: ScoreWeights):
        self.rule_manager = rule_manager
        self.score_weights = score_weights
        self.iam_evaluator = IAMEvaluator(rule_manager)
        self.encryption_evaluator = EncryptionEvaluator(rule_manager)
        self.network_evaluator = NetworkSecurityEvaluator(rule_manager)
        self.audit_evaluator = AuditEvaluator(rule_manager)
    
    def evaluate(self, project_info: ProjectInfo) -> SecurityEvaluation:
        """セキュリティ柱の包括的評価を実行"""
        # 各ドメインの評価を実行
        iam_result = self.iam_evaluator.evaluate(project_info)
        encryption_result = self.encryption_evaluator.evaluate(project_info)
        network_result = self.network_evaluator.evaluate(project_info)
        audit_result = self.audit_evaluator.evaluate(project_info)
        
        # 統合評価結果を作成
        return self._create_security_evaluation(
            iam_result, encryption_result, network_result, audit_result
        )
    
    def _create_security_evaluation(self, iam_result, encryption_result, 
                                  network_result, audit_result) -> SecurityEvaluation:
        """各ドメインの評価結果を統合"""
        # スコア計算
        iam_score = self._calculate_domain_score(iam_result)
        encryption_score = self._calculate_domain_score(encryption_result)
        network_score = self._calculate_domain_score(network_result)
        audit_score = self._calculate_domain_score(audit_result)
        
        # 重み付き総合スコア計算
        overall_score = int(
            iam_score * self.score_weights.security_iam_weight +
            encryption_score * self.score_weights.security_encryption_weight +
            network_score * self.score_weights.security_network_weight +
            audit_score * self.score_weights.security_audit_weight
        )
        
        # 問題と推奨事項を統合
        all_issues = (iam_result.issues + encryption_result.issues + 
                     network_result.issues + audit_result.issues)
        all_recommendations = (iam_result.recommendations + encryption_result.recommendations + 
                             network_result.recommendations + audit_result.recommendations)
        
        return SecurityEvaluation(
            score=overall_score,
            iam_score=iam_score,
            encryption_score=encryption_score,
            network_score=network_score,
            audit_score=audit_score,
            issues=all_issues,
            recommendations=all_recommendations,
            iam_findings=iam_result.findings,
            encryption_findings=encryption_result.findings,
            network_findings=network_result.findings,
            audit_findings=audit_result.findings
        )
```

### IAMEvaluator
IAM設定の評価を担当
```python
class IAMEvaluator:
    """IAM設定の評価サービス"""
    
    def __init__(self, rule_manager: RuleManager):
        self.rule_manager = rule_manager
        self.iam_rules = rule_manager.get_security_rules("iam")
    
    def evaluate(self, project_info: ProjectInfo) -> IAMEvaluationResult:
        """IAM設定の評価を実行"""
        findings = {}
        issues = []
        recommendations = []
        
        # IAMロールの評価
        iam_roles = project_info.get_resources_by_type("AWS::IAM::Role")
        for role in iam_roles:
            role_findings = self._evaluate_iam_role(role)
            findings[f"role_{role.logical_id}"] = role_findings
            issues.extend(role_findings.get("issues", []))
            recommendations.extend(role_findings.get("recommendations", []))
        
        # IAMポリシーの評価
        iam_policies = project_info.get_resources_by_type("AWS::IAM::Policy")
        for policy in iam_policies:
            policy_findings = self._evaluate_iam_policy(policy)
            findings[f"policy_{policy.logical_id}"] = policy_findings
            issues.extend(policy_findings.get("issues", []))
            recommendations.extend(policy_findings.get("recommendations", []))
        
        return IAMEvaluationResult(
            findings=findings,
            issues=issues,
            recommendations=recommendations
        )
    
    def _evaluate_iam_role(self, role_resource) -> Dict[str, Any]:
        """IAMロールの詳細評価"""
        findings = {
            "resource_id": role_resource.logical_id,
            "has_admin_permissions": False,
            "has_wildcard_permissions": False,
            "cross_account_access": False,
            "issues": [],
            "recommendations": []
        }
        
        # 管理者権限のチェック
        if self._has_admin_permissions(role_resource):
            findings["has_admin_permissions"] = True
            findings["issues"].append(
                Issue(
                    id=f"SEC-IAM-001-{role_resource.logical_id}",
                    pillar="security",
                    category="iam",
                    severity="high",
                    title="管理者権限の過度な付与",
                    description=f"IAMロール '{role_resource.logical_id}' に管理者権限が付与されています",
                    affected_resources=[role_resource.logical_id],
                    rule_id="SEC-IAM-001",
                    impact="セキュリティリスクが高く、最小権限原則に違反しています",
                    effort_to_fix="medium"
                )
            )
            findings["recommendations"].append(
                Recommendation(
                    id=f"REC-IAM-001-{role_resource.logical_id}",
                    related_issue_id=f"SEC-IAM-001-{role_resource.logical_id}",
                    pillar="security",
                    priority="high",
                    title="IAM権限の最小化",
                    description="必要最小限の権限のみを付与するようにポリシーを見直してください",
                    implementation_effort="medium",
                    expected_impact="セキュリティリスクの大幅な軽減",
                    aws_services=["IAM"],
                    cdk_patterns=["iam.PolicyStatement with specific actions"],
                    documentation_links=["https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html"]
                )
            )
        
        return findings
    
    def _has_admin_permissions(self, role_resource) -> bool:
        """管理者権限の有無をチェック"""
        # CDKリソースの属性から管理者権限をチェック
        # 実装例：ポリシー文書の解析
        return False  # 実装時に詳細ロジックを追加
    
    def _evaluate_iam_policy(self, policy_resource) -> Dict[str, Any]:
        """IAMポリシーの詳細評価"""
        findings = {
            "resource_id": policy_resource.logical_id,
            "wildcard_actions_count": 0,
            "overly_permissive": False,
            "issues": [],
            "recommendations": []
        }
        
        # ワイルドカード権限のチェック
        wildcard_count = self._count_wildcard_actions(policy_resource)
        findings["wildcard_actions_count"] = wildcard_count
        
        if wildcard_count > 3:  # 設定可能な閾値
            findings["overly_permissive"] = True
            findings["issues"].append(
                Issue(
                    id=f"SEC-IAM-002-{policy_resource.logical_id}",
                    pillar="security",
                    category="iam",
                    severity="medium",
                    title="ワイルドカード権限の過度な使用",
                    description=f"IAMポリシー '{policy_resource.logical_id}' でワイルドカード権限が{wildcard_count}個使用されています",
                    affected_resources=[policy_resource.logical_id],
                    rule_id="SEC-IAM-002",
                    impact="権限の範囲が不明確で、セキュリティリスクが増大します",
                    effort_to_fix="low"
                )
            )
        
        return findings
    
    def _count_wildcard_actions(self, policy_resource) -> int:
        """ワイルドカードアクションの数をカウント"""
        # 実装時に詳細ロジックを追加
        return 0
```

### EncryptionEvaluator
暗号化設定の評価を担当
```python
class EncryptionEvaluator:
    """暗号化設定の評価サービス"""
    
    def __init__(self, rule_manager: RuleManager):
        self.rule_manager = rule_manager
        self.encryption_rules = rule_manager.get_security_rules("encryption")
    
    def evaluate(self, project_info: ProjectInfo) -> EncryptionEvaluationResult:
        """暗号化設定の評価を実行"""
        findings = {}
        issues = []
        recommendations = []
        
        # S3バケットの暗号化評価
        s3_buckets = project_info.get_resources_by_type("AWS::S3::Bucket")
        for bucket in s3_buckets:
            bucket_findings = self._evaluate_s3_encryption(bucket)
            findings[f"s3_{bucket.logical_id}"] = bucket_findings
            issues.extend(bucket_findings.get("issues", []))
            recommendations.extend(bucket_findings.get("recommendations", []))
        
        # RDSの暗号化評価
        rds_instances = project_info.get_resources_by_type("AWS::RDS::DBInstance")
        for instance in rds_instances:
            rds_findings = self._evaluate_rds_encryption(instance)
            findings[f"rds_{instance.logical_id}"] = rds_findings
            issues.extend(rds_findings.get("issues", []))
            recommendations.extend(rds_findings.get("recommendations", []))
        
        return EncryptionEvaluationResult(
            findings=findings,
            issues=issues,
            recommendations=recommendations
        )
    
    def _evaluate_s3_encryption(self, bucket_resource) -> Dict[str, Any]:
        """S3バケットの暗号化設定評価"""
        findings = {
            "resource_id": bucket_resource.logical_id,
            "encryption_enabled": False,
            "encryption_type": None,
            "issues": [],
            "recommendations": []
        }
        
        # 暗号化設定のチェック
        if not self._has_s3_encryption(bucket_resource):
            findings["issues"].append(
                Issue(
                    id=f"SEC-ENC-001-{bucket_resource.logical_id}",
                    pillar="security",
                    category="encryption",
                    severity="high",
                    title="S3バケット暗号化未設定",
                    description=f"S3バケット '{bucket_resource.logical_id}' で保存時暗号化が設定されていません",
                    affected_resources=[bucket_resource.logical_id],
                    rule_id="SEC-ENC-001",
                    impact="データが暗号化されずに保存され、セキュリティリスクが高まります",
                    effort_to_fix="low"
                )
            )
            findings["recommendations"].append(
                Recommendation(
                    id=f"REC-ENC-001-{bucket_resource.logical_id}",
                    related_issue_id=f"SEC-ENC-001-{bucket_resource.logical_id}",
                    pillar="security",
                    priority="high",
                    title="S3バケット暗号化の有効化",
                    description="S3バケットでSSE-S3またはSSE-KMSを設定してください",
                    implementation_effort="low",
                    expected_impact="データ保護の大幅な向上",
                    aws_services=["S3", "KMS"],
                    cdk_patterns=["s3.Bucket with encryption property"],
                    documentation_links=["https://docs.aws.amazon.com/s3/latest/userguide/bucket-encryption.html"]
                )
            )
        else:
            findings["encryption_enabled"] = True
            findings["encryption_type"] = self._get_s3_encryption_type(bucket_resource)
        
        return findings
    
    def _has_s3_encryption(self, bucket_resource) -> bool:
        """S3バケットの暗号化設定有無をチェック"""
        # 実装時に詳細ロジックを追加
        return False
    
    def _get_s3_encryption_type(self, bucket_resource) -> str:
        """S3バケットの暗号化タイプを取得"""
        # 実装時に詳細ロジックを追加
        return "SSE-S3"
```

## 信頼性評価サービス

### ReliabilityEvaluator
信頼性柱の評価を統括するメインクラス
```python
class ReliabilityEvaluator:
    """信頼性柱の評価サービス"""
    
    def __init__(self, rule_manager: RuleManager, score_weights: ScoreWeights):
        self.rule_manager = rule_manager
        self.score_weights = score_weights
        self.multi_az_evaluator = MultiAZEvaluator(rule_manager)
        self.auto_scaling_evaluator = AutoScalingEvaluator(rule_manager)
        self.backup_evaluator = BackupEvaluator(rule_manager)
        self.health_check_evaluator = HealthCheckEvaluator(rule_manager)
    
    def evaluate(self, project_info: ProjectInfo) -> ReliabilityEvaluation:
        """信頼性柱の包括的評価を実行"""
        # 各ドメインの評価を実行
        multi_az_result = self.multi_az_evaluator.evaluate(project_info)
        auto_scaling_result = self.auto_scaling_evaluator.evaluate(project_info)
        backup_result = self.backup_evaluator.evaluate(project_info)
        health_check_result = self.health_check_evaluator.evaluate(project_info)
        
        # 障害シナリオ対応状況の評価
        failure_scenario_coverage = self._evaluate_failure_scenarios(
            project_info, multi_az_result, auto_scaling_result, backup_result, health_check_result
        )
        
        # 統合評価結果を作成
        return self._create_reliability_evaluation(
            multi_az_result, auto_scaling_result, backup_result, health_check_result,
            failure_scenario_coverage
        )
    
    def _evaluate_failure_scenarios(self, project_info, multi_az_result, 
                                  auto_scaling_result, backup_result, health_check_result) -> Dict[str, bool]:
        """中級障害シナリオに対する対応状況を評価"""
        scenarios = {
            "リージョン障害": False,
            "サービス障害": False,
            "ネットワーク分断": False,
            "依存関係障害": False
        }
        
        # リージョン障害対応の評価
        if backup_result.findings.get("cross_region_backup", False):
            scenarios["リージョン障害"] = True
        
        # サービス障害対応の評価
        if (auto_scaling_result.findings.get("auto_scaling_enabled", False) and 
            health_check_result.findings.get("health_checks_configured", False)):
            scenarios["サービス障害"] = True
        
        # ネットワーク分断対応の評価
        if multi_az_result.findings.get("multi_az_deployment", False):
            scenarios["ネットワーク分断"] = True
        
        # 依存関係障害対応の評価
        if health_check_result.findings.get("circuit_breaker_pattern", False):
            scenarios["依存関係障害"] = True
        
        return scenarios
```

### MultiAZEvaluator
Multi-AZ配置の評価を担当
```python
class MultiAZEvaluator:
    """Multi-AZ配置の評価サービス"""
    
    def __init__(self, rule_manager: RuleManager):
        self.rule_manager = rule_manager
        self.multi_az_rules = rule_manager.get_reliability_rules("multi-az")
    
    def evaluate(self, project_info: ProjectInfo) -> MultiAZEvaluationResult:
        """Multi-AZ配置の評価を実行"""
        findings = {}
        issues = []
        recommendations = []
        
        # RDSのMulti-AZ評価
        rds_instances = project_info.get_resources_by_type("AWS::RDS::DBInstance")
        for instance in rds_instances:
            rds_findings = self._evaluate_rds_multi_az(instance)
            findings[f"rds_{instance.logical_id}"] = rds_findings
            issues.extend(rds_findings.get("issues", []))
            recommendations.extend(rds_findings.get("recommendations", []))
        
        # EC2/Auto ScalingのMulti-AZ評価
        asg_groups = project_info.get_resources_by_type("AWS::AutoScaling::AutoScalingGroup")
        for asg in asg_groups:
            asg_findings = self._evaluate_asg_multi_az(asg)
            findings[f"asg_{asg.logical_id}"] = asg_findings
            issues.extend(asg_findings.get("issues", []))
            recommendations.extend(asg_findings.get("recommendations", []))
        
        return MultiAZEvaluationResult(
            findings=findings,
            issues=issues,
            recommendations=recommendations
        )
    
    def _evaluate_rds_multi_az(self, rds_resource) -> Dict[str, Any]:
        """RDSのMulti-AZ設定評価"""
        findings = {
            "resource_id": rds_resource.logical_id,
            "multi_az_enabled": False,
            "issues": [],
            "recommendations": []
        }
        
        if not self._has_rds_multi_az(rds_resource):
            findings["issues"].append(
                Issue(
                    id=f"REL-MAZ-001-{rds_resource.logical_id}",
                    pillar="reliability",
                    category="multi-az",
                    severity="high",
                    title="RDS Multi-AZ未設定",
                    description=f"RDSインスタンス '{rds_resource.logical_id}' でMulti-AZ配置が設定されていません",
                    affected_resources=[rds_resource.logical_id],
                    rule_id="REL-MAZ-001",
                    impact="単一AZ障害時にデータベースが利用不可になるリスクがあります",
                    effort_to_fix="low"
                )
            )
            findings["recommendations"].append(
                Recommendation(
                    id=f"REC-MAZ-001-{rds_resource.logical_id}",
                    related_issue_id=f"REL-MAZ-001-{rds_resource.logical_id}",
                    pillar="reliability",
                    priority="high",
                    title="RDS Multi-AZ配置の有効化",
                    description="RDSインスタンスでMulti-AZ配置を有効にしてください",
                    implementation_effort="low",
                    expected_impact="単一AZ障害に対する耐性向上",
                    aws_services=["RDS"],
                    cdk_patterns=["rds.DatabaseInstance with multiAz: true"],
                    documentation_links=["https://docs.aws.amazon.com/rds/latest/userguide/Concepts.MultiAZ.html"]
                )
            )
        else:
            findings["multi_az_enabled"] = True
        
        return findings
    
    def _has_rds_multi_az(self, rds_resource) -> bool:
        """RDSのMulti-AZ設定有無をチェック"""
        # 実装時に詳細ロジックを追加
        return False
```

---
*作成日: 2025年12月13日*
*Unit2 - ステップ3&4: セキュリティ・信頼性評価サービス設計*

## スコア計算・推奨事項生成・統合評価サービス

### ScoreCalculator
スコア計算を担当するサービス
```python
class ScoreCalculator:
    """スコア計算サービス"""
    
    def __init__(self, score_weights: ScoreWeights):
        self.score_weights = score_weights
    
    def calculate_domain_score(self, issues: List[Issue], total_checks: int) -> int:
        """ドメイン別スコアを計算"""
        if total_checks == 0:
            return 100
        
        # 重要度別の減点計算
        high_penalty = len([i for i in issues if i.severity == "high"]) * 20
        medium_penalty = len([i for i in issues if i.severity == "medium"]) * 10
        low_penalty = len([i for i in issues if i.severity == "low"]) * 5
        
        total_penalty = high_penalty + medium_penalty + low_penalty
        score = max(0, 100 - total_penalty)
        
        return score
    
    def calculate_pillar_score(self, domain_scores: Dict[str, int], pillar: str) -> int:
        """柱別の総合スコアを計算"""
        if pillar == "security":
            return int(
                domain_scores.get("iam", 0) * self.score_weights.security_iam_weight +
                domain_scores.get("encryption", 0) * self.score_weights.security_encryption_weight +
                domain_scores.get("network", 0) * self.score_weights.security_network_weight +
                domain_scores.get("audit", 0) * self.score_weights.security_audit_weight
            )
        elif pillar == "reliability":
            return int(
                domain_scores.get("multi_az", 0) * self.score_weights.reliability_multi_az_weight +
                domain_scores.get("auto_scaling", 0) * self.score_weights.reliability_auto_scaling_weight +
                domain_scores.get("backup", 0) * self.score_weights.reliability_backup_weight +
                domain_scores.get("health_check", 0) * self.score_weights.reliability_health_check_weight
            )
        else:
            return 0
    
    def calculate_overall_score(self, security_score: int, reliability_score: int) -> int:
        """全体の総合スコアを計算"""
        return int(
            security_score * self.score_weights.security_pillar_weight +
            reliability_score * self.score_weights.reliability_pillar_weight
        )
```

### RecommendationGenerator
推奨事項生成を担当するサービス
```python
class RecommendationGenerator:
    """推奨事項生成サービス"""
    
    def __init__(self):
        self.recommendation_templates = self._load_recommendation_templates()
    
    def generate_recommendations(self, issues: List[Issue]) -> List[Recommendation]:
        """問題に基づいて推奨事項を生成"""
        recommendations = []
        
        for issue in issues:
            recommendation = self._generate_recommendation_for_issue(issue)
            if recommendation:
                recommendations.append(recommendation)
        
        # 優先度でソート
        return sorted(recommendations, key=lambda r: self._get_priority_order(r.priority))
    
    def _generate_recommendation_for_issue(self, issue: Issue) -> Recommendation:
        """個別の問題に対する推奨事項を生成"""
        template = self.recommendation_templates.get(issue.rule_id)
        if not template:
            return None
        
        return Recommendation(
            id=f"REC-{issue.rule_id}-{issue.id.split('-')[-1]}",
            related_issue_id=issue.id,
            pillar=issue.pillar,
            priority=self._determine_priority(issue.severity),
            title=template["title"],
            description=template["description"].format(
                resource_name=issue.affected_resources[0] if issue.affected_resources else "リソース"
            ),
            implementation_effort=template["effort"],
            expected_impact=template["impact"],
            aws_services=template["aws_services"],
            cdk_patterns=template["cdk_patterns"],
            documentation_links=template["documentation_links"]
        )
    
    def _determine_priority(self, severity: str) -> str:
        """重要度から優先度を決定"""
        priority_map = {
            "high": "high",
            "medium": "medium",
            "low": "low"
        }
        return priority_map.get(severity, "low")
    
    def _get_priority_order(self, priority: str) -> int:
        """優先度のソート順序を取得"""
        order_map = {"high": 1, "medium": 2, "low": 3}
        return order_map.get(priority, 4)
    
    def _load_recommendation_templates(self) -> Dict[str, Dict[str, Any]]:
        """推奨事項テンプレートを読み込み"""
        return {
            "SEC-IAM-001": {
                "title": "IAM権限の最小化",
                "description": "{resource_name}の権限を必要最小限に制限してください",
                "effort": "medium",
                "impact": "セキュリティリスクの大幅な軽減",
                "aws_services": ["IAM"],
                "cdk_patterns": ["iam.PolicyStatement with specific actions"],
                "documentation_links": ["https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html"]
            },
            "SEC-ENC-001": {
                "title": "S3バケット暗号化の有効化",
                "description": "{resource_name}でSSE-S3またはSSE-KMSを設定してください",
                "effort": "low",
                "impact": "データ保護の大幅な向上",
                "aws_services": ["S3", "KMS"],
                "cdk_patterns": ["s3.Bucket with encryption property"],
                "documentation_links": ["https://docs.aws.amazon.com/s3/latest/userguide/bucket-encryption.html"]
            },
            "REL-MAZ-001": {
                "title": "RDS Multi-AZ配置の有効化",
                "description": "{resource_name}でMulti-AZ配置を有効にしてください",
                "effort": "low",
                "impact": "単一AZ障害に対する耐性向上",
                "aws_services": ["RDS"],
                "cdk_patterns": ["rds.DatabaseInstance with multiAz: true"],
                "documentation_links": ["https://docs.aws.amazon.com/rds/latest/userguide/Concepts.MultiAZ.html"]
            }
        }
```

### WellArchitectedEvaluator
評価処理全体を統括するメインサービス
```python
class WellArchitectedEvaluator:
    """Well-Architected評価の統合サービス"""
    
    def __init__(self, rule_manager: RuleManager, score_weights: ScoreWeights):
        self.rule_manager = rule_manager
        self.score_weights = score_weights
        self.security_evaluator = SecurityEvaluator(rule_manager, score_weights)
        self.reliability_evaluator = ReliabilityEvaluator(rule_manager, score_weights)
        self.score_calculator = ScoreCalculator(score_weights)
        self.recommendation_generator = RecommendationGenerator()
    
    def evaluate_project(self, project_info: ProjectInfo) -> EvaluationResult:
        """プロジェクト全体のWell-Architected評価を実行"""
        try:
            # 各柱の評価を実行
            security_evaluation = self.security_evaluator.evaluate(project_info)
            reliability_evaluation = self.reliability_evaluator.evaluate(project_info)
            
            # 全体スコアを計算
            overall_score = self.score_calculator.calculate_overall_score(
                security_evaluation.score, reliability_evaluation.score
            )
            
            # 統計情報を計算
            all_issues = security_evaluation.issues + reliability_evaluation.issues
            total_issues = len(all_issues)
            high_priority_issues = len([i for i in all_issues if i.severity == "high"])
            
            # 推奨事項を統合
            all_recommendations = (security_evaluation.recommendations + 
                                 reliability_evaluation.recommendations)
            recommendations_count = len(all_recommendations)
            
            # 評価結果を作成
            return EvaluationResult(
                project_name=project_info.project_name,
                evaluation_timestamp=datetime.now(),
                security_evaluation=security_evaluation,
                reliability_evaluation=reliability_evaluation,
                overall_score=overall_score,
                total_issues=total_issues,
                high_priority_issues=high_priority_issues,
                recommendations_count=recommendations_count
            )
            
        except Exception as e:
            self._handle_evaluation_error(e, project_info)
            raise
    
    def _handle_evaluation_error(self, error: Exception, project_info: ProjectInfo) -> None:
        """評価エラーのハンドリング"""
        error_message = f"評価エラーが発生しました: {str(error)}"
        print(f"[ERROR] {error_message}")
        print(f"[ERROR] プロジェクト: {project_info.project_name}")
        print(f"[ERROR] エラー詳細: {type(error).__name__}")
        
        # ログ出力やエラー通知の実装
        # 実装時に詳細なエラーハンドリングを追加
```

## 設定・拡張機能サービス

### ConfigurationManager
評価ルール設定の管理を担当
```python
class ConfigurationManager:
    """評価設定管理サービス"""
    
    def __init__(self, config_path: str = "evaluation_rules.yaml"):
        self.config_path = config_path
        self.config_data = None
        self.rule_manager = None
        self.score_weights = None
    
    def load_configuration(self) -> None:
        """設定ファイルから設定を読み込み"""
        try:
            with open(self.config_path, 'r', encoding='utf-8') as file:
                if self.config_path.endswith('.yaml') or self.config_path.endswith('.yml'):
                    import yaml
                    self.config_data = yaml.safe_load(file)
                else:
                    import json
                    self.config_data = json.load(file)
            
            self._initialize_components()
            
        except FileNotFoundError:
            print(f"設定ファイルが見つかりません: {self.config_path}")
            self._load_default_configuration()
        except Exception as e:
            print(f"設定ファイルの読み込みエラー: {str(e)}")
            self._load_default_configuration()
    
    def _initialize_components(self) -> None:
        """設定データからコンポーネントを初期化"""
        # RuleManagerの初期化
        self.rule_manager = RuleManager(self.config_path)
        self.rule_manager.load_rules_from_config()
        
        # ScoreWeightsの初期化
        weights_config = self.config_data.get("score_weights", {})
        self.score_weights = self._create_score_weights(weights_config)
    
    def _create_score_weights(self, weights_config: Dict[str, Any]) -> ScoreWeights:
        """設定からScoreWeightsオブジェクトを作成"""
        security_weights = weights_config.get("security", {})
        reliability_weights = weights_config.get("reliability", {})
        pillar_weights = weights_config.get("pillars", {})
        
        return ScoreWeights(
            security_iam_weight=security_weights.get("iam", 0.30),
            security_encryption_weight=security_weights.get("encryption", 0.25),
            security_network_weight=security_weights.get("network", 0.25),
            security_audit_weight=security_weights.get("audit", 0.20),
            reliability_multi_az_weight=reliability_weights.get("multi_az", 0.30),
            reliability_auto_scaling_weight=reliability_weights.get("auto_scaling", 0.25),
            reliability_backup_weight=reliability_weights.get("backup", 0.25),
            reliability_health_check_weight=reliability_weights.get("health_check", 0.20),
            security_pillar_weight=pillar_weights.get("security", 0.50),
            reliability_pillar_weight=pillar_weights.get("reliability", 0.50)
        )
    
    def _load_default_configuration(self) -> None:
        """デフォルト設定を読み込み"""
        print("デフォルト設定を使用します")
        self.rule_manager = RuleManager("")
        self.score_weights = ScoreWeights()  # デフォルト値を使用
    
    def get_evaluator(self) -> WellArchitectedEvaluator:
        """設定済みのWellArchitectedEvaluatorを取得"""
        if not self.rule_manager or not self.score_weights:
            self.load_configuration()
        
        return WellArchitectedEvaluator(self.rule_manager, self.score_weights)
    
    def validate_configuration(self) -> bool:
        """設定の妥当性を検証"""
        if not self.score_weights:
            return False
        
        return self.score_weights.validate_weights()
```

### ExtensionManager
将来の柱追加のための拡張機能管理
```python
class ExtensionManager:
    """拡張機能管理サービス"""
    
    def __init__(self):
        self.available_pillars = ["security", "reliability"]
        self.future_pillars = ["performance", "cost", "operational", "sustainability"]
        self.custom_evaluators = {}
    
    def register_custom_evaluator(self, pillar_name: str, evaluator_class) -> None:
        """カスタム評価器を登録"""
        self.custom_evaluators[pillar_name] = evaluator_class
        if pillar_name not in self.available_pillars:
            self.available_pillars.append(pillar_name)
    
    def get_available_pillars(self) -> List[str]:
        """利用可能な柱の一覧を取得"""
        return self.available_pillars.copy()
    
    def get_future_pillars(self) -> List[str]:
        """将来実装予定の柱の一覧を取得"""
        return self.future_pillars.copy()
    
    def is_pillar_available(self, pillar_name: str) -> bool:
        """指定した柱が利用可能かチェック"""
        return pillar_name in self.available_pillars
    
    def create_evaluator_for_pillar(self, pillar_name: str, rule_manager: RuleManager, 
                                  score_weights: ScoreWeights):
        """指定した柱の評価器を作成"""
        if pillar_name == "security":
            return SecurityEvaluator(rule_manager, score_weights)
        elif pillar_name == "reliability":
            return ReliabilityEvaluator(rule_manager, score_weights)
        elif pillar_name in self.custom_evaluators:
            return self.custom_evaluators[pillar_name](rule_manager, score_weights)
        else:
            raise ValueError(f"未対応の柱です: {pillar_name}")
```

---
*作成日: 2025年12月13日*
*Unit2 - ステップ5-8: スコア計算・推奨事項生成・統合評価・設定管理サービス設計*