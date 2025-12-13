# Unit4: アクションプラン・統合サービス設計

## アクションプラン生成サービス

### ActionPlanGenerator
改善アクションプラン生成を担当
```python
class ActionPlanGenerator:
    """改善アクションプラン生成サービス"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
    
    def generate_action_plan(self, report_data: ReportData) -> ActionPlan:
        """改善アクションプランを生成"""
        try:
            # 全ての問題と推奨事項を収集
            all_issues = self._collect_all_issues(report_data)
            all_recommendations = self._collect_all_recommendations(report_data)
            
            # アクションアイテムを生成
            action_items = self._generate_action_items(all_issues, all_recommendations)
            
            # 優先度と期間で分類
            immediate_actions = [a for a in action_items if self._is_immediate_action(a)]
            short_term_actions = [a for a in action_items if self._is_short_term_action(a)]
            long_term_actions = [a for a in action_items if self._is_long_term_action(a)]
            
            # 実装フェーズを生成
            phases = self._generate_implementation_phases(immediate_actions, short_term_actions, long_term_actions)
            
            # 全体工数を見積もり
            estimated_effort = self._estimate_total_effort(action_items)
            
            return ActionPlan(
                plan_title=f"{report_data.project_name} 改善アクションプラン",
                plan_description=f"AWS Well-Architectedレビュー結果に基づく改善計画",
                total_actions=len(action_items),
                immediate_actions=immediate_actions,
                short_term_actions=short_term_actions,
                long_term_actions=long_term_actions,
                phases=phases,
                created_date=datetime.now(),
                estimated_total_effort=estimated_effort
            )
            
        except Exception as e:
            self.logger.error(f"アクションプラン生成エラー: {str(e)}")
            raise
    
    def _collect_all_issues(self, report_data: ReportData) -> List[Dict[str, Any]]:
        """全ての問題を収集"""
        all_issues = []
        
        # Well-Architected評価からの問題
        if 'violations' in report_data.evaluation_result:
            violations = report_data.evaluation_result['violations'].get('all_violations', [])
            all_issues.extend(violations)
        
        # CDK Nagからの問題
        if 'violations' in report_data.cdk_nag_result:
            cdk_violations = report_data.cdk_nag_result['violations'].get('all_violations', [])
            all_issues.extend(cdk_violations)
        
        return all_issues
    
    def _collect_all_recommendations(self, report_data: ReportData) -> List[Dict[str, Any]]:
        """全ての推奨事項を収集"""
        all_recommendations = []
        
        # Well-Architected評価からの推奨事項
        if 'recommendations' in report_data.evaluation_result:
            high_priority_fixes = report_data.evaluation_result['recommendations'].get('high_priority_fixes', [])
            all_recommendations.extend(high_priority_fixes)
        
        # CDK Nagからの推奨事項
        if 'recommendations' in report_data.cdk_nag_result:
            suppression_improvements = report_data.cdk_nag_result['recommendations'].get('suppression_improvements', [])
            all_recommendations.extend(suppression_improvements)
        
        return all_recommendations
    
    def _generate_action_items(self, issues: List[Dict[str, Any]], 
                             recommendations: List[Dict[str, Any]]) -> List[ActionItem]:
        """アクションアイテムを生成"""
        action_items = []
        action_id_counter = 1
        
        # 問題ベースのアクション生成
        for issue in issues:
            action_item = self._create_action_from_issue(issue, action_id_counter)
            if action_item:
                action_items.append(action_item)
                action_id_counter += 1
        
        # 推奨事項ベースのアクション生成
        for recommendation in recommendations:
            action_item = self._create_action_from_recommendation(recommendation, action_id_counter)
            if action_item:
                action_items.append(action_item)
                action_id_counter += 1
        
        # 優先度でソート
        action_items.sort(key=lambda x: self._get_priority_order(x.priority), reverse=True)
        
        return action_items
    
    def _create_action_from_issue(self, issue: Dict[str, Any], action_id: int) -> ActionItem:
        """問題からアクションアイテムを作成"""
        severity = issue.get('severity', 'low')
        rule_id = issue.get('rule_id', issue.get('rule', 'unknown'))
        
        # 優先度を決定
        priority = 'high' if severity in ['high', 'error'] else 'medium' if severity == 'medium' else 'low'
        
        # 工数を見積もり
        effort = self._estimate_effort_from_severity(severity)
        
        # 実装手順を生成
        implementation_steps = self._generate_implementation_steps_for_issue(issue)
        
        # リスクを特定
        risks = self._identify_risks_for_issue(issue)
        
        return ActionItem(
            id=f"ACTION-{action_id:03d}",
            title=issue.get('title', f"問題の修正: {rule_id}"),
            description=issue.get('description', issue.get('message', '')),
            pillar=self._determine_pillar_from_issue(issue),
            category=issue.get('category', 'general'),
            priority=priority,
            effort=effort,
            current_state=f"問題が検出されています: {issue.get('message', '')}",
            target_state="問題が解決され、ベストプラクティスに準拠している状態",
            implementation_steps=implementation_steps,
            risks=risks,
            prerequisites=[],
            related_issues=[issue.get('id', rule_id)],
            documentation_links=self._get_documentation_links_for_issue(issue),
            estimated_duration=self._estimate_duration_from_effort(effort)
        )
    
    def _create_action_from_recommendation(self, recommendation: Dict[str, Any], action_id: int) -> ActionItem:
        """推奨事項からアクションアイテムを作成"""
        priority = recommendation.get('priority', 'medium')
        effort = recommendation.get('implementation_effort', '中')
        
        # 実装手順を生成
        implementation_steps = self._generate_implementation_steps_for_recommendation(recommendation)
        
        return ActionItem(
            id=f"ACTION-{action_id:03d}",
            title=recommendation.get('title', 'Unknown Recommendation'),
            description=recommendation.get('description', ''),
            pillar=recommendation.get('pillar', 'general'),
            category=recommendation.get('category', 'improvement'),
            priority=priority,
            effort=effort,
            current_state="現在の実装状態",
            target_state="推奨される実装状態",
            implementation_steps=implementation_steps,
            risks=[],
            prerequisites=[],
            related_issues=[],
            documentation_links=recommendation.get('documentation_links', []),
            estimated_duration=self._estimate_duration_from_effort(effort)
        )
    
    def _generate_implementation_steps_for_issue(self, issue: Dict[str, Any]) -> List[str]:
        """問題に対する実装手順を生成"""
        rule_id = issue.get('rule_id', issue.get('rule', ''))
        
        # ルールIDベースの具体的な手順
        steps_map = {
            'SEC-03-001': [
                "現在のIAMポリシーを確認する",
                "過度な権限を特定する", 
                "最小権限の原則に基づいてポリシーを修正する",
                "変更をテスト環境で検証する",
                "本番環境に適用する"
            ],
            'SEC-08-001': [
                "暗号化が未設定のリソースを特定する",
                "適切な暗号化方式を選択する",
                "暗号化設定を実装する",
                "暗号化の動作を確認する"
            ],
            'REL-MAZ-001': [
                "現在のAZ配置を確認する",
                "Multi-AZ配置の設計を行う",
                "Multi-AZ設定を実装する",
                "フェイルオーバーテストを実施する"
            ]
        }
        
        return steps_map.get(rule_id, [
            "問題の詳細を調査する",
            "修正方法を検討する",
            "修正を実装する",
            "動作を確認する"
        ])
    
    def _generate_implementation_steps_for_recommendation(self, recommendation: Dict[str, Any]) -> List[str]:
        """推奨事項に対する実装手順を生成"""
        return [
            "現在の実装状況を確認する",
            "推奨される実装方法を調査する",
            "実装計画を作成する",
            "段階的に実装する",
            "結果を検証する"
        ]
    
    def _identify_risks_for_issue(self, issue: Dict[str, Any]) -> List[str]:
        """問題に対するリスクを特定"""
        severity = issue.get('severity', 'low')
        category = issue.get('category', '')
        
        risks = []
        
        if severity in ['high', 'error']:
            risks.append("修正しない場合、セキュリティリスクが継続します")
        
        if 'iam' in category.lower():
            risks.append("権限変更により既存の機能に影響が出る可能性があります")
        
        if 'network' in category.lower():
            risks.append("ネットワーク設定変更により接続に影響が出る可能性があります")
        
        return risks
    
    def _determine_pillar_from_issue(self, issue: Dict[str, Any]) -> str:
        """問題から対象柱を決定"""
        pillar = issue.get('pillar', '')
        if pillar:
            return pillar
        
        # カテゴリから推定
        category = issue.get('category', '').lower()
        if any(keyword in category for keyword in ['iam', 'security', 'encryption']):
            return 'security'
        elif any(keyword in category for keyword in ['multi-az', 'backup', 'reliability']):
            return 'reliability'
        else:
            return 'general'
    
    def _get_documentation_links_for_issue(self, issue: Dict[str, Any]) -> List[str]:
        """問題に対するドキュメントリンクを取得"""
        return issue.get('documentation_links', [])
    
    def _estimate_effort_from_severity(self, severity: str) -> str:
        """重要度から工数を見積もり"""
        effort_map = {
            'high': '中',
            'error': '中', 
            'medium': '小',
            'warning': '小',
            'low': '小',
            'info': '小'
        }
        return effort_map.get(severity, '小')
    
    def _estimate_duration_from_effort(self, effort: str) -> str:
        """工数から期間を見積もり"""
        duration_map = {
            '小': '1-2日',
            '中': '3-5日',
            '大': '1-2週間'
        }
        return duration_map.get(effort, '1-2日')
    
    def _is_immediate_action(self, action: ActionItem) -> bool:
        """即座に実行すべきアクションかチェック"""
        return action.priority == 'high' and action.effort in ['小', '中']
    
    def _is_short_term_action(self, action: ActionItem) -> bool:
        """短期アクションかチェック"""
        return (action.priority in ['high', 'medium'] and action.effort != '大') and not self._is_immediate_action(action)
    
    def _is_long_term_action(self, action: ActionItem) -> bool:
        """長期アクションかチェック"""
        return action.effort == '大' or (action.priority == 'low' and not self._is_immediate_action(action) and not self._is_short_term_action(action))
    
    def _generate_implementation_phases(self, immediate: List[ActionItem], 
                                      short_term: List[ActionItem], 
                                      long_term: List[ActionItem]) -> List[Dict[str, Any]]:
        """実装フェーズを生成"""
        phases = []
        
        if immediate:
            phases.append({
                "phase": "フェーズ1: 緊急対応",
                "duration": "1-2週間",
                "actions": [action.title for action in immediate],
                "description": "セキュリティリスクや重大な問題への即座の対応"
            })
        
        if short_term:
            phases.append({
                "phase": "フェーズ2: 短期改善", 
                "duration": "1-3ヶ月",
                "actions": [action.title for action in short_term],
                "description": "基本的な改善とベストプラクティスの適用"
            })
        
        if long_term:
            phases.append({
                "phase": "フェーズ3: 長期最適化",
                "duration": "3ヶ月以上",
                "actions": [action.title for action in long_term],
                "description": "アーキテクチャの最適化と高度な機能の実装"
            })
        
        return phases
    
    def _estimate_total_effort(self, action_items: List[ActionItem]) -> str:
        """全体工数を見積もり"""
        effort_scores = {'小': 1, '中': 3, '大': 9}
        total_score = sum(effort_scores.get(action.effort, 1) for action in action_items)
        
        if total_score <= 10:
            return '小'
        elif total_score <= 30:
            return '中'
        else:
            return '大'
    
    def _get_priority_order(self, priority: str) -> int:
        """優先度の順序を取得"""
        order_map = {'high': 3, 'medium': 2, 'low': 1}
        return order_map.get(priority, 0)
```

