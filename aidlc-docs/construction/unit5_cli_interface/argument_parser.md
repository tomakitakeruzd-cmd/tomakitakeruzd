# Unit5: CLI・インターフェースサービス - コマンドライン解析サービス設計

## 概要
コマンドライン引数の解析、検証、設定オブジェクト生成を行うサービスの設計を行います。
使いやすく、拡張可能なCLIインターフェースを提供します。

## ArgumentParser サービス設計

### 基本クラス構造
```python
import argparse
from typing import List, Optional
from .data_structures import CLIConfig, OutputFormat, LogLevel

class ArgumentParser:
    """コマンドライン引数解析サービス"""
    
    def __init__(self):
        self.parser = self._create_parser()
    
    def parse_arguments(self, args: Optional[List[str]] = None) -> CLIConfig:
        """コマンドライン引数を解析してCLIConfigを生成"""
        parsed_args = self.parser.parse_args(args)
        return self._create_config(parsed_args)
    
    def _create_parser(self) -> argparse.ArgumentParser:
        """ArgumentParserの設定"""
        # 実装詳細は後述
        pass
    
    def _create_config(self, args: argparse.Namespace) -> CLIConfig:
        """解析結果からCLIConfigを生成"""
        # 実装詳細は後述
        pass
```

### コマンドライン引数定義

#### 基本引数
```python
def _create_parser(self) -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog='aidlc',
        description='AWS Well-Architected Framework レビューAIエージェント',
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog=self._get_usage_examples()
    )
    
    # 必須引数
    parser.add_argument(
        'project_path',
        help='分析対象のプロジェクトパス'
    )
    
    # オプション引数
    parser.add_argument(
        '--pillars', '-p',
        nargs='+',
        choices=['security', 'reliability', 'performance', 'cost', 'operational'],
        default=['security'],
        help='評価対象の柱を指定 (デフォルト: security)'
    )
    
    parser.add_argument(
        '--output', '-o',
        help='レポート出力パス (デフォルト: {project_path}/reports/)'
    )
    
    parser.add_argument(
        '--format', '-f',
        choices=['markdown', 'json'],
        default='markdown',
        help='出力形式 (デフォルト: markdown)'
    )
    
    parser.add_argument(
        '--verbose', '-v',
        action='store_true',
        help='詳細ログを出力'
    )
    
    parser.add_argument(
        '--quiet', '-q',
        action='store_true',
        help='進捗表示を抑制（CI/CD用）'
    )
    
    parser.add_argument(
        '--log-level',
        choices=['error', 'warning', 'info', 'debug'],
        default='info',
        help='ログレベル (デフォルト: info)'
    )
    
    return parser
```

#### 使用例表示
```python
def _get_usage_examples(self) -> str:
    """使用例を返す"""
    return """
使用例:
  # 基本的な実行
  aidlc ./my-cdk-project
  
  # セキュリティ柱のみ評価
  aidlc ./my-cdk-project --pillars security
  
  # 複数柱を評価
  aidlc ./my-cdk-project --pillars security reliability
  
  # 出力パス指定
  aidlc ./my-cdk-project --output ./reports/
  
  # CI/CD用（静寂モード）
  aidlc ./my-cdk-project --quiet --format json
  
  # デバッグモード
  aidlc ./my-cdk-project --verbose --log-level debug
"""
```

### 設定オブジェクト生成

```python
def _create_config(self, args: argparse.Namespace) -> CLIConfig:
    """解析結果からCLIConfigを生成"""
    
    # 出力パスの決定
    output_path = args.output
    if output_path is None:
        output_path = f"{args.project_path}/reports"
    
    # 設定オブジェクト生成
    config = CLIConfig(
        project_path=args.project_path,
        selected_pillars=args.pillars,
        output_format=OutputFormat(args.format),
        output_path=output_path,
        verbose=args.verbose,
        log_level=LogLevel(args.log_level),
        quiet_mode=args.quiet,
        exit_on_error=True  # CLI実行時は常にTrue
    )
    
    return config
```

## ArgumentValidator サービス設計

