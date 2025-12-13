# Unit5: 実行制御サービス設計

## ExecutionController サービス設計

### 基本クラス構造
```python
import asyncio
import logging
from typing import Dict, Any, List, Optional, Callable
from datetime import datetime
from .data_structures import CLIConfig, ExecutionResult, ProgressInfo, CLIError

class ExecutionController:
    """全ユニット統合実行制御サービス"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.logger = logging.getLogger(__name__)
        self.progress_callback: Optional[Callable[[ProgressInfo], None]] = None
        
        # ユニットサービスのインポート（実際の実装時）
        self.unit1_service = None  # Unit1ProjectDiscoveryService
        self.unit2_service = None  # Unit2EvaluationService
        self.unit3_service = None  # Unit3CDKIntegrationService
        self.unit4_service = None  # Unit4ReportGenerationService
        
        # 実行状態管理
        self.execution_result = ExecutionResult(
            success=False,
            exit_code=0,
            execution_time_seconds=0.0,
            executed_units=[],
            completed_units=[],
            failed_units=[]
        )
    
    def set_progress_callback(self, callback: Callable[[ProgressInfo], None]):
        """進捗コールバックを設定"""
        self.progress_callback = callback
    
    async def execute_full_pipeline(self) -> ExecutionResult:
        """全パイプラインを実行"""
        start_time = datetime.now()
        self.execution_result.start_time = start_time
        
        try:
            self.logger.info("AIDLC実行開始")
            
            # 実行するユニットを決定
            enabled_units = self.config.get_enabled_units()
            total_units = len(enabled_units)
            
            self.logger.info(f"実行対象ユニット: {enabled_units}")
            
            # 進捗情報を初期化
            progress = ProgressInfo(
                current_unit="",
                current_step="",
                current_message="実行準備中...",
                overall_progress=0.0,
                unit_progress=0.0,
                total_units=total_units,
                completed_units=0,
                total_steps=0,
                completed_steps=0,
                start_time=start_time
            )
            
            self._report_progress(progress)
            
            # 各ユニットを順次実行
            for i, unit_name in enumerate(enabled_units):
                try:
                    # ユニット開始
                    progress.set_unit_info(unit_name, i, total_units)
                    progress.update_progress(
                        overall_progress=i / total_units,
                        unit_progress=0.0,
                        message=f"{unit_name} 実行中..."
                    )
                    self._report_progress(progress)
                    
                    # ユニット実行
                    unit_result = await self._execute_unit(unit_name, progress)
                    
                    # 結果を記録
                    self.execution_result.add_unit_result(
                        unit_name, 
                        unit_result.get('success', False),
                        unit_result.get('data', {}),
                        unit_result.get('error_message')
                    )
                    
                    # ユニット完了
                    progress.set_unit_info(unit_name, i + 1, total_units)
                    progress.update_progress(
                        overall_progress=(i + 1) / total_units,
                        unit_progress=1.0,
                        message=f"{unit_name} 完了"
                    )
                    self._report_progress(progress)
                    
                    self.logger.info(f"{unit_name} 実行完了")
                    
                except Exception as e:
                    error_message = f"{unit_name} 実行エラー: {str(e)}"
                    self.logger.error(error_message)
                    
                    self.execution_result.add_unit_result(
                        unit_name, False, None, error_message
                    )
                    
                    # エラー時の処理継続判定
                    if not self._should_continue_on_error(unit_name):
                        break
            
            # 実行結果を確定
            end_time = datetime.now()
            self.execution_result.finalize(end_time)
            
            # 最終進捗報告
            progress.update_progress(
                overall_progress=1.0,
                message="実行完了" if self.execution_result.success else "実行失敗"
            )
            self._report_progress(progress)
            
            self.logger.info(f"AIDLC実行完了: {self.execution_result.success}")
            
            return self.execution_result
            
        except Exception as e:
            self.logger.error(f"パイプライン実行エラー: {str(e)}")
            
            end_time = datetime.now()
            self.execution_result.add_error(f"パイプライン実行エラー: {str(e)}")
            self.execution_result.finalize(end_time)
            
            return self.execution_result
    
    async def _execute_unit(self, unit_name: str, progress: ProgressInfo) -> Dict[str, Any]:
        """個別ユニットを実行"""
        try:
            if unit_name == "unit1_project_discovery":
                return await self._execute_unit1(progress)
            elif unit_name == "unit2_evaluation_engine":
                return await self._execute_unit2(progress)
            elif unit_name == "unit3_cdk_mcp_integration":
                return await self._execute_unit3(progress)
            elif unit_name == "unit4_report_generation":
                return await self._execute_unit4(progress)
            else:
                raise ValueError(f"未知のユニット: {unit_name}")
                
        except Exception as e:
            return {
                'success': False,
                'error_message': str(e),
                'data': {}
            }
    
    async def _execute_unit1(self, progress: ProgressInfo) -> Dict[str, Any]:
        """Unit1: プロジェクト発見サービス実行"""
        progress.update_progress(
            unit_progress=0.1,
            step="プロジェクト構造分析",
            message="プロジェクト発見中..."
        )
        self._report_progress(progress)
        
        # Unit1サービス呼び出し（実装時に置き換え）
        # result = await self.unit1_service.discover_project(self.config.project_path)
        
        # モック実装
        await asyncio.sleep(2)  # 実行時間をシミュレート
        
        progress.update_progress(
            unit_progress=0.5,
            step="ファイル分析",
            message="ファイル構造分析中..."
        )
        self._report_progress(progress)
        
        await asyncio.sleep(1)
        
        progress.update_progress(
            unit_progress=1.0,
            step="分析完了",
            message="プロジェクト発見完了"
        )
        self._report_progress(progress)
        
        # モック結果
        return {
            'success': True,
            'data': {
                'project_info': {
                    'name': 'sample-project',
                    'type': 'cdk',
                    'files_count': 25,
                    'cdk_stacks': ['MyStack']
                },
                'file_analysis': {
                    'typescript_files': 15,
                    'python_files': 0,
                    'yaml_files': 5,
                    'json_files': 5
                }
            }
        }
    
    async def _execute_unit2(self, progress: ProgressInfo) -> Dict[str, Any]:
        """Unit2: 評価エンジン実行"""
        progress.update_progress(
            unit_progress=0.1,
            step="評価ルール読み込み",
            message="評価エンジン初期化中..."
        )
        self._report_progress(progress)
        
        await asyncio.sleep(1)
        
        progress.update_progress(
            unit_progress=0.3,
            step="セキュリティ評価",
            message="セキュリティ評価実行中..."
        )
        self._report_progress(progress)
        
        await asyncio.sleep(3)
        
        progress.update_progress(
            unit_progress=0.8,
            step="結果集計",
            message="評価結果集計中..."
        )
        self._report_progress(progress)
        
        await asyncio.sleep(1)
        
        progress.update_progress(
            unit_progress=1.0,
            step="評価完了",
            message="評価エンジン実行完了"
        )
        self._report_progress(progress)
        
        # モック結果
        return {
            'success': True,
            'data': {
                'overall_score': 75,
                'pillar_scores': {
                    'security': 70
                },
                'violations': {
                    'total': 5,
                    'by_severity': {'high': 1, 'medium': 2, 'low': 2}
                },
                'recommendations': {
                    'high_priority_fixes': [
                        {'id': 'SEC-001', 'fix_suggestion': 'IAM権限の最小化'}
                    ]
                }
            }
        }
    
    async def _execute_unit3(self, progress: ProgressInfo) -> Dict[str, Any]:
        """Unit3: CDK MCP統合実行"""
        progress.update_progress(
            unit_progress=0.2,
            step="CDK Nag実行",
            message="CDK Nag分析中..."
        )
        self._report_progress(progress)
        
        await asyncio.sleep(2)
        
        progress.update_progress(
            unit_progress=0.7,
            step="結果統合",
            message="CDK分析結果統合中..."
        )
        self._report_progress(progress)
        
        await asyncio.sleep(1)
        
        progress.update_progress(
            unit_progress=1.0,
            step="統合完了",
            message="CDK統合完了"
        )
        self._report_progress(progress)
        
        # モック結果
        return {
            'success': True,
            'data': {
                'cdk_nag_violations': {
                    'total': 3,
                    'by_severity': {'error': 1, 'warning': 2}
                },
                'suppression_analysis': {
                    'total_suppressions': 2,
                    'justified_suppressions': 1
                }
            }
        }
    
    async def _execute_unit4(self, progress: ProgressInfo) -> Dict[str, Any]:
        """Unit4: レポート生成実行"""
        progress.update_progress(
            unit_progress=0.1,
            step="レポート準備",
            message="レポート生成準備中..."
        )
        self._report_progress(progress)
        
        await asyncio.sleep(1)
        
        progress.update_progress(
            unit_progress=0.4,
            step="Markdown生成",
            message="Markdownレポート生成中..."
        )
        self._report_progress(progress)
        
        await asyncio.sleep(2)
        
        progress.update_progress(
            unit_progress=0.8,
            step="ファイル出力",
            message="レポートファイル出力中..."
        )
        self._report_progress(progress)
        
        await asyncio.sleep(1)
        
        progress.update_progress(
            unit_progress=1.0,
            step="出力完了",
            message="レポート生成完了"
        )
        self._report_progress(progress)
        
        # モック結果
        return {
            'success': True,
            'data': {
                'generated_files': [
                    f"{self.config.output_path}/sample-project_report.md",
                    f"{self.config.output_path}/sample-project_action_plan.csv"
                ],
                'report_size_chars': 15000,
                'generation_time_seconds': 4.2
            }
        }
    
    def _should_continue_on_error(self, failed_unit: str) -> bool:
        """エラー時の処理継続判定"""
        # Unit1, Unit2が失敗した場合は処理を停止
        critical_units = ["unit1_project_discovery", "unit2_evaluation_engine"]
        
        if failed_unit in critical_units:
            self.logger.error(f"重要なユニット {failed_unit} が失敗したため処理を停止します")
            return False
        
        # その他のユニットは処理を継続
        self.logger.warning(f"ユニット {failed_unit} が失敗しましたが処理を継続します")
        return True
    
    def _report_progress(self, progress: ProgressInfo):
        """進捗を報告"""
        if self.progress_callback:
            self.progress_callback(progress)
```

