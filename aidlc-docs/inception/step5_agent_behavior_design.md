# ステップ5: AIエージェントの動作設計

## レビュープロセスのワークフロー設計

### 1. **メインワークフロー**

```mermaid
graph TD
    A[ユーザー入力] --> B[プロジェクト検証]
    B --> C[ファイル発見・分類]
    C --> D[静的解析実行]
    D --> E[CDK-MCP連携分析]
    E --> F[Well-Architected評価]
    F --> G[スコア算出]
    G --> H[改善提案生成]
    H --> I[レポート生成]
    I --> J[結果出力]
    
    B --> K[エラー: 無効なプロジェクト]
    C --> L[警告: ファイル未発見]
    D --> M[エラー: 解析失敗]
    E --> N[警告: MCP接続失敗]
```

### 2. **エージェント思考プロセス**

#### Phase 1: プロジェクト理解
```python
class ProjectUnderstandingPhase:
    """プロジェクト理解フェーズ"""
    
    async def execute(self, project_path: str) -> ProjectContext:
        """
        プロジェクトの理解と文脈構築
        
        思考プロセス:
        1. プロジェクト構造の把握
        2. CDK/CloudFormationタイプの判定
        3. 規模・複雑度の評価
        4. 分析戦略の決定
        """
        
        # エージェントの思考ログ
        self.log_thinking("プロジェクト構造を分析しています...")
        
        # ファイル発見実行
        discovery_result = await self.file_discovery_tool.execute(project_path)
        
        # プロジェクトタイプ判定
        project_type = self._determine_project_type(discovery_result)
        
        self.log_thinking(f"プロジェクトタイプ: {project_type}")
        self.log_thinking(f"発見ファイル数: {len(discovery_result.files)}")
        
        # 分析戦略決定
        strategy = self._determine_analysis_strategy(discovery_result)
        
        self.log_thinking(f"分析戦略: {strategy}")
        
        return ProjectContext(
            project_type=project_type,
            files=discovery_result.files,
            strategy=strategy
        )
```

#### Phase 2: 技術分析
```python
class TechnicalAnalysisPhase:
    """技術分析フェーズ"""
    
    async def execute(self, context: ProjectContext) -> TechnicalAnalysis:
        """
        技術的な分析の実行
        
        思考プロセス:
        1. 静的解析の実行
        2. CDK-MCP連携分析
        3. アーキテクチャパターンの識別
        4. 潜在的問題の発見
        """
        
        self.log_thinking("静的解析を開始します...")
        
        # 静的解析実行
        if context.project_type == "cdk":
            static_result = await self.cdk_analyzer_tool.execute(context.files)
            
            self.log_thinking("CDK-MCP Serverとの連携分析を実行します...")
            
            # CDK-MCP連携（必須）
            mcp_result = await self.cdk_mcp_connector_tool.execute(
                CDKMCPRequest(
                    code_files=context.files,
                    analysis_types=["nag_rules", "solutions_constructs", "best_practices"]
                )
            )
            
            self.log_thinking(f"CDK Nagルール違反: {len(mcp_result.nag_rules)} 件")
            self.log_thinking(f"Solutions Constructsマッチ: {len(mcp_result.solutions_constructs)} 件")
            
        else:  # CloudFormation
            static_result = await self.cf_analyzer_tool.execute(context.files)
            mcp_result = None  # CloudFormationはMCP連携なし
        
        # アーキテクチャパターン分析
        patterns = self._analyze_architecture_patterns(static_result)
        
        self.log_thinking(f"検出されたアーキテクチャパターン: {[p.name for p in patterns]}")
        
        return TechnicalAnalysis(
            static_analysis=static_result,
            mcp_analysis=mcp_result,
            architecture_patterns=patterns
        )
```

