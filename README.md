# GitHub Repository Policy - LabCubes 异构实验室

## 1. 宗旨与范围 (Scope & Purpose)
本政策适用于 **LabCubes (异构实验室)** 组织下的所有公开与私有仓库。作为连接软件开发、硬件工程、IT 运维及 AI 设计的跨学科协作中心，本政策旨在通过标准化的流程保障代码质量、社区安全及知识产权。

---

## 2. 治理与权限 (Governance)
*   **管理委员会 (The Committee)**：由五人组成的最高决策机构，负责重大架构调整、权限分配及全局规则设定。
*   **责任制**：每个核心仓库均指派至少一名委员会成员作为 **Lead Maintainer**。负责人需确保 Issue 的响应速度与代码质量。
*   **访问级别**：
    *   **Core Members**: 拥有 `Write` 权限，负责日常功能开发。
    *   **Contributors**: 外部贡献者，通过 `Fork & Pull Request` 模式贡献代码。
*   **权限控制**：通过组织级 **Rulesets** 统一管理，严禁个人绕过委员会直接操作主分支。

---

## 3. 分支管理与提交流程 (Branching & Workflow)
我们采用类 GitFlow 的简化模型，强制执行 PR 审核流程：

*   **`main` 分支**：仅存储经过验证、生产可用的稳定版本。
*   **`develop` 分支**：日常开发集成分支。
*   **临时分支命名**：
    *   新功能：`feat/short-description`
    *   修复：`fix/issue-number`
*   **Pull Requests (PR) 规范**：
    *   所有 PR 必须关联至少一个 Issue。
    *   **强制审查**：必须获得至少一名委员会成员的 `Approve` 才能合并。
    *   **自动化门槛**：合并前必须通过所有 GitHub Actions 设定的 CI 检查（如 .NET Build/Test）。

---

## 4. 技术标准 (Technical Standards)
*   **代码规范**：
    *   **.NET 项目**：严格遵循 C# 编码约定与 .NET 官方设计指南。
    *   **基础设施**：优先使用 IaC（Terraform/CloudFormation）管理资源，严禁手动修改云控制台配置。
*   **文档要求**：
    *   每个仓库必须包含 `README.md`，涵盖项目背景、安装指南及运行环境。
    *   复杂模块需在 `docs/` 目录下提供详细技术设计方案。

---

## 5. 知识产权与授权 (Intellectual Property & Licensing)
*   **开源协议**：LabCubes 开源项目默认使用 **Apache License 2.0**。
*   **IP 归属**：
    *   贡献者提交 PR 即视为同意将代码授权给 LabCubes 及其发起方 **InnoLotus Software** 使用。
    *   涉及特定商业协议的项目，知识产权在支付完成后按合同约定转移至公司。
*   **协议兼容性**：严禁引入 GPL 等强传染性协议依赖，优先选择 Apache、MIT 或 BSD。

---

## 6. 安全与隐私 (Security)
*   **密钥管理**：严禁将 API Key、数据库连接字符串、AWS 密钥等敏感信息以明文形式提交至仓库。
*   **自动扫描**：所有仓库必须开启 GitHub Secret Scanning 和 Dependabot 依赖监测。
*   **泄露处理**：一经发现泄露，必须立即滚动更新（Rotate）相关密钥，并使用 `git-filter-repo` 等工具清除历史记录。

---

## 7. 行为准则 (Code of Conduct)
我们提倡专业、务实、尊重的技术交流环境。严禁任何形式的骚扰、歧视或无建设性的言论攻击。

---
**最后更新日期：** 2026-05-02
**归属组织：** LabCubes | InnoLotus Software (INNO LOTUS PTY LTD)
