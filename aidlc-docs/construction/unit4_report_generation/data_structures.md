# Unit4: データ構造設計

## 基本データクラス

### ReportData
レポート生成用の統合データクラス
```python
@dataclass
class ReportData:
    """レポート生成用の統合データ"""
    # プロジェクト基本情報
    project_name: str
    project_path: str
    analysis_timestamp: datetime
    analysis_duration_seconds: float
    
    # 評価結果データ
    evaluation_result: Dict[str, Any]  # Unit2からの評価結果
    cdk_nag_result: Dict[str, Any]     # Unit3からのCDK Nag結果
    
    # 統計サマリー
    overall_score: int
    pillar_scores: Dict[str, int]
    total_issues: int
    high_priority_issues: int
    total_recommendations: int
    
    # メタデータ
    report_version: str = "1.0"
    generated_by: str = "AIDLC"
    
    def get_project_summary(self) -> Dict[str, Any]:
        """プロジェクトサマリーを取得"""
        return {
            "name": self.project_name,
            "path": self.project_path,
            "analysis_date": self.analysis_timestamp.strftime("%Y年%m月%d日 %H:%M"),
            "analysis_duration": f"{self.analysis_duration_seconds:.1f}秒",
            "overall_score": self.overall_score,
            "total_issues": self.total_issues,
            "high_priority_issues": self.high_priority_issues
        }
    
    def get_score_summary(self) -> Dict[str, Any]:
        """スコアサマリーを取得"""
        return {
            "overall": self.overall_score,
            "pillars": self.pillar_scores,
            "grade": self._calculate_grade(self.overall_score)
        }
    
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

### ExecutiveSummary
エグゼクティブサマリー用データクラス
```python
@dataclass
class ExecutiveSummary:
    """エグゼクティブサマリー"""
    # 概要
    project_overview: str
    key_findings: List[str]
    overall_assessment: str
    
    # スコア情報
    overall_score: int
    grade: str
    pillar_scores: Dict[str, int]
    
    # 重要な指摘事項
    critical_issues: List[str]
    high_impact_recommendations: List[str]
    
    # 次のステップ
    immediate_actions: List[str]
    long_term_goals: List[str]
    
    def generate_key_findings(self, report_data: ReportData) -> List[str]:
        """主要な発見事項を生成"""
        findings = []
        
        # スコアベースの発見事項
        if report_data.overall_score >= 80:
            findings.append("全体的に良好なアーキテクチャ設計が確認されました")
        elif report_data.overall_score >= 60:
            findings.append("基本的な要件は満たしていますが、改善の余地があります")
        else:
            findings.append("重要な改善が必要な領域が複数確認されました")
        
        # 高優先度問題の発見事項
        if report_data.high_priority_issues > 0:
            findings.append(f"高優先度の問題が{report_data.high_priority_issues}件発見されました")
        
        # 柱別の発見事項
        for pillar, score in report_data.pillar_scores.items():
            if score < 60:
                pillar_name = self._get_pillar_japanese_name(pillar)
                findings.append(f"{pillar_name}の分野で大幅な改善が必要です")
        
        return findings
    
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

### PillarSection
各柱のセクション用データクラス
```python
@dataclass
class PillarSection:
    """Well-Architected柱のセクション"""
    pillar_name: str
    pillar_name_japanese: str
    score: int
    grade: str
    
    # 評価結果
    total_checks: int
    passed_checks: int
    failed_checks: int
    
    # 問題と推奨事項
    issues: List[Dict[str, Any]]
    recommendations: List[Dict[str, Any]]
    
    # セクション固有の詳細
    detailed_findings: Dict[str, Any]
    best_practices: List[str]
    
    def get_section_summary(self) -> Dict[str, Any]:
        """セクションサマリーを取得"""
        return {
            "name": self.pillar_name_japanese,
            "score": self.score,
            "grade": self.grade,
            "pass_rate": f"{(self.passed_checks / max(1, self.total_checks)) * 100:.1f}%",
            "issues_count": len(self.issues),
            "recommendations_count": len(self.recommendations)
        }
    
    def get_top_issues(self, limit: int = 5) -> List[Dict[str, Any]]:
        """上位の問題を取得"""
        # 重要度でソート
        sorted_issues = sorted(
            self.issues,
            key=lambda x: self._get_severity_order(x.get("severity", "low")),
            reverse=True
        )
        return sorted_issues[:limit]
    
    def _get_severity_order(self, severity: str) -> int:
        """重要度の順序を取得"""
        order_map = {"high": 3, "medium": 2, "low": 1}
        return order_map.get(severity.lower(), 0)
    
    def get_top_recommendations(self, limit: int = 3) -> List[Dict[str, Any]]:
        """上位の推奨事項を取得"""
        # 優先度でソート
        sorted_recommendations = sorted(
            self.recommendations,
            key=lambda x: self._get_priority_order(x.get("priority", "low")),
            reverse=True
        )
        return sorted_recommendations[:limit]
    
    def _get_priority_order(self, priority: str) -> int:
        """優先度の順序を取得"""
        order_map = {"high": 3, "medium": 2, "low": 1}
        return order_map.get(priority.lower(), 0)
```

