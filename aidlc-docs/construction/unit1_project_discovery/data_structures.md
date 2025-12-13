# Unit1: プロジェクト分析・発見エンジン - データ構造設計

## データクラス設計

### ProjectInfo データクラス
プロジェクト全体の基本情報を保持するメインデータクラス

```python
from dataclasses import dataclass
from typing import List, Optional, Dict
from enum import Enum
from pathlib import Path

@dataclass
class ProjectInfo:
    """CDKプロジェクトの基本情報"""
    project_path: Path
    project_type: str  # "cdk-typescript", "cdk-python", "cloudformation"
    files: List['ProjectFile']
    config_files: List[Path]
    total_files: int
    discovery_timestamp: str
    
    def get_files_by_type(self, file_type: str) -> List['ProjectFile']:
        """指定されたタイプのファイル一覧を取得"""
        return [f for f in self.files if f.file_type == file_type]
    
    def get_aws_services(self) -> List[str]:
        """プロジェクト全体で使用されているAWSサービス一覧を取得"""
        services = set()
        for file in self.files:
            services.update(file.aws_services)
        return sorted(list(services))
```

### ProjectFile データクラス
個別ファイルの詳細情報を保持

```python
@dataclass
class ProjectFile:
    """プロジェクト内の個別ファイル情報"""
    file_path: Path
    relative_path: Path
    file_type: str  # "stack", "construct", "app", "config", "test"
    language: str  # "typescript", "python", "yaml", "json"
    size_bytes: int
    
    # 解析結果
    imports: List[str]
    aws_services: List[str]
    class_definitions: List[str]
    method_definitions: List[str]
    
    # メタデータ
    last_modified: str
    analysis_timestamp: str
    
    def is_cdk_file(self) -> bool:
        """CDK関連ファイルかどうかを判定"""
        return self.file_type in ["stack", "construct", "app"]
    
    def get_complexity_score(self) -> int:
        """ファイルの複雑度スコアを算出"""
        return len(self.class_definitions) * 2 + len(self.method_definitions)
```

### StructureAnalysis データクラス
プロジェクト構造の分析結果を保持

```python
@dataclass
class StructureAnalysis:
    """プロジェクト構造分析結果"""
    scale: str  # "small", "medium", "large"
    aws_services: List[str]
    total_complexity: int
    
    # 規模指標
    total_files: int
    cdk_files: int
    total_lines: int
    
    # 構造指標
    stack_count: int
    construct_count: int
    service_diversity: int  # 使用サービス数
    
    # 品質指標
    test_coverage_estimated: float  # テストファイル比率から推定
    config_completeness: float  # 設定ファイルの充実度
    
    def get_scale_metrics(self) -> Dict[str, int]:
        """規模判定の詳細メトリクスを取得"""
        return {
            "files": self.total_files,
            "cdk_files": self.cdk_files,
            "lines": self.total_lines,
            "complexity": self.total_complexity
        }
```

### AnalysisStrategy データクラス
分析戦略と実行計画を保持

```python
@dataclass
class AnalysisStrategy:
    """Well-Architected分析戦略"""
    recommended_pillars: List[str]  # ["security", "reliability"]
    estimated_time_minutes: int
    processing_order: List[str]  # 処理順序
    
    # 戦略詳細
    priority_areas: List[str]  # 重点分析領域
    skip_areas: List[str]  # スキップ可能領域
    parallel_processing: bool  # 並列処理可能性
    
    # リソース要件
    memory_requirement_mb: int
    cpu_intensive: bool
    
    def get_execution_plan(self) -> Dict[str, any]:
        """実行計画の詳細を取得"""
        return {
            "pillars": self.recommended_pillars,
            "estimated_time": self.estimated_time_minutes,
            "order": self.processing_order,
            "parallel": self.parallel_processing,
            "resources": {
                "memory_mb": self.memory_requirement_mb,
                "cpu_intensive": self.cpu_intensive
            }
        }
```

## 補助的なEnum・定数

### プロジェクトタイプ定義
```python
class ProjectType(Enum):
    CDK_TYPESCRIPT = "cdk-typescript"
    CDK_PYTHON = "cdk-python"
    CLOUDFORMATION = "cloudformation"

class FileType(Enum):
    STACK = "stack"
    CONSTRUCT = "construct"
    APP = "app"
    CONFIG = "config"
    TEST = "test"
    UNKNOWN = "unknown"

class ProjectScale(Enum):
    SMALL = "small"      # < 50 files, < 10k lines
    MEDIUM = "medium"    # 50-200 files, 10k-50k lines
    LARGE = "large"      # > 200 files, > 50k lines
```

### AWS サービス識別用定数
```python
# メソッド定義から AWS サービスを識別するためのマッピング
AWS_SERVICE_PATTERNS = {
    "s3": ["S3", "Bucket", "s3."],
    "lambda": ["Lambda", "Function", "lambda."],
    "dynamodb": ["DynamoDB", "Table", "dynamodb."],
    "apigateway": ["ApiGateway", "RestApi", "apigateway."],
    "iam": ["IAM", "Role", "Policy", "iam."],
    "ec2": ["EC2", "Instance", "VPC", "ec2."],
    "rds": ["RDS", "Database", "rds."],
    "cloudformation": ["CloudFormation", "Stack", "cloudformation."]
}
```

## データ構造の設計原則

1. **不変性**: データクラスは基本的に不変（frozen=True は必要に応じて）
2. **型安全性**: 型ヒントを完全に指定
3. **拡張性**: 将来の機能追加に対応できる構造
4. **パフォーマンス**: 大規模プロジェクトでも効率的に処理可能
5. **テスタビリティ**: 単体テストが容易な構造

---
*作成日: 2025年12月13日*
*ステップ1完了: データ構造設計*