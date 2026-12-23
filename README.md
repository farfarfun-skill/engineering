# FarFarFun Engineering

[组织 Skill 导航](https://github.com/farfarfun-skill/.github/blob/master/docs/skill-router.md) · [项目说明](docs/project/project-overview.md)

本仓库统一维护应用架构、语言开发和服务工程规范。原 service-governance 已更名为 engineering，原 `rust-app-architecture` 已更名为 `app-architecture`，请使用新名称安装。

## Skills

| Skill | 能力 |
| --- | --- |
| [`app-architecture`](skills/app-architecture/SKILL.md) | 所有应用遵守前端、业务 API、业务无关核心三层边界，支持多核心与核心内部分层 |
| [`service-release-governance`](skills/service-release-governance/SKILL.md) | 约束服务通过正式包发布、仓库安装和生产启动 |
| [`bash-service-guide`](skills/bash-service-guide/SKILL.md) | 统一 Bash 服务生命周期脚本及开发、生产运行边界 |
| [`submodule-workspace-governance`](skills/submodule-workspace-governance/SKILL.md) | 搭建和审计以 `apps/` 下 Git 子模块聚合多个独立仓库应用的 `<product>-dev` 编排仓库 |
| [`python-development-standards`](skills/python-development-standards/SKILL.md) | Python 代码、测试、项目配置及 farfarfun 工具复用规范 |
| [`java-development-standards`](skills/java-development-standards/SKILL.md) | Java 代码、测试、Maven/Gradle 项目的实现和审查 |

## Install

安装全部工程规范，或按名称安装架构规范。

```bash
npx skills add farfarfun-skill/engineering --skill '*'
npx skills add farfarfun-skill/engineering --skill app-architecture
```

服务发布、Bash、子模块编排与 Python 规范通过相对链接共享文档。需要离线查阅这些规范时，建议整组安装。旧仓库已删除，已有安装请将来源更新为 `farfarfun-skill/engineering`。

也可以将仓库中的各个目录链接至 Codex。

```bash
git clone https://github.com/farfarfun-skill/engineering.git
cd engineering

mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
for skill in skills/*; do
  ln -sn "$(pwd)/$skill" "${CODEX_HOME:-$HOME/.codex}/skills/$(basename "$skill")"
done
```

链接命令在同名 Skill 已存在时会失败，不会覆盖现有安装。更新仓库后，符号链接会继续指向最新工作树。

## Quick Start

在 Codex 中直接说明要使用的 Skill：

```text
Use $app-architecture to review application boundaries and multiple reusable cores.
Use $service-release-governance to review how this service is packaged, installed, and started in production.
Use $bash-service-guide to design or audit scripts/setup.sh and per-service lifecycle scripts.
Use $submodule-workspace-governance to scaffold or audit this <product>-dev repository's apps/ submodules and scripts/ layout.
Use $python-development-standards to implement or review this Python change.
Use $java-development-standards to implement or review this Java change.
```
