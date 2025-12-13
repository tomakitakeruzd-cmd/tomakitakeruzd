# Unit4: 拡張機能設計と設計検証

## ステップ9: 拡張機能設計

### 新しい出力形式追加のための拡張ポイント

#### OutputFormatInterface
新しい出力形式を追加するためのインターフェース
```python
from abc import ABC, abstractmethod

class OutputFormatInterface(ABC):
    """出力形式インターフェース"""
    
    @abstractmethod
    def get_format_name(self) -> str:
        """出力形式名を取得"""
        pass
    
    @abstractmethod
    def get_file_extension(self) -> str:
        """ファイル拡張子を取得"""
        pass
    
    @abstractmethod
    def convert_content(self, markdown_content: str, report_data: ReportData) -> str:
        """Markdownコンテンツを指定形式に変換"""
        pass
    
    @abstractmethod
    def validate_content(self, content: str) -> List[str]:
        """コンテンツの妥当性をチェック"""
        pass
```

#### HTMLOutputFormat
HTML出力形式の実装例
```python
class HTMLOutputFormat(OutputFormatInterface):
    """HTML出力形式"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
    
    def get_format_name(self) -> str:
        return "html"
    
    def get_file_extension(self) -> str:
        return ".html"
    
    def convert_content(self, markdown_content: str, report_data: ReportData) -> str:
        """MarkdownをHTMLに変換"""
        try:
            import markdown
            
            # Markdownを拡張機能付きでHTMLに変換
            md = markdown.Markdown(extensions=[
                'tables',
                'fenced_code',
                'toc'
            ])
            
            html_body = md.convert(markdown_content)
            
            # HTMLテンプレートに埋め込み
            html_template = self._get_html_template()
            
            full_html = html_template.format(
                title=f"{report_data.project_name} - AWS Well-Architected レポート",
                body=html_body,
                project_name=report_data.project_name,
                generation_date=report_data.analysis_timestamp.strftime("%Y年%m月%d日")
            )
            
            return full_html
            
        except Exception as e:
            self.logger.error(f"HTML変換エラー: {str(e)}")
            raise
    
    def validate_content(self, content: str) -> List[str]:
        """HTMLコンテンツの妥当性をチェック"""
        errors = []
        
        # 基本的なHTMLタグの存在チェック
        if '<html>' not in content:
            errors.append("HTMLタグが見つかりません")
        
        if '<body>' not in content:
            errors.append("BODYタグが見つかりません")
        
        return errors
    
    def _get_html_template(self) -> str:
        """HTMLテンプレートを取得"""
        return """<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{title}</title>
    <style>
        body {{ font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin: 40px; }}
        h1, h2, h3 {{ color: #232F3E; }}
        table {{ border-collapse: collapse; width: 100%; margin: 20px 0; }}
        th, td {{ border: 1px solid #ddd; padding: 12px; text-align: left; }}
        th {{ background-color: #f2f2f2; }}
        .score-high {{ color: #28a745; font-weight: bold; }}
        .score-medium {{ color: #ffc107; font-weight: bold; }}
        .score-low {{ color: #dc3545; font-weight: bold; }}
    </style>
</head>
<body>
    {body}
    <hr>
    <footer>
        <p><em>このレポートは {generation_date} に生成されました。</em></p>
    </footer>
</body>
</html>"""
```

#### PDFOutputFormat
PDF出力形式の実装例
```python
class PDFOutputFormat(OutputFormatInterface):
    """PDF出力形式"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
    
    def get_format_name(self) -> str:
        return "pdf"
    
    def get_file_extension(self) -> str:
        return ".pdf"
    
    def convert_content(self, markdown_content: str, report_data: ReportData) -> bytes:
        """MarkdownをPDFに変換"""
        try:
            # まずHTMLに変換
            html_format = HTMLOutputFormat()
            html_content = html_format.convert_content(markdown_content, report_data)
            
            # HTMLをPDFに変換（weasyprint使用）
            import weasyprint
            
            pdf_bytes = weasyprint.HTML(string=html_content).write_pdf()
            
            return pdf_bytes
            
        except Exception as e:
            self.logger.error(f"PDF変換エラー: {str(e)}")
            raise
    
    def validate_content(self, content: bytes) -> List[str]:
        """PDFコンテンツの妥当性をチェック"""
        errors = []
        
        # PDFヘッダーの確認
        if not content.startswith(b'%PDF-'):
            errors.append("有効なPDFファイルではありません")
        
        # ファイルサイズの確認
        if len(content) < 1000:  # 1KB未満
            errors.append("PDFファイルが小さすぎます")
        
        return errors
```

