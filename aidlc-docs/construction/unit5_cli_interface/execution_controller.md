# Unit5: CLI・インターフェースサービス - 実行制御サービス設計

## 概要
全ユニットを統合し、実行フローを制御するサービスの設計を行います。
各ユニットのオーケストレーションと実行状態管理を担当します。

## ExecutionController サービス設計

### 基本クラス構造
```python
from typing import Optional, Callable
from datetime import datetime
import asyncio
from .data_structures import CLIConfig, ExecutionResult, ProgressInfo, ExecutionStep, CLIError, ErrorType

class ExecutionController:
    """実行制御・オーケストレーションサービス"""
    
    def __init__(self, progress_callback: Optional[Callable[[ProgressInfo], None]] = None):
        self.progress_callback = progress_callback
        self.current_result: Optional[ExecutionResult] = None
        
        # 各ユニットサービスの初期化（依存性注入）
        self.discovery_service = None      # Unit1
        self.evaluation_service = None     # Unit2
        self.cdk_mcp_service = None       # Unit3
        self.report_service = None        # Unit4
    
    def execute(self, config: CLIConfig) -> ExecutionResult:
        """メイン実行フロー"""
        start_time = datetime.now()
        
        try:
            # 実行結果初期化
            self.current_result = ExecutionResult(
                success=False,
                execution_time=0.0,
                start_time=start_time,
                end_time=start_time,
                output_files=[],
                error_messages=[],
                warnings=[]
            )
            
            # 実行フロー実行
            self._execute_flow(config)
            
            # 成功時の処理
            end_time = datetime.now()
            self.current_result.success = True
            self.current_result.end_time = end_time
            self.current_result.execution_time = (end_time - start_time).total_seconds()
            
            return self.current_result
            
        except Exception as e:
            # エラー時の処理
            end_time = datetime.now()
            self.current_result.success = False
            self.current_result.end_time = end_time
            self.current_result.execution_time = (end_time - start_time).total_seconds()
            self.current_result.error_messages.append(str(e))
            
            return self.current_result
    
    def _execute_flow(self, config: CLIConfig) -> None:
        """実行フロー実装"""
        # 実装詳細は後述
        pass
```

### 実行フロー設計

#### メイン実行フロー
```python
def _execute_flow(self, config: CLIConfig) -> None:
    """メイン実行フローの実装"""
    
    # ステップ1: 初期化
    self._report_progress(ExecutionStep.INITIALIZATION, "初期化中", 0.0)
    self._initialize_services(config)
    
    # ステップ2: プロジェクト分析・発見
    self._report_progress(ExecutionStep.PROJECT_DISCOVERY, "プロジェクト分析中", 10.0)
    discovery_result = self._execute_project_discovery(config)
    
    # ステップ3: Well-Architected評価
    self._report_progress(ExecutionStep.EVALUATION, "Well-Architected評価中", 30.0)
    evaluation_result = self._execute_evaluation(config, discovery_result)
    
    # ステップ4: CDK-MCP統合分析
    self._report_progress(ExecutionStep.CDK_MCP_INTEGRATION, "CDK-MCP統合分析中", 60.0)
    cdk_mcp_result = self._execute_cdk_mcp_integration(config, discovery_result)
    
    # ステップ5: レポート生成
    self._report_progress(ExecutionStep.REPORT_GENERATION, "レポート生成中", 80.0)
    report_result = self._execute_report_generation(config, evaluation_result, cdk_mcp_result)
    
    # ステップ6: 完了処理
    self._report_progress(ExecutionStep.FINALIZATION, "完了処理中", 95.0)
    self._finalize_execution(config, report_result)
    
    # 完了
    self._report_progress(ExecutionStep.FINALIZATION, "完了", 100.0)

def _report_progress(self, step: ExecutionStep, step_name: str, percentage: float, current_file: Optional[str] = None):
    """進捗報告"""
    if self.progress_callback:
        progress = ProgressInfo(
            current_step=step,
            step_name=step_name,
            progress_percentage=percentage,
            current_file=current_file
        )
        self.progress_callback(progress)
```