## テンプレート管理サービス

### TemplateManager
レポートテンプレート管理を担当
```python
class TemplateManager:
    """レポートテンプレート管理サービス"""
    
    def __init__(self):
        self.templates = {}
        self.logger = logging.getLogger(__name__)
        self._load_default_templates()
    
    def _load_default_templates(self) -> None:
        """デフォルトテンプレートを読み込み"""
        # メインレポートテンプレート
        self.templates['main_report'] = ReportTemplate(
            template_name='main_report',
            template_version='1.0',
            template_content=self._get_main_report_template(),
            variables={
                'project_name': 'プロジェクト名',
                'analysis_date': '分析日時',
                'overall_score': '総合スコア',
                'executive_summary': 'エグゼクティブサマリー',
                'detailed_findings': '詳細評価結果',
                'action_plan': 'アクションプラン',
                'technical_appendix': '技術的付録'
            },
            required_variables=['project_name', 'analysis_date', 'overall_score'],
            created_date=datetime.now()
        )
        
        # サマリーテンプレート
        self.templates['summary_only'] = ReportTemplate(
            template_name='summary_only',
            template_version='1.0',
            template_content=self._get_summary_template(),
            variables={
                'project_name': 'プロジェクト名',
                'analysis_date': '分析日時',
                'executive_summary': 'エグゼクティブサマリー'
            },
            required_variables=['project_name', 'executive_summary'],
            created_date=datetime.now()
        )
    
    def _get_main_report_template(self) -> str:
        """メインレポートテンプレートを取得"""
        return """# {{report_title}}

{{header}}

{{executive_summary}}

{{detailed_findings}}

{{action_plan}}

{{technical_appendix}}

{{footer}}
"""
    
    def _get_summary_template(self) -> str:
        """サマリーテンプレートを取得"""
        return """# {{project_name}} - 評価サマリー

**分析日時**: {{analysis_date}}

{{executive_summary}}

---
*このサマリーは AIDLC により生成されました。*
"""
    
    def get_template(self, template_name: str) -> ReportTemplate:
        """テンプレートを取得"""
        if template_name not in self.templates:
            raise ValueError(f"テンプレートが見つかりません: {template_name}")
        
        return self.templates[template_name]
    
    def load_custom_template(self, template_path: str) -> ReportTemplate:
        """カスタムテンプレートを読み込み"""
        try:
            with open(template_path, 'r', encoding='utf-8') as file:
                template_content = file.read()
            
            template_name = os.path.basename(template_path).replace('.md', '')
            
            custom_template = ReportTemplate(
                template_name=template_name,
                template_version='custom',
                template_content=template_content,
                variables={},
                required_variables=[],
                created_date=datetime.now()
            )
            
            self.templates[template_name] = custom_template
            self.logger.info(f"カスタムテンプレート読み込み完了: {template_name}")
            
            return custom_template
            
        except Exception as e:
            self.logger.error(f"カスタムテンプレート読み込みエラー: {str(e)}")
            raise
    
    def render_template(self, template_name: str, variables: Dict[str, Any]) -> str:
        """テンプレートをレンダリング"""
        template = self.get_template(template_name)
        return template.render(variables)
    
    def list_templates(self) -> List[str]:
        """利用可能なテンプレート一覧を取得"""
        return list(self.templates.keys())
```

