# lizi-pbr-skill

> 返回合集总览：[`../README.md`](../README.md)

## 这个 Skill 做什么

`lizi-pbr-skill` v1.3.0 是面向 Blender 5.2+ LTS / Cycles 的商业写实 PBR 材质制作 Skill，支持 Blender MCP 实时交互和无头 CLI 两种方式。它覆盖场景审计、材质 BOM、简单提示词决策、空间磨损分析、商业灯光棚、多层 PBR 构建、自动反 CG 检查、遮罩诊断和交付报告。

核心能力包括：

- 一句话提示词自动映射磨损等级 `wear_tier` 和灯光棚 `studio_rig`；
- 真实尺度自动 UV（`PBR_AutoUV`，1.0 UV 单位对应 1.0 米）；
- 3D 连续空间采样的磨损打散与凸边门控掉漆；
- 金属、玻璃、钻石、陶瓷、织物、皮革、木材、电子件等材质家族；
- `metal_darkroom`、`jewelry_caustics`、`textile_raking`、`beverage_backlit` 等商业灯光棚；
- 6 波段物理 Cauchy 色散钻石材质；
- 自动物理检查与反 CG lint、Solo 遮罩诊断、四机位校准渲染和交接报告。

## 适用场景

- 腕表、相机、钢笔、手机、工业机箱等精密金属产品；
- 钻石、水晶、宝石戒指和高奢饰品；
- 亚麻、丝绒、网布、真皮、实木、粗陶等织物与有机材质；
- 红酒、香槟、香水和透明玻璃饮品瓶；
- 汽车车漆、电子背板、包装印刷、屏幕和粉末喷涂等商业 Lookdev。

## 运行要求

- **Blender**：5.2.0+ LTS，使用 Cycles；
- **材质脚本**：使用 Blender 自带 Python，依赖 `bmesh` 和 `numpy`；
- **素材下载脚本**：标准 Python 3.10+，仅使用标准库，无额外 pip 依赖；
- 离线核心包含 4 套 Poly Haven CC0 棚拍 HDRI 和 25 张通用微缺陷贴图；其他实扫 PBR 贴图在需要时按需下载到本地缓存目录。

## 从合集仓库安装

### 全局安装

**macOS / Linux（Antigravity 示例路径）**

```bash
mkdir -p "$HOME/.gemini/antigravity/skills"
tmp=$(mktemp -d)

git clone --depth 1 https://github.com/haizaimoyu/Skills.git "$tmp/repo"
cp -R "$tmp/repo/lizi-pbr-skill" "$HOME/.gemini/antigravity/skills/lizi-pbr-skill"

rm -rf "$tmp"
```

**Windows**

```powershell
$skillsDir = "$env:USERPROFILE\.gemini\antigravity\skills"
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null

$tmp = Join-Path $env:TEMP "skills-repo"
git clone --depth 1 https://github.com/haizaimoyu/Skills.git $tmp
Copy-Item "$tmp/lizi-pbr-skill" "$skillsDir/lizi-pbr-skill" -Recurse
Remove-Item -Recurse -Force $tmp
```

### 项目级安装

```text
<项目目录>/.agents/skills/lizi-pbr-skill/
```

### 安装检查

1. 确认 `lizi-pbr-skill/SKILL.md` 存在；
2. 重启 Agent 会话；
3. 在 Skill 列表中查找 `lizi-pbr-skill`；
4. 在 Skill 目录运行素材校验：

```bash
python scripts/fetch_cc0_assets.py --verify
```

## 目录结构

```text
lizi-pbr-skill/
├── SKILL.md                     # Skill 入口、决策矩阵、SOP 和检查规则
├── README.md                    # 本说明文件
├── LICENSE                      # CC BY-NC-SA 4.0 与上游 CC0 素材说明
├── assets/
│   ├── manifest.json            # 离线 HDRI 与微缺陷贴图清单
│   ├── hdri/                    # 4 套离线 Poly Haven CC0 棚拍 HDRI
│   └── textures/
│       ├── imperfections/        # 25 张通用微缺陷 / 微结构贴图
│       ├── cache/               # 按需下载的实扫 PBR 缓存（Git 忽略）
│       └── custom/              # 用户自定义贴图覆盖目录
├── examples/                    # material_spec.json 示例
├── references/                  # Cycles API、光学、着色模式、材质配方、磨损参考
└── scripts/                     # 审计、灯光棚、材质构建、lint、遮罩和素材脚本
```