### ActionPlan
改善アクションプラン用データクラス
```python
@dataclass
class ActionPlan:
    """改善アクションプラン"""
    plan_title: str
    plan_description: str
    total_actions: int
    
    # アクションアイテム
    immediate_actions: List['ActionItem']  # 即座に実行すべき
    short_term_actions: List['ActionItem']  # 1-3ヶ月以内
    long_term_actions: List['ActionItem']   # 3ヶ月以上
    
    # 実装ロードマップ
    phases: List[Dict[str, Any]]
    
    # メタデータ
    created_date: datetime
    estimated_total_effort: str  # "小", "中", "大"
    
    def get_plan_summary(self) -> Dict[str, Any]:
        """プランサマリーを取得"""
        return {
            "title": self.plan_title,
            "total_actions": self.total_actions,
            "immediate_count": len(self.immediate_actions),
            "short_term_count": len(self.short_term_actions),
            "long_term_count": len(self.long_term_actions),
            "estimated_effort": self.estimated_total_effort
        }
    
    def get_next_actions(self, limit: int = 5) -> List['ActionItem']:
        """次に実行すべきアクションを取得"""
        next_actions = []
        
        # 即座に実行すべきアクションを優先
        next_actions.extend(self.immediate_actions[:limit])
        
        # 不足分を短期アクションで補完
        remaining = limit - len(next_actions)
        if remaining > 0:
            next_actions.extend(self.short_term_actions[:remaining])
        
        return next_actions
    
    def generate_implementation_phases(self) -> List[Dict[str, Any]]:
        """実装フェーズを生成"""
        phases = []
        
        if self.immediate_actions:
            phases.append({
                "phase": "フェーズ1: 緊急対応",
                "duration": "1-2週間",
                "actions": [action.title for action in self.immediate_actions],
                "description": "セキュリティリスクや重大な問題への即座の対応"
            })
        
        if self.short_term_actions:
            phases.append({
                "phase": "フェーズ2: 短期改善",
                "duration": "1-3ヶ月",
                "actions": [action.title for action in self.short_term_actions],
                "description": "基本的な改善とベストプラクティスの適用"
            })
        
        if self.long_term_actions:
            phases.append({
                "phase": "フェーズ3: 長期最適化",
                "duration": "3ヶ月以上",
                "actions": [action.title for action in self.long_term_actions],
                "description": "アーキテクチャの最適化と高度な機能の実装"
            })
        
        return phases
```

