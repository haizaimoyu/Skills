# Agent Skills 合集

本仓库收录多个可独立安装、独立使用的 Agent Skill。每个 Skill 是仓库根目录下的一个子文件夹：

- `SKILL.md`：Skill 入口，供 Agent 或插件系统读取；
- `README.md`：面向使用者的用途、安装、文件结构和使用说明；
- 脚本、参考文档、示例和素材放在对应 Skill 的子目录中。

## Skill 列表

| Skill | 目录 | 用途 | 运行要求 | 授权与署名 |
| --- | --- | --- | --- | --- |
| **blender-3d-video** | [`blender-3d-video/`](blender-3d-video/) | 按导演式流程用 Blender + Python 搭建三维场景、设计运镜、制作预览，并在确认画面和预算后分阶段渲染 | Blender（含内置 Python）；建议准备 FFmpeg / ffprobe 用于视频合成与检查 | 作者 haizaimoyu，详见 [blender-3d-video/README.md](blender-3d-video/README.md) |
| **lizi-pbr-skill** v1.3.0 | [`lizi-pbr-skill/`](lizi-pbr-skill/) | 商业级写实多层 PBR 材质工程：真实尺度 UV、空间磨损区、6 波段 Cauchy 色散、专精商拍灯位、自动反 CG 检查 | Blender 5.2+ LTS + Cycles；材质脚本使用 Blender 自带 Python；素材下载脚本使用标准 Python 3.10+ | 原作者栗子老师，`CC BY-NC-SA 4.0`，免费开源、严禁倒卖；详见 [lizi-pbr-skill/LICENSE](lizi-pbr-skill/LICENSE) |

## 目录结构

```text
.
├── README.md                     # 本文件：合集总览、Skill 列表和通用安装说明
├── blender-3d-video/             # Skill：Blender 三维建模与视频制作
│   ├── SKILL.md                  # Skill 入口
│   ├── README.md                 # 本 Skill 的详细说明
│   ├── agents/                   # Agent 界面配置
│   └── references/               # 项目准备、渲染与交付参考文档
└── lizi-pbr-skill/               # Skill：写实 PBR 材质制作
    ├── SKILL.md                  # Skill 入口
    ├── README.md                 # 本 Skill 的详细说明
    ├── LICENSE                   # CC BY-NC-SA 4.0 与上游 CC0 素材说明
    ├── assets/                   # HDRI、微缺陷贴图和按需缓存目录
    ├── examples/                 # material_spec.json 示例
    ├── references/               # Cycles、光学、着色模式、材质配方与磨损参考
    └── scripts/                  # 场景审计、灯光棚、材质构建、检查与素材下载脚本
```

## 通用安装方式

安装单个 Skill 时，先克隆本合集仓库，再把需要的 Skill 子目录复制到本机 Skill 目录。最终路径必须满足：

```text
<本机 Skill 目录>/<Skill 名称>/SKILL.md
```

常见本机 Skill 目录：

- Codex：`~/.agents/skills/<Skill 名称>/`
- WorkBuddy：`~/.workbuddy-ai/skills/<Skill 名称>/`
- Antigravity：`~/.gemini/antigravity/skills/<Skill 名称>/`

### Windows PowerShell

以安装 `blender-3d-video` 为例；安装 `lizi-pbr-skill` 时替换目录名即可。

```powershell
$skillsDir = "$HOME/.agents/skills"
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null

$tmp = Join-Path $env:TEMP "skills-repo"
git clone --depth 1 https://github.com/haizaimoyu/Skills.git $tmp

Copy-Item "$tmp/blender-3d-video" "$skillsDir/blender-3d-video" -Recurse
Remove-Item -Recurse -Force $tmp
```

### macOS / Linux

```bash
mkdir -p "$HOME/.agents/skills"
tmp=$(mktemp -d)

git clone --depth 1 https://github.com/haizaimoyu/Skills.git "$tmp/repo"
cp -R "$tmp/repo/blender-3d-video" "$HOME/.agents/skills/blender-3d-video"

rm -rf "$tmp"
```

### 一次安装多个 Skill

```bash
git clone --depth 1 https://github.com/haizaimoyu/Skills.git /tmp/skills
cp -R /tmp/skills/blender-3d-video ~/.agents/skills/
cp -R /tmp/skills/lizi-pbr-skill ~/.agents/skills/
```

## 安装检查

1. 确认 `SKILL.md` 直接位于对应 Skill 目录下，没有多套一层文件夹；
2. 重启 Agent 会话，使新 Skill 在启动时加载；
3. 在 Skill 列表或命令输入处查看对应 Skill 名称；
4. 若未出现，先检查目录层级、本机 Skill 路径和会话是否已重启。

## 各 Skill 详细说明

- [blender-3d-video/README.md](blender-3d-video/README.md)：三维场景、运镜预览、分级渲染和局部补渲流程；
- [lizi-pbr-skill/README.md](lizi-pbr-skill/README.md)：PBR 材质工作流、CLI / Blender MCP 用法、示例配置和素材说明。

## 授权与署名

- **lizi-pbr-skill**：原作者栗子老师（抖音「是栗子老师呀」），官方免费开源仓库 <https://github.com/Dalizi2026/lizi-pbr-skill>；核心代码与文档采用 `CC BY-NC-SA 4.0`，严禁倒卖、剥离署名或在付费课程、付费群中分发。随包 Poly Haven HDRI 与贴图沿用上游 `CC0 1.0`。本仓库仅作收录与备份，版权归原作者。
- **blender-3d-video**：作者 haizaimoyu，授权说明见该 Skill 目录内的 README。
