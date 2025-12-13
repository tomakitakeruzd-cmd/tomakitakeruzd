# Unit1: プロジェクト分析・発見エンジン - ファイル発見サービス設計

## ProjectDiscoveryService クラス設計

### クラス概要
CDK/CloudFormationプロジェクトのファイル発見を担当するメインサービス

```python
from pathlib import Path
from typing import List, Set, Optional
import os
import fnmatch
from concurrent.futures import ThreadPoolExecutor, as_completed
import logging

class ProjectDiscoveryService:
    """CDK/CloudFormationプロジェクトファイル発見サービス"""
    
    def __init__(self, max_workers: int = 4):
        self.max_workers = max_workers
        self.logger = logging.getLogger(__name__)
        
        # 除外ディレクトリ・ファイルパターン
        self.excluded_dirs = {
            'node_modules', '.git', '.venv', '__pycache__', 
            'venv', 'env', '.env', 'dist', 'build', 
            '.aws-cdk', 'cdk.out', '.pytest_cache'
        }
        
        self.excluded_file_patterns = {
            '*.pyc', '*.pyo', '*.pyd', '*.so', '*.egg-info',
            '*.log', '*.tmp', '*.cache', '.DS_Store',
            '*.js.map', '*.d.ts.map'
        }
        
        # CDK/CloudFormation関連ファイル拡張子
        self.cdk_extensions = {'.ts', '.py', '.js'}
        self.cf_extensions = {'.yaml', '.yml', '.json'}
        self.config_files = {
            'cdk.json', 'package.json', 'requirements.txt',
            'tsconfig.json', 'jest.config.js', 'setup.py'
        }
    
    def discover_project(self, project_path: str) -> ProjectInfo:
        """プロジェクト全体の発見・分析を実行"""
        path = Path(project_path).resolve()
        
        if not path.exists():
            raise FileNotFoundError(f"Project path does not exist: {project_path}")
        
        self.logger.info(f"Starting project discovery: {path}")
        
        # 1. プロジェクトタイプの判定
        project_type = self._determine_project_type(path)
        
        # 2. ファイル発見
        all_files = self._discover_files(path)
        
        # 3. 設定ファイル発見
        config_files = self._find_config_files(path)
        
        # 4. ProjectInfo作成
        project_info = ProjectInfo(
            project_path=path,
            project_type=project_type,
            files=all_files,
            config_files=config_files,
            total_files=len(all_files),
            discovery_timestamp=self._get_timestamp()
        )
        
        self.logger.info(f"Discovery completed: {len(all_files)} files found")
        return project_info
    
    def _determine_project_type(self, path: Path) -> str:
        """プロジェクトタイプを判定"""
        # cdk.json の存在確認
        if (path / 'cdk.json').exists():
            # package.json があれば TypeScript
            if (path / 'package.json').exists():
                return ProjectType.CDK_TYPESCRIPT.value
            # requirements.txt があれば Python
            elif (path / 'requirements.txt').exists() or (path / 'setup.py').exists():
                return ProjectType.CDK_PYTHON.value
        
        # CloudFormation テンプレートファイルの存在確認
        cf_patterns = ['*.yaml', '*.yml', '*.json']
        for pattern in cf_patterns:
            if list(path.glob(pattern)):
                # template.yaml/json があれば CloudFormation
                if (path / 'template.yaml').exists() or (path / 'template.json').exists():
                    return ProjectType.CLOUDFORMATION.value
        
        # デフォルトは CDK TypeScript
        return ProjectType.CDK_TYPESCRIPT.value
    
    def _discover_files(self, path: Path) -> List[ProjectFile]:
        """ファイル発見の並列実行"""
        all_files = []
        
        # ディレクトリ走査
        file_paths = []
        for root, dirs, files in os.walk(path):
            # 除外ディレクトリをスキップ
            dirs[:] = [d for d in dirs if d not in self.excluded_dirs]
            
            for file in files:
                file_path = Path(root) / file
                if self._should_include_file(file_path):
                    file_paths.append(file_path)
        
        # 並列でファイル解析
        with ThreadPoolExecutor(max_workers=self.max_workers) as executor:
            future_to_path = {
                executor.submit(self._analyze_file, fp, path): fp 
                for fp in file_paths
            }
            
            for future in as_completed(future_to_path):
                try:
                    project_file = future.result()
                    if project_file:
                        all_files.append(project_file)
                except Exception as e:
                    file_path = future_to_path[future]
                    self.logger.warning(f"Failed to analyze {file_path}: {e}")
        
        return all_files
    
    def _should_include_file(self, file_path: Path) -> bool:
        """ファイルを解析対象に含めるかどうかを判定"""
        # 除外パターンチェック
        for pattern in self.excluded_file_patterns:
            if fnmatch.fnmatch(file_path.name, pattern):
                return False
        
        # 拡張子チェック
        suffix = file_path.suffix.lower()
        return (suffix in self.cdk_extensions or 
                suffix in self.cf_extensions or
                file_path.name in self.config_files)
    
    def _analyze_file(self, file_path: Path, project_root: Path) -> Optional[ProjectFile]:
        """個別ファイルの解析"""
        try:
            # ファイル基本情報
            stat = file_path.stat()
            relative_path = file_path.relative_to(project_root)
            
            # ファイルタイプ判定
            file_type = self._determine_file_type(file_path)
            language = self._determine_language(file_path)
            
            # ファイル内容解析（メソッド定義まで）
            imports, aws_services, classes, methods = self._parse_file_content(file_path)
            
            return ProjectFile(
                file_path=file_path,
                relative_path=relative_path,
                file_type=file_type,
                language=language,
                size_bytes=stat.st_size,
                imports=imports,
                aws_services=aws_services,
                class_definitions=classes,
                method_definitions=methods,
                last_modified=self._format_timestamp(stat.st_mtime),
                analysis_timestamp=self._get_timestamp()
            )
            
        except Exception as e:
            self.logger.error(f"Error analyzing file {file_path}: {e}")
            return None
    
    def _determine_file_type(self, file_path: Path) -> str:
        """ファイルタイプを判定"""
        name = file_path.name.lower()
        stem = file_path.stem.lower()
        
        # 設定ファイル
        if name in self.config_files:
            return FileType.CONFIG.value
        
        # テストファイル
        if 'test' in stem or 'spec' in stem:
            return FileType.TEST.value
        
        # CDKファイル
        if file_path.suffix in self.cdk_extensions:
            if 'stack' in stem:
                return FileType.STACK.value
            elif 'construct' in stem:
                return FileType.CONSTRUCT.value
            elif 'app' in stem or name == 'app.py' or name == 'app.ts':
                return FileType.APP.value
        
        return FileType.UNKNOWN.value
    
    def _determine_language(self, file_path: Path) -> str:
        """プログラミング言語を判定"""
        suffix = file_path.suffix.lower()
        language_map = {
            '.ts': 'typescript',
            '.js': 'javascript', 
            '.py': 'python',
            '.yaml': 'yaml',
            '.yml': 'yaml',
            '.json': 'json'
        }
        return language_map.get(suffix, 'unknown')
    
    def _find_config_files(self, path: Path) -> List[Path]:
        """設定ファイルを発見"""
        config_files = []
        for config_name in self.config_files:
            config_path = path / config_name
            if config_path.exists():
                config_files.append(config_path)
        return config_files
    
    def _get_timestamp(self) -> str:
        """現在のタイムスタンプを取得"""
        from datetime import datetime
        return datetime.now().isoformat()
    
    def _format_timestamp(self, timestamp: float) -> str:
        """タイムスタンプをフォーマット"""
        from datetime import datetime
        return datetime.fromtimestamp(timestamp).isoformat()
```