### 引数検証クラス
```python
import os
from pathlib import Path
from .data_structures import CLIError, ErrorType

class ArgumentValidator:
    """コマンドライン引数の検証サービス"""
    
    def validate_config(self, config: CLIConfig) -> List[CLIError]:
        """CLIConfigの検証を実行"""
        errors = []
        
        # プロジェクトパス検証
        errors.extend(self._validate_project_path(config.project_path))
        
        # 出力パス検証
        errors.extend(self._validate_output_path(config.output_path))
        
        # 柱選択検証
        errors.extend(self._validate_pillars(config.selected_pillars))
        
        return errors
    
    def _validate_project_path(self, project_path: str) -> List[CLIError]:
        """プロジェクトパスの検証"""
        errors = []
        
        if not project_path:
            errors.append(CLIError(
                error_type=ErrorType.CONFIGURATION_ERROR,
                message="プロジェクトパスが指定されていません"
            ))
            return errors
        
        path = Path(project_path)
        
        if not path.exists():
            errors.append(CLIError(
                error_type=ErrorType.CONFIGURATION_ERROR,
                message=f"指定されたプロジェクトパスが存在しません: {project_path}"
            ))
        elif not path.is_dir():
            errors.append(CLIError(
                error_type=ErrorType.CONFIGURATION_ERROR,
                message=f"指定されたパスはディレクトリではありません: {project_path}"
            ))
        
        return errors
    
    def _validate_output_path(self, output_path: str) -> List[CLIError]:
        """出力パスの検証"""
        errors = []
        
        if not output_path:
            return errors  # None/空文字は許可（デフォルト値使用）
        
        path = Path(output_path)
        parent_dir = path.parent
        
        if not parent_dir.exists():
            errors.append(CLIError(
                error_type=ErrorType.CONFIGURATION_ERROR,
                message=f"出力パスの親ディレクトリが存在しません: {parent_dir}"
            ))
        elif not os.access(parent_dir, os.W_OK):
            errors.append(CLIError(
                error_type=ErrorType.CONFIGURATION_ERROR,
                message=f"出力パスに書き込み権限がありません: {parent_dir}"
            ))
        
        return errors
    
    def _validate_pillars(self, pillars: List[str]) -> List[CLIError]:
        """柱選択の検証"""
        errors = []
        
        if not pillars:
            errors.append(CLIError(
                error_type=ErrorType.CONFIGURATION_ERROR,
                message="評価対象の柱が指定されていません"
            ))
            return errors
        
        valid_pillars = {'security', 'reliability', 'performance', 'cost', 'operational'}
        invalid_pillars = set(pillars) - valid_pillars
        
        if invalid_pillars:
            errors.append(CLIError(
                error_type=ErrorType.CONFIGURATION_ERROR,
                message=f"無効な柱が指定されています: {', '.join(invalid_pillars)}"
            ))
        
        # MVP制限: セキュリティ柱のみサポート
        unsupported_pillars = set(pillars) - {'security'}
        if unsupported_pillars:
            errors.append(CLIError(
                error_type=ErrorType.CONFIGURATION_ERROR,
                message=f"MVPでは以下の柱はサポートされていません: {', '.join(unsupported_pillars)}"
            ))
        
        return errors
```

## ヘルプ・使用方法表示サービス設計

### HelpFormatter クラス
```python
class HelpFormatter:
    """ヘルプ・使用方法表示サービス"""
    
    def show_help(self, parser: argparse.ArgumentParser) -> None:
        """ヘルプを表示"""
        parser.print_help()
    
    def show_version(self) -> None:
        """バージョン情報を表示"""
        print("AIDLC (AWS Well-Architected Framework Review AI Agent) v1.0.0-MVP")
        print("Copyright (c) 2025")
    
    def show_examples(self) -> None:
        """詳細な使用例を表示"""
        examples = """
詳細な使用例:

1. 基本的な実行
   aidlc ./my-cdk-project
   → セキュリティ柱を評価し、./my-cdk-project/reports/ にMarkdownレポートを出力

2. 出力パス指定
   aidlc ./my-cdk-project --output ./custom-reports/
   → 指定したパスにレポートを出力

3. CI/CDパイプライン統合
   aidlc ./my-cdk-project --quiet --format json --output ./reports/result.json
   → 進捗表示を抑制し、JSON形式で結果を出力

4. デバッグ実行
   aidlc ./my-cdk-project --verbose --log-level debug
   → 詳細なログとデバッグ情報を出力

5. ヘルプ表示
   aidlc --help
   → このヘルプを表示
"""
        print(examples)
```

## 統合サービス設計

### CLIArgumentService クラス
```python
class CLIArgumentService:
    """コマンドライン引数処理の統合サービス"""
    
    def __init__(self):
        self.parser = ArgumentParser()
        self.validator = ArgumentValidator()
        self.help_formatter = HelpFormatter()
    
    def process_arguments(self, args: Optional[List[str]] = None) -> CLIConfig:
        """コマンドライン引数を処理してCLIConfigを返す"""
        try:
            # 引数解析
            config = self.parser.parse_arguments(args)
            
            # 検証実行
            errors = self.validator.validate_config(config)
            
            if errors:
                # エラーがある場合は例外を発生
                error_messages = [str(error) for error in errors]
                raise ValueError("\n".join(error_messages))
            
            return config
            
        except SystemExit as e:
            # argparseのヘルプ表示等で発生
            raise e
        except Exception as e:
            # その他のエラー
            raise ValueError(f"コマンドライン引数の処理中にエラーが発生しました: {str(e)}")
```

## 拡張ポイント設計

### 将来拡張用インターフェース
```python
class ExtendedArgumentParser(ArgumentParser):
    """拡張機能用ArgumentParser（将来実装）"""
    
    def add_batch_arguments(self):
        """バッチ処理用引数追加"""
        # 将来実装
        pass
    
    def add_interactive_arguments(self):
        """インタラクティブモード用引数追加"""
        # 将来実装
        pass
    
    def add_config_file_arguments(self):
        """設定ファイル用引数追加"""
        # 将来実装
        pass
```

## 設計方針

### 使いやすさの重視
- 直感的なコマンド構造
- 分かりやすいエラーメッセージ
- 豊富な使用例の提供

### 拡張性の確保
- 新しいオプション追加のための拡張ポイント
- 設定ファイル対応の準備
- バッチ処理機能の拡張準備

### エラーハンドリング
- 適切なエラー分類と終了コード
- ユーザーフレンドリーなエラーメッセージ
- デバッグ情報の提供

---
*作成日: 2025年12月13日*
*ステップ2完了: コマンドライン解析サービス設計*