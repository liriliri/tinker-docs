# tinker-bg-remover

基于 [@imgly/background-removal](https://github.com/imgly/background-removal-js) 的 [TINKER](https://github.com/liriliri/tinker) 背景去除插件。

![截图](/screenshots/bg_remover.png)

## 功能特性

- **本地处理** — 模型在你的机器上运行，图片不会被上传
- **两种抠图模式**
  - **AI 抠图** — 分割模型，适用于任意照片
  - **绿幕抠图** — 对纯色背景做 chroma key 抠除，支持柔和边缘
- **Small 与 Medium** 两种模型大小
- **拖拽加载** — 通过拖拽或文件选择器加载图片
- **PNG 导出** — 将透明结果保存为 PNG 格式
- **记忆设置** — 模式、模型大小与绿幕参数会在下次运行时自动恢复
- **桌面与浏览器皆可用** — 同一份构建既是桌面插件，也是网页应用
- **国际化** — 支持中英文界面

## 安装

直接在[浏览器](https://tinker.liriliri.io/plugins/bg-remover)中体验，或通过 [TINKER](https://tinker.liriliri.io/) 安装：

```bash
npm i -g tinker-bg-remover
```

## 使用方法

### AI 抠图

分割模型不随插件一起打包。首次使用时将从 imgly CDN 下载（Small 约 84 MB，Medium 约 167 MB），插件会在下载过程中显示进度。

1. 通过拖拽或 **Open Image** 按钮打开图片
2. 选择模型大小（Small 或 Medium）
3. 点击 **Remove Background** 去除背景
4. 将结果保存为 PNG

### 绿幕抠图

完全在 CPU 上运行，无需下载模型。

1. 通过拖拽或 **Open Image** 按钮打开图片
2. 将模式切换为 **Green Screen**
3. 选择背景色 — 点击魔棒自动从边缘检测背景色，使用色块，或直接从图片上拾取像素
4. 按需调整各项参数
5. 点击 **Remove Green Screen** 应用设置
6. 将结果保存为 PNG

遮罩会针对局部背景色与前景色逐像素求解，因此头发等半透明边缘能保留真实的覆盖度，不会出现生硬的硬切，同时边缘上的背景色会被一并去除（无绿边）。

| 参数 | 作用 |
| --- | --- |
| 容差 | 颜色偏离键控色多远仍被视为背景 |
| 边缘柔和 | 主体周围过渡带的宽度 |
| 去色边 | 前景颜色还原强度，用于消除键控色残留 |
| 溢色抑制 | 去除渗入边缘像素的键控色 |
| 边缘优化 | 感知边缘的遮罩平滑 |
| 边缘收缩 / 羽化 | 使遮罩从轮廓处收缩，或进行柔化 |
