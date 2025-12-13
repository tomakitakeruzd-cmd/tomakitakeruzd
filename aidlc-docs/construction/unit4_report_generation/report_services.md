# Unit4: レポート生成サービス設計

## Markdownレポート生成サービス

### MarkdownReportGenerator
Markdownレポート生成のメインクラス
```python
class MarkdownReportGenerator:
    """Markdownレポート生成サービス"""
    
    def __init__(self, config: ReportConfiguration):
        self.config = config
        self.template_manager = TemplateManager()
        self.logger = logging.getLogger(__name__)
    
    def generate_report(self, report_data: ReportData) -> str:
        """完全なMarkdownレポートを生成"""
        try:
            sections = []
            
            # ヘッダー生成
            sections.append(self._generate_header(report_data))
            
            # エグゼクティブサマリー
            if self.config.include_executive_summary:
                summary = self._generate_executive_summary(report_data)
                sections.append(summary)
            
            # 詳細評価結果
            if self.config.include_detailed_findings:
                detailed_findings = self._generate_detailed_findings(report_data)
                sections.append(detailed_findings)
            
            # アクションプラン
            if self.config.include_action_plan:
                action_plan = self._generate_action_plan_section(report_data)
                sections.append(action_plan)
            
            # 技術的付録
            if self.config.include_technical_appendix:
                appendix = self._generate_technical_appendix(report_data)
                sections.append(appendix)
            
            # フッター生成
            sections.append(self._generate_footer(report_data))
            
            # セクションを結合
            full_report = "\n\n".join(sections)
            
            self.logger.info(f"Markdownレポート生成完了: {len(full_report)}文字")
            return full_report
            
        except Exception as e:
            self.logger.error(f"レポート生成エラー: {str(e)}")
            raise
```

続きを追加します：

<function_calls>
<invoke name="fsAppend">
<parameter name="path">aidlc-docs/construction/unit4_report_generation/report_services.md
    def _generate_header(self, report_data: ReportData) -> str:
        """レポートヘッダーを生成"""
        project_summary = report_data.get_project_summary()
        score_summary = report_data.get_score_summary()
        
        header = f"""# {self.config.report_title_prefix}

## プロジェクト概要

| 項目 | 内容 |
|------|------|
| プロジェクト名 | {project_summary['name']} |
| 分析日時 | {project_summary['analysis_date']} |
| 分析時間 | {project_summary['analysis_duration']} |
| 総合スコア | **{score_summary['overall']}点 ({score_summary['grade']})** |
| 発見された問題 | {project_summary['total_issues']}件 (高優先度: {project_summary['high_priority_issues']}件) |

---"""
        
        return header
    
    def _generate_executive_summary(self, report_data: ReportData) -> str:
        """エグゼクティブサマリーを生成"""
        summary_generator = SummaryGenerator()
        executive_summary = summary_generator.generate_summary(report_data)
        
        markdown = f"""## エグゼクティブサマリー

### 概要
{executive_summary.overall_assessment}

### 主要な発見事項
"""
        
        for i, finding in enumerate(executive_summary.key_findings, 1):
            markdown += f"{i}. {finding}\n"
        
        markdown += f"""
### スコア詳細

| 柱 | スコア | 評価 |
|---|------|------|"""
        
        for pillar, score in executive_summary.pillar_scores.items():
            pillar_name = self._get_pillar_japanese_name(pillar)
            grade = self._calculate_grade(score)
            markdown += f"\n| {pillar_name} | {score}点 | {grade} |"
        
        if executive_summary.critical_issues:
            markdown += "\n\n### 重要な指摘事項\n"
            for issue in executive_summary.critical_issues:
                markdown += f"- ⚠️ {issue}\n"
        
        if executive_summary.immediate_actions:
            markdown += "\n### 即座に対応すべき項目\n"
            for action in executive_summary.immediate_actions:
                markdown += f"- 🔥 {action}\n"
        
        return markdown
    
    def _get_pillar_japanese_name(self, pillar: str) -> str:
        """柱名の日本語変換"""
        pillar_names = {
            "security": "セキュリティ",
            "reliability": "信頼性", 
            "performance": "パフォーマンス効率",
            "cost": "コスト最適化",
            "operational": "運用上の優秀性",
            "sustainability": "持続可能性"
        }
        return pillar_names.get(pillar, pillar)
    
    def _calculate_grade(self, score: int) -> str:
        """スコアからグレードを算出"""
        if score >= 90:
            return "優秀 (A)"
        elif score >= 80:
            return "良好 (B)"
        elif score >= 70:
            return "普通 (C)"
        elif score >= 60:
            return "要改善 (D)"
        else:
            return "要大幅改善 (F)"
