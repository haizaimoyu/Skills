# Blender Agent Skills

本仓库收录与 Blender 相关的 Agent Skills（技能）。每条技能是一个独立文件夹，`SKILL.md` 位于各自目录的根下，可单独安装、单独使用。

> 仓库名 `blender-3d-video` 沿用最早那条技能的名字，现在它是本仓库中 `blender-3d-video/` 目录下的技能；仓库本身已改为多条技能并存的结构。

## 技能列表

| 技能 | 目录 | 作用 | 运行要求 | 授权 |
| --- | --- | --- | --- | --- |
| **blender-3d-video** | [`blender-3d-video/`](blender-3d-video/) | 中文 Codex 技能：按导演式流程用 Blender + Python 搭场景、设计运镜、制作预览，并在确认画面和预算后分阶段渲染 | Blender（含内置 Python）；合成编码建议 FFmpeg / ffprobe | 作者 haizaimoyu，见 [blender-3d-video/README.md](blender-3d-video/README.md) |
| **lizi-pbr-skill** v1.3.0 | [`lizi-pbr-skill/`](lizi-pbr-skill/) | 商业级写实多层 PBR 材质工程：Simple-Prompt Autopilot、自动真实尺度 UV、空间磨损区、6 波段 Cauchy 色散、4 套专精商拍灯位、防 CG lint | Blender 5.2+ LTS + Cycles；脚本用 Blender 自带 Python | 原作者栗子老师，`CC BY-NC-SA 4.0`（免费开源、严禁倒卖），见 [lizi-pbr-skill/LICENSE](lizi-pbr-skill/LICENSE) |

## 目录结构

```text
.
├── README.md                 # 本文件：仓库总览与通用安装说明
├── blender-3d-video/         # 技能一：Blender 3D 建模与视频制作
│   ├── SKILL.md              # 技能入口（必须直接在这一层）
│   ├── README.md             # 该技能的详细说明
│   ├── agents/openai.yaml    # Codex 界面配置
│   └── references/           # 技术手册
└── lizi-pbr-skill/           # 技能二：栗子老师的材质 Skill
    ├── SKILL.md              # 技能入口
    ├── README.md             # 该技能的详细说明
    ├── LICENSE               # CC BY-NC-SA 4.0
    ├── references/           # 5 篇技术手册
    ├── scripts/              # Blender 材质构建脚本
    ├── examples/             # material_spec.json 示例
    └── assets/               # 4 个 HDRI + 25 张微缺陷贴图（约 74 MB）
```

## 安装

安装一条技能的方式都一样：**把该技能文件夹整个放到你的 Agent 技能目录下**，并保证路径是 `<技能目录>/<技能名>/SKILL.md`（`SKILL.md` 必须直接在该文件夹内，不能多套一层）。

常见技能目录：

- **Codex**：用户级 `~/.agents/skills/<技能名>/`；项目级 `<项目>/.agents/skills/<技能名>/`
- **WorkBuddy**：用户级 `~/.workbuddy-ai/skills/<技能名>/`；项目级 `<项目>/.workbuddy-ai/skills/<技能名>/`

### 方式一 · 让 Codex 用 `$skill-installer` 安装（需指明子目录）

把 `SKILL.md 位于 main 分支的 lizi-pbr-skill 子目录` 里的 `lizi-pbr-skill` 换成 `blender-3d-video` 就是安装另一条。

```text
请用 $skill-installer 从 https://github.com/haizaimoyu/blender-3d-video 安装技能。
SKILL.md 位于 main 分支的 lizi-pbr-skill 子目录，安装目录请命名为 lizi-pbr-skill。
```

### 方式二 · 用 Git 手动安装

只装一条时，克隆后把需要的子目录复制到技能目录即可（下面以 `lizi-pbr-skill` 为例，换名字即装另一条）。

**Windows PowerShell**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME/.agents/skills" | Out-Null
git clone --depth 1 https://github.com/haizaimoyu/blender-3d-video.git "$HOME/.agents/skills/_skills-repo"
Move-Item "$HOME/.agents/skills/_skills-repo/lizi-pbr-skill" "$HOME/.agents/skills/lizi-pbr-skill"
Remove-Item -Recurse -Force "$HOME/.agents/skills/_skills-repo"
```

**macOS 或 Linux**

```bash
mkdir -p "$HOME/.agents/skills"
tmp=$(mktemp -d)
git clone --depth 1 https://github.com/haizaimoyu/blender-3d-video.git "$tmp/repo"
cp -R "$tmp/repo/lizi-pbr-skill" "$HOME/.agents/skills/lizi-pbr-skill"
rm -rf "$tmp"
```

想一次装多条，克隆整个仓库后把所有需要的子目录复制过去即可，例如：

```bash
git clone --depth 1 https://github.com/haizaimoyu/blender-3d-video.git /tmp/blender-skills
cp -R /tmp/blender-skills/blender-3d-video ~/.agents/skills/
cp -R /tmp/blender-skills/lizi-pbr-skill   ~/.agents/skills/
```

### 检查安装

1. 确认 `<技能目录>/<技能名>/SKILL.md` 存在（在 WorkBuddy 里则是在 `~/.workbuddy-ai/skills/<技能名>/` 下）。
2. 重开一个 Agent 会话（新技能通常在会话启动时加载），在 Codex 输入 `$` 应能看到 `blender-3d-video`，技能列表里应能看到 `lizi-pbr-skill`。
3. 手动装完若未出现，先检查目录层级是否多了/少了一层。

## 各技能详细说明

- `blender-3d-video`：[blender-3d-video/README.md](blender-3d-video/README.md)（使用示例、五个确认点、更多用法）
- `lizi-pbr-skill`：[lizi-pbr-skill/README.md](lizi-pbr-skill/README.md)（能力清单、6 阶段工作流、5 种灯位、CLI / MCP 用法）

## 授权与署名

- **lizi-pbr-skill**：原作者栗子老师（抖音「是栗子老师呀」），官方免费开源仓库 <https://github.com/Dalizi2026/lizi-pbr-skill>，核心代码与文档采用 `CC BY-NC-SA 4.0`，严禁任何形式倒卖；随包的 Poly Haven HDRI 与贴图沿用上游 `CC0 1.0`。本仓库仅作收录与备份，版权归原作者，使用时请保留署名、协议与非商业限制。
- **blender-3d-video**：作者 haizaimoyu，说明见 [blender-3d-video/README.md](blender-3d-video/README.md)。