## 标准工作流

```text
Phase 0   场景只读体检：尺度、零件邻接、UV 拉伸、着色卫生审计
Phase 1   材质 BOM、磨损等级、灯光棚和材质家族决策
Phase 1.5 空间磨损区分析，避免全模型均匀撒划痕或噪点
Phase 2   物理光学与艺术家配方调研；按需获取 Poly Haven CC0 实扫贴图
Phase 3   激活 HDRI 或商业专精校准灯光棚
Phase 4   构建多层 PBR、自动 UV、3D 磨损打散和色散材质
Phase 5   自动 lint、Solo 遮罩、四机位渲染、场景恢复与交接报告
```

完整参数规则、材质家族字段和红线说明见 [`SKILL.md`](SKILL.md) 与 [`references/`](references/)。

## CLI 常用命令

以下命令在 `lizi-pbr-skill` 目录或指定 `scripts/` 路径下运行。

### 场景审计

```bash
blender --background hero.blend --python scripts/pbr_scene_audit.py -- --output specs/material_scene_audit.json
```

### 按需获取 CC0 贴图

```bash
python scripts/fetch_cc0_assets.py --search "walnut wood"
python scripts/fetch_cc0_assets.py --fetch-pbr smoked_walnut_veneer --res 2k
```

### 激活灯光棚

```bash
blender --background hero.blend --python scripts/pbr_calib_studio.py -- activate \
  --preset neutral_softbox --studio-mood luxury_dark \
  --studio-rig metal_darkroom --save-blend hero_calib.blend
```

### 按材质配置构建材质

```bash
blender --background hero_calib.blend --python scripts/pbr_builders.py -- \
  --spec examples/spec_horology_titanium_watch.json --wear-tier 2 --save-blend hero_lookdev.blend
```

### 检查、遮罩诊断与交接

```bash
blender --background hero_lookdev.blend --python scripts/pbr_lint_and_solo.py -- lint
blender --background hero_lookdev.blend --python scripts/pbr_lint_and_solo.py -- solo \
  --material M_Chassis_PowderCoat_Olive --mask "Convex Wear Mask" --output renders/solo_convex.png
blender --background hero_lookdev.blend --python scripts/pbr_lint_and_solo.py -- calib \
  --output renders/calib_suite --samples 64
blender --background hero_lookdev.blend --python scripts/pbr_lint_and_solo.py -- handoff \
  --spec examples/spec_horology_titanium_watch.json --output specs/material_handoff.md
```

## 示例配置

- [`examples/spec_automotive_obsidian.json`](examples/spec_automotive_obsidian.json)：跑车车漆、碳纤、轮胎、车灯和旧化钛金属；
- [`examples/spec_horology_titanium_watch.json`](examples/spec_horology_titanium_watch.json)：Grade-5 钛金属腕表、玑镂纹、太阳纹、蓝宝石 AR 和皮革；
- [`examples/spec_cosmetic_glass_bottle.json`](examples/spec_cosmetic_glass_bottle.json)：磨砂玻璃、琥珀液体、玫瑰金、烫金标签和乳霜次表面散射。

## 授权与署名

- 原作者：栗子老师（抖音「是栗子老师呀」）；
- 官方免费开源仓库：<https://github.com/Dalizi2026/lizi-pbr-skill>；
- 核心代码、文档和工作流采用 `CC BY-NC-SA 4.0`，仅限个人学习、研究和署名的非商业分享；严禁付费倒卖、剥离署名、打包进付费课程或付费群分发；
- 随包 Poly Haven HDRI、微缺陷贴图和按需缓存的实扫素材沿用上游 `CC0 1.0 Universal`；
- 本仓库仅作收录与备份，版权归原作者及上游素材权利人所有。