```

</invoke>
# Unit4: レポート生成サービス設計

## Markdownレポート生成サービス

### MarkdownReportGenerator
Markdownレポート生成のメインクラス
```python
class MarkdownReportGenerator:
    """Markdownレポート生成サービス"""
    
    def __init__(self, config: ReportConfiguration):
        self.config = config
        self.template_manager = TemplateManager()
        self.logger = logging.getLogger(__name__)
    
    def generate_report(self, report_data: ReportData) -> str:
        """完全なMarkdownレポートを生成"""
        try:
            markdown_sections = []
            
            # ヘッダー生成
            markdown_sections.append(self._generate_header(report_data))
            
            # エグゼクティブサマリー生成
            if self.config.include_executive_summary:
                markdown_sections.append(self._generate_executive_summary(report_data))
            
            # 詳細評価結果生成
            if self.config.include_detailed_findings:
                markdown_sections.append(self._generate_detailed_findings(report_data))
            
            # アクションプラン生成
            if self.config.include_action_plan:
                markdown_sections.append(self._generate_action_plan_section(report_data))
            
            # 技術的付録生成
            if self.config.include_technical_appendix:
                markdown_sections.append(self._generate_technical_appendix(report_data))
            
            # フッター生成
            markdown_sections.append(self._generate_footer())
            
            # セクションを結合
            full_report = "\n\n".join(markdown_sections)
            
            self.logger.info("Markdownレポート生成完了")
            return full_report
            
        except Exception as e:
            self.logger.error(f"レポート生成エラー: {str(e)}")
            raise
    
    def _generate_detailed_findings(self, report_data: ReportData) -> str:
        """詳細評価結果を生成"""
        markdown = "## 詳細評価結果\n"
        
        # 各柱の詳細セクションを生成
        pillar_generator = PillarSectionGenerator()
        
        for pillar_name, pillar_score in report_data.pillar_scores.items():
            pillar_section = pillar_generator.generate_pillar_section(
                pillar_name, report_data.evaluation_result, report_data.cdk_nag_result
            )
            markdown += self._render_pillar_section(pillar_section)
        
        return markdown
    
    def _render_pillar_section(self, pillar_section: PillarSection) -> str:
        """柱セクションをMarkdownに変換"""
        section_summary = pillar_section.get_section_summary()
        
        markdown = f"""
### {section_summary['name']}

**スコア**: {section_summary['score']}点 ({section_summary['grade']})  
**合格率**: {section_summary['pass_rate']}  
**問題数**: {section_summary['issues_count']}件  
**推奨事項**: {section_summary['recommendations_count']}件

#### 主要な問題

"""
        
        top_issues = pillar_section.get_top_issues(3)
        if top_issues:
            for issue in top_issues:
                severity_icon = self._get_severity_icon(issue.get('severity', 'low'))
                markdown += f"- {severity_icon} **{issue.get('title', 'Unknown')}**\n"
                markdown += f"  - {issue.get('description', '')}\n"
        else:
            markdown += "問題は発見されませんでした。\n"
        
        markdown += "\n#### 推奨事項\n\n"
        
        top_recommendations = pillar_section.get_top_recommendations(3)
        if top_recommendations:
            for rec in top_recommendations:
                priority_icon = self._get_priority_icon(rec.get('priority', 'low'))
                markdown += f"- {priority_icon} **{rec.get('title', 'Unknown')}**\n"
                markdown += f"  - {rec.get('description', '')}\n"
        else:
            markdown += "追加の推奨事項はありません。\n"
        
        return markdown
    
    def _get_severity_icon(self, severity: str) -> str:
        """重要度アイコンを取得"""
        icons = {"high": "🔴", "medium": "🟡", "low": "🟢"}
        return icons.get(severity.lower(), "⚪")
    
    def _get_priority_icon(self, priority: str) -> str:
        """優先度アイコンを取得"""
        icons = {"high": "🔥", "medium": "⚡", "low": "💡"}
        return icons.get(priority.lower(), "📝")
    
    def _generate_action_plan_section(self, report_data: ReportData) -> str:
        """アクションプランセクションを生成"""
        action_plan_generator = ActionPlanGenerator()
        action_plan = action_plan_generator.generate_action_plan(report_data)
        
        plan_summary = action_plan.get_plan_summary()
        
        markdown = f"""## 改善アクションプラン

### プラン概要

**総アクション数**: {plan_summary['total_actions']}件  
**即座に実行**: {plan_summary['immediate_count']}件  
**短期実行**: {plan_summary['short_term_count']}件  
**長期実行**: {plan_summary['long_term_count']}件  
**見積もり工数**: {plan_summary['estimated_effort']}

### 次に実行すべきアクション

"""
        
        next_actions = action_plan.get_next_actions(5)
        for i, action in enumerate(next_actions, 1):
            action_summary = action.get_action_summary()
            priority_icon = self._get_priority_icon(action_summary['priority'])
            
            markdown += f"""#### {i}. {action_summary['title']}

- **優先度**: {priority_icon} {action_summary['priority'].upper()}
- **工数**: {action_summary['effort']}
- **期間**: {action_summary['duration']}
- **対象柱**: {self._get_pillar_japanese_name(action_summary['pillar'])}

**説明**: {action.description}

**実装手順**:
"""
            
            for step_num, step in enumerate(action.implementation_steps, 1):
                markdown += f"{step_num}. {step}\n"
            
            if action.risks:
                markdown += "\n**注意点・リスク**:\n"
                for risk in action.risks:
                    markdown += f"- ⚠️ {risk}\n"
            
            markdown += "\n"
        
        # 実装フェーズ
        phases = action_plan.generate_implementation_phases()
        if phases:
            markdown += "### 実装ロードマップ\n\n"
            for phase in phases:
                markdown += f"""#### {phase['phase']}
**期間**: {phase['duration']}  
**説明**: {phase['description']}

**含まれるアクション**:
"""
                for action_title in phase['actions']:
                    markdown += f"- {action_title}\n"
                markdown += "\n"
        
        return markdown
    
    def _generate_technical_appendix(self, report_data: ReportData) -> str:
        """技術的付録を生成"""
        markdown = """## 技術的付録

### 分析詳細

"""
        
        # CDK Nag結果の詳細
        if report_data.cdk_nag_result:
            markdown += "#### CDK Nag分析結果\n\n"
            nag_summary = report_data.cdk_nag_result.get('violations', {}).get('summary', {})
            
            if 'by_severity' in nag_summary:
                markdown += "**違反数 (重要度別)**:\n"
                for severity, count in nag_summary['by_severity'].items():
                    severity_icon = self._get_severity_icon(severity)
                    markdown += f"- {severity_icon} {severity.upper()}: {count}件\n"
                markdown += "\n"
        
        # 評価基準の説明
        markdown += """#### 評価基準

**スコア算出方法**:
- 各柱は0-100点で評価されます
- 全体スコアは各柱の重み付き平均です
- グレードは以下の基準で決定されます:
  - A (90-100点): 優秀
  - B (80-89点): 良好
  - C (70-79点): 普通
  - D (60-69点): 要改善
  - F (0-59点): 要大幅改善

**重要度分類**:
- 🔴 HIGH: セキュリティリスクや重大な問題
- 🟡 MEDIUM: 改善が推奨される問題
- 🟢 LOW: 軽微な改善点

"""
        
        return markdown
    
    def _generate_footer(self) -> str:
        """フッターを生成"""
        current_time = datetime.now().strftime(self.config.date_format + " %H:%M")
        
        return f"""---

*このレポートは {self.config.organization_name or 'AIDLC'} により {current_time} に生成されました。*

*AWS Well-Architected Framework に基づく分析結果です。*
"""
```
## エグゼクティブサマリー生成サービス

### SummaryGenerator
エグゼクティブサマリー生成を担当
```python
class SummaryGenerator:
    """エグゼクティブサマリー生成サービス"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
    
    def generate_summary(self, report_data: ReportData) -> ExecutiveSummary:
        """エグゼクティブサマリーを生成"""
        try:
            # プロジェクト概要を生成
            project_overview = self._generate_project_overview(report_data)
            
            # 主要な発見事項を生成
            key_findings = self._generate_key_findings(report_data)
            
            # 全体評価を生成
            overall_assessment = self._generate_overall_assessment(report_data)
            
            # 重要な問題を抽出
            critical_issues = self._extract_critical_issues(report_data)
            
            # 高影響推奨事項を抽出
            high_impact_recommendations = self._extract_high_impact_recommendations(report_data)
            
            # 即座のアクションを生成
            immediate_actions = self._generate_immediate_actions(report_data)
            
            # 長期目標を生成
            long_term_goals = self._generate_long_term_goals(report_data)
            
            return ExecutiveSummary(
                project_overview=project_overview,
                key_findings=key_findings,
                overall_assessment=overall_assessment,
                overall_score=report_data.overall_score,
                grade=report_data.get_score_summary()['grade'],
                pillar_scores=report_data.pillar_scores,
                critical_issues=critical_issues,
                high_impact_recommendations=high_impact_recommendations,
                immediate_actions=immediate_actions,
                long_term_goals=long_term_goals
            )
            
        except Exception as e:
            self.logger.error(f"サマリー生成エラー: {str(e)}")
            raise
    
    def _generate_project_overview(self, report_data: ReportData) -> str:
        """プロジェクト概要を生成"""
        project_summary = report_data.get_project_summary()
        
        overview = f"""プロジェクト「{project_summary['name']}」のAWS Well-Architectedレビューを実施しました。
