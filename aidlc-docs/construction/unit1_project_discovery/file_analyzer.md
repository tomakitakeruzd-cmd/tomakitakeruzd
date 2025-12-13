# Unit1: プロジェクト分析・発見エンジン - ファイル解析サービス設計

## FileAnalyzer クラス設計

### クラス概要
個別ファイルの詳細解析（メソッド定義まで）を担当するサービス

```python
import ast
import re
from pathlib import Path
from typing import List, Tuple, Dict, Set
import logging
from abc import ABC, abstractmethod

class FileAnalyzer:
    """ファイル内容解析サービス"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
        self.parsers = {
            'python': PythonFileParser(),
            'typescript': TypeScriptFileParser(),
            'javascript': JavaScriptFileParser(),
            'yaml': YamlFileParser(),
            'json': JsonFileParser()
        }
    
    def parse_file_content(self, file_path: Path) -> Tuple[List[str], List[str], List[str], List[str]]:
        """
        ファイル内容を解析してメソッド定義まで抽出
        
        Returns:
            Tuple[imports, aws_services, class_definitions, method_definitions]
        """
        try:
            language = self._determine_language(file_path)
            parser = self.parsers.get(language)
            
            if not parser:
                self.logger.warning(f"No parser available for language: {language}")
                return [], [], [], []
            
            with open(file_path, 'r', encoding='utf-8') as f:
                content = f.read()
            
            return parser.parse(content, file_path)
            
        except Exception as e:
            self.logger.error(f"Error parsing file {file_path}: {e}")
            return [], [], [], []
    
    def _determine_language(self, file_path: Path) -> str:
        """ファイルの言語を判定"""
        suffix = file_path.suffix.lower()
        language_map = {
            '.py': 'python',
            '.ts': 'typescript',
            '.js': 'javascript',
            '.yaml': 'yaml',
            '.yml': 'yaml',
            '.json': 'json'
        }
        return language_map.get(suffix, 'unknown')
```

## 言語別パーサー設計

### 抽象基底クラス
```python
class FileParser(ABC):
    """ファイルパーサーの抽象基底クラス"""
    
    @abstractmethod
    def parse(self, content: str, file_path: Path) -> Tuple[List[str], List[str], List[str], List[str]]:
        """
        ファイル内容を解析
        
        Returns:
            Tuple[imports, aws_services, class_definitions, method_definitions]
        """
        pass
    
    def extract_aws_services(self, content: str) -> List[str]:
        """AWS サービスを識別"""
        services = set()
        
        # AWS サービス識別パターン
        aws_patterns = {
            's3': [r'S3\b', r'Bucket\b', r's3\.', r'aws-s3'],
            'lambda': [r'Lambda\b', r'Function\b', r'lambda\.', r'aws-lambda'],
            'dynamodb': [r'DynamoDB\b', r'Table\b', r'dynamodb\.', r'aws-dynamodb'],
            'apigateway': [r'ApiGateway\b', r'RestApi\b', r'apigateway\.', r'aws-apigateway'],
            'iam': [r'IAM\b', r'Role\b', r'Policy\b', r'iam\.', r'aws-iam'],
            'ec2': [r'EC2\b', r'Instance\b', r'VPC\b', r'ec2\.', r'aws-ec2'],
            'rds': [r'RDS\b', r'Database\b', r'rds\.', r'aws-rds'],
            'cloudformation': [r'CloudFormation\b', r'Stack\b', r'cloudformation\.'],
            'sns': [r'SNS\b', r'Topic\b', r'sns\.', r'aws-sns'],
            'sqs': [r'SQS\b', r'Queue\b', r'sqs\.', r'aws-sqs'],
            'cloudwatch': [r'CloudWatch\b', r'Alarm\b', r'cloudwatch\.', r'aws-cloudwatch'],
            'kinesis': [r'Kinesis\b', r'Stream\b', r'kinesis\.', r'aws-kinesis']
        }
        
        for service, patterns in aws_patterns.items():
            for pattern in patterns:
                if re.search(pattern, content, re.IGNORECASE):
                    services.add(service)
                    break
        
        return sorted(list(services))
```

