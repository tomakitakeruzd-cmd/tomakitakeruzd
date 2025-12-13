# Unit5: データ構造設計

## 基本データクラス

### CLIConfig
CLI実行設定用データクラス
```python
@dataclass
class CLIConfig:
    """CLI実行設定"""
    # 基本設定
    project_path: str
    output_path: str = "./reports"
    verbose: bool = False
    quiet: bool = False
    
    # 実行制御
    skip_discovery: bool = False
    skip_evaluation: bool = False
    skip_cdk_integration: bool = False
    skip_report_generation: bool = False
    
    # 出力設定
    output_format: str = "markdown"  # "markdown", "json", "both"
    include_action_plan: bool = True
    include_technical_details: bool = True
    
    # パフォーマンス設定
    timeout_seconds: int = 600  # 10分
    max_concurrent_tasks: int = 4
    
    # ログ設定
    log_level: str = "INFO"  # "DEBUG", "INFO", "WARNING", "ERROR"
    log_to_file: bool = False
    log_file_path: str = ""
    
    # 拡張設定（将来用）
    config_file_path: str = ""
    custom_rules_path: str = ""
    
    def validate(self) -> List[str]:
        """設定の妥当性をチェック"""
        errors = []
        
        # プロジェクトパスの検証
        if not self.project_path.strip():
            errors.append("プロジェクトパスが指定されていません")
        elif not os.path.exists(self.project_path):
            errors.append(f"プロジェクトパスが存在しません: {self.project_path}")
        
        # 出力パスの検証
        if not self.output_path.strip():
            errors.append("出力パスが指定されていません")
        
        # 出力形式の検証
        if self.output_format not in ["markdown", "json", "both"]:
            errors.append(f"無効な出力形式: {self.output_format}")
        
        # タイムアウトの検証
        if self.timeout_seconds <= 0:
            errors.append("タイムアウト時間は正の値である必要があります")
        
        # ログレベルの検証
        if self.log_level not in ["DEBUG", "INFO", "WARNING", "ERROR"]:
            errors.append(f"無効なログレベル: {self.log_level}")
        
        # 矛盾する設定のチェック
        if self.verbose and self.quiet:
            errors.append("verboseとquietオプションは同時に指定できません")
        
        # 全ステップスキップのチェック
        if all([self.skip_discovery, self.skip_evaluation, 
                self.skip_cdk_integration, self.skip_report_generation]):
            errors.append("すべてのステップがスキップされています")
        
        return errors
    
    def get_enabled_units(self) -> List[str]:
        """有効なユニット一覧を取得"""
        enabled_units = []
        
        if not self.skip_discovery:
            enabled_units.append("unit1_project_discovery")
        
        if not self.skip_evaluation:
            enabled_units.append("unit2_evaluation_engine")
        
        if not self.skip_cdk_integration:
            enabled_units.append("unit3_cdk_mcp_integration")
        
        if not self.skip_report_generation:
            enabled_units.append("unit4_report_generation")
        
        return enabled_units
    
    def get_log_config(self) -> Dict[str, Any]:
        """ログ設定を取得"""
        return {
            "level": self.log_level,
            "format": "%(asctime)s - %(name)s - %(levelname)s - %(message)s",
            "to_file": self.log_to_file,
            "file_path": self.log_file_path if self.log_to_file else None
        }
    
    def to_dict(self) -> Dict[str, Any]:
        """辞書形式に変換"""
        return {
            "project_path": self.project_path,
            "output_path": self.output_path,
            "verbose": self.verbose,
            "quiet": self.quiet,
            "skip_discovery": self.skip_discovery,
            "skip_evaluation": self.skip_evaluation,
            "skip_cdk_integration": self.skip_cdk_integration,
            "skip_report_generation": self.skip_report_generation,
            "output_format": self.output_format,
            "include_action_plan": self.include_action_plan,
            "include_technical_details": self.include_technical_details,
            "timeout_seconds": self.timeout_seconds,
            "max_concurrent_tasks": self.max_concurrent_tasks,
            "log_level": self.log_level,
            "log_to_file": self.log_to_file,
            "log_file_path": self.log_file_path
        }
    
    @classmethod
    def from_dict(cls, config_dict: Dict[str, Any]) -> 'CLIConfig':
        """辞書から設定を復元"""
        return cls(**config_dict)
```

