# 定量評価方法の詳細仕様

## スコア算出の基本構造

### 階層構造
```
総合スコア (0-100点)
├── 運用上の優秀性 (0-100点)
│   ├── 自動化レベル (0-100点)
│   │   ├── CI/CDパイプライン実装 (0-25点)
│   │   ├── デプロイメント自動化 (0-25点)
│   │   ├── ロールバック機能 (0-25点)
│   │   └── インフラ更新自動化 (0-25点)
│   ├── 監視・ログ設定 (0-100点)
│   └── IaCベストプラクティス (0-100点)
├── セキュリティ (0-100点)
├── 信頼性 (0-100点)
├── パフォーマンス効率 (0-100点)
├── コスト最適化 (0-100点)
└── 持続可能性 (0-100点)
```

## 具体的な点数算出方法

### 1. チェック項目ベースの評価

#### 基本パターン: バイナリチェック
```python
# 例: S3バケット暗号化
def check_s3_encryption(bucket_config):
    if bucket_config.has_encryption():
        return 100  # 実装済み
    else:
        return 0    # 未実装

# 例: IAM最小権限原則
def check_iam_least_privilege(iam_policies):
    violations = count_overprivileged_policies(iam_policies)
    if violations == 0:
        return 100
    elif violations <= 2:
        return 70   # 軽微な違反
    elif violations <= 5:
        return 40   # 中程度の違反
    else:
        return 0    # 重大な違反
```

#### 段階的評価パターン
```python
# 例: Multi-AZ設定
def check_multi_az_setup(resources):
    az_count = count_availability_zones(resources)
    if az_count >= 3:
        return 100  # 3AZ以上
    elif az_count == 2:
        return 80   # 2AZ
    elif az_count == 1:
        return 30   # 単一AZ（基本的な冗長性なし）
    else:
        return 0    # AZ設定なし
```

### 2. 各柱の詳細スコア算出

#### セキュリティ柱の例
```python
def calculate_security_score(cdk_analysis):
    # サブカテゴリごとの重み付け
    weights = {
        'access_control': 0.30,      # 30%
        'data_protection': 0.25,     # 25%
        'network_security': 0.25,    # 25%
        'logging_monitoring': 0.20   # 20%
    }
    
    scores = {
        'access_control': calculate_access_control_score(cdk_analysis),
        'data_protection': calculate_data_protection_score(cdk_analysis),
        'network_security': calculate_network_security_score(cdk_analysis),
        'logging_monitoring': calculate_logging_score(cdk_analysis)
    }
    
    weighted_score = sum(scores[category] * weights[category] 
                        for category in scores)
    return weighted_score
```

#### アクセス制御スコアの詳細
```python
def calculate_access_control_score(cdk_analysis):
    checks = [
        ('iam_least_privilege', check_iam_least_privilege, 40),
        ('mfa_enabled', check_mfa_configuration, 20),
        ('resource_based_policies', check_resource_policies, 20),
        ('role_assumption_conditions', check_role_conditions, 20)
    ]
    
    total_score = 0
    for check_name, check_function, max_points in checks:
        # 各チェックは0-100の結果を返す
        check_result = check_function(cdk_analysis)
        # 最大点数で重み付け
        total_score += (check_result / 100) * max_points
    
    return total_score
```

### 3. 実装レベル別の点数配分

#### レベル定義と点数
```python
IMPLEMENTATION_LEVELS = {
    'not_implemented': 0,      # 未実装
    'basic': 25,              # 基本実装
    'standard': 50,           # 標準実装
    'advanced': 75,           # 高度実装
    'best_practice': 100      # ベストプラクティス
}

# 例: Auto Scaling設定評価
def evaluate_auto_scaling(auto_scaling_config):
    if not auto_scaling_config.exists():
        return IMPLEMENTATION_LEVELS['not_implemented']
    
    score = IMPLEMENTATION_LEVELS['basic']  # 基本点
    
    # 追加機能による加点
    if auto_scaling_config.has_target_tracking():
        score += 15
    if auto_scaling_config.has_predictive_scaling():
        score += 15
    if auto_scaling_config.has_custom_metrics():
        score += 15
    if auto_scaling_config.has_lifecycle_hooks():
        score += 10
    if auto_scaling_config.has_warm_pools():
        score += 20
    
    return min(score, 100)  # 最大100点
```