分析の結果、総合スコア{project_summary['overall_score']}点を獲得し、{report_data.get_score_summary()['grade']}の評価となりました。"""
        
        if project_summary['total_issues'] > 0:
            overview += f" 合計{project_summary['total_issues']}件の改善点が発見され、そのうち{project_summary['high_priority_issues']}件が高優先度の対応が必要な項目です。"
        else:
            overview += " 重大な問題は発見されず、良好なアーキテクチャ設計が確認されました。"
        
        return overview
    
    def _generate_key_findings(self, report_data: ReportData) -> List[str]:
        """主要な発見事項を生成"""
        findings = []
        
        # スコアベースの発見事項
        overall_score = report_data.overall_score
        if overall_score >= 90:
            findings.append("全体的に優秀なアーキテクチャ設計が確認されました")
        elif overall_score >= 80:
            findings.append("良好なアーキテクチャ設計ですが、さらなる改善の余地があります")
        elif overall_score >= 70:
            findings.append("基本的な要件は満たしていますが、重要な改善点があります")
        elif overall_score >= 60:
            findings.append("改善が必要な領域が複数確認されました")
        else:
            findings.append("重要な改善が必要な領域が多数確認されました")
        
        # 柱別の発見事項
        best_pillar = max(report_data.pillar_scores.items(), key=lambda x: x[1])
        worst_pillar = min(report_data.pillar_scores.items(), key=lambda x: x[1])
        
        best_pillar_name = self._get_pillar_japanese_name(best_pillar[0])
        worst_pillar_name = self._get_pillar_japanese_name(worst_pillar[0])
        
        findings.append(f"{best_pillar_name}の分野で最も高いスコア（{best_pillar[1]}点）を獲得しています")
        
        if worst_pillar[1] < 70:
            findings.append(f"{worst_pillar_name}の分野で改善が必要です（{worst_pillar[1]}点）")
        
        # 高優先度問題の発見事項
        if report_data.high_priority_issues > 0:
            findings.append(f"高優先度の問題が{report_data.high_priority_issues}件発見されました")
        
        return findings
    
    def _generate_overall_assessment(self, report_data: ReportData) -> str:
        """全体評価を生成"""
        score = report_data.overall_score
        
        if score >= 90:
            return "このプロジェクトは AWS Well-Architected Framework の原則に非常によく準拠しており、優秀なアーキテクチャ設計が実現されています。継続的な改善により、さらなる最適化が期待できます。"
        elif score >= 80:
            return "このプロジェクトは AWS Well-Architected Framework の原則によく準拠しており、良好なアーキテクチャ設計が確認されました。いくつかの改善点に対応することで、より優秀な設計に発展させることができます。"
        elif score >= 70:
            return "このプロジェクトは基本的な要件を満たしていますが、AWS Well-Architected Framework の原則により準拠するための改善が推奨されます。特定の領域に焦点を当てた改善により、大幅な品質向上が期待できます。"
        elif score >= 60:
            return "このプロジェクトには改善が必要な領域が複数確認されました。AWS Well-Architected Framework の原則に基づいた体系的な改善により、アーキテクチャの品質を大幅に向上させることができます。"
        else:
            return "このプロジェクトには重要な改善が必要な領域が多数確認されました。AWS Well-Architected Framework の原則に基づいた包括的な見直しと改善が強く推奨されます。"
    
    def _extract_critical_issues(self, report_data: ReportData) -> List[str]:
        """重要な問題を抽出"""
        critical_issues = []
        
        # 評価結果から高重要度の問題を抽出
        if 'violations' in report_data.evaluation_result:
            violations = report_data.evaluation_result['violations']
            if 'prioritized_list' in violations:
                for violation in violations['prioritized_list'][:3]:  # 上位3件
                    if violation.get('severity') == 'high':
                        critical_issues.append(violation.get('message', 'Unknown issue'))
        
        # CDK Nag結果から重要な問題を抽出
        if 'violations' in report_data.cdk_nag_result:
            cdk_violations = report_data.cdk_nag_result['violations']
            if 'prioritized_list' in cdk_violations:
                for violation in cdk_violations['prioritized_list'][:2]:  # 上位2件
                    if violation.get('severity') == 'error':
                        critical_issues.append(f"CDK Nag: {violation.get('rule', 'Unknown rule')}")
        
        return critical_issues[:5]  # 最大5件
    
    def _extract_high_impact_recommendations(self, report_data: ReportData) -> List[str]:
        """高影響推奨事項を抽出"""
        recommendations = []
        
        # 評価結果から高優先度の推奨事項を抽出
        if 'recommendations' in report_data.evaluation_result:
            high_priority_fixes = report_data.evaluation_result['recommendations'].get('high_priority_fixes', [])
            for fix in high_priority_fixes[:3]:  # 上位3件
                recommendations.append(fix.get('fix_suggestion', 'Unknown recommendation'))
        
        return recommendations
    
    def _generate_immediate_actions(self, report_data: ReportData) -> List[str]:
        """即座のアクションを生成"""
        immediate_actions = []
        
        # 高優先度問題に基づく即座のアクション
        if report_data.high_priority_issues > 0:
            immediate_actions.append("高優先度の問題への対応を最優先で実施してください")
        
        # セキュリティスコアが低い場合
        security_score = report_data.pillar_scores.get('security', 100)
        if security_score < 70:
            immediate_actions.append("セキュリティ設定の見直しと強化を実施してください")
        
        # CDK Nagエラーがある場合
        if 'violations' in report_data.cdk_nag_result:
            error_count = report_data.cdk_nag_result['violations'].get('summary', {}).get('by_severity', {}).get('error', 0)
            if error_count > 0:
                immediate_actions.append("CDK Nagで検出されたエラーの修正を実施してください")
        
        return immediate_actions[:3]  # 最大3件
    
    def _generate_long_term_goals(self, report_data: ReportData) -> List[str]:
        """長期目標を生成"""
        long_term_goals = []
        
        # スコア向上目標
        current_score = report_data.overall_score
        if current_score < 90:
            target_score = min(90, current_score + 20)
            long_term_goals.append(f"総合スコアを{target_score}点以上に向上させる")
        
        # 柱別の改善目標
        for pillar, score in report_data.pillar_scores.items():
            if score < 80:
                pillar_name = self._get_pillar_japanese_name(pillar)
                long_term_goals.append(f"{pillar_name}の分野でベストプラクティスを完全に実装する")
        
        # 継続的改善
        long_term_goals.append("定期的なWell-Architectedレビューの実施体制を確立する")
        
        return long_term_goals[:4]  # 最大4件
    
    def _get_pillar_japanese_name(self, pillar: str) -> str:
        """柱名の日本語変換"""
        pillar_names = {
            "security": "セキュリティ",
            "reliability": "信頼性",
            "performance": "パフォーマンス効率", 
            "cost": "コスト最適化",
            "operational": "運用上の優秀性",
            "sustainability": "持続可能性"
        }
        return pillar_names.get(pillar, pillar)
```

## 柱別セクション生成サービス

### PillarSectionGenerator
各柱の詳細セクション生成を担当
```python
class PillarSectionGenerator:
    """柱別セクション生成サービス"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
    
    def generate_pillar_section(self, pillar_name: str, evaluation_result: Dict[str, Any], 
                              cdk_nag_result: Dict[str, Any]) -> PillarSection:
        """指定された柱のセクションを生成"""
        try:
            pillar_name_japanese = self._get_pillar_japanese_name(pillar_name)
            
            # 柱別の評価データを抽出
            pillar_data = self._extract_pillar_data(pillar_name, evaluation_result)
            
            # スコアとグレードを計算
            score = pillar_data.get('score', 0)
            grade = self._calculate_grade(score)
            
            # チェック統計を計算
            total_checks, passed_checks, failed_checks = self._calculate_check_statistics(pillar_data)
            
            # 問題と推奨事項を抽出
            issues = self._extract_pillar_issues(pillar_name, evaluation_result, cdk_nag_result)
            recommendations = self._extract_pillar_recommendations(pillar_name, evaluation_result)
            
            # 詳細な発見事項を生成
            detailed_findings = self._generate_detailed_findings(pillar_name, pillar_data)
            
            # ベストプラクティスを生成
            best_practices = self._generate_best_practices(pillar_name)
            
            return PillarSection(
                pillar_name=pillar_name,
                pillar_name_japanese=pillar_name_japanese,
                score=score,
                grade=grade,
                total_checks=total_checks,
                passed_checks=passed_checks,
                failed_checks=failed_checks,
                issues=issues,
                recommendations=recommendations,
                detailed_findings=detailed_findings,
                best_practices=best_practices
            )
            
        except Exception as e:
            self.logger.error(f"柱セクション生成エラー ({pillar_name}): {str(e)}")
            raise
    
    def _extract_pillar_data(self, pillar_name: str, evaluation_result: Dict[str, Any]) -> Dict[str, Any]:
        """柱別の評価データを抽出"""
        if pillar_name == 'security' and 'security_details' in evaluation_result:
            return evaluation_result['security_details']
        elif pillar_name == 'reliability' and 'reliability_details' in evaluation_result:
            return evaluation_result['reliability_details']
        else:
            # 他の柱のデータ構造（将来の拡張用）
            return {}
    
    def _calculate_check_statistics(self, pillar_data: Dict[str, Any]) -> tuple:
        """チェック統計を計算"""
        issues = pillar_data.get('issues', [])
        total_checks = len(issues) + 10  # 仮の値（実装時に調整）
        failed_checks = len(issues)
        passed_checks = total_checks - failed_checks
        
        return total_checks, passed_checks, failed_checks
    
    def _extract_pillar_issues(self, pillar_name: str, evaluation_result: Dict[str, Any], 
                             cdk_nag_result: Dict[str, Any]) -> List[Dict[str, Any]]:
        """柱別の問題を抽出"""
        issues = []
        
        # Well-Architected評価からの問題
        pillar_data = self._extract_pillar_data(pillar_name, evaluation_result)
        for issue in pillar_data.get('issues', []):
            issues.append({
                'id': issue.get('id', 'unknown'),
                'title': issue.get('title', 'Unknown Issue'),
                'description': issue.get('description', ''),
                'severity': issue.get('severity', 'low'),
                'source': 'well-architected'
            })
        
        # CDK Nagからの関連問題（セキュリティ柱の場合）
        if pillar_name == 'security' and 'violations' in cdk_nag_result:
            cdk_violations = cdk_nag_result['violations'].get('all_violations', [])
            for violation in cdk_violations[:5]:  # 上位5件
                issues.append({
                    'id': violation.get('rule', 'unknown'),
                    'title': f"CDK Nag: {violation.get('rule', 'Unknown Rule')}",
                    'description': violation.get('message', ''),
                    'severity': 'high' if violation.get('severity') == 'error' else 'medium',
                    'source': 'cdk-nag'
                })
        
        return issues
    
    def _extract_pillar_recommendations(self, pillar_name: str, 
                                      evaluation_result: Dict[str, Any]) -> List[Dict[str, Any]]:
        """柱別の推奨事項を抽出"""
        recommendations = []
        
        pillar_data = self._extract_pillar_data(pillar_name, evaluation_result)
        for rec in pillar_data.get('recommendations', []):
            recommendations.append({
                'id': rec.get('id', 'unknown'),
                'title': rec.get('title', 'Unknown Recommendation'),
                'description': rec.get('description', ''),
                'priority': rec.get('priority', 'low'),
                'implementation_effort': rec.get('implementation_effort', 'medium')
            })
        
        return recommendations
    
    def _generate_detailed_findings(self, pillar_name: str, pillar_data: Dict[str, Any]) -> Dict[str, Any]:
        """詳細な発見事項を生成"""
        findings = {}
        
        if pillar_name == 'security':
            findings = {
                'iam_analysis': pillar_data.get('domain_scores', {}).get('iam', 0),
                'encryption_analysis': pillar_data.get('domain_scores', {}).get('encryption', 0),
                'network_analysis': pillar_data.get('domain_scores', {}).get('network', 0),
                'audit_analysis': pillar_data.get('domain_scores', {}).get('audit', 0)
            }
        elif pillar_name == 'reliability':
            findings = {
                'multi_az_analysis': pillar_data.get('domain_scores', {}).get('multi_az', 0),
                'auto_scaling_analysis': pillar_data.get('domain_scores', {}).get('auto_scaling', 0),
                'backup_analysis': pillar_data.get('domain_scores', {}).get('backup', 0),
                'health_check_analysis': pillar_data.get('domain_scores', {}).get('health_check', 0)
            }
        
        return findings
    
    def _generate_best_practices(self, pillar_name: str) -> List[str]:
        """ベストプラクティスを生成"""
        best_practices_map = {
            'security': [
                "最小権限の原則を適用する",
                "保存時および転送時のデータ暗号化を実装する",
                "多層防御のセキュリティ戦略を採用する",
                "定期的なセキュリティ監査を実施する"
            ],
            'reliability': [
                "複数のアベイラビリティーゾーンにリソースを分散する",
                "自動スケーリングとヘルスチェックを設定する",
                "定期的なバックアップと災害復旧テストを実施する",
                "障害の自動検出と復旧メカニズムを実装する"
            ]
        }
        
        return best_practices_map.get(pillar_name, [])
    
    def _get_pillar_japanese_name(self, pillar: str) -> str:
        """柱名の日本語変換"""
        pillar_names = {
            "security": "セキュリティ",
            "reliability": "信頼性",
            "performance": "パフォーマンス効率",
            "cost": "コスト最適化", 
            "operational": "運用上の優秀性",
            "sustainability": "持続可能性"
        }
        return pillar_names.get(pillar, pillar)
    
    def _calculate_grade(self, score: int) -> str:
        """スコアからグレードを算出"""
        if score >= 90:
            return "優秀 (A)"
        elif score >= 80:
            return "良好 (B)"
        elif score >= 70:
            return "普通 (C)"
        elif score >= 60:
            return "要改善 (D)"
        else:
            return "要大幅改善 (F)"
