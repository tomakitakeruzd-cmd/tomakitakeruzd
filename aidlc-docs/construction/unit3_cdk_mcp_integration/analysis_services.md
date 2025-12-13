# Unit3: 分析・統合サービス設計

## 違反分析サービス

### ViolationAnalyzer
CDK Nag違反の分析を担当するサービス
```python
class ViolationAnalyzer:
    """CDK Nag違反分析サービス"""
    
    def __init__(self, mcp_executor: MCPToolExecutor):
        self.mcp_executor = mcp_executor
        self.logger = logging.getLogger(__name__)
    
    async def analyze_violations(self, violations: List[NagViolation]) -> List[NagViolation]:
        """違反を分析して詳細情報を付加"""
        analyzed_violations = []
        
        for violation in violations:
            try:
                # MCP Serverを使用してルール詳細を取得
                enhanced_violation = await self._enhance_violation_with_mcp(violation)
                analyzed_violations.append(enhanced_violation)
                
            except Exception as e:
                self.logger.warning(f"Failed to enhance violation {violation.rule_id}: {str(e)}")
                # MCP Server呼び出しに失敗した場合は元の違反をそのまま使用
                analyzed_violations.append(violation)
        
        return analyzed_violations
    
    async def _enhance_violation_with_mcp(self, violation: NagViolation) -> NagViolation:
        """MCP Serverを使用して違反情報を拡張"""
        try:
            # CDK Nagルールの詳細説明を取得
            rule_response = await self.mcp_executor.execute_tool(
                server_name="cdk-mcp-server",
                tool_name="ExplainCDKNagRule",
                params={"rule_id": violation.rule_id}
            )
            
            if rule_response.success:
                rule_data = rule_response.response_data
                
                # 修正提案を生成
                violation.fix_suggestion = self._generate_fix_suggestion(
                    violation, rule_data
                )
                
                # ドキュメントURLを設定
                violation.documentation_url = rule_data.get("documentation_url", "")
                
                # ルール名を更新（より詳細な名前がある場合）
                if rule_data.get("rule_name"):
                    violation.rule_name = rule_data["rule_name"]
            
            return violation
            
        except Exception as e:
            self.logger.error(f"MCP enhancement failed for {violation.rule_id}: {str(e)}")
            return violation
    
    def _generate_fix_suggestion(self, violation: NagViolation, rule_data: Dict[str, Any]) -> str:
        """設定変更手順レベルの修正提案を生成"""
        rule_id = violation.rule_id
        resource_type = violation.resource_type
        
        # ルールIDとリソースタイプに基づいて修正提案を生成
        suggestions = {
            "AwsSolutions-IAM4": {
                "AWS::IAM::Role": "IAMロールのポリシーを見直し、管理ポリシーではなくカスタムポリシーを使用してください。最小権限の原則に従って必要な権限のみを付与してください。",
                "AWS::IAM::User": "IAMユーザーに直接管理ポリシーをアタッチせず、カスタムポリシーまたはグループを通じて権限を付与してください。"
            },
            "AwsSolutions-S3-1": {
                "AWS::S3::Bucket": "S3バケットでサーバーアクセスログを有効にしてください。bucketLoggingプロパティを設定し、ログ出力先バケットを指定してください。"
            },
            "AwsSolutions-S3-2": {
                "AWS::S3::Bucket": "S3バケットでパブリック読み取りアクセスをブロックしてください。publicReadAccessプロパティをfalseに設定してください。"
            },
            "AwsSolutions-RDS-2": {
                "AWS::RDS::DBInstance": "RDSインスタンスで保存時暗号化を有効にしてください。storageEncryptedプロパティをtrueに設定してください。"
            },
            "AwsSolutions-RDS-3": {
                "AWS::RDS::DBInstance": "RDSインスタンスでMulti-AZ配置を有効にしてください。multiAzプロパティをtrueに設定してください。"
            }
        }
        
        # 具体的な提案があるかチェック
        if rule_id in suggestions and resource_type in suggestions[rule_id]:
            return suggestions[rule_id][resource_type]
        
        # 汎用的な提案を生成
        return self._generate_generic_fix_suggestion(rule_id, resource_type, rule_data)
    
    def _generate_generic_fix_suggestion(self, rule_id: str, resource_type: str, 
                                       rule_data: Dict[str, Any]) -> str:
        """汎用的な修正提案を生成"""
        category = self._categorize_rule(rule_id)
        
        generic_suggestions = {
            "security": f"{resource_type}のセキュリティ設定を見直してください。暗号化、アクセス制御、ログ設定を確認してください。",
            "reliability": f"{resource_type}の可用性設定を見直してください。Multi-AZ、バックアップ、モニタリング設定を確認してください。",
            "performance": f"{resource_type}のパフォーマンス設定を見直してください。リソースサイズ、キャッシュ設定を確認してください。",
            "cost": f"{resource_type}のコスト最適化設定を見直してください。リソースサイズ、ライフサイクル設定を確認してください。"
        }
        
        return generic_suggestions.get(category, f"{rule_id}の要件に従って{resource_type}の設定を見直してください。")
    
    def _categorize_rule(self, rule_id: str) -> str:
        """ルールIDからカテゴリを推定"""
        if any(keyword in rule_id.lower() for keyword in ["iam", "s3", "kms", "security"]):
            return "security"
        elif any(keyword in rule_id.lower() for keyword in ["rds", "multi", "backup", "availability"]):
            return "reliability"
        elif any(keyword in rule_id.lower() for keyword in ["performance", "cache", "cdn"]):
            return "performance"
        elif any(keyword in rule_id.lower() for keyword in ["cost", "pricing", "billing"]):
            return "cost"
        else:
            return "general"
    
    def prioritize_violations(self, violations: List[NagViolation]) -> List[NagViolation]:
        """違反を重要度順にソート"""
        def get_priority_score(violation: NagViolation) -> int:
            # 重要度スコア計算
            severity_scores = {"error": 100, "warning": 50, "info": 10}
            base_score = severity_scores.get(violation.severity.lower(), 0)
            
            # セキュリティ関連は優先度を上げる
            if self._is_security_related(violation.rule_id):
                base_score += 20
            
            # 抑制されていない違反は優先度を上げる
            if not violation.is_suppressed:
                base_score += 10
            
            return base_score
        
        return sorted(violations, key=get_priority_score, reverse=True)
    
    def _is_security_related(self, rule_id: str) -> bool:
        """セキュリティ関連のルールかチェック"""
        security_keywords = ["iam", "security", "kms", "encryption", "access", "auth"]
        return any(keyword in rule_id.lower() for keyword in security_keywords)
    
    def generate_violation_summary(self, violations: List[NagViolation]) -> Dict[str, Any]:
        """違反のサマリーを生成"""
        summary = {
            "total_violations": len(violations),
            "by_severity": {},
            "by_category": {},
            "top_rules": {},
            "suppressed_count": 0,
            "active_count": 0
        }
        
        # 重要度別集計
        for violation in violations:
            severity = violation.severity.lower()
            summary["by_severity"][severity] = summary["by_severity"].get(severity, 0) + 1
            
            # カテゴリ別集計
            category = self._categorize_rule(violation.rule_id)
            summary["by_category"][category] = summary["by_category"].get(category, 0) + 1
            
            # ルール別集計
            rule_id = violation.rule_id
            summary["top_rules"][rule_id] = summary["top_rules"].get(rule_id, 0) + 1
            
            # 抑制状態集計
            if violation.is_suppressed:
                summary["suppressed_count"] += 1
            else:
                summary["active_count"] += 1
        
        # トップ10ルールに絞る
        summary["top_rules"] = dict(
            sorted(summary["top_rules"].items(), key=lambda x: x[1], reverse=True)[:10]
        )
        
        return summary
```