## ファイル出力サービス

### FileExporter
ファイル出力を担当
```python
class FileExporter:
    """ファイル出力サービス"""
    
    def __init__(self, config: ReportConfiguration):
        self.config = config
        self.logger = logging.getLogger(__name__)
    
    def export_report(self, report_content: str, report_data: ReportData) -> str:
        """レポートをファイルに出力"""
        try:
            # 出力ディレクトリを作成
            os.makedirs(self.config.output_path, exist_ok=True)
            
            # ファイル名を生成
            filename = self.config.get_output_filename(
                report_data.project_name, 
                report_data.analysis_timestamp
            )
            
            # フルパスを構築
            full_path = os.path.join(self.config.output_path, filename)
            
            # ファイルサイズをチェック
            content_size_mb = len(report_content.encode('utf-8')) / (1024 * 1024)
            if content_size_mb > self.config.max_file_size_mb:
                raise ValueError(f"レポートサイズが上限を超えています: {content_size_mb:.1f}MB > {self.config.max_file_size_mb}MB")
            
            # ファイルに書き込み
            with open(full_path, 'w', encoding='utf-8') as file:
                file.write(report_content)
            
            self.logger.info(f"レポート出力完了: {full_path}")
            return full_path
            
        except Exception as e:
            self.logger.error(f"ファイル出力エラー: {str(e)}")
            raise
    
    def export_multiple_formats(self, report_content: str, report_data: ReportData) -> Dict[str, str]:
        """複数形式でレポートを出力"""
        exported_files = {}
        
        # Markdown形式で出力
        if self.config.output_format in ['markdown', 'all']:
            md_path = self.export_report(report_content, report_data)
            exported_files['markdown'] = md_path
        
        # 将来の拡張: HTML, PDF形式
        # if self.config.output_format in ['html', 'all']:
        #     html_path = self._export_as_html(report_content, report_data)
        #     exported_files['html'] = html_path
        
        return exported_files
    
    def validate_output_path(self) -> bool:
        """出力パスの妥当性をチェック"""
        try:
            # ディレクトリの作成テスト
            os.makedirs(self.config.output_path, exist_ok=True)
            
            # 書き込み権限のテスト
            test_file = os.path.join(self.config.output_path, '.write_test')
            with open(test_file, 'w') as f:
                f.write('test')
            os.remove(test_file)
            
            return True
            
        except Exception as e:
            self.logger.error(f"出力パス検証エラー: {str(e)}")
            return False
```

