# Fast Engineer

让 AI 编程助手沿着实际调用路径定位问题，改动尽量小，交付前验证结果。适合在现有项目里修复缺陷、实现明确需求、清理重复判断。

## 安装到 Codex

在 PowerShell、macOS 或 Linux 终端执行下面的命令。需要 Git，无需额外的运行时或 API 密钥。

```sh
git clone https://github.com/yaoxiayu/fast-engineer.git "$HOME/.codex/skills/fast-engineer"
```

自定义了 `CODEX_HOME` 时，将安装位置改为 `$CODEX_HOME/skills/fast-engineer`。已有同名目录时先核对来源和本地修改。如果是从本仓库克隆的副本，可在技能目录执行 `git pull --ff-only` 更新。

## 试一试

新开一个 Codex 会话，在项目里使用 `$fast-engineer`。根据你希望助手做到哪一步，可以这样说。

**只做评审**

> 用 $fast-engineer 看看订单详情里哪些空值判断有必要。列出调用方和依据，先别改代码。

**直接修复**

> 用 $fast-engineer 修复搜索条件清空后仍显示旧结果的问题。沿用项目现有写法，验证清空和再次搜索两条路径。

**精简代码**

> 用 $fast-engineer 检查这次改动里的重复校验。确认上游契约后再精简，保留外部输入和权限检查。

## 它如何做取舍

| 遇到的情况 | 技能建议 |
| --- | --- |
| 同类实现已有约定 | 沿用已有模式，自行决定可逆的技术细节 |
| 查询可能返回空值 | 核实返回契约，区分查无记录和真实的零值 |
| 只改一个按钮的文字 | 核对渲染，保留事件和权限条件 |
| 涉及资金、身份或数据归属 | 保留必要保护，按风险验证拒绝路径、事务或重试行为 |

技能由 [SKILL.md](SKILL.md) 和 [Codex 界面配置](agents/openai.yaml) 组成。它提供工作指引，实际行为受项目规则、工具权限和模型影响。使用技能不会自动授权推送、合并或部署。

调用关系复杂时，可搭配 [Code Atlas](https://github.com/yaoxiayu/code-atlas) 查询上下游和相关测试。Fast Engineer 也可独立使用。
