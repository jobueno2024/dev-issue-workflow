# dev-issue-workflow

[![GitHub Template](https://img.shields.io/badge/GitHub-Template-green)](https://github.com/ku/dev-issue-workflow/generate)

GitHub Issue から実装まで、SDD（仕様駆動設計）+ TDD（テスト駆動開発）による完全自動開発ワークフローを提供する Claude Code コマンドです。

---

## 📋 目次

- [English](#english-readme)
- [日本語](#日本語readme)

---

## English README

### Overview

**dev-issue** is a Claude Code command that automates the entire development workflow from GitHub Issue to Pull Request, combining Specification-Driven Design (SDD) and Test-Driven Development (TDD).

#### Features
- **Automated SDD**: Analyzes issues and generates comprehensive implementation plans
- **Security Review**: Detects OWASP Top 10 vulnerabilities before implementation
- **TDD RED/GREEN**: Creates tests first, then minimal implementation to pass them
- **Code Review**: Automatic refactoring review (DRY, function size, nesting depth, etc.)
- **Git Integration**: Conventional Commits format, automatic PR creation

#### Prerequisites
- Claude Code CLI/Extension installed
- GitHub CLI (`gh`) installed and authenticated
- Git configured for your project

### Installation

#### Option 1: Clone & Copy (Recommended)
```bash
git clone https://github.com/ku/dev-issue-workflow.git /tmp/dev-issue-workflow
cp -r /tmp/dev-issue-workflow/.claude/commands/* ~/.claude/commands/
cp -r /tmp/dev-issue-workflow/.claude/agents/* ~/.claude/agents/
```

#### Option 2: Use as Template Repository
Click the **"Use this template"** button on GitHub and clone the generated repository.

### Usage

```bash
/dev-issue <issue-number>
```

Example:
```bash
/dev-issue 123
```

The workflow will automatically:
1. Fetch the issue details from GitHub
2. Create a feature branch
3. Generate implementation design (SDD)
4. Conduct security review
5. Write tests (TDD RED phase)
6. Implement code (TDD GREEN phase)
7. Refactor code quality
8. Create a commit and push
9. Create a Pull Request

### Workflow Steps

| Step | Phase | Agent | Output |
|------|-------|-------|--------|
| 0 | Pre-flight | - | Verify environment, stash changes |
| 1 | Analysis | - | Extract requirements, acceptance criteria |
| 2 | Branching | - | Create feature/fix/refactor branch |
| 3 | SDD | planner | Implementation plan & architecture |
| 4 | Security | security-reviewer | Vulnerability assessment |
| 5 | RED | tdd-guide | Test suite (failing) |
| 6 | GREEN | tdd-guide | Implementation (all tests passing) |
| 7 | REFACTOR | code-reviewer | Code quality improvements |
| 8 | Commit | - | Conventional commit message |
| 9 | PR | - | Pull request with summary |

### Project Configuration (CLAUDE.md)

For optimal results, each project should have a `.claude/CLAUDE.md` file defining:
- Codebase structure
- Coding conventions
- Test frameworks and patterns
- Security requirements

Example:
```yaml
# Project: my-app
## Language: Python
## Framework: Django
## Testing: pytest
## Rules: [development-workflow, git-workflow, code-review]
```

### Troubleshooting

**Issue not found**: Check GitHub CLI authentication
```bash
gh auth status
```

**Tests fail on implementation**: The command will retry up to 3 times. Check error messages for root cause.

**PR creation fails**: Verify that the branch is up-to-date and pushed to origin.

### License

MIT

---

## 日本語README

### 概要

**dev-issue** は GitHub Issue から Pull Request 作成までを自動化する Claude Code コマンドです。仕様駆動設計（SDD）とテスト駆動開発（TDD）を組み合わせた完全な開発ワークフローを実行します。

#### 特徴
- **自動SDD設計**: Issue を解析し、詳細な実装計画を生成
- **セキュリティ審査**: OWASP Top 10 の脆弱性を実装前に検出
- **TDD RED/GREENフェーズ**: テストファーストで堅牢なコードを実装
- **コード品質レビュー**: DRY原則・関数サイズ・ネスト深さの自動改善
- **Git連携**: Conventional Commits 形式、自動PR作成

#### 前提条件
- Claude Code CLI・拡張機能がインストール済み
- GitHub CLI (`gh`) インストール・認証済み
- プロジェクトが git リポジトリ化済み

### インストール

#### 方法1: Clone & Copy（推奨）
```bash
git clone https://github.com/ku/dev-issue-workflow.git /tmp/dev-issue-workflow
cp -r /tmp/dev-issue-workflow/.claude/commands/* ~/.claude/commands/
cp -r /tmp/dev-issue-workflow/.claude/agents/* ~/.claude/agents/
```

#### 方法2: Template リポジトリ
GitHub の **"Use this template"** ボタンをクリックして新しいリポジトリを生成し、clone してください。

### 使い方

```bash
/dev-issue <issue番号>
```

例：
```bash
/dev-issue 123
```

ワークフローは以下を自動実行します：
1. GitHub から issue 情報を取得
2. ブランチを作成
3. 実装設計を生成（SDD）
4. セキュリティ審査を実施
5. テストを作成（TDD RED フェーズ）
6. 実装コードを作成（TDD GREEN フェーズ）
7. コードをリファクタリング
8. コミットして push
9. Pull Request を作成

### ワークフロー詳細

| ステップ | フェーズ | エージェント | 出力 |
|---------|---------|------------|-----|
| 0 | 前提確認 | - | 環境確認、作業ツリークリーン化 |
| 1 | 解析 | - | 要件・受け入れ条件を抽出 |
| 2 | ブランチ | - | Feature/Fix/Refactor ブランチ作成 |
| 3 | SDD | planner | 実装計画・アーキテクチャ設計 |
| 4 | セキュリティ | security-reviewer | 脆弱性診断 |
| 5 | RED | tdd-guide | テストスイート（失敗状態） |
| 6 | GREEN | tdd-guide | 実装コード（全テストパス） |
| 7 | REFACTOR | code-reviewer | コード品質向上 |
| 8 | コミット | - | Conventional Commits 形式 |
| 9 | PR | - | PR サマリー・説明付き |

### プロジェクト設定（CLAUDE.md）

各プロジェクトで最適な結果を得るには、`.claude/CLAUDE.md` ファイルで以下を定義してください：
- コードベース構造
- コーディング規約
- テストフレームワーク・パターン
- セキュリティ要件

例：
```yaml
# Project: my-app
## Language: Python
## Framework: Django
## Testing: pytest
## Rules: [development-workflow, git-workflow, code-review]
```

### トラブルシューティング

**Issue が見つからない**: GitHub CLI の認証を確認
```bash
gh auth status
```

**実装時にテストが失敗**: コマンドは最大3回リトライします。エラーメッセージから根本原因を確認してください。

**PR作成に失敗**: ブランチが最新の状態に保たれ、push されていることを確認してください。

### ライセンス

MIT