# independent-thinker（独立思考）

一个让 AI 在直接动手之前先停下来做判断的 Agent Skill，主要帮它理清三件事：你到底要什么、值不值得做、做到什么程度算完。

[English](README.md)

目录按标准 Agent Skills 结构组织（`SKILL.md` + `modes/`），支持读取这个结构的 agent 都能直接装。

## 三个模式

| 模式 | 适用场景 | 输出内容 |
|---|---|---|
| 对齐（默认） | 需求还比较模糊，或想先听个「值不值得做」的判断 | 一句结论 + 四行对齐（要什么 / 不做什么 / 怎么算完 / 默认假设） |
| 决策辅助 | 心里已有倾向方案，想让人唱唱反调 | 可逆性与成本评估、带严重度与证据级的挑错清单、价值前提、旁观视角、三选一结论 |
| 第一性原理 | 问题聊来聊去一直在表层打转 | 从目标倒推、区分硬约束与软约束、找最脆弱的一层、标出关键变量 |

## 它主要约束什么

倒推挑错、区分硬软约束、看可逆性这些都是常见的决策方法。这个 skill 做的事情比较单纯，就是给模型立三条输出规矩，防止它长篇大论却给不出落点：

1. **结论必须表态**：最后落在「做 / 不做 / 换个做法做」三选一，不能用「看情况」收尾。
2. **每条问题标清权重和依据**：带严重度（翻车 / 返工 / 难看）和证据级（1 实测、2 文档、3 推理、4 推测），猜出来的就老老实实标成推测。
3. **写够就停**：模板里的几块内容填齐就结束，不再为了显得全面继续凑角度。

## 安装

仓库里有中英文两套构建，声明的技能名相同，按自己常用语言装一份即可。

**直接下压缩包（推荐）：** 到 [Releases](https://github.com/HbS66-pro/independent-thinker/releases/latest) 下载 `independent-thinker-zh.zip`（英文版为 `-en.zip`），解压到你的 agent 技能目录（例如 `~/.claude/skills/` 或 `~/.dsh/skills/`）。包里自带 `independent-thinker/` 目录层。

**从源码安装：**

```bash
git clone --depth 1 https://github.com/HbS66-pro/independent-thinker.git independent-thinker-src
rm -rf ~/.dsh/skills/independent-thinker
cp -r independent-thinker-src/zh ~/.dsh/skills/independent-thinker   # 英文版换成 en
```

如果用的不是 DSH，把 `~/.dsh/skills/` 换成对应工具的技能目录。Windows PowerShell 下将后两行替换为 `Remove-Item -Recurse -Force` 和 `Copy-Item -Recurse`。拷贝前先删旧目录，避免新文件被套进旧目录里导致仍然加载旧版。

## 用法

日常说话就能触发，不需要背命令：

- 「你先想想这事值不值得做」→ 对齐
- 「唱反调，帮我挑挑毛病」→ 决策辅助
- 「拆到底，这事的本质是什么」→ 第一性原理

需求本身很含糊时默认进对齐模式；明确的纯执行指令（比如「复制这个文件」「改下缩进」「统计行数」）不会触发。

## 输出示例

下面以「这个 skill 该不该开源」为例，展示决策辅助模式的压缩输出格式（这里先用手工整理版示意结构，真实任务的前后对比记录见 [ROADMAP.md](ROADMAP.md)）：

```text
[翻车·3] 没有 LICENSE -> 默认保留所有权利，别人没法合法使用 -> 先补上 MIT 协议
[返工·2] 缺少输出示例 -> 读者装完还是不知道回复长什么样 -> 在 README 里贴一段具体样例
[难看·2] 名字偏宽泛，搜 thinking 不容易命中 -> 保留仓库名，靠简介和 Topics 补检索词

成立前提：你确实希望开工前有一次结构化停顿；团队讨论容易陷入扯皮时，用来对齐前提比较顺手。

旁观视角：看起来像一套偏严肃的检查表，不过试错成本也就一次 push。

下限：最坏情况浪费三天，随时能撤。
结论：可逆且无致命问题 -> 做，先补上 LICENSE 和示例。
```

方括号左侧是严重度（翻车 / 返工 / 难看），右侧是证据级（1 实测、2 文档、3 推理、4 推测），每条问题限制在一行内。

## 目录结构

```text
en/    英文版：SKILL.md、modes/decide.md、modes/first-principles.md
zh/    中文版，结构一致
```

默认路径「对齐」直接写在 `SKILL.md` 里；另外两个模式拆在 `modes/` 下，用到时再读，减少平时占用的上下文。修改规则时需要两边同步。

## 目前的局限

这个 skill 只规范输出结构，不能替你把底层模型变聪明，目前也没有配套评测集。待补项（真实任务对比记录、中英文同步检查脚本等）都记在 [ROADMAP.md](ROADMAP.md) 里。

## 参考与致谢

设计思路参考了 [cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills)、[growth](https://github.com/zhu1090093659/growth)、[thinking-partner](https://github.com/mattnowdev/thinking-partner) 等公开项目的做法，并沿用了常见的决策工具名词（Gary Klein 的 pre-mortem、可逆性与机会成本、第一性原理、XY Problem）。

## License

MIT。