### ExecutionResult
実行結果用データクラス
```python
@dataclass
class ExecutionResult:
    """実行結果"""
    # 実行情報
    success: bool
    exit_code: int
    execution_time_seconds: float
    
    # 実行されたユニット
    executed_units: List[str]
    completed_units: List[str]
    failed_units: List[str]
    
    # 結果データ
    project_info: Dict[str, Any] = field(default_factory=dict)
    evaluation_results: Dict[str, Any] = field(default_factory=dict)
    cdk_integration_results: Dict[str, Any] = field(default_factory=dict)
    report_generation_results: Dict[str, Any] = field(default_factory=dict)
    
    # 出力ファイル
    generated_files: List[str] = field(default_factory=list)
    
    # エラー情報
    errors: List[str] = field(default_factory=list)
    warnings: List[str] = field(default_factory=list)
    
    # メタデータ
    start_time: datetime = field(default_factory=datetime.now)
    end_time: datetime = field(default_factory=datetime.now)
    
    def get_summary(self) -> Dict[str, Any]:
        """実行結果サマリーを取得"""
        return {
            "success": self.success,
            "exit_code": self.exit_code,
            "execution_time": f"{self.execution_time_seconds:.2f}秒",
            "completed_units": len(self.completed_units),
            "failed_units": len(self.failed_units),
            "generated_files": len(self.generated_files),
            "errors": len(self.errors),
            "warnings": len(self.warnings)
        }
    
    def get_detailed_status(self) -> Dict[str, Any]:
        """詳細ステータスを取得"""
        unit_status = {}
        
        for unit in self.executed_units:
            if unit in self.completed_units:
                unit_status[unit] = "completed"
            elif unit in self.failed_units:
                unit_status[unit] = "failed"
            else:
                unit_status[unit] = "unknown"
        
        return {
            "summary": self.get_summary(),
            "unit_status": unit_status,
            "generated_files": self.generated_files,
            "errors": self.errors,
            "warnings": self.warnings,
            "timing": {
                "start_time": self.start_time.isoformat(),
                "end_time": self.end_time.isoformat(),
                "duration_seconds": self.execution_time_seconds
            }
        }
    
    def add_unit_result(self, unit_name: str, success: bool, 
                       result_data: Dict[str, Any] = None, 
                       error_message: str = None):
        """ユニット実行結果を追加"""
        if unit_name not in self.executed_units:
            self.executed_units.append(unit_name)
        
        if success:
            if unit_name not in self.completed_units:
                self.completed_units.append(unit_name)
            
            # 結果データを保存
            if result_data:
                if unit_name == "unit1_project_discovery":
                    self.project_info = result_data
                elif unit_name == "unit2_evaluation_engine":
                    self.evaluation_results = result_data
                elif unit_name == "unit3_cdk_mcp_integration":
                    self.cdk_integration_results = result_data
                elif unit_name == "unit4_report_generation":
                    self.report_generation_results = result_data
                    # 生成されたファイルを追加
                    if 'generated_files' in result_data:
                        self.generated_files.extend(result_data['generated_files'])
        else:
            if unit_name not in self.failed_units:
                self.failed_units.append(unit_name)
            
            if error_message:
                self.errors.append(f"{unit_name}: {error_message}")
    
    def add_warning(self, message: str):
        """警告メッセージを追加"""
        self.warnings.append(message)
    
    def add_error(self, message: str):
        """エラーメッセージを追加"""
        self.errors.append(message)
    
    def finalize(self, end_time: datetime = None):
        """実行結果を確定"""
        self.end_time = end_time or datetime.now()
        self.execution_time_seconds = (self.end_time - self.start_time).total_seconds()
        
        # 成功判定
        self.success = len(self.failed_units) == 0 and len(self.errors) == 0
        
        # 終了コード設定
        if self.success:
            self.exit_code = 0
        elif self.failed_units:
            self.exit_code = 2  # 実行エラー
        else:
            self.exit_code = 1  # 設定エラー
    
    def to_json(self) -> str:
        """JSON形式に変換"""
        import json
        
        # datetime オブジェクトを文字列に変換
        data = self.get_detailed_status()
        
        return json.dumps(data, ensure_ascii=False, indent=2)
```