#### 各ユニット実行メソッド
```python
def _initialize_services(self, config: CLIConfig) -> None:
    """サービス初期化"""
    try:
        # 各ユニットサービスの初期化
        # 実際の実装では依存性注入コンテナを使用
        from unit1_project_discovery import DiscoveryService
        from unit2_evaluation_engine import EvaluationService
        from unit3_cdk_mcp_integration import CDKMCPService
        from unit4_report_generation import ReportService
        
        self.discovery_service = DiscoveryService()
        self.evaluation_service = EvaluationService()
        self.cdk_mcp_service = CDKMCPService()
        self.report_service = ReportService()
        
    except Exception as e:
        raise CLIError(
            error_type=ErrorType.SYSTEM_ERROR,
            message=f"サービス初期化に失敗しました: {str(e)}"
        )

def _execute_project_discovery(self, config: CLIConfig) -> dict:
    """Unit1: プロジェクト分析・発見実行"""
    try:
        # プロジェクト分析実行
        result = self.discovery_service.analyze_project(config.project_path)
        
        # 統計情報更新
        self.current_result.total_files_analyzed = result.get('total_files', 0)
        
        return result
        
    except Exception as e:
        raise CLIError(
            error_type=ErrorType.EXECUTION_ERROR,
            message=f"プロジェクト分析中にエラーが発生しました: {str(e)}"
        )

def _execute_evaluation(self, config: CLIConfig, discovery_result: dict) -> dict:
    """Unit2: Well-Architected評価実行"""
    try:
        # 評価実行
        result = self.evaluation_service.evaluate_project(
            discovery_result, 
            config.selected_pillars
        )
        
        # 統計情報更新
        self.current_result.total_issues_found = result.get('total_issues', 0)
        
        return result
        
    except Exception as e:
        raise CLIError(
            error_type=ErrorType.EXECUTION_ERROR,
            message=f"Well-Architected評価中にエラーが発生しました: {str(e)}"
        )

def _execute_cdk_mcp_integration(self, config: CLIConfig, discovery_result: dict) -> dict:
    """Unit3: CDK-MCP統合分析実行"""
    try:
        # CDK-MCP統合分析実行
        result = self.cdk_mcp_service.analyze_cdk_project(discovery_result)
        
        return result
        
    except Exception as e:
        # CDK-MCP統合はオプショナル機能として警告レベルで処理
        warning_msg = f"CDK-MCP統合分析中に警告が発生しました: {str(e)}"
        self.current_result.warnings.append(warning_msg)
        
        # 空の結果を返して処理を継続
        return {}

def _execute_report_generation(self, config: CLIConfig, evaluation_result: dict, cdk_mcp_result: dict) -> dict:
    """Unit4: レポート生成実行"""
    try:
        # レポート生成実行
        result = self.report_service.generate_report(
            evaluation_result=evaluation_result,
            cdk_mcp_result=cdk_mcp_result,
            output_path=config.output_path,
            output_format=config.output_format
        )
        
        # 出力ファイル情報更新
        self.current_result.output_files = result.get('output_files', [])
        self.current_result.report_path = result.get('main_report_path')
        
        return result
        
    except Exception as e:
        raise CLIError(
            error_type=ErrorType.EXECUTION_ERROR,
            message=f"レポート生成中にエラーが発生しました: {str(e)}"
        )

def _finalize_execution(self, config: CLIConfig, report_result: dict) -> None:
    """完了処理"""
    try:
        # 出力ディレクトリの確認
        if config.output_path and self.current_result.output_files:
            # 出力ファイルの存在確認
            from pathlib import Path
            for file_path in self.current_result.output_files:
                if not Path(file_path).exists():
                    self.current_result.warnings.append(f"出力ファイルが見つかりません: {file_path}")
        
        # 実行詳細情報の設定
        self.current_result.execution_details = {
            'config': config.__dict__,
            'report_result': report_result
        }
        
    except Exception as e:
        # 完了処理のエラーは警告として処理
        self.current_result.warnings.append(f"完了処理中に警告が発生しました: {str(e)}")
```