## 実行フロー制御サービス

### ExecutionFlowController
```python
class ExecutionFlowController:
    """実行フローの詳細制御"""
    
    def __init__(self, config: CLIConfig):
        self.config = config
        self.logger = logging.getLogger(__name__)
    
    def create_execution_plan(self) -> List[Dict[str, Any]]:
        """実行計画を作成"""
        plan = []
        
        if not self.config.skip_discovery:
            plan.append({
                'unit': 'unit1_project_discovery',
                'name': 'プロジェクト発見',
                'estimated_duration': 30,  # 秒
                'dependencies': [],
                'critical': True
            })
        
        if not self.config.skip_evaluation:
            plan.append({
                'unit': 'unit2_evaluation_engine',
                'name': '評価エンジン',
                'estimated_duration': 120,  # 秒
                'dependencies': ['unit1_project_discovery'],
                'critical': True
            })
        
        if not self.config.skip_cdk_integration:
            plan.append({
                'unit': 'unit3_cdk_mcp_integration',
                'name': 'CDK統合',
                'estimated_duration': 60,  # 秒
                'dependencies': ['unit1_project_discovery'],
                'critical': False
            })
        
        if not self.config.skip_report_generation:
            plan.append({
                'unit': 'unit4_report_generation',
                'name': 'レポート生成',
                'estimated_duration': 45,  # 秒
                'dependencies': ['unit2_evaluation_engine'],
                'critical': False
            })
        
        return plan
    
    def validate_execution_plan(self, plan: List[Dict[str, Any]]) -> List[str]:
        """実行計画の妥当性をチェック"""
        errors = []
        
        # 依存関係チェック
        available_units = set()
        
        for step in plan:
            unit = step['unit']
            dependencies = step.get('dependencies', [])
            
            # 依存関係の確認
            missing_deps = set(dependencies) - available_units
            if missing_deps:
                errors.append(f"{unit} の依存関係が満たされていません: {missing_deps}")
            
            available_units.add(unit)
        
        # 最低限の実行ユニットチェック
        if not plan:
            errors.append("実行するユニットがありません")
        
        return errors
    
    def estimate_total_duration(self, plan: List[Dict[str, Any]]) -> int:
        """総実行時間を見積もり（秒）"""
        return sum(step.get('estimated_duration', 0) for step in plan)
```

