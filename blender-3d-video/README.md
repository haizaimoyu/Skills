# Blender 3D 建模与视频制作

> 本文件是 `blender-3d-video` 技能的说明文档；仓库内其他技能与总览见 [仓库根 README](../README.md)。

`blender-3d-video` 是一款中文 Codex 技能。你负责导演，Codex 按你的创意用 Blender 和 Python 搭场景、设计运镜、制作预览，并在你确认画面和预算后分阶段渲染。

适合产品展示、建筑漫游、历史场景复原和三维动画短片。可以从零开始，也可以接着已有的 `.blend` 工程，只改一个镜头或补渲一段画面。

## 先试一个镜头

安装后，在 Codex 中打开一个空的项目文件夹，发送下面这段话。

> 请用 $blender-3d-video 做一段 8 秒的陶瓷茶壶展示，横屏 16∶9，24 fps。先给我看茶壶全貌，再缓慢推近壶嘴，让观众看清弧线。只做灰模运镜预览，暂时不用做釉面和正式渲染。

先确认拍摄方案。看到预览后，可以按时间码给反馈，例如「第 5 秒推得太快，最后 2 秒停在壶嘴，其他部分保持不变」。这样可以在精修材质之前先确定构图和节奏。

## 安装

本目录包含 Codex 技能说明、界面配置和制作指南。无需在 Blender 的插件管理器中安装。实际制作需要本机能够运行 Blender 及其内置 Python。需要合成、编码和检查视频时，建议准备好 FFmpeg 和 ffprobe。

### 方法一 · 让 Codex 安装

在 Codex 中发送以下指令。

```text
请用 $skill-installer 从 https://github.com/haizaimoyu/blender-3d-video 安装技能。
SKILL.md 位于 main 分支的 blender-3d-video 子目录，安装目录请命名为 blender-3d-video。
```

### 方法二 · 使用 Git 手动安装

如果已安装 Git，可按系统选择一组命令。以下命令只取本技能所在的 `blender-3d-video/` 子目录，将其安装到当前用户的技能目录，供多个项目使用。

**Windows PowerShell**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME/.agents/skills" | Out-Null
git clone --depth 1 https://github.com/haizaimoyu/blender-3d-video.git "$HOME/.agents/skills/_skills-repo"
Move-Item "$HOME/.agents/skills/_skills-repo/blender-3d-video" "$HOME/.agents/skills/blender-3d-video"
Remove-Item -Recurse -Force "$HOME/.agents/skills/_skills-repo"
```

**macOS 或 Linux**

```bash
mkdir -p "$HOME/.agents/skills"
tmp=$(mktemp -d)
git clone --depth 1 https://github.com/haizaimoyu/blender-3d-video.git "$tmp/repo"
cp -R "$tmp/repo/blender-3d-video" "$HOME/.agents/skills/blender-3d-video"
rm -rf "$tmp"
```

只想在一个项目中使用时，可将技能目录放在该项目的 `.agents/skills/blender-3d-video/` 下。两种安装方式任选一种即可。

### 检查安装

在 Codex CLI 或 IDE 扩展中输入 `$`，查找 `blender-3d-video`。如果没有出现，先重启 Codex。手动安装时，请确认 `SKILL.md` 就在 `blender-3d-video` 目录下，解压后不要多套一层文件夹。详见 [Codex 技能安装与调用说明](https://developers.openai.com/codex/skills/)。

## 完整短片怎么做

完整制作有五个确认点。只需要某一步时，直接说明交付范围即可。

| 阶段 | 你会看到什么 | 你来决定 |
| --- | --- | --- |
| 1. 创作方向 | 主体、风格、镜头顺序、时长与交付规格 | 画面要传达什么，先拍什么 |
| 2. 运镜定稿 | 完整的低成本动态预览和关键时间码 | 构图、速度、转场与停留时间 |
| 3. 画面定调 | 代表性远中近景、材质试光和局部细节 | 光线、质感和细节是否达标 |
| 4. 完整试片 | 实测帧耗时、磁盘需求、预计总时长和费用 | 是否按这份预算渲染完整试片 |
| 5. 成片定稿 | 可播放的试片、问题时间码和终渲预算 | 直接验收、局部返修，或提高规格终渲 |

制作过程中，技能会引导 Codex 检查相机、外部依赖、可用空间和渲染设备，按版本保留工程与帧序列。中断后先核对已有帧，再补渲缺失或损坏的部分。长时间整片渲染、外传工程和付费提交都需要你明确同意。

## 更多用法

**只检查环境**

> 请用 $blender-3d-video 初始化当前项目。检查 Blender、渲染设备和视频编码工具，用小场景验证保存、重开与渲染。列出实测结果和缺失项，先不要开始正式建模。

**修改已有工程**

> 请用 $blender-3d-video 继续制作 scenes/courtyard.blend。保留原文件和机位，只调整庭院傍晚的光线。给我第 48 帧和第 120 帧的同机位前后对照，先不渲染全片。

**中断后补渲**

> 请用 $blender-3d-video 检查上一版第 1 到 240 帧。列出缺帧、损坏帧和规格不一致的帧，估算补渲时间，等我确认后再执行。

## 仓库文件

- [SKILL.md](SKILL.md) 规定制作流程、导演确认点与质量检查方法。
- [项目准备与检查](references/project.md) 介绍环境实测、项目组织和自动检查。
- [分级渲染与交付](references/render.md) 介绍预览、试光、渲染预算、断点恢复和交付。
- [界面配置](agents/openai.yaml) 定义技能显示名称、简介和默认提示词。