### Python ファイルパーサー
```python
class PythonFileParser(FileParser):
    """Python ファイル専用パーサー"""
    
    def parse(self, content: str, file_path: Path) -> Tuple[List[str], List[str], List[str], List[str]]:
        """Python ファイルの解析"""
        try:
            tree = ast.parse(content)
            
            imports = self._extract_imports(tree)
            classes = self._extract_classes(tree)
            methods = self._extract_methods(tree)
            aws_services = self.extract_aws_services(content)
            
            return imports, aws_services, classes, methods
            
        except SyntaxError as e:
            self.logger.warning(f"Python syntax error in {file_path}: {e}")
            # フォールバック: 正規表現ベースの解析
            return self._fallback_parse_python(content)
    
    def _extract_imports(self, tree: ast.AST) -> List[str]:
        """import 文を抽出"""
        imports = []
        
        for node in ast.walk(tree):
            if isinstance(node, ast.Import):
                for alias in node.names:
                    imports.append(alias.name)
            elif isinstance(node, ast.ImportFrom):
                module = node.module or ''
                for alias in node.names:
                    imports.append(f"{module}.{alias.name}")
        
        return imports
    
    def _extract_classes(self, tree: ast.AST) -> List[str]:
        """クラス定義を抽出"""
        classes = []
        
        for node in ast.walk(tree):
            if isinstance(node, ast.ClassDef):
                # 基底クラス情報も含める
                bases = [self._get_node_name(base) for base in node.bases]
                class_info = f"{node.name}"
                if bases:
                    class_info += f"({', '.join(bases)})"
                classes.append(class_info)
        
        return classes
    
    def _extract_methods(self, tree: ast.AST) -> List[str]:
        """メソッド定義を抽出"""
        methods = []
        
        for node in ast.walk(tree):
            if isinstance(node, ast.FunctionDef):
                # 引数情報も含める
                args = [arg.arg for arg in node.args.args]
                method_info = f"{node.name}({', '.join(args)})"
                methods.append(method_info)
        
        return methods
    
    def _get_node_name(self, node: ast.AST) -> str:
        """AST ノードから名前を取得"""
        if isinstance(node, ast.Name):
            return node.id
        elif isinstance(node, ast.Attribute):
            return f"{self._get_node_name(node.value)}.{node.attr}"
        else:
            return str(node)
    
    def _fallback_parse_python(self, content: str) -> Tuple[List[str], List[str], List[str], List[str]]:
        """正規表現ベースのフォールバック解析"""
        imports = re.findall(r'^(?:from\s+\S+\s+)?import\s+([^\n]+)', content, re.MULTILINE)
        classes = re.findall(r'^class\s+(\w+)(?:\([^)]*\))?:', content, re.MULTILINE)
        methods = re.findall(r'^\s*def\s+(\w+)\s*\([^)]*\):', content, re.MULTILINE)
        aws_services = self.extract_aws_services(content)
        
        return imports, aws_services, classes, methods
```

### TypeScript ファイルパーサー
```python
class TypeScriptFileParser(FileParser):
    """TypeScript ファイル専用パーサー"""
    
    def parse(self, content: str, file_path: Path) -> Tuple[List[str], List[str], List[str], List[str]]:
        """TypeScript ファイルの解析（正規表現ベース）"""
        imports = self._extract_ts_imports(content)
        classes = self._extract_ts_classes(content)
        methods = self._extract_ts_methods(content)
        aws_services = self.extract_aws_services(content)
        
        return imports, aws_services, classes, methods
    
    def _extract_ts_imports(self, content: str) -> List[str]:
        """TypeScript import 文を抽出"""
        imports = []
        
        # import { ... } from '...'
        import_patterns = [
            r"import\s+\{([^}]+)\}\s+from\s+['\"]([^'\"]+)['\"]",
            r"import\s+(\w+)\s+from\s+['\"]([^'\"]+)['\"]",
            r"import\s+\*\s+as\s+(\w+)\s+from\s+['\"]([^'\"]+)['\"]"
        ]
        
        for pattern in import_patterns:
            matches = re.findall(pattern, content)
            for match in matches:
                if len(match) == 2:
                    imports.append(f"{match[1]}.{match[0]}")
                else:
                    imports.append(match[0])
        
        return imports
    
    def _extract_ts_classes(self, content: str) -> List[str]:
        """TypeScript クラス定義を抽出"""
        # class ClassName extends BaseClass implements Interface
        class_pattern = r'class\s+(\w+)(?:\s+extends\s+(\w+))?(?:\s+implements\s+([^{]+))?'
        matches = re.findall(class_pattern, content)
        
        classes = []
        for match in matches:
            class_name = match[0]
            extends = match[1] if match[1] else ''
            implements = match[2].strip() if match[2] else ''
            
            class_info = class_name
            if extends:
                class_info += f" extends {extends}"
            if implements:
                class_info += f" implements {implements}"
            
            classes.append(class_info)
        
        return classes
    
    def _extract_ts_methods(self, content: str) -> List[str]:
        """TypeScript メソッド定義を抽出"""
        methods = []
        
        # メソッド定義パターン
        method_patterns = [
            r'(\w+)\s*\([^)]*\)\s*:\s*[^{]+\s*{',  # method(): type {
            r'(\w+)\s*\([^)]*\)\s*{',              # method() {
            r'public\s+(\w+)\s*\([^)]*\)',         # public method()
            r'private\s+(\w+)\s*\([^)]*\)',        # private method()
            r'protected\s+(\w+)\s*\([^)]*\)'       # protected method()
        ]
        
        for pattern in method_patterns:
            matches = re.findall(pattern, content)
            methods.extend(matches)
        
        # 重複除去
        return list(set(methods))
```