## タイムアウト管理サービス

### TimeoutManager
```python
import signal
from contextlib import contextmanager

class TimeoutManager:
    """タイムアウト管理サービス"""
    
    def __init__(self, timeout_seconds: int):
        self.timeout_seconds = timeout_seconds
        self.logger = logging.getLogger(__name__)
    
    @contextmanager
    def timeout_context(self):
        """タイムアウト付きコンテキスト"""
        def timeout_handler(signum, frame):
            raise TimeoutError(f"実行がタイムアウトしました ({self.timeout_seconds}秒)")
        
        # シグナルハンドラーを設定
        old_handler = signal.signal(signal.SIGALRM, timeout_handler)
        signal.alarm(self.timeout_seconds)
        
        try:
            yield
        finally:
            # タイムアウトを解除
            signal.alarm(0)
            signal.signal(signal.SIGALRM, old_handler)
    
    async def execute_with_timeout(self, coro, timeout_seconds: int = None):
        """非同期関数をタイムアウト付きで実行"""
        timeout = timeout_seconds or self.timeout_seconds
        
        try:
            return await asyncio.wait_for(coro, timeout=timeout)
        except asyncio.TimeoutError:
            raise TimeoutError(f"実行がタイムアウトしました ({timeout}秒)")
```

## リソース管理サービス