#### OutputFormatRegistry
出力形式の登録・管理
```python
class OutputFormatRegistry:
    """出力形式レジストリ"""
    
    def __init__(self):
        self._formats = {}
        self.logger = logging.getLogger(__name__)
        
        # デフォルト形式を登録
        self.register_format(HTMLOutputFormat())
        self.register_format(PDFOutputFormat())
    
    def register_format(self, format_impl: OutputFormatInterface):
        """新しい出力形式を登録"""
        format_name = format_impl.get_format_name()
        self._formats[format_name] = format_impl
        self.logger.info(f"出力形式を登録: {format_name}")
    
    def get_format(self, format_name: str) -> OutputFormatInterface:
        """出力形式を取得"""
        if format_name not in self._formats:
            raise ValueError(f"未知の出力形式: {format_name}")
        
        return self._formats[format_name]
    
    def get_available_formats(self) -> List[str]:
        """利用可能な出力形式一覧を取得"""
        return list(self._formats.keys())
    
    def is_format_supported(self, format_name: str) -> bool:
        """出力形式がサポートされているかチェック"""
        return format_name in self._formats
```

### カスタムテンプレート対応のための拡張ポイント

#### TemplateLoaderInterface
カスタムテンプレートローダーのインターフェース
```python
class TemplateLoaderInterface(ABC):
    """テンプレートローダーインターフェース"""
    
    @abstractmethod
    def load_template(self, template_name: str) -> ReportTemplate:
        """テンプレートを読み込み"""
        pass
    
    @abstractmethod
    def list_templates(self) -> List[str]:
        """利用可能なテンプレート一覧を取得"""
        pass
    
    @abstractmethod
    def validate_template(self, template: ReportTemplate) -> List[str]:
        """テンプレートの妥当性をチェック"""
        pass
```

#### FileSystemTemplateLoader
ファイルシステムからのテンプレート読み込み
```python
class FileSystemTemplateLoader(TemplateLoaderInterface):
    """ファイルシステムテンプレートローダー"""
    
    def __init__(self, template_directory: str):
        self.template_directory = template_directory
        self.logger = logging.getLogger(__name__)
    
    def load_template(self, template_name: str) -> ReportTemplate:
        """ファイルからテンプレートを読み込み"""
        template_path = os.path.join(self.template_directory, f"{template_name}.md")
        
        if not os.path.exists(template_path):
            raise FileNotFoundError(f"テンプレートファイルが見つかりません: {template_path}")
        
        return self._parse_template_file(template_path)
    
    def list_templates(self) -> List[str]:
        """ディレクトリ内のテンプレート一覧を取得"""
        templates = []
        
        if os.path.exists(self.template_directory):
            for filename in os.listdir(self.template_directory):
                if filename.endswith('.md'):
                    template_name = filename[:-3]  # .md を除去
                    templates.append(template_name)
        
        return templates
    
    def validate_template(self, template: ReportTemplate) -> List[str]:
        """テンプレートの妥当性をチェック"""
        errors = []
        
        # 必須変数の存在チェック
        content = template.template_content
        for required_var in template.required_variables:
            placeholder = f"{{{{{required_var}}}}}"
            if placeholder not in content:
                errors.append(f"必須変数が見つかりません: {required_var}")
        
        return errors
    
    def _parse_template_file(self, file_path: str) -> ReportTemplate:
        """テンプレートファイルを解析"""
        # 実装は TemplateManager._load_template_from_file と同様
        pass
```

#### RemoteTemplateLoader
リモートからのテンプレート読み込み
```python
class RemoteTemplateLoader(TemplateLoaderInterface):
    """リモートテンプレートローダー"""
    
    def __init__(self, base_url: str, auth_token: str = None):
        self.base_url = base_url
        self.auth_token = auth_token
        self.logger = logging.getLogger(__name__)
    
    def load_template(self, template_name: str) -> ReportTemplate:
        """リモートからテンプレートを読み込み"""
        import requests
        
        url = f"{self.base_url}/templates/{template_name}.md"
        headers = {}
        
        if self.auth_token:
            headers['Authorization'] = f"Bearer {self.auth_token}"
        
        try:
            response = requests.get(url, headers=headers, timeout=30)
            response.raise_for_status()
            
            return self._parse_template_content(template_name, response.text)
            
        except requests.RequestException as e:
            self.logger.error(f"リモートテンプレート取得エラー: {str(e)}")
            raise
    
    def list_templates(self) -> List[str]:
        """リモートのテンプレート一覧を取得"""
        import requests
        
        url = f"{self.base_url}/templates"
        headers = {}
        
        if self.auth_token:
            headers['Authorization'] = f"Bearer {self.auth_token}"
        
        try:
            response = requests.get(url, headers=headers, timeout=30)
            response.raise_for_status()
            
            return response.json().get('templates', [])
            
        except requests.RequestException as e:
            self.logger.error(f"テンプレート一覧取得エラー: {str(e)}")
            return []
    
    def validate_template(self, template: ReportTemplate) -> List[str]:
        """テンプレートの妥当性をチェック"""
        # FileSystemTemplateLoader と同様の実装
        pass
    
    def _parse_template_content(self, template_name: str, content: str) -> ReportTemplate:
        """テンプレートコンテンツを解析"""
        # 実装は TemplateManager._load_template_from_file と同様
        pass
```