## 抑制検証サービス

### SuppressionValidator
CDK Nag抑制の適切性を検証するサービス
```python
class SuppressionValidator:
    """CDK Nag抑制検証サービス"""
    
    def __init__(self, config: MCPIntegrationConfig, mcp_executor: MCPToolExecutor):
        self.config = config
        self.mcp_executor = mcp_executor
        self.logger = logging.getLogger(__name__)
    
    async def validate_suppressions(self, suppressions: List[NagSuppression]) -> List[NagSuppression]:
        """抑制の適切性を検証"""
        validated_suppressions = []
        
        for suppression in suppressions:
            try:
                # 基本的な適切性評価を実行
                suppression.evaluate_appropriateness()
                
                # MCP Serverを使用した追加検証（オプション）
                if self.config.suppression_evaluation_enabled:
                    await self._enhance_suppression_validation(suppression)
                
                validated_suppressions.append(suppression)
                
            except Exception as e:
                self.logger.warning(f"Suppression validation failed for {suppression.rule_id}: {str(e)}")
                validated_suppressions.append(suppression)
        
        return validated_suppressions
    
    async def _enhance_suppression_validation(self, suppression: NagSuppression) -> None:
        """MCP Serverを使用した抑制検証の拡張"""
        try:
            # CDK Nag抑制のチェック
            response = await self.mcp_executor.execute_tool(
                server_name="cdk-mcp-server",
                tool_name="CheckCDKNagSuppressions",
                params={
                    "rule_id": suppression.rule_id,
                    "resource_id": suppression.resource_logical_id,
                    "reason": suppression.reason
                }
            )
            
            if response.success:
                validation_data = response.response_data
                
                # MCP Serverからの評価結果を反映
                if "appropriateness_score" in validation_data:
                    suppression.appropriateness_score = min(
                        suppression.appropriateness_score,
                        validation_data["appropriateness_score"]
                    )
                
                if "additional_patterns" in validation_data:
                    suppression.detected_patterns.extend(validation_data["additional_patterns"])
                
                if "enhanced_reason" in validation_data:
                    suppression.evaluation_reason = validation_data["enhanced_reason"]
        
        except Exception as e:
            self.logger.error(f"MCP suppression validation failed: {str(e)}")
    
    def generate_suppression_report(self, suppressions: List[NagSuppression]) -> Dict[str, Any]:
        """抑制レポートを生成"""
        report = {
            "total_suppressions": len(suppressions),
            "appropriate_count": 0,
            "inappropriate_count": 0,
            "average_score": 0.0,
            "by_rule": {},
            "inappropriate_suppressions": [],
            "detected_patterns": {}
        }
        
        total_score = 0.0
        
        for suppression in suppressions:
            # 適切性カウント
            if suppression.is_appropriate:
                report["appropriate_count"] += 1
            else:
                report["inappropriate_count"] += 1
                report["inappropriate_suppressions"].append(suppression.get_evaluation_summary())
            
            # スコア集計
            total_score += suppression.appropriateness_score
            
            # ルール別集計
            rule_id = suppression.rule_id
            if rule_id not in report["by_rule"]:
                report["by_rule"][rule_id] = {"total": 0, "appropriate": 0, "inappropriate": 0}
            
            report["by_rule"][rule_id]["total"] += 1
            if suppression.is_appropriate:
                report["by_rule"][rule_id]["appropriate"] += 1
            else:
                report["by_rule"][rule_id]["inappropriate"] += 1
            
            # パターン集計
            for pattern in suppression.detected_patterns:
                report["detected_patterns"][pattern] = report["detected_patterns"].get(pattern, 0) + 1
        
        # 平均スコア計算
        if suppressions:
            report["average_score"] = total_score / len(suppressions)
        
        return report
    
    def get_improvement_suggestions(self, suppressions: List[NagSuppression]) -> List[Dict[str, Any]]:
        """抑制改善提案を生成"""
        suggestions = []
        
        inappropriate_suppressions = [s for s in suppressions if not s.is_appropriate]
        
        for suppression in inappropriate_suppressions:
            suggestion = {
                "rule_id": suppression.rule_id,
                "resource": suppression.resource_logical_id,
                "current_reason": suppression.reason,
                "issues": suppression.detected_patterns,
                "suggestions": []
            }
            
            # 具体的な改善提案を生成
            if "todo" in suppression.detected_patterns:
                suggestion["suggestions"].append("TODOを具体的な理由に置き換えてください")
            
            if "temporary" in suppression.detected_patterns:
                suggestion["suggestions"].append("一時的な抑制の場合は、期限と恒久対応計画を記載してください")
            
            if "test" in suppression.detected_patterns:
                suggestion["suggestions"].append("テスト環境での抑制の場合は、本番環境での対応方針を明記してください")
            
            if len(suppression.reason.strip()) < self.config.min_reason_length:
                suggestion["suggestions"].append(f"抑制理由を{self.config.min_reason_length}文字以上で詳細に記載してください")
            
            if not suppression.reason.strip():
                suggestion["suggestions"].append("抑制理由を必ず記載してください")
            
            # 汎用的な提案
            if not suggestion["suggestions"]:
                suggestion["suggestions"].append("抑制理由をより具体的で明確な内容に改善してください")
            
            suggestions.append(suggestion)
        
        return suggestions
```

