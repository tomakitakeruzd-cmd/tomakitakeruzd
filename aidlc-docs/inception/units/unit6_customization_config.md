# Unit6: カスタマイズ・設定サービス

## ユニット概要
**責任範囲**: 評価対象柱の選択と組織固有ルールのカスタマイズ機能  
**ビジネス価値**: 組織のニーズに応じた柔軟な評価の実現  
**技術スタック**: Strands + Python  
**開発優先度**: 中（基本機能の後に実装）

## 含まれるユーザーストーリー

### US-013: 評価対象柱の選択
**ユーザーストーリー**:  
クラウドアーキテクトとして、プロジェクトの状況に応じて評価したい柱を選択し、必要な部分のみに焦点を当てた効率的な評価を実行したい。

**受け入れ基準**:
- [ ] CLIオプションによる柱選択
- [ ] インタラクティブな柱選択UI
- [ ] 設定ファイルでの柱指定
- [ ] 短縮形オプションの対応
- [ ] 選択された柱のみの評価実行
- [ ] 未評価柱の明確な表示

**優先度**: P2  
**見積もり**: 3ポイント

### US-014: 組織固有ルールのカスタマイズ
**ユーザーストーリー**:  
クラウドアーキテクトとして、組織固有のセキュリティポリシーやガバナンス要件を追加ルールとして定義し、標準評価に加えて適用したい。

**受け入れ基準**:
- [ ] カスタムルールの定義機能
- [ ] ルールの重要度・重み設定
- [ ] 組織テンプレートの作成・共有
- [ ] 標準ルールとの統合評価
- [ ] カスタムルール結果の分離表示

**優先度**: P3  
**見積もり**: 2ポイント

## 外部インターフェース

### 提供するインターフェース
```python
# 基本的なデータ構造とメソッド名
def load_configuration(config_path: str) -> Configuration
def select_pillars(available_pillars: List[str]) -> List[str]
def load_custom_rules(rules_path: str) -> CustomRules
def apply_custom_weights(evaluation: PillarEvaluation, weights: Dict[str, float]) -> PillarEvaluation
```

### データ構造
```python
class Configuration:
    selected_pillars: List[str]
    custom_rules: CustomRules
    output_settings: OutputSettings
    
class CustomRules:
    rules: List[CustomRule]
    weights: Dict[str, float]
    
class CustomRule:
    rule_id: str
    description: str
    severity: str
    check_function: str
    
class OutputSettings:
    format: str
    include_details: bool
    language: str
```

## 依存関係
**上流依存**: なし（設定提供）  
**下流提供先**: Unit2 (Well-Architected評価エンジン), Unit5 (CLI・インターフェースサービス)

## 開発上の注意点
- 設定ファイルの後方互換性
- カスタムルールの安全性検証
- 設定の妥当性チェック機能