#### ExtendedTemplateManager
拡張テンプレートマネージャー
```python
class ExtendedTemplateManager(TemplateManager):
    """拡張テンプレートマネージャー"""
    
    def __init__(self, template_dir: str = "./templates"):
        super().__init__(template_dir)
        self._loaders = []
        
        # デフォルトローダーを追加
        self.add_loader(FileSystemTemplateLoader(template_dir))
    
    def add_loader(self, loader: TemplateLoaderInterface):
        """テンプレートローダーを追加"""
        self._loaders.append(loader)
        self.logger.info(f"テンプレートローダーを追加: {type(loader).__name__}")
    
    def get_template(self, template_name: str) -> ReportTemplate:
        """複数のローダーからテンプレートを取得"""
        for loader in self._loaders:
            try:
                template = loader.load_template(template_name)
                
                # テンプレートの妥当性をチェック
                errors = loader.validate_template(template)
                if errors:
                    self.logger.warning(f"テンプレート検証エラー ({template_name}): {errors}")
                    continue
                
                return template
                
            except Exception as e:
                self.logger.debug(f"ローダー {type(loader).__name__} でテンプレート取得失敗: {str(e)}")
                continue
        
        # すべてのローダーで失敗した場合はデフォルトテンプレートを使用
        return self._get_default_template(template_name)
    
    def list_all_templates(self) -> Dict[str, List[str]]:
        """すべてのローダーからテンプレート一覧を取得"""
        all_templates = {}
        
        for loader in self._loaders:
            loader_name = type(loader).__name__
            try:
                templates = loader.list_templates()
                all_templates[loader_name] = templates
            except Exception as e:
                self.logger.error(f"テンプレート一覧取得エラー ({loader_name}): {str(e)}")
                all_templates[loader_name] = []
        
        return all_templates
```

## ステップ10: 設計検証

### ユーザーストーリーの受け入れ基準との整合性確認

#### US-011: 包括的Markdownレポート生成
**受け入れ基準**:
- [x] プロジェクト概要セクションの生成
- [x] エグゼクティブサマリーの生成
- [x] 各柱の詳細評価結果の生成
- [x] 問題と推奨事項の整理
- [x] 技術的付録の生成
- [x] 読みやすいMarkdown形式での出力

**実装確認**:
- ✅ `MarkdownReportGenerator.generate_report()` でフル機能実装
- ✅ `_generate_header()` でプロジェクト概要生成
- ✅ `_generate_executive_summary()` でサマリー生成
- ✅ `_generate_detailed_findings()` で柱別詳細生成
- ✅ `_generate_technical_appendix()` で技術付録生成
- ✅ Markdownテーブル、リスト、アイコンを使用した読みやすい形式

#### US-012: 改善アクションプラン生成
**受け入れ基準**:
- [x] 優先度別のアクション分類
- [x] 実装手順の詳細化
- [x] 実装ロードマップの生成
- [x] CSV形式での出力対応

**実装確認**:
- ✅ `ActionPlanGenerator.generate_action_plan()` で包括的なプラン生成
- ✅ 即座・短期・長期の3段階での優先度分類
- ✅ `ActionItem` クラスで詳細な実装手順を管理
- ✅ `generate_implementation_phases()` でロードマップ生成
- ✅ `FileExporter.export_action_plan_csv()` でCSV出力対応

### Unit2からの入力データ形式との整合性確認

#### 期待される入力データ形式
```python
# Unit2からの評価結果データ
evaluation_result = {
    "overall_score": 75,
    "pillar_scores": {
        "security": 70,
        "reliability": 80,
        "performance": 75,
        "cost": 85,
        "operational": 70,
        "sustainability": 65
    },
    "violations": {
        "summary": {
            "total": 15,
            "by_severity": {"high": 3, "medium": 7, "low": 5}
        },
        "prioritized_list": [
            {
                "id": "SEC-001",
                "title": "IAM権限過多",
                "description": "過度な権限を持つIAMロール",
                "severity": "high",
                "pillar": "security"
            }
        ]
    },
    "recommendations": {
        "high_priority_fixes": [
            {
                "id": "REC-001",
                "fix_suggestion": "IAM権限の最小化",
                "priority": "high"
            }
        ]
    },
    "security_details": {
        "domain_scores": {
            "iam": 60,
            "encryption": 80,
            "network": 70,
            "audit": 75
        },
        "issues": [
            {
                "id": "SEC-IAM-001",
                "title": "過度なIAM権限",
                "description": "最小権限の原則に違反",
                "severity": "high"
            }
        ],
        "recommendations": [
            {
                "id": "SEC-REC-001",
                "title": "IAM権限見直し",
                "description": "最小権限ポリシーの適用",
                "priority": "high"
            }
        ]
    }
}

# CDK Nag結果データ
cdk_nag_result = {
    "violations": {
        "summary": {
            "total": 8,
            "by_severity": {"error": 2, "warning": 6}
        },
        "all_violations": [
            {
                "rule": "AwsSolutions-IAM4",
                "message": "IAMユーザーにAWSマネージドポリシーが直接アタッチされています",
                "severity": "error",
                "resource": "MyUser"
            }
        ]
    }
}
```

