# Unit1: プロジェクト分析・発見エンジン - プロジェクト構造分析サービス設計

## StructureAnalyzer クラス設計

### クラス概要
プロジェクト全体の構造分析と規模判定を担当するサービス

```python
from typing import List, Dict, Set
import logging
from pathlib import Path

class StructureAnalyzer:
    """プロジェクト構造分析サービス"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
        
        # 規模判定の閾値
        self.scale_thresholds = {
            'small': {'files': 50, 'lines': 10000, 'complexity': 100},
            'medium': {'files': 200, 'lines': 50000, 'complexity': 500},
            'large': {'files': float('inf'), 'lines': float('inf'), 'complexity': float('inf')}
        }
    
    def analyze_structure(self, project_info: ProjectInfo) -> StructureAnalysis:
        """プロジェクト構造の包括的分析"""
        self.logger.info(f"Analyzing project structure: {project_info.project_path}")
        
        # 基本メトリクス計算
        metrics = self._calculate_basic_metrics(project_info)
        
        # 規模判定
        scale = self._determine_scale(metrics)
        
        # AWS サービス統合
        aws_services = self._consolidate_aws_services(project_info)
        
        # 構造指標計算
        structure_metrics = self._calculate_structure_metrics(project_info)
        
        # 品質指標計算
        quality_metrics = self._calculate_quality_metrics(project_info)
        
        return StructureAnalysis(
            scale=scale,
            aws_services=aws_services,
            total_complexity=metrics['complexity'],
            total_files=metrics['files'],
            cdk_files=metrics['cdk_files'],
            total_lines=metrics['lines'],
            stack_count=structure_metrics['stacks'],
            construct_count=structure_metrics['constructs'],
            service_diversity=len(aws_services),
            test_coverage_estimated=quality_metrics['test_coverage'],
            config_completeness=quality_metrics['config_completeness']
        )
    
    def _calculate_basic_metrics(self, project_info: ProjectInfo) -> Dict[str, int]:
        """基本メトリクスの計算"""
        total_files = len(project_info.files)
        cdk_files = len([f for f in project_info.files if f.is_cdk_file()])
        
        # 総行数の推定（ファイルサイズから）
        total_lines = sum(self._estimate_lines_from_size(f.size_bytes, f.language) 
                         for f in project_info.files)
        
        # 複雑度の計算
        total_complexity = sum(f.get_complexity_score() for f in project_info.files)
        
        return {
            'files': total_files,
            'cdk_files': cdk_files,
            'lines': total_lines,
            'complexity': total_complexity
        }
    
    def _estimate_lines_from_size(self, size_bytes: int, language: str) -> int:
        """ファイルサイズから行数を推定"""
        # 言語別の平均文字数/行
        chars_per_line = {
            'typescript': 45,
            'python': 40,
            'javascript': 45,
            'yaml': 30,
            'json': 25
        }
        
        avg_chars = chars_per_line.get(language, 40)
        return max(1, size_bytes // avg_chars)
    
    def _determine_scale(self, metrics: Dict[str, int]) -> str:
        """プロジェクト規模の判定"""
        files = metrics['files']
        lines = metrics['lines']
        complexity = metrics['complexity']
        
        # 複数の指標を総合的に判定
        scale_scores = {}
        
        for scale, thresholds in self.scale_thresholds.items():
            score = 0
            
            # ファイル数による判定
            if files <= thresholds['files']:
                score += 1
            
            # 行数による判定
            if lines <= thresholds['lines']:
                score += 1
            
            # 複雑度による判定
            if complexity <= thresholds['complexity']:
                score += 1
            
            scale_scores[scale] = score
        
        # 最も高いスコアの規模を選択
        best_scale = max(scale_scores.items(), key=lambda x: x[1])
        
        # 同点の場合は、より大きな規模を選択
        if best_scale[1] == 0:  # すべての閾値を超えている
            return 'large'
        elif files <= self.scale_thresholds['small']['files']:
            return 'small'
        elif files <= self.scale_thresholds['medium']['files']:
            return 'medium'
        else:
            return 'large'
    
    def _consolidate_aws_services(self, project_info: ProjectInfo) -> List[str]:
        """プロジェクト全体の AWS サービス一覧を統合"""
        all_services = set()
        
        for file in project_info.files:
            all_services.update(file.aws_services)
        
        # サービス名の正規化
        normalized_services = self._normalize_service_names(all_services)
        
        return sorted(list(normalized_services))
    
    def _normalize_service_names(self, services: Set[str]) -> Set[str]:
        """AWS サービス名の正規化"""
        normalized = set()
        
        # サービス名の統一
        service_aliases = {
            'apigateway': 'api-gateway',
            'cloudformation': 'cloudformation',
            'cloudwatch': 'cloudwatch',
            'dynamodb': 'dynamodb',
            'ec2': 'ec2',
            'iam': 'iam',
            'lambda': 'lambda',
            'rds': 'rds',
            's3': 's3',
            'sns': 'sns',
            'sqs': 'sqs',
            'kinesis': 'kinesis'
        }
        
        for service in services:
            service_lower = service.lower()
            normalized_name = service_aliases.get(service_lower, service_lower)
            normalized.add(normalized_name)
        
        return normalized
    
    def _calculate_structure_metrics(self, project_info: ProjectInfo) -> Dict[str, int]:
        """構造指標の計算"""
        stacks = 0
        constructs = 0
        
        for file in project_info.files:
            if file.file_type == 'stack':
                stacks += 1
            elif file.file_type == 'construct':
                constructs += 1
            
            # クラス定義からも推定
            for class_def in file.class_definitions:
                if 'Stack' in class_def:
                    stacks += 1
                elif 'Construct' in class_def:
                    constructs += 1
        
        return {
            'stacks': stacks,
            'constructs': constructs
        }
    
    def _calculate_quality_metrics(self, project_info: ProjectInfo) -> Dict[str, float]:
        """品質指標の計算"""
        # テストカバレッジの推定
        test_files = len([f for f in project_info.files if f.file_type == 'test'])
        total_cdk_files = len([f for f in project_info.files if f.is_cdk_file()])
        
        test_coverage = min(1.0, test_files / max(1, total_cdk_files))
        
        # 設定ファイルの充実度
        expected_config_files = {
            'cdk.json', 'package.json', 'tsconfig.json', 
            'requirements.txt', 'setup.py'
        }
        
        found_configs = set(f.name for f in project_info.config_files)
        config_completeness = len(found_configs & expected_config_files) / len(expected_config_files)
        
        return {
            'test_coverage': test_coverage,
            'config_completeness': config_completeness
        }
```