### ProgressInfo
進捗情報用データクラス
```python
@dataclass
class ProgressInfo:
    """進捗情報"""
    # 現在の状態
    current_unit: str
    current_step: str
    current_message: str
    
    # 進捗率
    overall_progress: float  # 0.0 - 1.0
    unit_progress: float     # 0.0 - 1.0
    
    # ユニット情報
    total_units: int
    completed_units: int
    
    # ステップ情報
    total_steps: int
    completed_steps: int
    
    # 時間情報
    start_time: datetime
    current_time: datetime = field(default_factory=datetime.now)
    estimated_remaining_seconds: float = 0.0
    
    # 詳細情報
    details: Dict[str, Any] = field(default_factory=dict)
    
    def get_progress_percentage(self) -> int:
        """進捗率をパーセンテージで取得"""
        return int(self.overall_progress * 100)
    
    def get_unit_progress_percentage(self) -> int:
        """ユニット進捗率をパーセンテージで取得"""
        return int(self.unit_progress * 100)
    
    def get_elapsed_time(self) -> float:
        """経過時間を取得（秒）"""
        return (self.current_time - self.start_time).total_seconds()
    
    def get_estimated_total_time(self) -> float:
        """推定総実行時間を取得（秒）"""
        if self.overall_progress > 0:
            elapsed = self.get_elapsed_time()
            return elapsed / self.overall_progress
        return 0.0
    
    def get_formatted_message(self) -> str:
        """フォーマット済みメッセージを取得"""
        progress_pct = self.get_progress_percentage()
        unit_pct = self.get_unit_progress_percentage()
        
        if self.current_step:
            return f"{self.current_message} ({progress_pct}%) - {self.current_step} ({unit_pct}%)"
        else:
            return f"{self.current_message} ({progress_pct}%)"
    
    def get_simple_message(self) -> str:
        """シンプルなメッセージを取得"""
        progress_pct = self.get_progress_percentage()
        return f"{self.current_message} ({progress_pct}%)"
    
    def get_detailed_info(self) -> Dict[str, Any]:
        """詳細情報を取得"""
        return {
            "current_unit": self.current_unit,
            "current_step": self.current_step,
            "current_message": self.current_message,
            "progress": {
                "overall_percentage": self.get_progress_percentage(),
                "unit_percentage": self.get_unit_progress_percentage(),
                "completed_units": self.completed_units,
                "total_units": self.total_units,
                "completed_steps": self.completed_steps,
                "total_steps": self.total_steps
            },
            "timing": {
                "elapsed_seconds": self.get_elapsed_time(),
                "estimated_remaining_seconds": self.estimated_remaining_seconds,
                "estimated_total_seconds": self.get_estimated_total_time()
            },
            "details": self.details
        }
    
    def update_progress(self, overall_progress: float = None, 
                       unit_progress: float = None,
                       message: str = None,
                       step: str = None):
        """進捗情報を更新"""
        if overall_progress is not None:
            self.overall_progress = max(0.0, min(1.0, overall_progress))
        
        if unit_progress is not None:
            self.unit_progress = max(0.0, min(1.0, unit_progress))
        
        if message is not None:
            self.current_message = message
        
        if step is not None:
            self.current_step = step
        
        self.current_time = datetime.now()
        
        # 残り時間を推定
        if self.overall_progress > 0:
            elapsed = self.get_elapsed_time()
            estimated_total = elapsed / self.overall_progress
            self.estimated_remaining_seconds = max(0, estimated_total - elapsed)
    
    def set_unit_info(self, unit_name: str, completed_units: int, total_units: int):
        """ユニット情報を設定"""
        self.current_unit = unit_name
        self.completed_units = completed_units
        self.total_units = total_units
    
    def set_step_info(self, completed_steps: int, total_steps: int):
        """ステップ情報を設定"""
        self.completed_steps = completed_steps
        self.total_steps = total_steps
    
    def add_detail(self, key: str, value: Any):
        """詳細情報を追加"""
        self.details[key] = value
```