```

---
*作成日: 2025年12月13日*
*Unit4 - ステップ2-4: Markdownレポート生成・エグゼクティブサマリー・柱別セクション生成サービス設計*
## アクションプラン生成サービス

### ActionPlanGenerator
改善アクションプラン生成を担当
```python
class ActionPlanGenerator:
    """アクションプラン生成サービス"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
    
    def generate_action_plan(self, report_data: ReportData) -> ActionPlan:
        """改善アクションプランを生成"""
        try:
            # アクションアイテムを生成
            all_actions = self._generate_action_items(report_data)
            
            # 優先度と期間で分類
            immediate_actions = [a for a in all_actions if self._is_immediate_action(a)]
            short_term_actions = [a for a in all_actions if self._is_short_term_action(a)]
            long_term_actions = [a for a in all_actions if self._is_long_term_action(a)]
            
            # 実装フェーズを生成
            phases = self._generate_implementation_phases(immediate_actions, short_term_actions, long_term_actions)
            
            # 総工数を見積もり
            estimated_effort = self._estimate_total_effort(all_actions)
            
            return ActionPlan(
                plan_title=f"{report_data.project_name} 改善アクションプラン",
                plan_description=f"AWS Well-Architectedレビュー結果に基づく改善計画",
                total_actions=len(all_actions),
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
    
    def _generate_action_items(self, report_data: ReportData) -> List[ActionItem]:
        """アクションアイテムを生成"""
        actions = []
        action_id_counter = 1
        
        # 高優先度問題からアクションを生成
        actions.extend(self._generate_actions_from_high_priority_issues(
            report_data, action_id_counter
        ))
        action_id_counter += len(actions)
        
        # CDK Nag違反からアクションを生成
        cdk_actions = self._generate_actions_from_cdk_nag(
            report_data.cdk_nag_result, action_id_counter
        )
        actions.extend(cdk_actions)
        action_id_counter += len(cdk_actions)
        
        # 柱別の推奨事項からアクションを生成
        pillar_actions = self._generate_actions_from_pillar_recommendations(
            report_data, action_id_counter
        )
        actions.extend(pillar_actions)
        
        return actions
    
    def _generate_actions_from_high_priority_issues(self, report_data: ReportData, 
                                                  start_id: int) -> List[ActionItem]:
        """高優先度問題からアクションを生成"""
        actions = []
        
        if 'violations' in report_data.evaluation_result:
            violations = report_data.evaluation_result['violations']
            high_priority_violations = [
                v for v in violations.get('prioritized_list', [])
                if v.get('severity') == 'high'
            ]
            
            for i, violation in enumerate(high_priority_violations[:5]):  # 上位5件
                action = ActionItem(
                    id=f"ACT-{start_id + i:03d}",
                    title=f"高優先度問題の修正: {violation.get('title', 'Unknown')}",
                    description=violation.get('description', ''),
                    pillar=violation.get('pillar', 'security'),
                    category="問題修正",
                    priority="high",
                    effort="中",
                    current_state=violation.get('current_state', '問題が存在する状態'),
                    target_state=violation.get('target_state', '問題が解決された状態'),
                    implementation_steps=self._generate_fix_steps(violation),
                    risks=["実装中のサービス停止の可能性", "設定変更による予期しない影響"],
                    prerequisites=["現在の設定のバックアップ", "テスト環境での事前検証"],
                    related_issues=[violation.get('id', 'unknown')],
                    documentation_links=self._get_documentation_links(violation.get('pillar', 'security')),
                    estimated_duration="1-2週間"
                )
                actions.append(action)
        
        return actions
    
    def _generate_actions_from_cdk_nag(self, cdk_nag_result: Dict[str, Any], 
                                     start_id: int) -> List[ActionItem]:
        """CDK Nag違反からアクションを生成"""
        actions = []
        
        if 'violations' in cdk_nag_result:
            violations = cdk_nag_result['violations'].get('all_violations', [])
            error_violations = [v for v in violations if v.get('severity') == 'error']
            
            for i, violation in enumerate(error_violations[:3]):  # 上位3件
                action = ActionItem(
                    id=f"CDK-{start_id + i:03d}",
                    title=f"CDK Nag違反の修正: {violation.get('rule', 'Unknown Rule')}",
                    description=violation.get('message', ''),
                    pillar="security",
                    category="CDK Nag修正",
                    priority="high",
                    effort="小",
                    current_state="CDK Nag違反が存在する状態",
                    target_state="CDK Nag違反が解決された状態",
                    implementation_steps=self._generate_cdk_nag_fix_steps(violation),
                    risks=["CDKデプロイメントの失敗", "リソース設定の変更による影響"],
                    prerequisites=["CDKコードのバックアップ", "テスト環境での検証"],
                    related_issues=[violation.get('rule', 'unknown')],
                    documentation_links=[
                        "https://github.com/cdklabs/cdk-nag",
                        "https://docs.aws.amazon.com/cdk/"
                    ],
                    estimated_duration="3-5日"
                )
                actions.append(action)
        
        return actions
    
    def _generate_actions_from_pillar_recommendations(self, report_data: ReportData, 
                                                    start_id: int) -> List[ActionItem]:
        """柱別推奨事項からアクションを生成"""
        actions = []
        action_counter = 0
        
        for pillar_name, pillar_score in report_data.pillar_scores.items():
            if pillar_score < 80:  # 改善が必要な柱
                pillar_actions = self._generate_pillar_specific_actions(
                    pillar_name, pillar_score, start_id + action_counter
                )
                actions.extend(pillar_actions)
                action_counter += len(pillar_actions)
        
        return actions
    
    def _generate_pillar_specific_actions(self, pillar_name: str, score: int, 
                                        start_id: int) -> List[ActionItem]:
        """柱固有のアクションを生成"""
        actions = []
        
        if pillar_name == 'security':
            actions.extend(self._generate_security_actions(score, start_id))
        elif pillar_name == 'reliability':
            actions.extend(self._generate_reliability_actions(score, start_id))
        elif pillar_name == 'performance':
            actions.extend(self._generate_performance_actions(score, start_id))
        elif pillar_name == 'cost':
            actions.extend(self._generate_cost_actions(score, start_id))
        elif pillar_name == 'operational':
            actions.extend(self._generate_operational_actions(score, start_id))
        elif pillar_name == 'sustainability':
            actions.extend(self._generate_sustainability_actions(score, start_id))
        
        return actions
    
    def _generate_security_actions(self, score: int, start_id: int) -> List[ActionItem]:
        """セキュリティ関連のアクションを生成"""
        actions = []
        
        if score < 70:
            actions.append(ActionItem(
                id=f"SEC-{start_id:03d}",
                title="IAM権限の最小化",
                description="過度な権限を持つIAMロールとポリシーを見直し、最小権限の原則を適用する",
                pillar="security",
                category="IAM改善",
                priority="high",
                effort="中",
                current_state="過度な権限を持つIAMロールが存在",
                target_state="最小権限の原則に基づくIAM設定",
                implementation_steps=[
                    "現在のIAMロールと権限を監査する",
                    "不要な権限を特定する",
                    "最小権限ポリシーを作成する",
                    "段階的に権限を制限する",
                    "アプリケーションの動作を検証する"
                ],
                risks=["アプリケーションの機能停止", "予期しないアクセス拒否"],
                prerequisites=["現在のIAM設定の完全なドキュメント化", "テスト環境の準備"],
                related_issues=["iam-overprivileged"],
                documentation_links=[
                    "https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html"
                ],
                estimated_duration="2-3週間"
            ))
        
        if score < 60:
            actions.append(ActionItem(
                id=f"SEC-{start_id + 1:03d}",
                title="データ暗号化の実装",
                description="保存時および転送時のデータ暗号化を全面的に実装する",
                pillar="security",
                category="暗号化",
                priority="high",
                effort="大",
                current_state="一部のデータが暗号化されていない",
                target_state="全データの暗号化が実装済み",
                implementation_steps=[
                    "暗号化されていないリソースを特定する",
                    "暗号化戦略を策定する",
                    "KMS キーを設定する",
                    "段階的に暗号化を実装する",
                    "暗号化の動作を検証する"
                ],
                risks=["データ移行中の損失", "パフォーマンスへの影響"],
                prerequisites=["データのバックアップ", "暗号化キー管理戦略"],
                related_issues=["encryption-missing"],
                documentation_links=[
                    "https://docs.aws.amazon.com/kms/latest/developerguide/"
                ],
                estimated_duration="4-6週間"
            ))
        
        return actions
    
    def _generate_reliability_actions(self, score: int, start_id: int) -> List[ActionItem]:
        """信頼性関連のアクションを生成"""
        actions = []
        
        if score < 70:
            actions.append(ActionItem(
                id=f"REL-{start_id:03d}",
                title="マルチAZ構成の実装",
                description="単一AZに依存するリソースをマルチAZ構成に変更する",
                pillar="reliability",
                category="可用性向上",
                priority="medium",
                effort="中",
                current_state="単一AZでの運用",
                target_state="マルチAZ構成での高可用性運用",
                implementation_steps=[
                    "単一AZリソースを特定する",
                    "マルチAZ移行計画を策定する",
                    "段階的にリソースを複製する",
                    "ロードバランサーを設定する",
                    "フェイルオーバーテストを実施する"
                ],
                risks=["移行中のサービス停止", "コスト増加"],
                prerequisites=["現在のアーキテクチャの詳細分析", "移行テスト環境"],
                related_issues=["single-az-dependency"],
                documentation_links=[
                    "https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html"
                ],
                estimated_duration="3-4週間"
            ))
        
        return actions
    
    def _generate_performance_actions(self, score: int, start_id: int) -> List[ActionItem]:
        """パフォーマンス関連のアクションを生成"""
        actions = []
        
        if score < 70:
            actions.append(ActionItem(
                id=f"PERF-{start_id:03d}",
                title="Auto Scalingの最適化",
                description="Auto Scalingポリシーを見直し、パフォーマンス要件に最適化する",
                pillar="performance",
                category="スケーリング最適化",
                priority="medium",
                effort="中",
                current_state="基本的なAuto Scaling設定",
                target_state="最適化されたAuto Scaling設定",
                implementation_steps=[
                    "現在のスケーリングパターンを分析する",
                    "パフォーマンスメトリクスを収集する",
                    "最適なスケーリングポリシーを設計する",
                    "段階的にポリシーを適用する",
                    "パフォーマンスを監視・調整する"
                ],
                risks=["スケーリング遅延", "コスト増加"],
                prerequisites=["詳細なパフォーマンス分析", "監視体制の確立"],
                related_issues=["scaling-suboptimal"],
                documentation_links=[
                    "https://docs.aws.amazon.com/autoscaling/ec2/userguide/"
                ],
                estimated_duration="2-3週間"
            ))
        
        return actions
    
    def _generate_cost_actions(self, score: int, start_id: int) -> List[ActionItem]:
        """コスト最適化関連のアクションを生成"""
        actions = []
        
        if score < 70:
            actions.append(ActionItem(
                id=f"COST-{start_id:03d}",
                title="未使用リソースの削除",
                description="使用されていないリソースを特定し、削除してコストを削減する",
                pillar="cost",
                category="リソース最適化",
                priority="low",
                effort="小",
                current_state="未使用リソースが存在",
                target_state="必要なリソースのみが稼働",
                implementation_steps=[
                    "リソース使用状況を分析する",
                    "未使用リソースを特定する",
                    "削除対象リソースを確認する",
                    "段階的にリソースを削除する",
                    "コスト削減効果を測定する"
                ],
                risks=["必要なリソースの誤削除"],
                prerequisites=["リソース使用状況の詳細分析"],
                related_issues=["unused-resources"],
                documentation_links=[
                    "https://docs.aws.amazon.com/cost-management/"
                ],
                estimated_duration="1-2週間"
            ))
        
        return actions
    
    def _generate_operational_actions(self, score: int, start_id: int) -> List[ActionItem]:
        """運用上の優秀性関連のアクションを生成"""
        actions = []
        
        if score < 70:
            actions.append(ActionItem(
                id=f"OPS-{start_id:03d}",
                title="監視・ログ体制の強化",
                description="包括的な監視とログ収集体制を構築する",
                pillar="operational",
                category="監視強化",
                priority="medium",
                effort="中",
                current_state="基本的な監視のみ",
                target_state="包括的な監視・ログ体制",
                implementation_steps=[
                    "監視要件を定義する",
                    "CloudWatchメトリクスを設定する",
                    "ログ収集を設定する",
                    "アラートを設定する",
                    "ダッシュボードを作成する"
                ],
                risks=["監視コストの増加", "アラート疲れ"],
                prerequisites=["監視戦略の策定"],
                related_issues=["monitoring-insufficient"],
                documentation_links=[
                    "https://docs.aws.amazon.com/cloudwatch/"
                ],
                estimated_duration="2-3週間"
            ))
        
        return actions
    
    def _generate_sustainability_actions(self, score: int, start_id: int) -> List[ActionItem]:
        """持続可能性関連のアクションを生成"""
        actions = []
        
        if score < 70:
            actions.append(ActionItem(
                id=f"SUS-{start_id:03d}",
                title="リソース効率の最適化",
                description="リソース使用効率を向上させ、環境負荷を削減する",
                pillar="sustainability",
                category="効率最適化",
                priority="low",
                effort="中",
                current_state="標準的なリソース使用",
                target_state="最適化されたリソース使用",
                implementation_steps=[
                    "リソース使用効率を分析する",
                    "最適化機会を特定する",
                    "効率的なインスタンスタイプに変更する",
                    "使用パターンを最適化する",
                    "効果を測定する"
                ],
                risks=["パフォーマンスへの影響"],
                prerequisites=["詳細な使用パターン分析"],
                related_issues=["resource-inefficiency"],
                documentation_links=[
                    "https://docs.aws.amazon.com/wellarchitected/latest/sustainability-pillar/"
                ],
                estimated_duration="3-4週間"
            ))
        
        return actions
    
    def _generate_fix_steps(self, violation: Dict[str, Any]) -> List[str]:
        """違反修正手順を生成"""
        return [
            "問題の詳細を確認する",
            "修正方法を調査する",
            "テスト環境で修正を検証する",
            "本番環境に修正を適用する",
            "修正結果を確認する"
        ]
    
    def _generate_cdk_nag_fix_steps(self, violation: Dict[str, Any]) -> List[str]:
        """CDK Nag違反修正手順を生成"""
        rule = violation.get('rule', '')
        
        if 'IAM' in rule:
            return [
                "CDK Nagルールの詳細を確認する",
                "IAMポリシーを見直す",
                "最小権限の原則を適用する",
                "CDKコードを更新する",
                "cdk synth でテンプレートを確認する",
                "cdk deploy で変更を適用する"
            ]
        else:
            return [
                "CDK Nagルールの詳細を確認する",
                "推奨される設定を調査する",
                "CDKコードを更新する",
                "cdk synth でテンプレートを確認する",
                "cdk deploy で変更を適用する"
            ]
    
    def _get_documentation_links(self, pillar: str) -> List[str]:
        """ドキュメントリンクを取得"""
        links_map = {
            'security': [
                "https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/",
                "https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html"
            ],
            'reliability': [
                "https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/"
            ],
            'performance': [
                "https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/"
            ],
            'cost': [
                "https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/"
            ],
            'operational': [
                "https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/"
            ],
            'sustainability': [
                "https://docs.aws.amazon.com/wellarchitected/latest/sustainability-pillar/"
            ]
        }
        return links_map.get(pillar, [])
    
    def _is_immediate_action(self, action: ActionItem) -> bool:
        """即座に実行すべきアクションかどうか判定"""
        return action.priority == "high" and action.effort in ["小", "中"]
    
    def _is_short_term_action(self, action: ActionItem) -> bool:
        """短期アクションかどうか判定"""
        return (action.priority in ["high", "medium"] and action.effort == "中") or \
               (action.priority == "medium" and action.effort == "小")
    
    def _is_long_term_action(self, action: ActionItem) -> bool:
        """長期アクションかどうか判定"""
        return action.effort == "大" or \
               (action.priority == "low" and action.effort in ["中", "大"])
    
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
    
    def _estimate_total_effort(self, actions: List[ActionItem]) -> str:
        """総工数を見積もり"""
        effort_scores = {"小": 1, "中": 3, "大": 9}
        total_score = sum(effort_scores.get(action.effort, 3) for action in actions)
        
        if total_score <= 10:
            return "小"
        elif total_score <= 30:
            return "中"
        else:
            return "大"
```
## テンプレート管理サービス

### TemplateManager
Markdownテンプレート管理を担当
```python
class TemplateManager:
    """テンプレート管理サービス"""
    
    def __init__(self, template_dir: str = "./templates"):
        self.template_dir = template_dir
        self.logger = logging.getLogger(__name__)
        self._templates_cache = {}
    
    def get_template(self, template_name: str) -> ReportTemplate:
        """テンプレートを取得"""
        try:
            # キャッシュから取得を試行
            if template_name in self._templates_cache:
                return self._templates_cache[template_name]
            
            # ファイルから読み込み
            template_path = os.path.join(self.template_dir, f"{template_name}.md")
            
            if os.path.exists(template_path):
                template = self._load_template_from_file(template_path)
            else:
                # デフォルトテンプレートを使用
                template = self._get_default_template(template_name)
            
            # キャッシュに保存
            self._templates_cache[template_name] = template
            
            return template
            
        except Exception as e:
            self.logger.error(f"テンプレート取得エラー ({template_name}): {str(e)}")
            raise
    
    def _load_template_from_file(self, template_path: str) -> ReportTemplate:
        """ファイルからテンプレートを読み込み"""
        with open(template_path, 'r', encoding='utf-8') as f:
            content = f.read()
        
        # フロントマターを解析（簡易実装）
        variables = {}
        required_variables = []
        
        if content.startswith('---'):
            parts = content.split('---', 2)
            if len(parts) >= 3:
                # フロントマター部分を解析
                frontmatter = parts[1].strip()
                content = parts[2].strip()
                
                for line in frontmatter.split('\n'):
                    if ':' in line:
                        key, value = line.split(':', 1)
                        key = key.strip()
                        value = value.strip()
                        
                        if key == 'required_variables':
                            required_variables = [v.strip() for v in value.split(',')]
                        else:
                            variables[key] = value
        
        return ReportTemplate(
            template_name=os.path.basename(template_path).replace('.md', ''),
            template_version=variables.get('version', '1.0'),
            template_content=content,
            variables=variables,
            required_variables=required_variables,
            created_date=datetime.now()
        )
    
    def _get_default_template(self, template_name: str) -> ReportTemplate:
        """デフォルトテンプレートを取得"""
        if template_name == 'main_report':
            return self._get_main_report_template()
        elif template_name == 'executive_summary':
            return self._get_executive_summary_template()
        elif template_name == 'action_plan':
            return self._get_action_plan_template()
        else:
            raise ValueError(f"未知のテンプレート名: {template_name}")
    
    def _get_main_report_template(self) -> ReportTemplate:
        """メインレポートのデフォルトテンプレート"""
        content = """# {{report_title}}