## プロジェクト規模判定ロジック詳細

### 規模判定アルゴリズム
```python
class ProjectScaleCalculator:
    """プロジェクト規模計算の詳細実装"""
    
    def __init__(self):
        # 重み付けされた判定基準
        self.criteria_weights = {
            'file_count': 0.3,
            'line_count': 0.25,
            'complexity': 0.25,
            'service_diversity': 0.2
        }
        
        # 規模別スコア範囲
        self.scale_ranges = {
            'small': (0, 0.3),
            'medium': (0.3, 0.7),
            'large': (0.7, 1.0)
        }
    
    def calculate_scale_score(self, metrics: Dict[str, int]) -> float:
        """規模スコアの計算（0-1の範囲）"""
        # 各指標を正規化
        normalized_scores = {
            'file_count': min(1.0, metrics['files'] / 500),
            'line_count': min(1.0, metrics['lines'] / 100000),
            'complexity': min(1.0, metrics['complexity'] / 1000),
            'service_diversity': min(1.0, metrics.get('service_count', 0) / 20)
        }
        
        # 重み付け平均
        weighted_score = sum(
            score * self.criteria_weights[criterion]
            for criterion, score in normalized_scores.items()
        )
        
        return weighted_score
    
    def determine_scale_from_score(self, score: float) -> str:
        """スコアから規模を判定"""
        for scale, (min_score, max_score) in self.scale_ranges.items():
            if min_score <= score < max_score:
                return scale
        return 'large'  # デフォルト
```

### 使用AWSサービス一覧化ロジック

