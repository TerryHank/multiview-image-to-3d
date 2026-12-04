# 4090 工作站与纹理交接

## 复用现有环境

- 使用用户指定的工作站，从已配好的 Windows PowerShell 或 SSH 会话操作。优先复用现有工作流、权重和项目环境。
- 确认当前 ComfyUI 实例的基地址、端口和输入输出目录。在远程工作站本身使用回环地址时，以该实例实际监听的端口为准。
- 确认 SUPRA-Tex 源码、可运行的 Python 环境、相应版本的本地 `pipeline.json` 和 TRELLIS.2 VAE 目录。使用现有环境的 CUDA 启动设置。依赖安装与其他平台的运行方式参阅 [SUPRA-Tex 上游项目](https://github.com/Supra-3D/SUPRA-Tex)。
- 运行前查看共享 GPU 和 ComfyUI 队列。复用调度机制，已有作业占用资源时继续准备输入或等待。让新增产物进入当前任务专用目录，保留输入和其他作业产物。

## Pixal3D 与 ComfyUI

- 使用已安装的 Pixal3D MultiView 工作流。自动化前用现有 API 格式或 ComfyUI 导出的 API 工作流，核对加载器选项和 `Pixal3DMultiViewConditioning` 等已装节点的输入。ComfyUI 的普通画布 JSON 和 `/prompt` 的 API 格式各有用途。
- 用遮罩或现有抠图节点处理背景。遵循该节点对视图角度、裁切和画幅的定义。以一个运行名区分输入和结果，保留 seed、分辨率与作业 ID。按对应作业的 `/history/{prompt_id}` 和导出文件确认完成状态。
- 另存原始网格。把几何交给 SUPRA-Tex 前，用实际使用的网格、坐标轴、相机和原图变换做投影核对。配件样本的 FOV、距离、摆放方式与材质分区只适用于它自己的标定结果。

## 现有网格的 SUPRA-Tex 输入

| 文件 | 内容 |
| --- | --- |
| `geometry.pt` 或 `geometry.npz` | `verts` 为 `float[N,3]`，`faces` 为三角面 `int[M,3]`。单视图可用 NPZ，双视图按已部署版本的格式准备 |
| `camera.json` | `camera_angle_x` 用弧度，同时记录 `distance` 和可选 `mesh_scale` |
| `condition_rgba.png` | 与网格投影同画幅的正方形参考图，A 通道为前景 |
| `albedo.png` | 1024×1024 的 RGB 底色。原图 RGB 含有光照或高光时，采用它应标记为底色近似 |
| `mra.png` | 1024×1024 的 RGB，R 为金属度，G 为粗糙度，B 为前景 Alpha。手工设定材质时记录取值依据 |

- 已有可用材质前端时优先复用。`texturing.py` 使用准备好的材质图执行已有网格的补全。需要双视图补全或深度预过滤时读当前 checkout 的 `docs/texturing.md` 和相关子流程说明。
- 查看日志中的 `Observation:`，结合轮廓 IoU、遮罩覆盖与局部渲染截图找出错位。尤其核对眼线、唇缘、耳部和遮挡边界。原图裁切、镜像或网格坐标转换发生变化时，同步更新投影关系。

## Windows 原生调用示例

从已准备好的运行环境启动 PowerShell，替换示例路径。先将本次输入置入任务目录下的 `input`。输出文件与 `supra-refine` 工作目录由当前运行生成，重跑时换用独立的运行名。

```powershell
$source = 'D:\3D\SUPRA-Tex'
$python = 'D:\3D\envs\supra-tex\Scripts\python.exe'
$checkpoints = 'D:\3D\checkpoints'
$job = 'D:\3D\runs\asset-run-001'
$arguments = @(
    '--pipeline', (Join-Path $checkpoints 'supra-tex\pipeline.json'),
    '--trellis-root', (Join-Path $checkpoints 'TRELLIS.2-4B'),
    '--local-files-only', '--input-dir', (Join-Path $job 'input'),
    '--output', (Join-Path $job 'textured.glb'),
    '--work-dir', (Join-Path $job 'supra-refine'),
    '--seed', '42', '--low-vram', '--attention', 'sdpa',
    '--texture-size', '4096', '--refine'
)
Push-Location -LiteralPath $source
try {
    & $python -u texturing.py @arguments
    if ($LASTEXITCODE -ne 0) { throw "SUPRA-Tex exited with code $LASTEXITCODE" }
} finally {
    Pop-Location
}
```

查看 `supra-refine\receipt.json`，分别确认产物完成状态与 `refine` 是否为 `applied`。存在着色 GLB 时仍可能见到 `refine=skipped`，应读取错误并据实描述。比对像素效果时可以用工作目录里的未精调产物作基线。把最终 GLB 重新导入 Blender，检查嵌入图集的实际像素尺寸、UV、材质连接及顶点和面数变化。