## プロジェクト概要

| 項目 | 内容 |
|------|------|
| プロジェクト名 | {{project_name}} |
| 分析日時 | {{analysis_date}} |
| 分析時間 | {{analysis_duration}} |
| 総合スコア | **{{overall_score}}点 ({{grade}})** |
| 発見された問題 | {{total_issues}}件 (高優先度: {{high_priority_issues}}件) |

---

{{executive_summary}}

{{detailed_findings}}

{{action_plan}}

{{technical_appendix}}

---

*このレポートは {{organization_name}} により {{generation_date}} に生成されました。*

*AWS Well-Architected Framework に基づく分析結果です。*
"""
        
        return ReportTemplate(
            template_name='main_report',
            template_version='1.0',
            template_content=content,
            variables={},
            required_variables=[
                'report_title', 'project_name', 'analysis_date', 'analysis_duration',
                'overall_score', 'grade', 'total_issues', 'high_priority_issues',
                'executive_summary', 'detailed_findings', 'action_plan', 
                'technical_appendix', 'organization_name', 'generation_date'
            ],
            created_date=datetime.now()
        )
    
    def _get_executive_summary_template(self) -> ReportTemplate:
        """エグゼクティブサマリーのデフォルトテンプレート"""
        content = """## エグゼクティブサマリー