```python
class AWSServiceConsolidator:
    """AWS サービス統合・分析"""
    
    def __init__(self):
        # サービスカテゴリ分類
        self.service_categories = {
            'compute': ['lambda', 'ec2', 'ecs', 'fargate'],
            'storage': ['s3', 'efs', 'fsx'],
            'database': ['dynamodb', 'rds', 'aurora', 'redshift'],
            'networking': ['vpc', 'cloudfront', 'route53', 'elb'],
            'security': ['iam', 'cognito', 'secrets-manager', 'kms'],
            'messaging': ['sns', 'sqs', 'eventbridge'],
            'monitoring': ['cloudwatch', 'x-ray', 'cloudtrail'],
            'integration': ['api-gateway', 'step-functions', 'lambda']
        }
    
    def analyze_service_usage(self, services: List[str]) -> Dict[str, any]:
        """サービス使用状況の詳細分析"""
        analysis = {
            'total_services': len(services),
            'categories': self._categorize_services(services),
            'complexity_indicators': self._assess_complexity(services),
            'architecture_hints': self._infer_architecture_patterns(services)
        }
        
        return analysis
    
    def _categorize_services(self, services: List[str]) -> Dict[str, List[str]]:
        """サービスをカテゴリ別に分類"""
        categorized = {}
        
        for category, category_services in self.service_categories.items():
            found_services = [s for s in services if s in category_services]
            if found_services:
                categorized[category] = found_services
        
        return categorized
    
    def _assess_complexity(self, services: List[str]) -> Dict[str, any]:
        """サービス構成の複雑度評価"""
        complexity_score = len(services)
        
        # 複雑度を上げる要因
        complexity_factors = {
            'multi_region': any(s in ['route53', 'cloudfront'] for s in services),
            'event_driven': any(s in ['sns', 'sqs', 'eventbridge'] for s in services),
            'microservices': len([s for s in services if s == 'lambda']) > 5,
            'data_processing': any(s in ['kinesis', 'glue', 'emr'] for s in services)
        }
        
        return {
            'base_score': complexity_score,
            'factors': complexity_factors,
            'adjusted_score': complexity_score * (1 + sum(complexity_factors.values()) * 0.2)
        }
    
    def _infer_architecture_patterns(self, services: List[str]) -> List[str]:
        """サービス構成からアーキテクチャパターンを推測"""
        patterns = []
        
        # サーバーレスパターン
        if all(s in services for s in ['lambda', 'api-gateway', 'dynamodb']):
            patterns.append('serverless-api')
        
        # 3層アーキテクチャ
        if all(s in services for s in ['ec2', 'rds', 'elb']):
            patterns.append('three-tier')
        
        # イベント駆動
        if any(s in services for s in ['sns', 'sqs', 'eventbridge']):
            patterns.append('event-driven')
        
        # データレイク
        if all(s in services for s in ['s3', 'glue', 'athena']):
            patterns.append('data-lake')
        
        return patterns
```

## 構造分析の品質指標

### テストカバレッジ推定
```python
class TestCoverageEstimator:
    """テストカバレッジの推定"""
    
    def estimate_coverage(self, project_info: ProjectInfo) -> Dict[str, float]:
        """テストカバレッジの詳細推定"""
        test_files = [f for f in project_info.files if f.file_type == 'test']
        source_files = [f for f in project_info.files if f.is_cdk_file()]
        
        if not source_files:
            return {'overall': 0.0, 'by_type': {}}
        
        # ファイル数ベースの推定
        file_coverage = len(test_files) / len(source_files)
        
        # 行数ベースの推定
        test_lines = sum(self._estimate_lines(f) for f in test_files)
        source_lines = sum(self._estimate_lines(f) for f in source_files)
        line_coverage = test_lines / max(1, source_lines) if source_lines > 0 else 0
        
        # タイプ別カバレッジ
        type_coverage = {}
        for file_type in ['stack', 'construct', 'app']:
            type_files = [f for f in source_files if f.file_type == file_type]
            type_tests = [f for f in test_files if file_type in f.file_path.name.lower()]
            
            if type_files:
                type_coverage[file_type] = len(type_tests) / len(type_files)
        
        return {
            'overall': min(file_coverage, line_coverage),
            'file_based': file_coverage,
            'line_based': line_coverage,
            'by_type': type_coverage
        }
    
    def _estimate_lines(self, file: ProjectFile) -> int:
        """ファイルの行数推定"""
        # ファイルサイズから行数を推定
        chars_per_line = 40  # 平均的な文字数/行
        return max(1, file.size_bytes // chars_per_line)
```

---
*作成日: 2025年12月13日*
*ステップ4完了: プロジェクト構造分析サービス設計*