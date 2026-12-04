# 高精度多视图图生 3D

一个可复用的 Codex Skill。用 Pixal3D MultiView 从多视图重建几何，用 SUPRA-Tex 生成 PBR 贴图，再在 Blender 精修和验收。已有网格时可以直接进入着色阶段。

## 安装

将这个仓库克隆到 Codex 的 `skills` 目录。Windows PowerShell 示例如下。

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $env:USERPROFILE '.codex' }
$skills = Join-Path $codexHome 'skills'
New-Item -ItemType Directory -Path $skills -Force | Out-Null
git clone https://github.com/TerryHank/multiview-image-to-3d.git (Join-Path $skills 'multiview-image-to-3d')
```

## 使用

> 用 $multiview-image-to-3d 根据附上的正面和左右侧面参考图重建高精度头模，交付带材质的 GLB 和可编辑 Blender 工程。

运行依赖由使用者提供，包括可运行的 ComfyUI/Pixal3D MultiView、SUPRA-Tex 环境和权重，以及 Blender。可以使用现有的 Blender MCP，也可以通过 Blender CLI 完成检查和导出。工作站地址、环境路径和运行参数按实际部署填写。参阅 [工作站与纹理交接](references/windows-4090.md) 和 [Skill 定义](SKILL.md)。