#### Phase 3: Well-Architected評価
```python
class WellArchitectedEvaluationPhase:
    """Well-Architected評価フェーズ"""
    
    def __init__(self, config: WAReviewConfig):
        self.config = config
        self.selected_pillars = config.selected_pillars or WA_PILLARS
    
    async def execute(self, technical_analysis: TechnicalAnalysis) -> WAEvaluation:
        """
        Well-Architected Frameworkに基づく評価
        
        思考プロセス:
        1. 選択された柱の確認
        2. 各柱の個別評価
        3. 重要度による重み付け
        4. 総合スコア算出
        5. 改善優先度決定
        """
        
        self.log_thinking("Well-Architected Framework評価を開始します...")
        self.log_thinking(f"評価対象の柱: {', '.join(self.selected_pillars)}")
        
        pillar_evaluations = {}
        
        # 選択された柱のみ評価
        for pillar in self.selected_pillars:
            self.log_thinking(f"{pillar}の評価を実行中...")
            
            evaluation = await self._evaluate_pillar(pillar, technical_analysis)
            pillar_evaluations[pillar] = evaluation
            
            self.log_thinking(f"{pillar}スコア: {evaluation.score:.1f}/100")
            self.log_thinking(f"主要な問題: {len(evaluation.issues)} 件")
        
        # 総合評価（選択された柱のみで算出）
        overall_score = self._calculate_overall_score(pillar_evaluations)
        
        self.log_thinking(f"総合スコア: {overall_score:.1f}/100 (評価対象: {len(self.selected_pillars)}/6 柱)")
        
        # 改善提案生成
        recommendations = self._generate_recommendations(pillar_evaluations)
        
        self.log_thinking(f"改善提案: {len(recommendations)} 件生成")
        
        return WAEvaluation(
            pillar_scores=pillar_evaluations,
            overall_score=overall_score,
            recommendations=recommendations,
            evaluated_pillars=self.selected_pillars
        )
```

## 各Well-Architected柱の評価ロジック設計

### 1. **セキュリティ柱の評価ロジック**

```python
class SecurityPillarEvaluator:
    """セキュリティ柱評価器"""
    
    async def evaluate(self, analysis: TechnicalAnalysis) -> PillarEvaluation:
        """セキュリティ評価の実行"""
        
        evaluation_items = [
            # アクセス制御 (30%)
            self._evaluate_access_control(analysis),
            # データ保護 (25%)
            self._evaluate_data_protection(analysis),
            # ネットワークセキュリティ (25%)
            self._evaluate_network_security(analysis),
            # ログ・監視 (20%)
            self._evaluate_logging_monitoring(analysis)
        ]
        
        # CDK-MCP Nagルール結果の統合
        if analysis.mcp_analysis:
            nag_security_issues = [
                rule for rule in analysis.mcp_analysis.nag_rules
                if rule.pillar == "security"
            ]
            
            # Nagルール違反による減点
            for issue in nag_security_issues:
                severity_impact = {
                    "critical": -20,
                    "high": -10,
                    "medium": -5,
                    "low": -2
                }
                evaluation_items.append(
                    EvaluationItem(
                        name=f"CDK Nag: {issue.rule_id}",
                        score_impact=severity_impact.get(issue.severity, -5),
                        description=issue.description,
                        recommendation=issue.remediation
                    )
                )
        
        return self._calculate_pillar_score(evaluation_items)
    
    def _evaluate_access_control(self, analysis: TechnicalAnalysis) -> EvaluationItem:
        """アクセス制御評価"""
        
        score = 100  # 基準点
        issues = []
        
        # IAM最小権限原則チェック
        for resource in analysis.static_analysis.iam_resources:
            if self._has_overprivileged_policies(resource):
                score -= 15
                issues.append(f"過度な権限: {resource.name}")
        
        # MFA設定チェック
        if not self._has_mfa_configuration(analysis):
            score -= 20
            issues.append("MFA設定が不十分")
        
        return EvaluationItem(
            name="アクセス制御",
            score=max(0, score),
            issues=issues,
            weight=0.30
        )
```

### 2. **信頼性柱の評価ロジック**

```python
class ReliabilityPillarEvaluator:
    """信頼性柱評価器"""
    
    async def evaluate(self, analysis: TechnicalAnalysis) -> PillarEvaluation:
        """信頼性評価の実行"""
        
        # Multi-AZ配置チェック
        multi_az_score = self._evaluate_multi_az_deployment(analysis)
        
        # Auto Scaling設定チェック
        auto_scaling_score = self._evaluate_auto_scaling(analysis)
        
        # バックアップ戦略チェック
        backup_score = self._evaluate_backup_strategy(analysis)
        
        # ヘルスチェック設定チェック
        health_check_score = self._evaluate_health_checks(analysis)
        
        # Solutions Constructs パターンマッチング
        if analysis.mcp_analysis and analysis.mcp_analysis.solutions_constructs:
            reliability_patterns = [
                pattern for pattern in analysis.mcp_analysis.solutions_constructs
                if "reliability" in pattern.tags or "multi-az" in pattern.tags
            ]
            
            if reliability_patterns:
                # 推奨パターン使用による加点
                pattern_bonus = min(10, len(reliability_patterns) * 5)
            else:
                pattern_bonus = 0
        else:
            pattern_bonus = 0
        
        weighted_score = (
            multi_az_score * 0.30 +
            auto_scaling_score * 0.25 +
            backup_score * 0.25 +
            health_check_score * 0.20
        ) + pattern_bonus
        
        return PillarEvaluation(
            pillar="reliability",
            score=min(100, weighted_score),
            components={
                "multi_az": multi_az_score,
                "auto_scaling": auto_scaling_score,
                "backup": backup_score,
                "health_check": health_check_score,
                "pattern_bonus": pattern_bonus
            }
        )
```