## CDKファイル発見ロジック詳細

### TypeScript CDK プロジェクト発見
```python
def _discover_typescript_cdk(self, path: Path) -> List[Path]:
    """TypeScript CDK ファイルの発見"""
    patterns = [
        '**/*.ts',
        '!**/*.d.ts',  # 型定義ファイルは除外
        '!**/node_modules/**',
        '!**/dist/**'
    ]
    
    files = []
    for pattern in patterns:
        if pattern.startswith('!'):
            # 除外パターンは後で処理
            continue
        files.extend(path.glob(pattern))
    
    # 除外パターンの適用
    excluded_patterns = [p[1:] for p in patterns if p.startswith('!')]
    filtered_files = []
    
    for file in files:
        should_exclude = False
        for exclude_pattern in excluded_patterns:
            if file.match(exclude_pattern):
                should_exclude = True
                break
        if not should_exclude:
            filtered_files.append(file)
    
    return filtered_files
```

### Python CDK プロジェクト発見
```python
def _discover_python_cdk(self, path: Path) -> List[Path]:
    """Python CDK ファイルの発見"""
    patterns = [
        '**/*.py',
        '!**/__pycache__/**',
        '!**/venv/**',
        '!**/.venv/**'
    ]
    
    files = []
    for pattern in patterns:
        if not pattern.startswith('!'):
            files.extend(path.glob(pattern))
    
    return files
```

