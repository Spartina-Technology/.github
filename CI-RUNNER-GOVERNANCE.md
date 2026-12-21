# Spartina Technology — CI Runner Governance（公司级 CI/CD 执行环境治理）

生效日期：2026-12-21　批准人：Owner（Yingda-Yu）　适用范围：Spartina-Technology 组织全部仓库及 Owner 个人账户业务仓库

## 1. 默认执行环境

GitHub Actions 计算任务默认且原则上必须运行在公司自有服务器 Self-hosted Runner 上：

| Runner | Scope | 标签 | 用途 |
|--------|-------|------|------|
| spartina-ubuntu-01 | Yingda-Yu/wallmock-storefront | self-hosted, Linux, X64 | 门店 CI |
| spartina-ubuntu-02 | Spartina-Technology/HongMeiRen | self-hosted, linux, x64 | 艾岚岛 CI |
| spartina-ubuntu-03 | Spartina-Technology/universal-email-mcp | self-hosted, linux, x64 | Email MCP CI |
| spartina-ubuntu-04 | Spartina-Technology/spartina-agent | self-hosted, linux, x64 | Forge CI |
| spartina-ubuntu-05 | Spartina-Technology/Grass | self-hosted, linux, x64 | Grass CI |
| spartina-ubuntu-06 | Spartina-Technology/SpartinaTech | self-hosted, linux, x64 | 官网 CI |
| spartina-ubuntu-7 | Spartina-Technology/agent-continue | self-hosted, linux, x64 | continue infra CI（仅 ubuntu 作业） |
| spartina-ubuntu-8 | Yingda-Yu/TideTail | self-hosted, linux, x64 | TideTail CI |
| jinhong-ci-vm-01 | Yingda-Yu/jinhong-latam-sales-copilot | self-hosted, Linux, X64, jinhong-isolated | 锦宏 CRM 隔离 CI |

宿主机：GuanchaoTong（96C / 503G RAM），services：`actions.runner.*`（enabled，开机自启）。

## 2. Workflow 编写规则

1. 新建 Workflow 必须引用经过验证的 Runner Labels：
   ```yaml
   runs-on: [self-hosted, linux, x64]   # Linux 作业
   runs-on: [self-hosted, Linux, X64, jinhong-isolated]   # 锦宏隔离作业
   ```
2. 不得引入 `ubuntu-latest` / `windows-latest` / `macos-latest` 等 GitHub-hosted Runner，除非获得 Owner 明确批准并在本文件记录例外。
3. 已批准例外（截至 2026-12-21）：
   - `wallmock-storefront ci.yml live-smoke`：带密钥手工诊断，按安全策略不跑共享主机。
   - Vercel 部署类作业（`universal-email-mcp vercel-deploy-email-engine` 等）：宿主机无 vercel.com 出口（curl exit 28 实测），待 Owner 批准 hosted 或提供出口方案。
   - Windows/macOS 作业（`agent-continue native-runtime-tests / verify-windows-delivery / windows-bridge-release-identity`、`weflow-harness ci matrix`）：公司无 Windows/macOS Runner，待 Owner 决策。
4. Runner 离线/忙碌时作业排队等待并报告；严禁通过切换 GitHub-hosted Runner 逃避等待。
5. 公共仓库及不可信 PR 不得直接在拥有生产凭据的服务器环境中执行；带生产密钥的作业必须使用隔离 Runner（如 jinhong-isolated）或 Owner 批准的环境。
6. CI 必须使用隔离工作目录（runner `_work` 独立实例）、最小权限（workflow `permissions:` 显式声明）与资源限制；不得影响服务器上的 AI 模型、视频生产及其他业务服务。
7. 测试、构建、部署及审批逻辑不得删除或绕过；不得关闭 CI 或伪造成功状态。

## 3. 配置检查机制

- 本地周审计（零 GitHub 计算消耗）：`/data/yingda/infrastructure/security/ci-runner-governance/audit.sh`，systemd timer `ci-runner-governance-audit.timer`（每周一 09:00）。
- 审计输出：`/data/yingda/infrastructure/security/ci-runner-governance/reports/`，扫描全组织+个人业务仓库 `runs-on` 使用情况，发现未批准 hosted runner 即标记 ALARM。
- AGENTS.md 各仓库含本规则摘要；Agent 在修改 `.github/workflows/` 前必须阅读并遵守。

## 4. 迁移记录

2026-12-21：HongMeiRen（PR#14/main/dev）、universal-email-mcp（PR#27/main）、spartina-agent、Grass、SpartinaTech、agent-continue（ubuntu 作业）、TideTail 全部迁移至公司 Runner。PR #14/#27 CI 已在自托管 Runner 实跑恢复。
