# blender-3d-video

> 返回合集总览：[`../README.md`](../README.md)

## 这个 Skill 做什么

`blender-3d-video` 是中文 Blender 三维视频制作 Skill。使用者担任导演，负责决定主体、风格、镜头顺序、时长和交付规格；Skill 引导 Agent 使用 Blender 和 Python 搭建工程、设计运镜、制作低成本预览，并在画面、材质、预算确认后进入分级渲染。

可以从零开始制作，也可以接续已有 `.blend` 工程，只调整某个镜头、光线、材质或补渲缺失帧。

## 适用场景

- 产品展示与商业静物短片；
- 建筑漫游、空间场景和历史场景复原；
- 三维动画短片、镜头预览和分镜动态演示；
- 已有 Blender 工程的局部修改、试光、补渲和断点恢复。

## 运行要求

- 本机可运行 Blender，并使用 Blender 内置 Python；
- 需要视频合成、编码或帧规格检查时，建议安装 FFmpeg 和 ffprobe；
- 无需在 Blender 插件管理器中安装本 Skill；Skill 文件放在 Agent 技能目录即可。

## 从合集仓库安装

### 安装到当前用户目录

**Windows PowerShell**

```powershell
$skillsDir = "$HOME/.agents/skills"
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null

$tmp = Join-Path $env:TEMP "skills-repo"
git clone --depth 1 https://github.com/haizaimoyu/Skills.git $tmp
Copy-Item "$tmp/blender-3d-video" "$skillsDir/blender-3d-video" -Recurse
Remove-Item -Recurse -Force $tmp
```

**macOS / Linux**

```bash
mkdir -p "$HOME/.agents/skills"
tmp=$(mktemp -d)

git clone --depth 1 https://github.com/haizaimoyu/Skills.git "$tmp/repo"
cp -R "$tmp/repo/blender-3d-video" "$HOME/.agents/skills/blender-3d-video"

rm -rf "$tmp"
```

### 安装到单个项目

只在某个项目中使用时，把 Skill 目录放到：

```text
<项目目录>/.agents/skills/blender-3d-video/
```

## 安装检查

1. 确认 `blender-3d-video/SKILL.md` 存在；
2. 重启 Agent 会话；
3. 在 Skill 列表或命令输入处查找 `blender-3d-video`；
4. 如果未出现，检查是否多套了一层文件夹，以及路径是否符合本机 Agent 的技能目录约定。

## 制作流程

完整短片默认经过五个确认点；只需要方案、预览、试光或补渲时，按实际交付范围停在对应阶段。

| 阶段 | 交付内容 | 需要确认的事项 |
| --- | --- | --- |
| 1. 创作方向 | 主体、世界规则、参考风格、情绪、镜头语言、时长、画幅、帧率和交付规格 | 画面表达重点、叙事顺序和整体气氛 |
| 2. 运镜定稿 | 灰模空间、低成本动态预览、关键时间码 | 构图、运动速度、转场、停留时间和节奏 |
| 3. 画面定调 | 代表性远中近景、材质试光、复杂区域细节 | 光线、质感、细节密度是否作为全片标准 |
| 4. 完整试片 | 实测帧耗时、磁盘需求、预计总时长和渲染方案 | 是否按这份预算启动完整试片 |
| 5. 成片定稿 | 可播放试片、问题时间码、终渲规格和预算 | 验收、局部返修，或按确认规格终渲 |

长时间整片渲染、外传工程和付费提交，都需要单独说明范围并取得确认。

## 使用示例

### 先做灰模运镜预览

> 请用 `$blender-3d-video` 做一段 8 秒的陶瓷茶壶展示，横屏 16∶9，24 fps。先给我看茶壶全貌，再缓慢推近壶嘴，让观众看清弧线。只做灰模运镜预览，暂时不用做釉面和正式渲染。

预览确认后，可以按时间码反馈，例如：「第 5 秒推得太快，最后 2 秒停在壶嘴，其他部分保持不变。」

### 检查环境

> 请用 `$blender-3d-video` 初始化当前项目。检查 Blender、渲染设备和视频编码工具，用小场景验证保存、重开与渲染。列出实测结果和缺失项，先不要开始正式建模。

### 修改已有工程

> 请用 `$blender-3d-video` 继续制作 `scenes/courtyard.blend`。保留原文件和机位，只调整庭院傍晚的光线。给我第 48 帧和第 120 帧的同机位前后对照，先不渲染全片。

### 中断后补渲

> 请用 `$blender-3d-video` 检查上一版第 1 到 240 帧。列出缺帧、损坏帧和规格不一致的帧，估算补渲时间，等我确认后再执行。

## 仓库文件

- [`SKILL.md`](SKILL.md)：制作流程、导演确认点和质量检查规则；
- [`agents/openai.yaml`](agents/openai.yaml)：Agent 界面显示名称、简介和默认提示词配置；
- [`references/project.md`](references/project.md)：环境实测、项目组织和自动检查；
- [`references/render.md`](references/render.md)：预览、试光、渲染预算、断点恢复和交付要求。

## 授权

本 Skill 作者为 haizaimoyu；具体使用授权以本目录文件和仓库根目录说明为准。