### YAML/JSON ファイルパーサー
```python
class YamlFileParser(FileParser):
    """YAML ファイル専用パーサー（CloudFormation対応）"""
    
    def parse(self, content: str, file_path: Path) -> Tuple[List[str], List[str], List[str], List[str]]:
        """YAML ファイルの解析"""
        try:
            import yaml
            data = yaml.safe_load(content)
            
            aws_services = self._extract_cf_services(data)
            resources = self._extract_cf_resources(data)
            
            return [], aws_services, [], resources
            
        except Exception as e:
            self.logger.warning(f"YAML parsing error: {e}")
            return self._fallback_parse_yaml(content)
    
    def _extract_cf_services(self, data: dict) -> List[str]:
        """CloudFormation テンプレートから AWS サービスを抽出"""
        services = set()
        
        if isinstance(data, dict) and 'Resources' in data:
            for resource_name, resource_def in data['Resources'].items():
                if isinstance(resource_def, dict) and 'Type' in resource_def:
                    resource_type = resource_def['Type']
                    # AWS::S3::Bucket -> s3
                    if resource_type.startswith('AWS::'):
                        service = resource_type.split('::')[1].lower()
                        services.add(service)
        
        return sorted(list(services))
    
    def _extract_cf_resources(self, data: dict) -> List[str]:
        """CloudFormation リソース定義を抽出"""
        resources = []
        
        if isinstance(data, dict) and 'Resources' in data:
            for resource_name, resource_def in data['Resources'].items():
                if isinstance(resource_def, dict) and 'Type' in resource_def:
                    resources.append(f"{resource_name}: {resource_def['Type']}")
        
        return resources
    
    def _fallback_parse_yaml(self, content: str) -> Tuple[List[str], List[str], List[str], List[str]]:
        """正規表現ベースのフォールバック解析"""
        aws_services = self.extract_aws_services(content)
        resources = re.findall(r'^\s*(\w+):\s*$', content, re.MULTILINE)
        
        return [], aws_services, [], resources

class JsonFileParser(FileParser):
    """JSON ファイル専用パーサー"""
    
    def parse(self, content: str, file_path: Path) -> Tuple[List[str], List[str], List[str], List[str]]:
        """JSON ファイルの解析"""
        try:
            import json
            data = json.loads(content)
            
            if self._is_cloudformation_template(data):
                yaml_parser = YamlFileParser()
                return yaml_parser._extract_cf_services(data), [], [], yaml_parser._extract_cf_resources(data)
            else:
                aws_services = self.extract_aws_services(content)
                return [], aws_services, [], []
                
        except json.JSONDecodeError as e:
            self.logger.warning(f"JSON parsing error: {e}")
            return [], self.extract_aws_services(content), [], []
    
    def _is_cloudformation_template(self, data: dict) -> bool:
        """CloudFormation テンプレートかどうかを判定"""
        return (isinstance(data, dict) and 
                ('AWSTemplateFormatVersion' in data or 'Resources' in data))
```

## AWS サービス識別ロジック詳細

### 高度なサービス識別
```python
class AdvancedAWSServiceIdentifier:
    """高度な AWS サービス識別"""
    
    def __init__(self):
        # CDK コンストラクト名からサービスへのマッピング
        self.cdk_construct_mapping = {
            # S3
            'Bucket': 's3',
            'BucketNotification': 's3',
            'BucketPolicy': 's3',
            
            # Lambda
            'Function': 'lambda',
            'LayerVersion': 'lambda',
            'EventSourceMapping': 'lambda',
            
            # DynamoDB
            'Table': 'dynamodb',
            'GlobalTable': 'dynamodb',
            
            # API Gateway
            'RestApi': 'apigateway',
            'HttpApi': 'apigateway',
            'WebSocketApi': 'apigateway',
            
            # IAM
            'Role': 'iam',
            'Policy': 'iam',
            'User': 'iam',
            'Group': 'iam',
            
            # EC2
            'Instance': 'ec2',
            'Vpc': 'ec2',
            'Subnet': 'ec2',
            'SecurityGroup': 'ec2',
            
            # RDS
            'DatabaseInstance': 'rds',
            'DatabaseCluster': 'rds'
        }
    
    def identify_services_from_constructs(self, content: str) -> List[str]:
        """CDK コンストラクト名から AWS サービスを識別"""
        services = set()
        
        for construct, service in self.cdk_construct_mapping.items():
            # new Construct() パターン
            if re.search(rf'new\s+{construct}\s*\(', content):
                services.add(service)
            
            # import { Construct } パターン
            if re.search(rf'import\s*\{{[^}}]*{construct}[^}}]*\}}', content):
                services.add(service)
        
        return sorted(list(services))
    
    def identify_services_from_imports(self, imports: List[str]) -> List[str]:
        """import 文から AWS サービスを識別"""
        services = set()
        
        for imp in imports:
            # aws-cdk-lib/aws-s3 -> s3
            if 'aws-cdk-lib/aws-' in imp:
                service = imp.split('aws-')[-1].split('/')[0].split('.')[0]
                services.add(service)
            
            # @aws-cdk/aws-s3 -> s3
            elif '@aws-cdk/aws-' in imp:
                service = imp.split('aws-')[-1].split('/')[0].split('.')[0]
                services.add(service)
        
        return sorted(list(services))
```

---
*作成日: 2025年12月13日*
*ステップ3完了: ファイル解析サービス設計*