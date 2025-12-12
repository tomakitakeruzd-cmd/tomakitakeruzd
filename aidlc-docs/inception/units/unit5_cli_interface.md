# Unit5: CLI・インターフェースサービス

## ユニット概要
**責任範囲**: コマンドライン・インタラクティブ・バッチ実行機能  
**ビジネス価値**: 様々な使用シーンに対応した使いやすいインターフェース  
**技術スタック**: Strands + Python  
**開発優先度**: 中（ユーザビリティ向上）

## 含まれるユーザーストーリー

### US-015: コマンドライン実行
**ユーザーストーリー**:  
クラウドアーキテクトとして、シンプルなコマンドライン操作でレビューを実行し、CI/CDパイプラインに組み込めるようにしたい。

**受け入れ基準**:
- [ ] 基本的なCLI実行（プロジェクトパス指定）
- [ ] オプション指定（柱選択、出力形式等）
- [ ] 進捗表示とログ出力
- [ ] エラー時の適切な終了コード
- [ ] ヘルプ・使用方法の表示
- [ ] バッチ処理対応

**優先度**: P2  
**見積もり**: 3ポイント

### US-016: インタラクティブモード
**ユーザーストーリー**:  
クラウドアーキテクトとして、対話的なインターフェースで段階的に設定を行い、リアルタイムで結果を確認しながらレビューを進めたい。

**受け入れ基準**:
- [ ] 対話的な設定入力
- [ ] リアルタイム進捗表示
- [ ] 中間結果の確認機能
- [ ] 設定変更・再実行機能
- [ ] 結果の詳細表示・ドリルダウン

**優先度**: P3  
**見積もり**: 2ポイント

## 外部インターフェース

### 提供するインターフェース
```python
# 基本的なデータ構造とメソッド名
def parse_cli_arguments(args: List[str]) -> CLIConfig
def run_batch_mode(config: CLIConfig) -> ExecutionResult
def run_interactive_mode() -> ExecutionResult
def display_progress(current_step: str, progress: float) -> None
def handle_user_input(prompt: str) -> str
```

### データ構造
```python
class CLIConfig:
    project_path: str
    selected_pillars: List[str]
    output_format: str
    output_path: str
    verbose: bool
    
class ExecutionResult:
    success: bool
    execution_time: float
    output_files: List[str]
    error_messages: List[str]
```

## 依存関係
**上流依存**: 全ユニット（オーケストレーション役割）  
**下流提供先**: なし（ユーザーインターフェース）

## 開発上の注意点
- ユーザビリティとエラーメッセージの分かりやすさ
- 長時間実行時の進捗表示
- 異なるOS環境での動作保証