## エラーハンドリング・例外処理の設計

### 1. **エラー分類と対応戦略**

```python
class ErrorHandlingStrategy:
    """エラーハンドリング戦略"""
    
    ERROR_CATEGORIES = {
        "FATAL": {
            "description": "処理継続不可能なエラー",
            "action": "処理中断",
            "examples": ["プロジェクトパス不正", "設定ファイル破損"]
        },
        "RECOVERABLE": {
            "description": "部分的に処理継続可能",
            "action": "警告表示して継続",
            "examples": ["一部ファイル解析失敗", "MCP接続失敗"]
        },
        "WARNING": {
            "description": "処理に影響しない問題",
            "action": "警告ログ出力",
            "examples": ["推奨設定不足", "最適化の余地"]
        }
    }
    
    async def handle_error(self, error: Exception, context: str) -> ErrorResponse:
        """エラーハンドリングの実行"""
        
        error_category = self._classify_error(error)
        
        if error_category == "FATAL":
            return await self._handle_fatal_error(error, context)
        elif error_category == "RECOVERABLE":
            return await self._handle_recoverable_error(error, context)
        else:
            return await self._handle_warning(error, context)
    
    async def _handle_recoverable_error(self, error: Exception, context: str) -> ErrorResponse:
        """回復可能エラーの処理"""
        
        # エージェントによる自動回復試行
        if isinstance(error, CDKMCPConnectionError):
            self.log_thinking("CDK-MCP Server接続に失敗しました。代替手段を検討します...")
            
            # 代替分析手法の実行
            fallback_result = await self._execute_fallback_analysis(context)
            
            return ErrorResponse(
                category="RECOVERABLE",
                message="CDK-MCP Server連携に失敗しましたが、代替手法で分析を継続します",
                fallback_result=fallback_result,
                continue_processing=True
            )
        
        return ErrorResponse(
            category="RECOVERABLE",
            message=f"部分的なエラーが発生しました: {str(error)}",
            continue_processing=True
        )
```

### 2. **段階的フォールバック戦略**

```python
class FallbackStrategy:
    """段階的フォールバック戦略"""
    
    async def execute_with_fallback(self, primary_analysis: Callable) -> AnalysisResult:
        """フォールバック付き分析実行"""
        
        try:
            # 第1段階: 完全分析（CDK-MCP連携含む）
            self.log_thinking("完全分析を実行します...")
            return await primary_analysis()
            
        except CDKMCPConnectionError:
            self.log_thinking("CDK-MCP連携に失敗。静的解析のみで継続します...")
            
            # 第2段階: 静的解析のみ
            try:
                return await self._static_analysis_only()
            except StaticAnalysisError:
                self.log_thinking("静的解析に失敗。基本分析で継続します...")
                
                # 第3段階: 基本分析
                return await self._basic_analysis()
        
        except Exception as e:
            # 予期しないエラー
            self.log_thinking(f"予期しないエラーが発生しました: {str(e)}")
            raise FatalAnalysisError(f"分析処理が継続できません: {str(e)}")
```

### 3. **ユーザーフィードバック設計**

```python
class UserFeedbackManager:
    """ユーザーフィードバック管理"""
    
    def __init__(self, interactive_mode: bool = False):
        self.interactive_mode = interactive_mode
    
    async def provide_progress_feedback(self, phase: str, progress: float):
        """進捗フィードバック"""
        
        if self.interactive_mode:
            # インタラクティブモード: リアルタイム表示
            self._display_progress_bar(phase, progress)
        else:
            # バッチモード: ログ出力
            self._log_progress(phase, progress)
    
    async def request_user_input(self, question: str, options: List[str]) -> str:
        """ユーザー入力要求"""
        
        if not self.interactive_mode:
            # バッチモードではデフォルト選択
            return options[0]
        
        # インタラクティブモードでは実際に質問
        return await self._prompt_user_choice(question, options)
    
    async def handle_ambiguous_situation(self, situation: str, alternatives: List[str]) -> str:
        """曖昧な状況の処理"""
        
        self.log_thinking(f"曖昧な状況を検出: {situation}")
        
        if self.interactive_mode:
            # ユーザーに選択を求める
            choice = await self.request_user_input(
                f"以下の状況について判断してください: {situation}",
                alternatives
            )
            
            self.log_thinking(f"ユーザー選択: {choice}")
            return choice
        else:
            # 自動判断（最も安全な選択肢を選択）
            safe_choice = self._select_safest_option(alternatives)
            
            self.log_thinking(f"自動選択: {safe_choice}")
            return safe_choice
```