### 概要
{{overall_assessment}}

### 主要な発見事項
{{key_findings}}

### スコア詳細

| 柱 | スコア | 評価 |
|---|------|------|
{{pillar_scores_table}}

{{critical_issues_section}}

{{immediate_actions_section}}
"""
        
        return ReportTemplate(
            template_name='executive_summary',
            template_version='1.0',
            template_content=content,
            variables={},
            required_variables=[
                'overall_assessment', 'key_findings', 'pillar_scores_table',
                'critical_issues_section', 'immediate_actions_section'
            ],
            created_date=datetime.now()
        )
    
    def _get_action_plan_template(self) -> ReportTemplate:
        """アクションプランのデフォルトテンプレート"""
        content = """## 改善アクションプラン

### プラン概要

**総アクション数**: {{total_actions}}件  
**即座に実行**: {{immediate_count}}件  
**短期実行**: {{short_term_count}}件  
**長期実行**: {{long_term_count}}件  
**見積もり工数**: {{estimated_effort}}

### 次に実行すべきアクション

{{next_actions}}

### 実装ロードマップ

{{implementation_phases}}
"""
        
        return ReportTemplate(
            template_name='action_plan',
            template_version='1.0',
            template_content=content,
            variables={},
            required_variables=[
                'total_actions', 'immediate_count', 'short_term_count', 
                'long_term_count', 'estimated_effort', 'next_actions', 
                'implementation_phases'
            ],
            created_date=datetime.now()
        )
    
    def render_template(self, template_name: str, variables: Dict[str, Any]) -> str:
        """テンプレートをレンダリング"""
        template = self.get_template(template_name)
        return template.render(variables)
    
    def validate_template_variables(self, template_name: str, 
                                  variables: Dict[str, Any]) -> List[str]:
        """テンプレート変数の妥当性をチェック"""
        template = self.get_template(template_name)
        return template.validate_variables(variables)
    
    def clear_cache(self):
        """テンプレートキャッシュをクリア"""
        self._templates_cache.clear()
        self.logger.info("テンプレートキャッシュをクリアしました")
```

## ファイル出力サービス

### FileExporter
レポートファイル出力を担当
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
            
            # 完全なファイルパスを構築
            file_path = os.path.join(self.config.output_path, filename)
            
            # ファイルサイズをチェック
            content_size_mb = len(report_content.encode('utf-8')) / (1024 * 1024)
            if content_size_mb > self.config.max_file_size_mb:
                raise ValueError(f"レポートサイズが上限を超えています: {content_size_mb:.1f}MB > {self.config.max_file_size_mb}MB")
            
            # ファイルに書き込み
            with open(file_path, 'w', encoding='utf-8') as f:
                f.write(report_content)
            
            self.logger.info(f"レポートを出力しました: {file_path}")
            return file_path
            
        except Exception as e:
            self.logger.error(f"ファイル出力エラー: {str(e)}")
            raise
    
    def export_action_plan_csv(self, action_plan: ActionPlan, report_data: ReportData) -> str:
        """アクションプランをCSVファイルに出力"""
        try:
            # CSVファイル名を生成
            timestamp_str = report_data.analysis_timestamp.strftime("%Y%m%d_%H%M%S")
            csv_filename = f"{report_data.project_name}_action_plan_{timestamp_str}.csv"
            csv_path = os.path.join(self.config.output_path, csv_filename)
            
            # CSVデータを準備
            csv_data = []
            csv_data.append([
                "ID", "タイトル", "説明", "柱", "カテゴリ", "優先度", "工数", 
                "期間", "現在の状態", "目標状態", "リスク数", "前提条件数"
            ])
            
            all_actions = (action_plan.immediate_actions + 
                          action_plan.short_term_actions + 
                          action_plan.long_term_actions)
            
            for action in all_actions:
                csv_data.append([
                    action.id,
                    action.title,
                    action.description,
                    action.pillar,
                    action.category,
                    action.priority,
                    action.effort,
                    action.estimated_duration,
                    action.current_state,
                    action.target_state,
                    len(action.risks),
                    len(action.prerequisites)
                ])
            
            # CSVファイルに書き込み
            import csv
            with open(csv_path, 'w', newline='', encoding='utf-8') as f:
                writer = csv.writer(f)
                writer.writerows(csv_data)
            
            self.logger.info(f"アクションプランCSVを出力しました: {csv_path}")
            return csv_path
            
        except Exception as e:
            self.logger.error(f"CSV出力エラー: {str(e)}")
            raise
    
    def export_summary_json(self, report_data: ReportData) -> str:
        """サマリー情報をJSONファイルに出力"""
        try:
            # JSONファイル名を生成
            timestamp_str = report_data.analysis_timestamp.strftime("%Y%m%d_%H%M%S")
            json_filename = f"{report_data.project_name}_summary_{timestamp_str}.json"
            json_path = os.path.join(self.config.output_path, json_filename)
            
            # JSONデータを準備
            summary_data = {
                "project_info": report_data.get_project_summary(),
                "score_summary": report_data.get_score_summary(),
                "pillar_scores": report_data.pillar_scores,
                "statistics": {
                    "total_issues": report_data.total_issues,
                    "high_priority_issues": report_data.high_priority_issues,
                    "total_recommendations": report_data.total_recommendations
                },
                "metadata": {
                    "report_version": report_data.report_version,
                    "generated_by": report_data.generated_by,
                    "generation_timestamp": report_data.analysis_timestamp.isoformat()
                }
            }
            
            # JSONファイルに書き込み
            import json
            with open(json_path, 'w', encoding='utf-8') as f:
                json.dump(summary_data, f, ensure_ascii=False, indent=2)
            
            self.logger.info(f"サマリーJSONを出力しました: {json_path}")
            return json_path
            
        except Exception as e:
            self.logger.error(f"JSON出力エラー: {str(e)}")
            raise
    
    def validate_output_path(self) -> bool:
        """出力パスの妥当性をチェック"""
        try:
            # ディレクトリが存在するか、作成可能かチェック
            os.makedirs(self.config.output_path, exist_ok=True)
            
            # 書き込み権限をチェック
            test_file = os.path.join(self.config.output_path, '.write_test')
            with open(test_file, 'w') as f:
                f.write('test')
            os.remove(test_file)
            
            return True
            
        except Exception as e:
            self.logger.error(f"出力パス検証エラー: {str(e)}")
            return False
    
    def get_output_file_info(self, file_path: str) -> Dict[str, Any]:
        """出力ファイルの情報を取得"""
        try:
            stat = os.stat(file_path)
            
            return {
                "file_path": file_path,
                "file_name": os.path.basename(file_path),
                "file_size_bytes": stat.st_size,
                "file_size_mb": stat.st_size / (1024 * 1024),
                "created_time": datetime.fromtimestamp(stat.st_ctime),
                "modified_time": datetime.fromtimestamp(stat.st_mtime),
                "is_readable": os.access(file_path, os.R_OK),
                "is_writable": os.access(file_path, os.W_OK)
            }
            
        except Exception as e:
            self.logger.error(f"ファイル情報取得エラー: {str(e)}")
            return {}
```

## 統合サービス

### ReportOrchestrator
レポート生成全体を統合制御
```python
class ReportOrchestrator:
    """レポート生成統合サービス"""
    
    def __init__(self, config: ReportConfiguration):
        self.config = config
        self.logger = logging.getLogger(__name__)
        
        # サービスインスタンスを初期化
        self.markdown_generator = MarkdownReportGenerator(config)
        self.summary_generator = SummaryGenerator()
        self.pillar_generator = PillarSectionGenerator()
        self.action_plan_generator = ActionPlanGenerator()
        self.template_manager = TemplateManager()
        self.file_exporter = FileExporter(config)
    
    def generate_complete_report(self, report_data: ReportData) -> Dict[str, str]:
        """完全なレポートを生成"""
        try:
            start_time = time.time()
            
            # タイムアウト設定
            signal.signal(signal.SIGALRM, self._timeout_handler)
            signal.alarm(self.config.generation_timeout_seconds)
            
            try:
                self.logger.info(f"レポート生成開始: {report_data.project_name}")
                
                # 出力パスの検証
                if not self.file_exporter.validate_output_path():
                    raise RuntimeError("出力パスが無効です")
                
                # メインレポートを生成
                main_report = self.markdown_generator.generate_report(report_data)
                
                # メインレポートを出力
                main_report_path = self.file_exporter.export_report(main_report, report_data)
                
                # 追加ファイルを生成
                additional_files = {}
                
                # アクションプランCSVを生成
                if self.config.include_action_plan:
                    action_plan = self.action_plan_generator.generate_action_plan(report_data)
                    csv_path = self.file_exporter.export_action_plan_csv(action_plan, report_data)
                    additional_files['action_plan_csv'] = csv_path
                
                # サマリーJSONを生成
                json_path = self.file_exporter.export_summary_json(report_data)
                additional_files['summary_json'] = json_path
                
                # 生成時間を計算
                generation_time = time.time() - start_time
                
                self.logger.info(f"レポート生成完了: {generation_time:.2f}秒")
                
                # 結果を返す
                result = {
                    'main_report': main_report_path,
                    'generation_time_seconds': generation_time,
                    'status': 'success'
                }
                result.update(additional_files)
                
                return result
                
            finally:
                signal.alarm(0)  # タイムアウトを解除
                
        except TimeoutError:
            self.logger.error("レポート生成がタイムアウトしました")
            raise
        except Exception as e:
            self.logger.error(f"レポート生成エラー: {str(e)}")
            raise
    
    def generate_quick_summary(self, report_data: ReportData) -> str:
        """クイックサマリーを生成"""
        try:
            self.logger.info("クイックサマリー生成開始")
            
            # エグゼクティブサマリーのみを生成
            executive_summary = self.summary_generator.generate_summary(report_data)
            
            # 簡易Markdownを生成
            summary_markdown = f"""# {report_data.project_name} - クイックサマリー