### ResourceManager
```python
import psutil
import gc
from typing import Dict

class ResourceManager:
    """リソース使用量管理サービス"""
    
    def __init__(self, max_memory_mb: int = 1024):
        self.max_memory_mb = max_memory_mb
        self.logger = logging.getLogger(__name__)
        self.initial_memory = self._get_memory_usage()
    
    def _get_memory_usage(self) -> float:
        """現在のメモリ使用量を取得（MB）"""
        process = psutil.Process()
        return process.memory_info().rss / 1024 / 1024
    
    def check_memory_usage(self) -> Dict[str, Any]:
        """メモリ使用量をチェック"""
        current_memory = self._get_memory_usage()
        used_memory = current_memory - self.initial_memory
        
        status = {
            'current_mb': current_memory,
            'used_mb': used_memory,
            'max_mb': self.max_memory_mb,
            'usage_percentage': (used_memory / self.max_memory_mb) * 100,
            'warning': used_memory > (self.max_memory_mb * 0.8),
            'critical': used_memory > self.max_memory_mb
        }
        
        if status['critical']:
            self.logger.error(f"メモリ使用量が上限を超えました: {used_memory:.1f}MB > {self.max_memory_mb}MB")
        elif status['warning']:
            self.logger.warning(f"メモリ使用量が警告レベルです: {used_memory:.1f}MB")
        
        return status
    
    def cleanup_memory(self):
        """メモリクリーンアップを実行"""
        self.logger.info("メモリクリーンアップを実行中...")
        
        # ガベージコレクション実行
        collected = gc.collect()
        
        # メモリ使用量を再チェック
        after_memory = self._get_memory_usage()
        
        self.logger.info(f"メモリクリーンアップ完了: {collected}オブジェクト回収, 現在のメモリ使用量: {after_memory:.1f}MB")
```

## 並行実行制御サービス

### ConcurrencyController
```python
import asyncio
from asyncio import Semaphore

class ConcurrencyController:
    """並行実行制御サービス"""
    
    def __init__(self, max_concurrent_tasks: int = 4):
        self.max_concurrent_tasks = max_concurrent_tasks
        self.semaphore = Semaphore(max_concurrent_tasks)
        self.logger = logging.getLogger(__name__)
    
    async def execute_concurrent_tasks(self, tasks: List[Callable]) -> List[Any]:
        """複数タスクを並行実行"""
        async def limited_task(task):
            async with self.semaphore:
                return await task()
        
        # 並行実行
        results = await asyncio.gather(
            *[limited_task(task) for task in tasks],
            return_exceptions=True
        )
        
        return results
    
    def get_concurrency_status(self) -> Dict[str, Any]:
        """並行実行状況を取得"""
        return {
            'max_concurrent_tasks': self.max_concurrent_tasks,
            'available_slots': self.semaphore._value,
            'active_tasks': self.max_concurrent_tasks - self.semaphore._value
        }
```

---
*作成日: 2025年12月13日*
*Unit5 - ステップ3: 実行制御サービス設計*