### 4. 重要度による重み付け

#### 重要度レベル
```python
SEVERITY_WEIGHTS = {
    'critical': 1.0,    # セキュリティ重大項目
    'high': 0.8,        # 高重要度
    'medium': 0.6,      # 中重要度
    'low': 0.4          # 低重要度
}

# 例: セキュリティ項目の重み付け
SECURITY_CHECKS = [
    ('encryption_at_rest', 'critical'),
    ('encryption_in_transit', 'critical'),
    ('iam_root_access', 'critical'),
    ('public_access_block', 'high'),
    ('vpc_flow_logs', 'medium'),
    ('cloudtrail_enabled', 'high')
]
```

### 5. 総合スコア算出

#### 柱間の重み付け
```python
def calculate_overall_score(pillar_scores, weights=None):
    if weights is None:
        # デフォルト重み（均等）
        weights = {
            'operational_excellence': 1/6,
            'security': 1/6,
            'reliability': 1/6,
            'performance_efficiency': 1/6,
            'cost_optimization': 1/6,
            'sustainability': 1/6
        }
    
    # 組織によるカスタム重み付け例
    # weights = {
    #     'security': 0.25,           # セキュリティ重視
    #     'reliability': 0.20,
    #     'operational_excellence': 0.20,
    #     'performance_efficiency': 0.15,
    #     'cost_optimization': 0.15,
    #     'sustainability': 0.05
    # }
    
    weighted_score = sum(pillar_scores[pillar] * weights[pillar] 
                        for pillar in pillar_scores)
    return weighted_score
```

## スコア表示とレポート

### スコア区分
```python
def get_score_grade(score):
    if score >= 90:
        return "優秀", "green"
    elif score >= 70:
        return "良好", "blue"
    elif score >= 50:
        return "普通", "yellow"
    else:
        return "要改善", "red"
```

### 改善優先度の算出
```python
def calculate_improvement_priority(check_result):
    impact = check_result['severity_weight']  # 重要度
    effort = check_result['implementation_effort']  # 実装工数
    current_score = check_result['current_score']
    
    # 優先度 = (影響度 × (100 - 現在スコア)) / 実装工数
    priority = (impact * (100 - current_score)) / effort
    return priority
```

## 実装例: CloudFormationテンプレート解析

### リソース解析による点数算出
```python
def analyze_cloudformation_template(template):
    resources = template['Resources']
    scores = {}
    
    # S3バケットのセキュリティチェック
    s3_buckets = [r for r in resources.values() 
                  if r['Type'] == 'AWS::S3::Bucket']
    
    s3_security_score = 0
    for bucket in s3_buckets:
        bucket_score = 0
        
        # 暗号化設定チェック (25点)
        if 'BucketEncryption' in bucket.get('Properties', {}):
            bucket_score += 25
        
        # パブリックアクセスブロック (25点)
        if 'PublicAccessBlockConfiguration' in bucket.get('Properties', {}):
            bucket_score += 25
        
        # バージョニング (25点)
        if bucket.get('Properties', {}).get('VersioningConfiguration', {}).get('Status') == 'Enabled':
            bucket_score += 25
        
        # ログ設定 (25点)
        if 'LoggingConfiguration' in bucket.get('Properties', {}):
            bucket_score += 25
        
        s3_security_score += bucket_score
    
    # 平均スコア算出
    if s3_buckets:
        scores['s3_security'] = s3_security_score / len(s3_buckets)
    
    return scores
```

この詳細仕様により、客観的で再現可能な評価が実現できます。

---
*作成日: 2025年12月12日*