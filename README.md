# TimeAIGC 影视创作工具集

把一个故事想法发展成剧本，拆出角色、场景和镜头，再用三维预演检查构图与调度。整套包含 **1 个总控和 10 个专项 Skill**，适合在本地 Codex 中按阶段使用。

**[下载全部 11 项（ZIP）](https://github.com/aileigedada-web/TimeAIGC-Skills/archive/refs/heads/main.zip)**　·　[查看全部 Skill](skills)　·　[查看总控指令](skills/timeaigc-director/SKILL.md)

## 安装

**Windows**

1. 下载 ZIP 并完整解压。进入含有 `Install-Windows.cmd` 和 `skills` 的文件夹。
2. 阅读脚本后双击 `Install-Windows.cmd`。脚本使用 Windows PowerShell，在本地核对文件并复制到当前用户的 `%USERPROFILE%\.agents\skills`，不下载外部软件。
3. 首次完整安装应显示 `Installed and verified: 11`。出现 `SKIP existing` 表示保留了同名目录，已有版本不会被校验或更新。看到 `FAILED` 时请查看后面的文件名，检查解压是否完整。
4. 在 Codex 新建对话，输入下方的检查指令。

**手动安装（Windows、macOS、Linux）**

将解压所得 `skills` 中的 11 个子文件夹直接复制到用户目录下的 `.agents/skills/`。macOS 和 Linux 可通过 `~/.agents/skills/` 找到该位置。保留各目录内的脚本、参考资料和模板。正确的目录层级示例为 `~/.agents/skills/timeaigc-director/SKILL.md`。

更新时先把需要替换的旧目录备份到技能目录以外，再安装新版。卸载时只需移出下表中对应的文件夹。保留自己的剧本、素材和预演工程。

## 第一次使用

先检查安装，避免启动渲染或生成服务。

> 请检查 $timeaigc-director 和它引用的十个专项能否读取。列出名称、缺失项和重复项，只做检查。

想做一条短片时，告诉总控本轮要完成到哪一步。

> $timeaigc-director 做一条 30 秒无对白短片。雨停后，修伞师傅在关门前发现门口多了一把修好的旧伞。先给我分场剧本和角色、场景清单，等我确认后再拆镜。

已经有分镜时，可以直接指定专项。

> $timeaigc-create-camera-motion-prompts 为最后一镜设计三种运镜。起幅是门把手上滴落的水珠，落幅是师傅认出伞柄刻字时的眼神。时长 5 秒，保持人物和门的位置不变。

## 选择入口

| 创作环节 | Skill | 适合的任务 |
| --- | --- | --- |
| 影视创作总控 | [timeaigc-director](skills/timeaigc-director/SKILL.md) | 决定下一步、衔接多个专项、继续已有项目 |
| 剧本开发 | [timeaigc-develop-screenplay](skills/timeaigc-develop-screenplay/SKILL.md) | 将创意、大纲或小说改编为分场剧本 |
| 资产拆解 | [timeaigc-character-scene-asset-breakdown](skills/timeaigc-character-scene-asset-breakdown/SKILL.md) | 整理角色、服装、场景与视角，规划空场景 |
| 角色设计 | [midjourney-v82-character-design](skills/midjourney-v82-character-design/SKILL.md) | 为 MJ V8.2 设计面部特写和全身立绘提示词 |
| 15 秒分镜 | [timeaigc-seedance2-shot-breakdown](skills/timeaigc-seedance2-shot-breakdown/SKILL.md) | 按 Seedance 2.0 的工作流程切分剧本 |
| 30 秒分镜 | [timeaigc-seedance25-shot-breakdown](skills/timeaigc-seedance25-shot-breakdown/SKILL.md) | 按 Seedance 2.5 的工作流程规划较长片段 |
| 动作设计 | [timeaigc-seedance25-fight-storyboard](skills/timeaigc-seedance25-fight-storyboard/SKILL.md) | 编排打斗、追逐、攻防和动作衔接 |
| 单段分镜 | [timeaigc-seedance25-mini-storyboard](skills/timeaigc-seedance25-mini-storyboard/SKILL.md) | 用资产图设计 5–30 秒片段或局部补拍 |
| 动态运镜 | [timeaigc-create-camera-motion-prompts](skills/timeaigc-create-camera-motion-prompts/SKILL.md) | 设计机位、运动路径和焦点变化 |
| 动态预演 | [timeaigc-blender-scene-previs](skills/timeaigc-blender-scene-previs/SKILL.md) | 按定稿分镜和空场景制作简模预演 |
| 预演导演台 | [timeaigc-blender-director-desk](skills/timeaigc-blender-director-desk/SKILL.md) | 找回工程、调整相机、处理批注与局部试拍 |

## 预演与依赖

- 只做剧本或分镜时，无需先安装 Blender。涉及脚本校验或预演时，请按相应目录的说明准备 Python 和所选渲染环境。外部生成平台的账号、模型和额度需自行准备。
- 普通首次预演使用 v2.2 流程。如果需要后续在导演台修改，首次制作就请说明“需要 v2.3 可编辑工程”。保存工程、清单和视频，后续调整依赖这些文件。
- [导演台使用说明](skills/timeaigc-blender-director-desk/references/director.md) · [环境与依赖](skills/timeaigc-blender-director-desk/references/execution.md) · [第三方 C++ 组件许可](skills/timeaigc-blender-director-desk/scripts/cpp/LICENSE)

预演用简模检查空间关系、站位和相机运动。表情、细节动作与表演仍需在制作阶段完成。