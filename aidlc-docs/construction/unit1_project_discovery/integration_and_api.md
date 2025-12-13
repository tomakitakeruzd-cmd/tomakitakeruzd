# Unit1: プロジェクト分析・発見エンジン - 統合サービス・API設計

## ProjectAnalysisOrchestrator クラス設計

### 統合サービス概要
全体の処理フローを制御し、各サービスを統合するメインオーケストレーター

```python
import asyncio
import logging
from pathlib import Path
from typing import Optional, Dict, Any
from datetime import datetime
import time

class ProjectAnalysisOrchestrator:
    """プロジェクト分析の統合オーケストレーター"""
    
    def __init__(self, max_processing_time_minutes: int = 15):
        self.logger = logging.getLogger(__name__)
        self.max_processing_time = max_processing_time_minutes * 60  # 秒に変換
        
        # サービス初期化
        self.discovery_service = ProjectDiscoveryService()
        self.structure_analyzer = StructureAnalyzer()
        self.strategy_generator = AnalysisStrategyGenerator()
        
        # 処理状態管理
        self.current_operation = None
        self.start_time = None
    
    async def analyze_project_async(self, project_path: str, 
                                  progress_callback: Optional[callable] = None) -> Dict[str, Any]:
        """非同期でプロジェクト分析を実行"""
        self.start_time = time.time()
        
        try:
            # ステップ1: プロジェクト発見
            self._update_progress(progress_callback, "プロジェクトファイル発見中...", 0.1)
            project_info = await self._run_with_timeout(
                self.discovery_service.discover_project, project_path
            )
            
            # ステップ2: 構造分析
            self._update_progress(progress_callback, "プロジェクト構造分析中...", 0.6)
            structure_analysis = await self._run_with_timeout(
                self.structure_analyzer.analyze_structure, project_info
            )
            
            # ステップ3: 分析戦略生成
            self._update_progress(progress_callback, "分析戦略生成中...", 0.9)
            analysis_strategy = await self._run_with_timeout(
                self.strategy_generator.generate_strategy, 
                project_info, structure_analysis
            )
            
            # 結果統合
            self._update_progress(progress_callback, "分析完了", 1.0)
            
            return {
                'project_info': project_info,
                'structure_analysis': structure_analysis,
                'analysis_strategy': analysis_strategy,
                'processing_time_seconds': time.time() - self.start_time,
                'status': 'completed'
            }
            
        except TimeoutError:
            self.logger.error(f"Analysis timeout after {self.max_processing_time} seconds")
            return self._create_error_result("処理がタイムアウトしました")
        
        except Exception as e:
            self.logger.error(f"Analysis failed: {e}")
            return self._create_error_result(str(e))
    
    def analyze_project_sync(self, project_path: str, 
                           progress_callback: Optional[callable] = None) -> Dict[str, Any]:
        """同期でプロジェクト分析を実行"""
        return asyncio.run(self.analyze_project_async(project_path, progress_callback))
    
    async def _run_with_timeout(self, func, *args, **kwargs):
        """タイムアウト付きで関数を実行"""
        remaining_time = self.max_processing_time - (time.time() - self.start_time)
        
        if remaining_time <= 0:
            raise TimeoutError("Processing time exceeded")
        
        try:
            if asyncio.iscoroutinefunction(func):
                return await asyncio.wait_for(func(*args, **kwargs), timeout=remaining_time)
            else:
                # 同期関数を非同期で実行
                loop = asyncio.get_event_loop()
                return await asyncio.wait_for(
                    loop.run_in_executor(None, func, *args, **kwargs),
                    timeout=remaining_time
                )
        except asyncio.TimeoutError:
            raise TimeoutError(f"Operation {func.__name__} timed out")
    
    def _update_progress(self, callback: Optional[callable], message: str, progress: float):
        """進捗更新"""
        if callback:
            callback(message, progress)
        
        self.logger.info(f"Progress: {progress:.1%} - {message}")
    
    def _create_error_result(self, error_message: str) -> Dict[str, Any]:
        """エラー結果の作成"""
        return {
            'project_info': None,
            'structure_analysis': None,
            'analysis_strategy': None,
            'processing_time_seconds': time.time() - self.start_time if self.start_time else 0,
            'status': 'error',
            'error_message': error_message
        }
```

## 分析戦略生成サービス