## 統合サービス

### CDKMCPIntegrator
CDK NagとMCP Serverの統合を管理するメインサービス
```python
class CDKMCPIntegrator:
    """CDK-MCP統合メインサービス"""
    
    def __init__(self, config: MCPIntegrationConfig):
        self.config = config
        self.mcp_connector = MCPConnector(config)
        self.mcp_executor = MCPToolExecutor(self.mcp_connector)
        self.nag_executor = NagExecutor(config)
        self.violation_analyzer = ViolationAnalyzer(self.mcp_executor)
        self.suppression_validator = SuppressionValidator(config, self.mcp_executor)
        self.logger = logging.getLogger(__name__)
    
    async def initialize(self) -> bool:
        """統合サービスを初期化"""
        try:
            # MCP Server接続
            connection_results = await self.mcp_connector.connect_to_servers()
            
            # 必須ツールの検証
            missing_tools = self.mcp_connector.validate_required_tools()
            
            if missing_tools:
                error_msg = f"Required tools missing: {missing_tools}"
                self.logger.error(error_msg)
                raise MCPIntegrationError(error_msg)
            
            # 接続成功したサーバー数をチェック
            successful_connections = sum(1 for success in connection_results.values() if success)
            
            if successful_connections == 0:
                raise MCPConnectionError("all", "No MCP servers connected successfully")
            
            self.logger.info(f"CDK-MCP Integration initialized successfully. Connected to {successful_connections} servers.")
            return True
            
        except Exception as e:
            self.logger.error(f"CDK-MCP Integration initialization failed: {str(e)}")
            raise
    
    async def analyze_project(self, project_path: str, 
                            additional_nag_args: List[str] = None) -> Dict[str, Any]:
        """プロジェクト全体の分析を実行"""
        analysis_start_time = time.time()
        
        try:
            # CDK Nag実行
            self.logger.info(f"Starting CDK Nag analysis for project: {project_path}")
            nag_result = await self.nag_executor.execute_nag_analysis(
                project_path, additional_nag_args
            )
            
            # 違反分析
            self.logger.info(f"Analyzing {len(nag_result.violations)} violations")
            analyzed_violations = await self.violation_analyzer.analyze_violations(
                nag_result.violations
            )
            
            # 抑制検証
            self.logger.info(f"Validating {len(nag_result.suppressions)} suppressions")
            validated_suppressions = await self.suppression_validator.validate_suppressions(
                nag_result.suppressions
            )
            
            # 結果を統合
            integrated_result = self._create_integrated_result(
                nag_result, analyzed_violations, validated_suppressions
            )
            
            integrated_result["analysis_duration_seconds"] = time.time() - analysis_start_time
            
            self.logger.info("CDK-MCP analysis completed successfully")
            return integrated_result
            
        except Exception as e:
            self.logger.error(f"Project analysis failed: {str(e)}")
            raise
    
    def _create_integrated_result(self, nag_result: NagAnalysisResult, 
                                analyzed_violations: List[NagViolation],
                                validated_suppressions: List[NagSuppression]) -> Dict[str, Any]:
        """分析結果を統合"""
        # 違反を優先度順にソート
        prioritized_violations = self.violation_analyzer.prioritize_violations(analyzed_violations)
        
        # サマリー生成
        violation_summary = self.violation_analyzer.generate_violation_summary(analyzed_violations)
        suppression_report = self.suppression_validator.generate_suppression_report(validated_suppressions)
        improvement_suggestions = self.suppression_validator.get_improvement_suggestions(validated_suppressions)
        
        return {
            "project_info": {
                "name": nag_result.project_name,
                "analysis_timestamp": nag_result.analysis_timestamp.isoformat(),
                "nag_execution_time_seconds": nag_result.execution_time_seconds,
                "nag_version": nag_result.nag_version,
                "exit_code": nag_result.exit_code
            },
            "violations": {
                "total": len(analyzed_violations),
                "summary": violation_summary,
                "prioritized_list": [v.get_display_info() for v in prioritized_violations[:20]],  # トップ20
                "all_violations": [v.get_display_info() for v in analyzed_violations]
            },
            "suppressions": {
                "total": len(validated_suppressions),
                "report": suppression_report,
                "improvement_suggestions": improvement_suggestions,
                "all_suppressions": [s.get_evaluation_summary() for s in validated_suppressions]
            },
            "recommendations": {
                "high_priority_fixes": self._generate_high_priority_recommendations(prioritized_violations[:10]),
                "suppression_improvements": improvement_suggestions[:10]
            },
            "statistics": {
                "files_analyzed": nag_result.files_analyzed,
                "rules_checked": nag_result.rules_checked,
                "violations_by_severity": nag_result.violations_by_severity,
                "suppression_appropriateness_rate": suppression_report["appropriate_count"] / max(1, suppression_report["total_suppressions"])
            }
        }
    
    def _generate_high_priority_recommendations(self, top_violations: List[NagViolation]) -> List[Dict[str, Any]]:
        """高優先度の推奨事項を生成"""
        recommendations = []
        
        for violation in top_violations:
            if not violation.is_suppressed and violation.fix_suggestion:
                recommendations.append({
                    "rule_id": violation.rule_id,
                    "rule_name": violation.rule_name,
                    "severity": violation.severity,
                    "resource": f"{violation.resource_type} ({violation.resource_logical_id})",
                    "location": f"{violation.file_path}:{violation.line_number}",
                    "fix_suggestion": violation.fix_suggestion,
                    "documentation_url": violation.documentation_url
                })
        
        return recommendations
    
    async def cleanup(self) -> None:
        """リソースをクリーンアップ"""
        try:
            await self.mcp_connector.disconnect_all()
            self.logger.info("CDK-MCP Integration cleanup completed")
        except Exception as e:
            self.logger.error(f"Cleanup failed: {str(e)}")
```

---
*作成日: 2025年12月13日*
*Unit3 - ステップ4-6: 違反分析・抑制検証・統合サービス設計*