## 総合評価
**スコア**: {executive_summary.overall_score}点 ({executive_summary.grade})

## 概要
{executive_summary.overall_assessment}

## 主要な発見事項
"""
            
            for i, finding in enumerate(executive_summary.key_findings, 1):
                summary_markdown += f"{i}. {finding}\n"
            
            if executive_summary.immediate_actions:
                summary_markdown += "\n## 即座に対応すべき項目\n"
                for action in executive_summary.immediate_actions:
                    summary_markdown += f"- 🔥 {action}\n"
            
            self.logger.info("クイックサマリー生成完了")
            return summary_markdown
            
        except Exception as e:
            self.logger.error(f"クイックサマリー生成エラー: {str(e)}")
            raise
    
    def validate_report_data(self, report_data: ReportData) -> List[str]:
        """レポートデータの妥当性をチェック"""
        errors = []
        
        # 必須フィールドのチェック
        if not report_data.project_name.strip():
            errors.append("プロジェクト名が設定されていません")
        
        if not report_data.project_path.strip():
            errors.append("プロジェクトパスが設定されていません")
        
        if report_data.overall_score < 0 or report_data.overall_score > 100:
            errors.append("総合スコアが範囲外です (0-100)")
        
        # 柱スコアのチェック
        for pillar, score in report_data.pillar_scores.items():
            if score < 0 or score > 100:
                errors.append(f"柱スコアが範囲外です ({pillar}: {score})")
        
        # 評価結果データのチェック
        if not report_data.evaluation_result:
            errors.append("評価結果データが空です")
        
        return errors
    
    def get_generation_status(self) -> Dict[str, Any]:
        """生成ステータスを取得"""
        return {
            "config": {
                "output_format": self.config.output_format,
                "output_path": self.config.output_path,
                "timeout_seconds": self.config.generation_timeout_seconds,
                "max_file_size_mb": self.config.max_file_size_mb
            },
            "services": {
                "markdown_generator": "ready",
                "summary_generator": "ready",
                "pillar_generator": "ready",
                "action_plan_generator": "ready",
                "template_manager": "ready",
                "file_exporter": "ready"
            },
            "output_path_valid": self.file_exporter.validate_output_path()
        }
    
    def _timeout_handler(self, signum, frame):
        """タイムアウトハンドラー"""
        raise TimeoutError("レポート生成がタイムアウトしました")
    
    def cleanup_old_reports(self, days_to_keep: int = 30) -> int:
        """古いレポートファイルをクリーンアップ"""
        try:
            cleanup_count = 0
            cutoff_time = time.time() - (days_to_keep * 24 * 60 * 60)
            
            for filename in os.listdir(self.config.output_path):
                file_path = os.path.join(self.config.output_path, filename)
                
                if os.path.isfile(file_path):
                    file_mtime = os.path.getmtime(file_path)
                    
                    if file_mtime < cutoff_time:
                        os.remove(file_path)
                        cleanup_count += 1
                        self.logger.info(f"古いレポートファイルを削除: {filename}")
            
            self.logger.info(f"クリーンアップ完了: {cleanup_count}ファイル削除")
            return cleanup_count
            
        except Exception as e:
            self.logger.error(f"クリーンアップエラー: {str(e)}")
            return 0
```

---
*作成日: 2025年12月13日*
*Unit4 - ステップ5-8: アクションプラン生成・テンプレート管理・ファイル出力・統合サービス設計*