```python
class AnalysisStrategyGenerator:
    """Well-Architected分析戦略生成サービス"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
        
        # 規模別の推定処理時間（分）
        self.time_estimates = {
            'small': {'base': 2, 'per_service': 0.5},
            'medium': {'base': 5, 'per_service': 1.0},
            'large': {'base': 10, 'per_service': 1.5}
        }
    
    def generate_strategy(self, project_info: ProjectInfo, 
                         structure_analysis: StructureAnalysis) -> AnalysisStrategy:
        """分析戦略の生成"""
        
        # MVP対象の柱のみ
        recommended_pillars = ['security', 'reliability']
        
        # 処理時間の推定
        estimated_time = self._estimate_processing_time(structure_analysis)
        
        # 処理順序の決定
        processing_order = self._determine_processing_order(structure_analysis)
        
        # 重点分析領域の特定
        priority_areas = self._identify_priority_areas(structure_analysis)
        
        # リソース要件の算出
        resource_requirements = self._calculate_resource_requirements(structure_analysis)
        
        return AnalysisStrategy(
            recommended_pillars=recommended_pillars,
            estimated_time_minutes=estimated_time,
            processing_order=processing_order,
            priority_areas=priority_areas,
            skip_areas=[],  # MVPでは空
            parallel_processing=structure_analysis.scale != 'large',
            memory_requirement_mb=resource_requirements['memory'],
            cpu_intensive=resource_requirements['cpu_intensive']
        )
    
    def _estimate_processing_time(self, analysis: StructureAnalysis) -> int:
        """処理時間の推定"""
        base_time = self.time_estimates[analysis.scale]['base']
        service_time = len(analysis.aws_services) * self.time_estimates[analysis.scale]['per_service']
        
        # 複雑度による調整
        complexity_factor = min(2.0, analysis.total_complexity / 500)
        
        estimated_minutes = int((base_time + service_time) * complexity_factor)
        return min(15, estimated_minutes)  # 最大15分
    
    def _determine_processing_order(self, analysis: StructureAnalysis) -> List[str]:
        """処理順序の決定"""
        # MVPでは固定順序
        return ['discovery', 'cdk_nag_analysis', 'security_evaluation', 'reliability_evaluation', 'report_generation']
    
    def _identify_priority_areas(self, analysis: StructureAnalysis) -> List[str]:
        """重点分析領域の特定"""
        priority_areas = []
        
        # サービス構成に基づく重点領域
        if 'iam' in analysis.aws_services:
            priority_areas.append('iam_security')
        
        if 'lambda' in analysis.aws_services:
            priority_areas.append('serverless_security')
        
        if 'rds' in analysis.aws_services or 'dynamodb' in analysis.aws_services:
            priority_areas.append('data_security')
        
        if analysis.scale == 'large':
            priority_areas.append('scalability')
        
        return priority_areas
    
    def _calculate_resource_requirements(self, analysis: StructureAnalysis) -> Dict[str, Any]:
        """リソース要件の算出"""
        # ファイル数とサービス数に基づく要件
        memory_mb = max(512, analysis.total_files * 2 + len(analysis.aws_services) * 50)
        cpu_intensive = analysis.scale == 'large' or analysis.total_complexity > 1000
        
        return {
            'memory': min(2048, memory_mb),  # 最大2GB
            'cpu_intensive': cpu_intensive
        }
```

## 外部インターフェース・API設計

### 公開API
```python
class ProjectDiscoveryAPI:
    """Unit1の公開API"""
    
    def __init__(self):
        self.orchestrator = ProjectAnalysisOrchestrator()
    
    # メインAPI
    def discover_and_analyze_project(self, project_path: str, 
                                   async_mode: bool = False,
                                   progress_callback: Optional[callable] = None) -> Dict[str, Any]:
        """
        プロジェクト発見・分析のメインAPI
        
        Args:
            project_path: プロジェクトのパス
            async_mode: 非同期実行するかどうか
            progress_callback: 進捗コールバック関数
            
        Returns:
            分析結果辞書
        """
        if async_mode:
            return asyncio.run(
                self.orchestrator.analyze_project_async(project_path, progress_callback)
            )
        else:
            return self.orchestrator.analyze_project_sync(project_path, progress_callback)
    
    # 個別機能API
    def discover_project_files_only(self, project_path: str) -> ProjectInfo:
        """ファイル発見のみを実行"""
        discovery_service = ProjectDiscoveryService()
        return discovery_service.discover_project(project_path)
    
    def analyze_structure_only(self, project_info: ProjectInfo) -> StructureAnalysis:
        """構造分析のみを実行"""
        analyzer = StructureAnalyzer()
        return analyzer.analyze_structure(project_info)
    
    def generate_strategy_only(self, project_info: ProjectInfo, 
                             structure_analysis: StructureAnalysis) -> AnalysisStrategy:
        """戦略生成のみを実行"""
        generator = AnalysisStrategyGenerator()
        return generator.generate_strategy(project_info, structure_analysis)
```

