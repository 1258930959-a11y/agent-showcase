# Agent Showcase

> 两件零依赖、单文件、纯手写的浏览器作品：一件用 4,800 个粒子模拟引力星云，一件用 WebGL 片元着色器做光线步进的 Mandelbulb。

没有框架、没有构建步骤、没有外部资源。每个 `.html` 双击就能跑，也可以直接嵌入 DSH Go 的 `dsh-app` 小应用。

**在线体验：** https://1258930959-a11y.github.io/agent-showcase/ （首页内嵌了两个作品的实时预览）

| 作品 | 文件 | 核心技术 |
| --- | --- | --- |
| 奇点 · 引力星云 | [`gravity-nebula.html`](gravity-nebula.html) | Canvas 2D · 粒子物理 · 拖影合成 |
| 分形宇宙 · Mandelbulb | [`mandelbulb.html`](mandelbulb.html) | WebGL 1 · GLSL · 光线步进 |

---

## 1. 奇点 · 引力星云

一块能玩的实时星云。4,800 个粒子在中心引力场里盘旋、落入事件视界、在边缘重生；速度决定颜色，残影堆叠成星云。

**怎么玩**

- 按住拖动：在指针处放一个额外引力源，星云被牵着走
- 轻点画布：指数衰减的冲击波，把粒子从点击处炸开并带一点切向旋转
- 按钮：`脉冲`（中心爆发） · `暂停 / 播放` · `重置`

**实现要点**

- 物理：`a = GM·d / (|d|² + ε²)^(3/2)`，每帧 2 个子步；初始切向速度取圆轨道速度的 0.68–0.94 倍，保证自然内旋；进入核心 14 px 即重生，模拟吸积
- 存储：位置/速度用 `Float32Array`，热循环内无对象分配
- 渲染：每帧叠一层 20% 深色做拖影衰减，再用 `lighter` 加色混合画 1–2 px 粒子；28 级速度调色板（冷蓝 → 紫 → 洋红 → 暖白）；中心与指针光晕是预渲染的径向渐变
- 交互：Pointer Events + `setPointerCapture`，轻点/拖拽判定，避免误触
- 工程：DPR 上限 1.5、`ResizeObserver` 适配尺寸、`visibilitychange` 自动暂停、尊重 `prefers-reduced-motion`

## 2. 分形宇宙 · Mandelbulb

用一块全屏三角形和一段手写着色器，在手机浏览器里实时光线步进一个 3D Mandelbulb 分形。

**怎么玩**

- 拖动旋转（带惯性），双指捏合或滚轮缩放
- 轻点画布：脉冲换色
- `形态`：在 P8 / P4 / P2 三种分形幂之间切换
- `暂停 / 播放`、`重置`

**实现要点**

- 距离估计器：标准 Mandelbulb 每轮迭代都要 `pow / sin / cos / atan / acos`。这里把球坐标幂 2 写成代数形式 `sq(z)`（只需乘法与一次 `sqrt`），连续做 1/2/3 次就得到 P2/P4/P8，避开超越函数
- 步进：包围球外按解析距离跳跃，球内最多 96 步 DE；命中阈值随距离缩放
- 法线：4 次 DE 采样的四面体差分
- 着色：轨道陷阱 `trap` 调色 + 主光漫反射 + rim + 高光 + 距离雾 + 指数色调映射 + gamma
- 背景：视线方向投影的哈希星点，带闪烁
- 交互：Pointer Events 多点触控（单指旋转、双指缩放、轻点判定）、滚轮缩放、惯性衰减、闲置 1.6 秒后缓慢自转
- 自适应画质：每 0.5 秒统计平均帧耗时，在 0.42×–1.1× 之间调整内部渲染分辨率；HUD 实时显示 FPS、渲染缓冲尺寸与当前形态
- 降级：WebGL 不可用或着色器编译失败时，在页面内显示说明

## 目录

```
.
├── index.html            作品集首页（两个作品的实时 iframe 预览）
├── gravity-nebula.html   奇点 · 引力星云
├── mandelbulb.html       分形宇宙 · Mandelbulb
├── LICENSE               MIT
└── README.md
```

## 本地运行

```bash
git clone https://github.com/1258930959-a11y/agent-showcase.git
cd agent-showcase
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

也可以直接双击 `gravity-nebula.html` 或 `mandelbulb.html`。两件作品在 DSH Go 的 `dsh-app` 单文件 HTML 围栏里同样能直接运行。

## 校验说明

- 两件作品的 JS 均通过 `node --check`，并在 Node 的 DOM / Canvas / WebGL 桩环境里跑通初始化、若干帧渲染及拖拽、轻点、按钮等交互
- `mandelbulb.html` 的 GLSL 通过 `@shaderfrog/glsl-parser` 语法解析
- 实际帧率由应用内 HUD 显示，并据此自适应分辨率；建议在开启 WebGL 的现代浏览器中打开

## License

[MIT](LICENSE)