## 除外ディレクトリ処理設計

### 除外ルール設定
```python
class ExclusionRules:
    """ファイル・ディレクトリ除外ルール"""
    
    # 標準除外ディレクトリ
    STANDARD_EXCLUDED_DIRS = {
        'node_modules', '.git', '.svn', '.hg',
        '__pycache__', '.pytest_cache',
        'venv', '.venv', 'env', '.env',
        'dist', 'build', 'target',
        '.aws-cdk', 'cdk.out',
        '.idea', '.vscode'
    }
    
    # 言語固有除外パターン
    LANGUAGE_SPECIFIC_EXCLUSIONS = {
        'typescript': {
            'dirs': {'dist', 'lib', 'coverage'},
            'files': {'*.js.map', '*.d.ts.map'}
        },
        'python': {
            'dirs': {'__pycache__', '.pytest_cache', 'build', 'dist'},
            'files': {'*.pyc', '*.pyo', '*.pyd'}
        }
    }
    
    def should_exclude_dir(self, dir_name: str, language: str = None) -> bool:
        """ディレクトリを除外すべきかどうかを判定"""
        if dir_name in self.STANDARD_EXCLUDED_DIRS:
            return True
        
        if language and language in self.LANGUAGE_SPECIFIC_EXCLUSIONS:
            lang_rules = self.LANGUAGE_SPECIFIC_EXCLUSIONS[language]
            if dir_name in lang_rules.get('dirs', set()):
                return True
        
        return False
```

### パフォーマンス最適化
```python
class PerformanceOptimizer:
    """ファイル発見のパフォーマンス最適化"""
    
    def __init__(self, max_file_size_mb: int = 10):
        self.max_file_size_bytes = max_file_size_mb * 1024 * 1024
    
    def should_analyze_file(self, file_path: Path) -> bool:
        """ファイルを解析すべきかどうかを判定"""
        try:
            # ファイルサイズチェック
            if file_path.stat().st_size > self.max_file_size_bytes:
                return False
            
            # バイナリファイルチェック
            if self._is_binary_file(file_path):
                return False
            
            return True
            
        except (OSError, IOError):
            return False
    
    def _is_binary_file(self, file_path: Path) -> bool:
        """バイナリファイルかどうかを判定"""
        try:
            with open(file_path, 'rb') as f:
                chunk = f.read(1024)
                return b'\0' in chunk
        except:
            return True
```

---
*作成日: 2025年12月13日*
*ステップ2完了: ファイル発見サービス設計*