### データ変換・マッピング関数
```python
class DataMapper:
    """他ユニット向けのデータ変換"""
    
    @staticmethod
    def to_unit2_format(project_info: ProjectInfo, 
                       structure_analysis: StructureAnalysis) -> Dict[str, Any]:
        """Unit2（評価エンジン）向けのデータ形式に変換"""
        return {
            'project_type': project_info.project_type,
            'project_scale': structure_analysis.scale,
            'aws_services': structure_analysis.aws_services,
            'file_paths': [str(f.file_path) for f in project_info.files],
            'cdk_files': [f for f in project_info.files if f.is_cdk_file()],
            'complexity_score': structure_analysis.total_complexity,
            'service_diversity': structure_analysis.service_diversity
        }
    
    @staticmethod
    def to_unit3_format(project_info: ProjectInfo) -> Dict[str, Any]:
        """Unit3（CDK-MCP統合）向けのデータ形式に変換"""
        cdk_files = [f for f in project_info.files if f.is_cdk_file()]
        
        return {
            'project_path': str(project_info.project_path),
            'project_type': project_info.project_type,
            'cdk_files': [str(f.file_path) for f in cdk_files],
            'config_files': [str(f) for f in project_info.config_files],
            'language': 'typescript' if 'typescript' in project_info.project_type else 'python'
        }
    
    @staticmethod
    def to_unit4_format(project_info: ProjectInfo, 
                       structure_analysis: StructureAnalysis,
                       analysis_strategy: AnalysisStrategy) -> Dict[str, Any]:
        """Unit4（レポート生成）向けのデータ形式に変換"""
        return {
            'project_summary': {
                'path': str(project_info.project_path),
                'type': project_info.project_type,
                'scale': structure_analysis.scale,
                'total_files': structure_analysis.total_files,
                'aws_services': structure_analysis.aws_services
            },
            'analysis_metadata': {
                'estimated_time': analysis_strategy.estimated_time_minutes,
                'pillars': analysis_strategy.recommended_pillars,
                'complexity': structure_analysis.total_complexity
            }
        }
```

## エラーハンドリング設計

### 例外クラス定義
```python
class ProjectDiscoveryError(Exception):
    """プロジェクト発見関連のエラー"""
    pass

class ProjectAnalysisError(Exception):
    """プロジェクト分析関連のエラー"""
    pass

class FileParsingError(ProjectDiscoveryError):
    """ファイル解析エラー"""
    def __init__(self, file_path: str, original_error: Exception):
        self.file_path = file_path
        self.original_error = original_error
        super().__init__(f"Failed to parse file {file_path}: {original_error}")

class ProjectTimeoutError(ProjectAnalysisError):
    """処理タイムアウトエラー"""
    def __init__(self, elapsed_time: float, max_time: float):
        self.elapsed_time = elapsed_time
        self.max_time = max_time
        super().__init__(f"Analysis timed out after {elapsed_time:.1f}s (max: {max_time:.1f}s)")
```

### エラーハンドリング戦略
```python
class ErrorHandler:
    """統一エラーハンドリング"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
    
    def handle_file_error(self, file_path: Path, error: Exception) -> Optional[ProjectFile]:
        """ファイルエラーの処理"""
        self.logger.warning(f"Skipping file {file_path} due to error: {error}")
        return None  # ファイルをスキップ
    
    def handle_timeout_error(self, operation: str, elapsed_time: float) -> Dict[str, Any]:
        """タイムアウトエラーの処理"""
        self.logger.error(f"Operation {operation} timed out after {elapsed_time:.1f}s")
        return {
            'status': 'timeout',
            'error': f"Operation timed out: {operation}",
            'elapsed_time': elapsed_time
        }
    
    def handle_critical_error(self, error: Exception) -> Dict[str, Any]:
        """致命的エラーの処理"""
        self.logger.error(f"Critical error: {error}", exc_info=True)
        return {
            'status': 'error',
            'error': str(error),
            'error_type': type(error).__name__
        }
```

---
*作成日: 2025年12月13日*
*ステップ5-8完了: 統合サービス・API・エラーハンドリング設計*