## CLI引数関連データクラス

### CommandLineArgs
コマンドライン引数用データクラス
```python
@dataclass
class CommandLineArgs:
    """コマンドライン引数"""
    # 位置引数
    project_path: str = ""
    
    # 基本オプション
    output: str = "./reports"
    format: str = "markdown"
    verbose: bool = False
    quiet: bool = False
    help: bool = False
    version: bool = False
    
    # 実行制御オプション
    skip_discovery: bool = False
    skip_evaluation: bool = False
    skip_cdk: bool = False
    skip_report: bool = False
    
    # 出力制御オプション
    no_action_plan: bool = False
    no_technical_details: bool = False
    
    # パフォーマンスオプション
    timeout: int = 600
    max_tasks: int = 4
    
    # ログオプション
    log_level: str = "INFO"
    log_file: str = ""
    
    # 拡張オプション（将来用）
    config: str = ""
    rules: str = ""
    
    def to_cli_config(self) -> CLIConfig:
        """CLIConfigに変換"""
        return CLIConfig(
            project_path=self.project_path,
            output_path=self.output,
            verbose=self.verbose,
            quiet=self.quiet,
            skip_discovery=self.skip_discovery,
            skip_evaluation=self.skip_evaluation,
            skip_cdk_integration=self.skip_cdk,
            skip_report_generation=self.skip_report,
            output_format=self.format,
            include_action_plan=not self.no_action_plan,
            include_technical_details=not self.no_technical_details,
            timeout_seconds=self.timeout,
            max_concurrent_tasks=self.max_tasks,
            log_level=self.log_level,
            log_to_file=bool(self.log_file),
            log_file_path=self.log_file,
            config_file_path=self.config,
            custom_rules_path=self.rules
        )
    
    def validate_basic(self) -> List[str]:
        """基本的な妥当性をチェック"""
        errors = []
        
        # ヘルプやバージョン表示の場合はスキップ
        if self.help or self.version:
            return errors
        
        # プロジェクトパスの必須チェック
        if not self.project_path.strip():
            errors.append("プロジェクトパスが指定されていません")
        
        # 出力形式の検証
        if self.format not in ["markdown", "json", "both"]:
            errors.append(f"無効な出力形式: {self.format}")
        
        # ログレベルの検証
        if self.log_level not in ["DEBUG", "INFO", "WARNING", "ERROR"]:
            errors.append(f"無効なログレベル: {self.log_level}")
        
        # 数値範囲の検証
        if self.timeout <= 0:
            errors.append("タイムアウト時間は正の値である必要があります")
        
        if self.max_tasks <= 0:
            errors.append("最大タスク数は正の値である必要があります")
        
        return errors
```

## エラー関連データクラス