## 実行状態管理サービス設計

### ExecutionStateManager クラス
```python
from enum import Enum
from typing import Dict, Any

class ExecutionState(Enum):
    NOT_STARTED = "not_started"
    INITIALIZING = "initializing"
    DISCOVERING = "discovering"
    EVALUATING = "evaluating"
    INTEGRATING = "integrating"
    REPORTING = "reporting"
    FINALIZING = "finalizing"
    COMPLETED = "completed"
    FAILED = "failed"

class ExecutionStateManager:
    """実行状態管理サービス"""
    
    def __init__(self):
        self.current_state = ExecutionState.NOT_STARTED
        self.state_data: Dict[str, Any] = {}
        self.state_history: List[ExecutionState] = []
    
    def transition_to(self, new_state: ExecutionState, data: Optional[Dict[str, Any]] = None) -> None:
        """状態遷移"""
        self.state_history.append(self.current_state)
        self.current_state = new_state
        
        if data:
            self.state_data.update(data)
    
    def get_current_state(self) -> ExecutionState:
        """現在の状態を取得"""
        return self.current_state
    
    def get_state_data(self, key: str) -> Any:
        """状態データを取得"""
        return self.state_data.get(key)
    
    def is_completed(self) -> bool:
        """実行完了判定"""
        return self.current_state in [ExecutionState.COMPLETED, ExecutionState.FAILED]
```

## エラー回復・リトライ機能設計

### RetryManager クラス
```python
import time
from typing import Callable, Any
from functools import wraps

class RetryManager:
    """リトライ機能管理サービス"""
    
    def __init__(self, max_retries: int = 3, base_delay: float = 1.0):
        self.max_retries = max_retries
        self.base_delay = base_delay
    
    def with_retry(self, operation_name: str):
        """リトライデコレータ"""
        def decorator(func: Callable) -> Callable:
            @wraps(func)
            def wrapper(*args, **kwargs) -> Any:
                last_exception = None
                
                for attempt in range(self.max_retries + 1):
                    try:
                        return func(*args, **kwargs)
                    except Exception as e:
                        last_exception = e
                        
                        if attempt < self.max_retries:
                            delay = self.base_delay * (2 ** attempt)  # 指数バックオフ
                            print(f"[警告] {operation_name} 失敗 (試行 {attempt + 1}/{self.max_retries + 1}): {str(e)}")
                            print(f"[情報] {delay}秒後にリトライします...")
                            time.sleep(delay)
                        else:
                            print(f"[エラー] {operation_name} 最大リトライ回数に達しました")
                
                # 最終的に失敗した場合
                raise last_exception
            
            return wrapper
        return decorator
```

## 並行実行サポート設計（将来拡張）

### ConcurrentExecutionController クラス
```python
import asyncio
from concurrent.futures import ThreadPoolExecutor, as_completed

class ConcurrentExecutionController(ExecutionController):
    """並行実行対応ExecutionController（将来実装）"""
    
    def __init__(self, max_workers: int = 4, **kwargs):
        super().__init__(**kwargs)
        self.max_workers = max_workers
        self.executor = ThreadPoolExecutor(max_workers=max_workers)
    
    async def execute_async(self, config: CLIConfig) -> ExecutionResult:
        """非同期実行（将来実装）"""
        # 並行実行可能なタスクの識別と実行
        pass
    
    def execute_parallel_analysis(self, discovery_result: dict) -> dict:
        """並行分析実行（将来実装）"""
        # Unit2とUnit3の並行実行
        pass
```

## 設計方針

### 堅牢性の重視
- 各ステップでの適切なエラーハンドリング
- 部分的な失敗に対する回復機能
- 実行状態の詳細な管理

### 拡張性の確保
- 新しいユニット追加のための拡張ポイント
- 並行実行機能の追加準備
- カスタム実行フローの対応準備

### 監視・デバッグ支援
- 詳細な進捗報告
- 実行状態の履歴管理
- デバッグ情報の構造化

---
*作成日: 2025年12月13日*
*ステップ3完了: 実行制御サービス設計*