## エージェント学習・改善メカニズム

### 1. **分析結果の品質向上**

```python
class QualityImprovementEngine:
    """品質向上エンジン"""
    
    def __init__(self):
        self.analysis_history = []
        self.feedback_data = []
    
    async def learn_from_analysis(self, analysis_result: AnalysisResult, user_feedback: Optional[UserFeedback] = None):
        """分析結果からの学習"""
        
        # 分析履歴の記録
        self.analysis_history.append(analysis_result)
        
        if user_feedback:
            self.feedback_data.append(user_feedback)
            
            # フィードバックに基づく調整
            await self._adjust_evaluation_weights(user_feedback)
    
    async def _adjust_evaluation_weights(self, feedback: UserFeedback):
        """評価重みの調整"""
        
        if feedback.pillar_importance:
            # ユーザーが重視する柱の重みを増加
            for pillar, importance in feedback.pillar_importance.items():
                current_weight = self.config.pillar_weights.get(pillar, 1.0)
                adjusted_weight = current_weight * (1 + importance * 0.1)
                self.config.pillar_weights[pillar] = adjusted_weight
        
        self.log_thinking("ユーザーフィードバックに基づいて評価重みを調整しました")
```

---
*完了日: 2025年12月12日*

## 柱選択機能の詳細設計

### 1. **CLI オプション設計**

```bash
# 全ての柱を評価（デフォルト）
strands-wa-review /path/to/project

# 特定の柱のみ評価
strands-wa-review /path/to/project --pillars security reliability

# 短縮形オプション
strands-wa-review /path/to/project -p sec rel perf

# 柱の除外指定
strands-wa-review /path/to/project --exclude-pillars sustainability

# インタラクティブ選択
strands-wa-review /path/to/project --interactive-pillars
```

### 2. **柱識別子の定義**

```python
PILLAR_IDENTIFIERS = {
    # 完全名
    "operational_excellence": "運用上の優秀性",
    "security": "セキュリティ",
    "reliability": "信頼性", 
    "performance_efficiency": "パフォーマンス効率",
    "cost_optimization": "コスト最適化",
    "sustainability": "持続可能性",
    
    # 短縮形
    "ops": "operational_excellence",
    "sec": "security",
    "rel": "reliability",
    "perf": "performance_efficiency", 
    "cost": "cost_optimization",
    "sust": "sustainability"
}
```

### 3. **設定ファイルでの柱選択**

```yaml
# wa-review-config.yaml
analysis:
  pillars:
    operational_excellence:
      enabled: true
      weight: 1.0
    security:
      enabled: true
      weight: 1.2  # セキュリティ重視
    reliability:
      enabled: false  # 今回は評価しない
    performance_efficiency:
      enabled: true
      weight: 0.8
    cost_optimization:
      enabled: false  # 今回は評価しない
    sustainability:
      enabled: false  # 今回は評価しない

  # または簡潔な指定
  selected_pillars: ["security", "operational_excellence", "performance_efficiency"]
```

### 4. **インタラクティブ選択UI**

```python
class InteractivePillarSelector:
    """インタラクティブ柱選択"""
    
    async def select_pillars(self) -> List[str]:
        """対話的な柱選択"""
        
        print("評価したいWell-Architected Frameworkの柱を選択してください:")
        print("(スペース区切りで複数選択可能、Enterで全選択)")
        
        pillars = [
            ("1", "operational_excellence", "運用上の優秀性"),
            ("2", "security", "セキュリティ"),
            ("3", "reliability", "信頼性"),
            ("4", "performance_efficiency", "パフォーマンス効率"),
            ("5", "cost_optimization", "コスト最適化"),
            ("6", "sustainability", "持続可能性")
        ]
        
        for num, key, name in pillars:
            print(f"  {num}. {name} ({key})")
        
        selection = input("\n選択 (例: 1 2 3 または sec rel perf): ").strip()
        
        if not selection:
            # 全選択
            return [key for _, key, _ in pillars]
        
        # 選択解析
        selected = []
        tokens = selection.split()
        
        for token in tokens:
            if token.isdigit() and 1 <= int(token) <= 6:
                # 数字選択
                selected.append(pillars[int(token)-1][1])
            elif token in PILLAR_IDENTIFIERS:
                # 短縮形または完全��
                pillar_key = PILLAR_IDENTIFIERS.get(token, token)
                if pillar_key in [key for _, key, _ in pillars]:
                    selected.append(pillar_key)
        
        return selected if selected else [key for _, key, _ in pillars]
```