## 統合サービス

### ReportOrchestrator
レポート生成全体を統括するメインサービス
```python
class ReportOrchestrator:
    """レポート生成統合サービス"""
    
    def __init__(self, config: ReportConfiguration):
        self.config = config
        self.markdown_generator = MarkdownReportGenerator(config)
        self.action_plan_generator = ActionPlanGenerator()
        self.file_exporter = FileExporter(config)
        self.logger = logging.getLogger(__name__)
    
    def generate_complete_report(self, evaluation_result: Dict[str, Any], 
                               cdk_nag_result: Dict[str, Any], 
                               project_name: str, project_path: str) -> Dict[str, Any]:
        """完全なレポートを生成"""
        start_time = time.time()
        
        try:
            # ReportDataを構築
            report_data = self._build_report_data(
                evaluation_result, cdk_nag_result, project_name, project_path
            )
            
            # Markdownレポートを生成
            self.logger.info("Markdownレポート生成開始")
            markdown_content = self.markdown_generator.generate_report(report_data)
            
            # ファイルに出力
            self.logger.info("レポートファイル出力開始")
            exported_files = self.file_exporter.export_multiple_formats(markdown_content, report_data)
            
            generation_time = time.time() - start_time
            
            # 結果をまとめ
            result = {
                'success': True,
                'report_data': report_data,
                'exported_files': exported_files,
                'generation_time_seconds': generation_time,
                'report_size_chars': len(markdown_content),
                'summary': {
                    'project_name': project_name,
                    'overall_score': report_data.overall_score,
                    'total_issues': report_data.total_issues,
                    'high_priority_issues': report_data.high_priority_issues,
                    'total_recommendations': report_data.total_recommendations
                }
            }
            
            self.logger.info(f"レポート生成完了 ({generation_time:.2f}秒)")
            return result
            
        except Exception as e:
            generation_time = time.time() - start_time
            self.logger.error(f"レポート生成エラー ({generation_time:.2f}秒): {str(e)}")
            
            return {
                'success': False,
                'error_message': str(e),
                'generation_time_seconds': generation_time,
                'exported_files': {},
                'summary': {}
            }
    
    def _build_report_data(self, evaluation_result: Dict[str, Any], 
                          cdk_nag_result: Dict[str, Any], 
                          project_name: str, project_path: str) -> ReportData:
        """ReportDataを構築"""
        # スコア情報を抽出
        overall_score = evaluation_result.get('project_info', {}).get('overall_score', 0)
        pillar_scores = evaluation_result.get('pillar_scores', {})
        
        # 統計情報を計算
        total_issues = evaluation_result.get('violations', {}).get('total', 0)
        high_priority_issues = len([
            v for v in evaluation_result.get('violations', {}).get('all_violations', [])
            if v.get('severity') == 'high'
        ])
        total_recommendations = evaluation_result.get('recommendations_count', 0)
        
        return ReportData(
            project_name=project_name,
            project_path=project_path,
            analysis_timestamp=datetime.now(),
            analysis_duration_seconds=evaluation_result.get('analysis_duration_seconds', 0),
            evaluation_result=evaluation_result,
            cdk_nag_result=cdk_nag_result,
            overall_score=overall_score,
            pillar_scores=pillar_scores,
            total_issues=total_issues,
            high_priority_issues=high_priority_issues,
            total_recommendations=total_recommendations
        )
    
    def generate_summary_only(self, evaluation_result: Dict[str, Any], 
                            project_name: str) -> str:
        """サマリーのみのレポートを生成"""
        try:
            # 簡易ReportDataを構築
            report_data = ReportData(
                project_name=project_name,
                project_path="",
                analysis_timestamp=datetime.now(),
                analysis_duration_seconds=0,
                evaluation_result=evaluation_result,
                cdk_nag_result={},
                overall_score=evaluation_result.get('overall_score', 0),
                pillar_scores=evaluation_result.get('pillar_scores', {}),
                total_issues=0,
                high_priority_issues=0,
                total_recommendations=0
            )
            
            # サマリーのみ生成
            summary_generator = SummaryGenerator()
            executive_summary = summary_generator.generate_summary(report_data)
            
            # サマリーテンプレートを使用
            template_manager = TemplateManager()
            summary_content = template_manager.render_template('summary_only', {
                'project_name': project_name,
                'analysis_date': datetime.now().strftime('%Y年%m月%d日'),
                'executive_summary': executive_summary.overall_assessment
            })
            
            return summary_content
            
        except Exception as e:
            self.logger.error(f"サマリー生成エラー: {str(e)}")
            raise
    
    def validate_inputs(self, evaluation_result: Dict[str, Any], 
                       cdk_nag_result: Dict[str, Any]) -> List[str]:
        """入力データの妥当性をチェック"""
        errors = []
        
        # 必須フィールドのチェック
        if not evaluation_result:
            errors.append("評価結果が提供されていません")
        
        if 'project_info' not in evaluation_result:
            errors.append("プロジェクト情報が不足しています")
        
        # 出力パスの検証
        if not self.file_exporter.validate_output_path():
            errors.append("出力パスが無効です")
        
        return errors
```

---
*作成日: 2025年12月13日*
*Unit4 - ステップ5-8: アクションプラン生成・テンプレート管理・ファイル出力・統合サービス設計*