# pstack-for-codex

把 Cursor `pstack` 工程工作流迁移到 Codex 的版本。

这个仓库保留 pstack 的工程核心思想、playbook、原则和参考资料，并增加 Codex 适配层。入口 Skill 是根目录的 `SKILL.md`，安装到 Codex 全局目录后使用 `$pstack`。

## 内容

- `SKILL.md`：Codex 入口和任务路由
- `CODEX-ADAPTATION.md`：Cursor 能力到 Codex 的替换规则
- `skills/`：60 个 Skill、22 个 playbook 和 24 条工程原则
- `docs/`：上游指南和迁移后的说明
- `agents/`：保留的 Agent 参考资料以及 Codex UI 元数据
- `MIGRATION.md`：来源和迁移记录

## Codex 安装

把仓库复制到 Codex 全局 Skill 目录：

```bash
mkdir -p ~/.codex/skills
cp -R . ~/.codex/skills/pstack
```

重新开始一个 Codex 对话，然后使用：

```text
$pstack
```

## 适配原则

Codex 版本保留根因分析、最小修改、行为验证、决策记录和分阶段工作等核心方法。Cursor 专属的模型路由、`/loop`、Canvas、Bugbot、Cursor Cloud Agents、hooks 和自动外部操作不会被伪装成 Codex 能力；对应步骤会降级为当前 Codex 可用的工具、测试和人工确认。

提交、推送、合并、部署、删除和外部消息等不可逆或外部可见操作，仍需在具体动作前获得明确授权。

## 来源

上游项目：[cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack)

上游许可证见 [LICENSE](LICENSE)。
