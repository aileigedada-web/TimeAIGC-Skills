# TimeAIGC 影视创作工具集

**1 个影视创作总控 · 10 个专项 Skill · 适用于本地 Codex**

从一句故事创意开始，逐步完成分场剧本、角色与场景设计、分镜和三维预演。已有剧本、素材图或预演工程时，可以直接从对应环节开始。

[安装全部](#安装全部) · [单独安装](#单独安装) · [功能目录](#功能目录) · [联动流程](#联动流程) · [更新与卸载](#更新与卸载) · [下载 ZIP](https://github.com/aileigedada-web/TimeAIGC-Skills/archive/refs/heads/main.zip)

## 安装全部

将下面整段复制到**本地 Codex 对话框**，发送一次即可发起安装。需要 Codex 能访问 GitHub 并写入当前用户的技能目录。

```text
请使用 $skill-installer 从以下公开仓库的 main 分支安装 TimeAIGC 全套技能。
https://github.com/aileigedada-web/TimeAIGC-Skills

读取 skills/ 下的 11 个直属子目录，逐个核对 SKILL.md 中的 name 与目录名。
将这 11 个子目录作为独立的安装路径，安装到当前用户主目录下的 .agents/skills/。
保留每项的全部脚本、参考资料和模板。遇到已安装的同名项请跳过并列出位置。
完成后检查总控能否找到 10 个专项，分别列出新增、已存在、缺失和失败项。
只做安装与检查，不启动渲染、不下载模型、不提交生成任务。
```

### 检查安装

在新对话中发送以下指令。整套安装应能找到 1 个总控和 10 个不同的专项。

```text
请只检查 $timeaigc-director 及其引用的十个专项。
核对每项的名称、所在目录和 SKILL.md 是否可读，报告缺失项和重复项，不启动创作。
```

## 单独安装

只想设计运镜时，复制下面的示例。安装其他专项时，将路径末尾的 `timeaigc-create-camera-motion-prompts` 换成[功能目录](#功能目录)中对应的英文标识。

```text
请使用 $skill-installer 将下方 GitHub 目录中的单个 Skill 安装到当前用户主目录下的 .agents/skills/。
https://github.com/aileigedada-web/TimeAIGC-Skills/tree/main/skills/timeaigc-create-camera-motion-prompts
保留完整目录，跳过已有同名项，安装后核对 SKILL.md 并告诉我如何调用。
```

单独安装总控不会自动带上十个专项。希望从剧本一路做到预演时，建议安装整套。

<details>
<summary><strong>手动安装 · Windows / macOS / Linux</strong></summary>

1. [下载完整 ZIP](https://github.com/aileigedada-web/TimeAIGC-Skills/archive/refs/heads/main.zip) 并解压，打开其中的 `skills` 文件夹。
2. 复制所需的技能子文件夹。安装整套时选中全部 11 个子文件夹，保留各自目录中的所有文件。
3. 粘贴到下表所示的目录。如目录不存在，可先创建。如遇同名文件夹，先检查已有版本，避免直接合并。

| 系统 | 当前用户的安装目录 |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills\` |
| macOS / Linux | `~/.agents/skills/` |

以总控为例，正确层级是 `.agents/skills/timeaigc-director/SKILL.md`。如果路径中出现 `skills/skills/`，请把内层的技能子文件夹移到上一级。

如果原来使用默认安装器安装过，请同时检查 `$CODEX_HOME/skills`（通常为 `~/.codex/skills`），避免同一技能出现两个版本。

</details>

## 功能目录

点击英文标识可查看完整指令。在 Codex 中输入 `$` 加英文标识，即可指定某个 Skill。

| 创作环节 | 英文标识 | 适用任务 |
| --- | --- | --- |
| 影视创作总控 | [timeaigc-director](skills/timeaigc-director/SKILL.md) | 按已有素材选择专项，衔接各阶段，继续已有项目 |
| 创意剧本开发 | [timeaigc-develop-screenplay](skills/timeaigc-develop-screenplay/SKILL.md) | 把创意、大纲或小说改编为分场剧本，定向修订剧情 |
| 角色与场景资产拆解 | [timeaigc-character-scene-asset-breakdown](skills/timeaigc-character-scene-asset-breakdown/SKILL.md) | 整理角色、服装、场景与视角，按需规划三维空场景 |
| MJ V8.2 角色设计 | [midjourney-v82-character-design](skills/midjourney-v82-character-design/SKILL.md) | 先设计面部特写，确认后再设计全身立绘提示词 |
| Seedance 2.0 · 15 秒分镜 | [timeaigc-seedance2-shot-breakdown](skills/timeaigc-seedance2-shot-breakdown/SKILL.md) | 将完整剧本切成短片段，安排各段的镜头与时长 |
| Seedance 2.5 · 30 秒分镜 | [timeaigc-seedance25-shot-breakdown](skills/timeaigc-seedance25-shot-breakdown/SKILL.md) | 按较长片段规划整部作品，衔接上下段动作和视线 |
| Seedance 2.5 · 打斗分镜 | [timeaigc-seedance25-fight-storyboard](skills/timeaigc-seedance25-fight-storyboard/SKILL.md) | 编排格斗、追逐、攻防节奏与动作衔接 |
| Seedance 2.5 · 迷你分镜 | [timeaigc-seedance25-mini-storyboard](skills/timeaigc-seedance25-mini-storyboard/SKILL.md) | 用资产图设计 5–30 秒独立片段或局部补拍 |
| 动态运镜提示词 | [timeaigc-create-camera-motion-prompts](skills/timeaigc-create-camera-motion-prompts/SKILL.md) | 为单镜头、单图或首尾帧设计机位、运动路径和焦点变化 |
| Blender 动态预演 | [timeaigc-blender-scene-previs](skills/timeaigc-blender-scene-previs/SKILL.md) | 用定稿分镜、角色尺度与空场景检查构图、站位和运动 |
| 预演导演台 | [timeaigc-blender-director-desk](skills/timeaigc-blender-director-desk/SKILL.md) | 找回工程、调整相机、处理批注、局部试拍与另存版本 |

## 联动流程

总控根据已有素材和本轮目标选择步骤。下图以新建短片为例，项目可以停在任一交付阶段。

```mermaid
flowchart TD
    A["影视创作总控"] --> B["创意剧本开发"]
    B --> C["角色与场景资产拆解"]
    C -->|需要角色定妆| D["MJ 角色设计"]
    C -->|已有资产图| E{"选择分镜方式"}
    D --> E
    E -->|整部作品| F["15 秒或 30 秒分段"]
    E -->|复杂动作| G["打斗分镜"]
    E -->|独立片段| H["迷你分镜"]
    F --> I["定稿分镜"]
    G --> I
    H --> I
    I -->|深化单镜头| J["动态运镜提示词"]
    I -->|检查空间与调度| K["动态预演"]
    K -->|需要可编辑工程| L["预演导演台"]
```

**短片创作示例**　先完成剧本与资产清单，把拆镜留到确认之后。

```text
$timeaigc-director 做一条 30 秒无对白短片。雨停后，修伞师傅在关门前发现门口多了一把修好的旧伞。
请先写分场剧本，列出角色、道具和场景，等我确认后再拆镜。
```

**单镜头示例**　已经确定起幅和落幅时，可以直接调用运镜专项。

```text
$timeaigc-create-camera-motion-prompts 为最后一镜设计三种运镜。
起幅是门把手上滴落的水珠，落幅是师傅认出伞柄刻字时的眼神。
时长 5 秒，保持人物和门的位置不变。
```

### 预演准备

写剧本和拆分镜无需先装 Blender。制作预演前，请准备定稿分镜、三维空场景和角色尺度。若后续需要在导演台修改机位，首次预演就请说明“需要 v2.3 可编辑工程”，并保留工程、清单和视频。简模主要用于检查空间关系和摄影机运动。

按需准备 Python 和渲染环境。外部平台的账号、模型与生成额度需自行准备。

[导演台使用说明](skills/timeaigc-blender-director-desk/references/director.md) · [环境与依赖](skills/timeaigc-blender-director-desk/references/execution.md) · [第三方 C++ 组件许可](skills/timeaigc-blender-director-desk/scripts/cpp/LICENSE)

## 更新与卸载

**更新已安装的 Skill**　下方指令只更新来自本仓库的已安装项，保留原有安装位置。

```text
请对照 https://github.com/aileigedada-web/TimeAIGC-Skills 的 main 分支，检查本机从该仓库安装的 Skill。
只更新有变化的已安装项。先将旧版备份到技能目录之外，再按原位置更新并核对文件。
如果发现本地自定义修改、同名多份或来源不明，跳过相关项并列出差异。
保留我的项目、素材和设置，最后报告更新结果与备份位置。
```

**卸载并保留备份**　如果只想移除某一项，在指令中指定该项的英文标识即可。

```text
请卸载本机从 https://github.com/aileigedada-web/TimeAIGC-Skills 安装的技能。
逐项核对来源和名称，把确认匹配的技能文件夹移到技能扫描目录以外的备份位置。
跳过来源不明的同名项，不动其他技能、项目文件、素材和渲染环境。
完成后检查原目录，列出移出的技能、保留项和恢复路径。
```
