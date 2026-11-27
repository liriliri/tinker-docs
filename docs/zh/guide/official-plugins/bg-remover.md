# tinker-bg-remover

基于 [@imgly/background-removal](https://github.com/imgly/background-removal-js) 的 [TINKER](https://github.com/liriliri/tinker) 背景去除插件。

![Screenshot](https://raw.githubusercontent.com/liriliri/tinker-plugins/master/packages/tinker-bg-remover/screenshot.png)

## 功能特性

- **本地处理** — 模型在你的机器上运行，图片不会被上传
- **模型选择** — 可选择 Small 或 Medium 模型大小
- **拖拽加载** — 通过拖拽或文件选择器加载图片
- **PNG 导出** — 将透明结果保存为 PNG 格式
- **桌面与浏览器皆可用** — 同一份构建既是桌面插件，也是网页应用
- **国际化** — 支持中英文界面

## 安装

直接在[浏览器](https://tinker.liriliri.io/plugins/bg-remover)中体验，或通过 [TINKER](https://tinker.liriliri.io/) 安装：

```bash
npm i -g tinker-bg-remover
```

## 使用方法

分割模型不随插件一起打包。首次使用时将从 imgly CDN 下载（Small 约 84 MB，Medium 约 167 MB），插件会在下载过程中显示进度。

1. 通过拖拽或文件夹按钮打开图片
2. 选择模型大小（Small 或 Medium）
3. 点击 **Remove Background** 去除背景
4. 将结果保存为 PNG