### ActionItem
個別のアクションアイテム用データクラス
```python
@dataclass
class ActionItem:
    """個別のアクションアイテム"""
    id: str
    title: str
    description: str
    
    # 分類
    pillar: str  # 対象柱
    category: str  # カテゴリ
    priority: str  # "high", "medium", "low"
    effort: str  # "小", "中", "大"
    
    # 詳細情報
    current_state: str  # 現在の状態
    target_state: str   # 目標状態
    implementation_steps: List[str]  # 実装手順
    
    # リスクと注意点
    risks: List[str]
    prerequisites: List[str]  # 前提条件
    
    # 関連情報
    related_issues: List[str]  # 関連する問題ID
    documentation_links: List[str]  # 参考ドキュメント
    
    # メタデータ
    estimated_duration: str  # 見積もり期間
    assigned_team: str = ""  # 担当チーム
    
    def get_action_summary(self) -> Dict[str, Any]:
        """アクションサマリーを取得"""
        return {
            "id": self.id,
            "title": self.title,
            "pillar": self.pillar,
            "priority": self.priority,
            "effort": self.effort,
            "duration": self.estimated_duration,
            "steps_count": len(self.implementation_steps),
            "risks_count": len(self.risks)
        }
    
    def get_implementation_guide(self) -> Dict[str, Any]:
        """実装ガイドを取得"""
        return {
            "title": self.title,
            "description": self.description,
            "current_state": self.current_state,
            "target_state": self.target_state,
            "steps": self.implementation_steps,
            "prerequisites": self.prerequisites,
            "risks": self.risks,
            "documentation": self.documentation_links
        }
    
    def validate(self) -> List[str]:
        """アクションアイテムの妥当性をチェック"""
        errors = []
        
        if not self.title.strip():
            errors.append("タイトルが設定されていません")
        
        if not self.description.strip():
            errors.append("説明が設定されていません")
        
        if self.priority not in ["high", "medium", "low"]:
            errors.append("優先度が不正です")
        
        if self.effort not in ["小", "中", "大"]:
            errors.append("工数が不正です")
        
        if not self.implementation_steps:
            errors.append("実装手順が設定されていません")
        
        return errors
```

## テンプレート関連データクラス

### ReportTemplate
レポートテンプレート用データクラス
```python
@dataclass
class ReportTemplate:
    """レポートテンプレート"""
    template_name: str
    template_version: str
    template_content: str
    
    # テンプレート変数
    variables: Dict[str, str]
    required_variables: List[str]
    
    # メタデータ
    created_date: datetime
    language: str = "ja"
    encoding: str = "utf-8"
    
    def validate_variables(self, provided_variables: Dict[str, Any]) -> List[str]:
        """テンプレート変数の妥当性をチェック"""
        missing_variables = []
        
        for required_var in self.required_variables:
            if required_var not in provided_variables:
                missing_variables.append(required_var)
        
        return missing_variables
    
    def render(self, variables: Dict[str, Any]) -> str:
        """テンプレートをレンダリング"""
        # 必須変数のチェック
        missing = self.validate_variables(variables)
        if missing:
            raise ValueError(f"必須変数が不足しています: {', '.join(missing)}")
        
        # テンプレート変数の置換
        rendered_content = self.template_content
        
        for var_name, var_value in variables.items():
            placeholder = f"{{{{{var_name}}}}}"
            rendered_content = rendered_content.replace(placeholder, str(var_value))
        
        return rendered_content
```

### ReportConfiguration
レポート生成設定用データクラス
```python
@dataclass
class ReportConfiguration:
    """レポート生成設定"""
    # 出力設定
    output_format: str = "markdown"  # "markdown", "html", "pdf"
    output_path: str = "./reports"
    filename_template: str = "{project_name}_report_{timestamp}.md"
    
    # レポート内容設定
    include_executive_summary: bool = True
    include_detailed_findings: bool = True
    include_action_plan: bool = True
    include_technical_appendix: bool = True
    
    # 言語・地域設定
    language: str = "ja"
    timezone: str = "Asia/Tokyo"
    date_format: str = "%Y年%m月%d日"
    
    # パフォーマンス設定
    generation_timeout_seconds: int = 600  # 10分
    max_file_size_mb: int = 50
    
    # カスタマイズ設定
    custom_template_path: str = ""
    organization_name: str = ""
    report_title_prefix: str = "AWS Well-Architected レビュー結果"
    
    def get_output_filename(self, project_name: str, timestamp: datetime) -> str:
        """出力ファイル名を生成"""
        timestamp_str = timestamp.strftime("%Y%m%d_%H%M%S")
        
        return self.filename_template.format(
            project_name=project_name,
            timestamp=timestamp_str
        )
    
    def validate(self) -> List[str]:
        """設定の妥当性をチェック"""
        errors = []
        
        if self.generation_timeout_seconds <= 0:
            errors.append("生成タイムアウト時間は正の値である必要があります")
        
        if self.max_file_size_mb <= 0:
            errors.append("最大ファイルサイズは正の値である必要があります")
        
        if not self.output_path.strip():
            errors.append("出力パスが設定されていません")
        
        return errors
```

---
*作成日: 2025年12月13日*
*Unit4 - ステップ1: データ構造設計*