### CLIError
CLI固有のエラー情報用データクラス
```python
@dataclass
class CLIError:
    """CLIエラー情報"""
    error_type: str  # "config", "execution", "system", "user"
    error_code: str
    message: str
    details: str = ""
    
    # エラー発生場所
    unit: str = ""
    step: str = ""
    
    # 解決方法
    suggestion: str = ""
    documentation_link: str = ""
    
    # メタデータ
    timestamp: datetime = field(default_factory=datetime.now)
    
    def get_exit_code(self) -> int:
        """終了コードを取得"""
        exit_code_map = {
            "config": 1,    # 設定エラー
            "execution": 2, # 実行エラー
            "system": 3,    # システムエラー
            "user": 1       # ユーザーエラー
        }
        return exit_code_map.get(self.error_type, 1)
    
    def get_formatted_message(self) -> str:
        """フォーマット済みエラーメッセージを取得"""
        message_parts = [f"エラー [{self.error_code}]: {self.message}"]
        
        if self.details:
            message_parts.append(f"詳細: {self.details}")
        
        if self.unit:
            location = self.unit
            if self.step:
                location += f" - {self.step}"
            message_parts.append(f"発生場所: {location}")
        
        if self.suggestion:
            message_parts.append(f"解決方法: {self.suggestion}")
        
        if self.documentation_link:
            message_parts.append(f"参考: {self.documentation_link}")
        
        return "\n".join(message_parts)
    
    def to_dict(self) -> Dict[str, Any]:
        """辞書形式に変換"""
        return {
            "error_type": self.error_type,
            "error_code": self.error_code,
            "message": self.message,
            "details": self.details,
            "unit": self.unit,
            "step": self.step,
            "suggestion": self.suggestion,
            "documentation_link": self.documentation_link,
            "timestamp": self.timestamp.isoformat(),
            "exit_code": self.get_exit_code()
        }
```

## 設定管理関連データクラス

### LoggingConfig
ログ設定用データクラス
```python
@dataclass
class LoggingConfig:
    """ログ設定"""
    level: str = "INFO"
    format: str = "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
    
    # コンソール出力
    console_enabled: bool = True
    console_level: str = "INFO"
    
    # ファイル出力
    file_enabled: bool = False
    file_path: str = ""
    file_level: str = "DEBUG"
    file_max_size_mb: int = 10
    file_backup_count: int = 5
    
    # 特殊設定
    verbose: bool = False
    quiet: bool = False
    
    def get_effective_console_level(self) -> str:
        """実効的なコンソールログレベルを取得"""
        if self.quiet:
            return "ERROR"
        elif self.verbose:
            return "DEBUG"
        else:
            return self.console_level
    
    def validate(self) -> List[str]:
        """設定の妥当性をチェック"""
        errors = []
        
        valid_levels = ["DEBUG", "INFO", "WARNING", "ERROR"]
        
        if self.level not in valid_levels:
            errors.append(f"無効なログレベル: {self.level}")
        
        if self.console_level not in valid_levels:
            errors.append(f"無効なコンソールログレベル: {self.console_level}")
        
        if self.file_level not in valid_levels:
            errors.append(f"無効なファイルログレベル: {self.file_level}")
        
        if self.file_enabled and not self.file_path.strip():
            errors.append("ファイル出力が有効ですがファイルパスが指定されていません")
        
        if self.file_max_size_mb <= 0:
            errors.append("ファイル最大サイズは正の値である必要があります")
        
        if self.file_backup_count < 0:
            errors.append("バックアップファイル数は0以上である必要があります")
        
        return errors
    
    def to_logging_dict(self) -> Dict[str, Any]:
        """Python loggingモジュール用の設定辞書を生成"""
        config = {
            "version": 1,
            "disable_existing_loggers": False,
            "formatters": {
                "standard": {
                    "format": self.format
                }
            },
            "handlers": {},
            "loggers": {
                "": {  # root logger
                    "level": self.level,
                    "handlers": []
                }
            }
        }
        
        # コンソールハンドラー
        if self.console_enabled:
            config["handlers"]["console"] = {
                "class": "logging.StreamHandler",
                "level": self.get_effective_console_level(),
                "formatter": "standard",
                "stream": "ext://sys.stdout"
            }
            config["loggers"][""]["handlers"].append("console")
        
        # ファイルハンドラー
        if self.file_enabled:
            config["handlers"]["file"] = {
                "class": "logging.handlers.RotatingFileHandler",
                "level": self.file_level,
                "formatter": "standard",
                "filename": self.file_path,
                "maxBytes": self.file_max_size_mb * 1024 * 1024,
                "backupCount": self.file_backup_count
            }
            config["loggers"][""]["handlers"].append("file")
        
        return config
```

---
*作成日: 2025年12月13日*
*Unit5 - ステップ1: データ構造設計*