**整合性確認**:
- ✅ `ReportData` クラスがUnit2の出力形式を完全にサポート
- ✅ `PillarSectionGenerator._extract_pillar_data()` で柱別データを適切に抽出
- ✅ `ActionPlanGenerator._generate_actions_from_high_priority_issues()` で違反データを処理
- ✅ `SummaryGenerator._extract_critical_issues()` で重要問題を抽出

### Unit5への出力インターフェース確認

#### Unit5が期待する出力形式
```python
# レポート生成結果
report_generation_result = {
    "status": "success",  # "success" | "error" | "timeout"
    "main_report": "/path/to/report.md",
    "additional_files": {
        "action_plan_csv": "/path/to/action_plan.csv",
        "summary_json": "/path/to/summary.json"
    },
    "generation_time_seconds": 45.2,
    "file_info": {
        "main_report_size_mb": 2.1,
        "total_files": 3
    },
    "errors": []  # エラーがある場合のメッセージ
}

# クイックサマリー結果
quick_summary_result = {
    "summary_markdown": "# プロジェクト名 - クイックサマリー\n...",
    "overall_score": 75,
    "grade": "良好 (B)",
    "key_findings": ["発見事項1", "発見事項2"],
    "immediate_actions": ["即座のアクション1"]
}
```

**インターフェース確認**:
- ✅ `ReportOrchestrator.generate_complete_report()` が期待される形式で結果を返却
- ✅ `ReportOrchestrator.generate_quick_summary()` でクイックサマリー対応
- ✅ エラーハンドリングとタイムアウト処理を実装
- ✅ ファイル情報とメタデータを適切に提供

### 設計品質の検証

#### アーキテクチャ原則の遵守
- ✅ **単一責任原則**: 各クラスが明確な責任を持つ
- ✅ **開放閉鎖原則**: 拡張ポイントを提供し、既存コードを変更せずに機能追加可能
- ✅ **依存性逆転原則**: インターフェースを使用した疎結合設計
- ✅ **関心の分離**: レポート生成、テンプレート管理、ファイル出力を分離

#### エラーハンドリングの妥当性
- ✅ 各サービスで適切な例外処理を実装
- ✅ ログ出力による問題の追跡可能性
- ✅ タイムアウト処理による無限待機の防止
- ✅ 入力データの妥当性チェック

#### パフォーマンス考慮事項
- ✅ テンプレートキャッシュによる処理高速化
- ✅ ファイルサイズ制限による メモリ使用量制御
- ✅ タイムアウト設定による処理時間制御
- ✅ 段階的なレポート生成による応答性向上

#### 拡張性の確保
- ✅ 新しい出力形式の追加が容易
- ✅ カスタムテンプレートの対応
- ✅ 新しい柱やメトリクスの追加に対応
- ✅ プラグイン的な機能拡張が可能

## 検証結果サマリー

### 完了した設計要素
1. ✅ 包括的なデータ構造設計
2. ✅ Markdownレポート生成サービス
3. ✅ エグゼクティブサマリー生成サービス
4. ✅ 柱別セクション生成サービス
5. ✅ アクションプラン生成サービス
6. ✅ テンプレート管理サービス
7. ✅ ファイル出力サービス
8. ✅ 統合制御サービス
9. ✅ 拡張機能設計
10. ✅ 設計検証

### 品質確認項目
- ✅ ユーザーストーリーの受け入れ基準を満たす
- ✅ Unit2からの入力データ形式に対応
- ✅ Unit5への出力インターフェースを提供
- ✅ 拡張性と保守性を考慮した設計
- ✅ 適切なエラーハンドリングとログ出力
- ✅ パフォーマンス要件（10分以内）を満たす設計

### 次のステップ
Unit4の設計が完了しました。次は実装フェーズに移行し、各サービスクラスの詳細実装を行います。

---
*作成日: 2025年12月13日*
*Unit4 - ステップ9-10: 拡張機能設計と設計検証*