### 5. **柱選択に基づく処理最適化**

```python
class OptimizedAnalysisEngine:
    """最適化された分析エンジン"""
    
    def __init__(self, selected_pillars: List[str]):
        self.selected_pillars = selected_pillars
        self.required_analysis = self._determine_required_analysis()
    
    def _determine_required_analysis(self) -> Dict[str, bool]:
        """選択された柱に基づいて必要な分析を決定"""
        
        analysis_requirements = {
            "iam_analysis": False,
            "encryption_analysis": False,
            "network_analysis": False,
            "scaling_analysis": False,
            "backup_analysis": False,
            "monitoring_analysis": False,
            "cost_analysis": False,
            "performance_analysis": False
        }
        
        # 柱に応じて必要な分析を有効化
        if "security" in self.selected_pillars:
            analysis_requirements.update({
                "iam_analysis": True,
                "encryption_analysis": True,
                "network_analysis": True
            })
        
        if "reliability" in self.selected_pillars:
            analysis_requirements.update({
                "scaling_analysis": True,
                "backup_analysis": True,
                "monitoring_analysis": True
            })
        
        if "cost_optimization" in self.selected_pillars:
            analysis_requirements["cost_analysis"] = True
        
        if "performance_efficiency" in self.selected_pillars:
            analysis_requirements["performance_analysis"] = True
        
        return analysis_requirements
    
    async def execute_optimized_analysis(self, technical_analysis: TechnicalAnalysis) -> OptimizedResult:
        """最適化された分析実行"""
        
        self.log_thinking("選択された柱に基づいて分析を最適化します...")
        
        results = {}
        
        # 必要な分析のみ実行
        if self.required_analysis["iam_analysis"]:
            self.log_thinking("IAM分析を実行中...")
            results["iam"] = await self._analyze_iam(technical_analysis)
        
        if self.required_analysis["encryption_analysis"]:
            self.log_thinking("暗号化分析を実行中...")
            results["encryption"] = await self._analyze_encryption(technical_analysis)
        
        # ... 他の分析も同様
        
        self.log_thinking(f"実行された分析: {list(results.keys())}")
        
        return OptimizedResult(
            selected_pillars=self.selected_pillars,
            analysis_results=results,
            optimization_savings=self._calculate_time_savings()
        )
```

### 6. **レポート生成の調整**

```python
class SelectivePillarReportGenerator:
    """選択的柱レポート生成器"""
    
    def __init__(self, selected_pillars: List[str]):
        self.selected_pillars = selected_pillars
    
    async def generate_report(self, evaluation: WAEvaluation) -> str:
        """選択された柱のみのレポート生成"""
        
        report_sections = []
        
        # エグゼクティブサマリー
        report_sections.append(self._generate_executive_summary(evaluation))
        
        # 選択された柱の詳細
        for pillar in self.selected_pillars:
            if pillar in evaluation.pillar_scores:
                report_sections.append(
                    self._generate_pillar_section(pillar, evaluation.pillar_scores[pillar])
                )
        
        # 未評価柱の注記
        unevaluated_pillars = set(WA_PILLARS) - set(self.selected_pillars)
        if unevaluated_pillars:
            report_sections.append(
                self._generate_unevaluated_notice(unevaluated_pillars)
            )
        
        return "\n\n".join(report_sections)
    
    def _generate_unevaluated_notice(self, unevaluated_pillars: Set[str]) -> str:
        """未評価柱の注記生成"""
        
        pillar_names = [PILLAR_IDENTIFIERS[p] for p in unevaluated_pillars]
        
        return f"""
## 未評価の柱

以下の柱は今回の評価対象に含まれていません：
{chr(10).join(f"- {name}" for name in pillar_names)}

完全なWell-Architected評価を行う場合は、全ての柱を評価することを推奨します。
        """
```

この修正により、ユーザーは必要な柱のみを選択して効率的な評価が可能になります。

---
*更新日: 2025年12月12日*