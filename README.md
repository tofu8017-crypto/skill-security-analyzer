# Skill Security Analyzer

Claude Code スキルのセキュリティを自動分析し、日本語レポートを生成するスキルです。

## 機能

- GitHub リポジトリまたはローカルのスキルを分析
- 危険なコードパターン（exec, eval, shell 等）を検出
- OWASP Agentic AI Top 10 に基づくリスク評価
- GitHub リポジトリの信頼性評価（スター数、更新頻度など）
- **日本語で人間が即判断できるレポート**を生成

## インストール

```bash
# スキルディレクトリにクローン
git clone https://github.com/tofu8017-crypto/skill-security-analyzer.git ~/.claude/skills/skill-security-analyzer
```

または手動でファイルをコピー：

```
~/.claude/skills/skill-security-analyzer/
├── SKILL.md
└── references/
    ├── dangerous_patterns.yaml
    └── owasp_mapping.yaml
```

## 使い方

新しい Claude Code セッションで：

```bash
# GitHub リポジトリのスキルを分析
/skill-security-analyzer owner/repo

# サブディレクトリ指定
/skill-security-analyzer anthropics/skills --path=skills/pdf

# ローカルスキルを分析
/skill-security-analyzer ~/.claude/skills/my-skill

# 複数スキル比較
/skill-security-analyzer owner/repo1 owner/repo2 --compare
```

## 出力例

### リスク分類

| スコア | バッジ | 分類 |
|--------|--------|------|
| 80-100 | 🟢 | 安全 |
| 50-79 | 🟡 | 注意 |
| 0-49 | 🔴 | 危険 |

### レポート例

```markdown
# 🔍 スキルセキュリティ分析レポート

## 📋 基本情報

| 項目 | 内容 |
|------|------|
| **スキル名** | example-skill |
| **リスクレベル** | 🟡 注意 |
| **スコア** | **65/100** |

## 📝 このスキルは何をするか

このスキルは...（平易な日本語で説明）

## ⚠️ セキュリティ評価

> 🟡 **注意**: いくつかの懸念点があります。

### 検出された問題
- 🟡 **警告**: 外部APIへのHTTPリクエストが含まれています
```

## 評価基準

### カテゴリ別重み

| カテゴリ | 重み | 評価内容 |
|---------|------|---------|
| フロントマター設定 | 25% | allowed-tools の制限状況 |
| コードパターン | 35% | exec/eval/shell 等の危険関数 |
| GitHub 信頼性 | 20% | スター数、更新頻度 |
| OWASP 準拠 | 20% | Agentic AI Top 10 リスク |

### 検出する危険パターン

- **Critical**: `eval()`, `exec()`, `subprocess`, `os.system`, `shell=True`
- **High**: 外部HTTP通信、環境変数アクセス、pickle/yaml デシリアライズ
- **Medium**: ファイル書き込み、動的インポート
- **Low**: 難読化の兆候

## 制限事項

- 絶対的な安全保証ではなく、指標ベースの評価です
- 静的解析のみで、実行時の挙動は評価しません
- 高度な難読化コードは検出困難な場合があります

## ライセンス

MIT License

## 関連リンク

- [Claude Code Skills Documentation](https://docs.anthropic.com/en/docs/claude-code/skills)
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/)
- [SkillsMP - Agent Skills Marketplace](https://skillsmp.com/)
