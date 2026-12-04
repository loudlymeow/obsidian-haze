# Haze

面向 Obsidian 的半透明主题。暗色与亮色都可用；在 macOS 开启「半透明窗口」后，侧栏、标签栏与笔记共用同一层透色平面，桌面可透进来。色调可调，界面跟着色走。

## 特性

- **macOS 半透明窗口**：侧栏、标签、标题栏与笔记落在同一透色平面。请在「设置 → 外观」打开 **半透明窗口**。
- **色调可跟**：八套色调预设，或用 Style Settings 自选颜色；悬停、描边、标签、选区会跟着变。

## 预览

![亮色 · 海岸](screenshots/screenshot1.png)

![亮色 · 海岸](screenshots/screenshot2.png)

![暗色 · 海岸](screenshots/screenshot3.png)

![暗色 · 海岸](screenshots/screenshot4.png)

![亮色 · 湖山](screenshots/screenshot5.png)

![亮色 · 湖山](screenshots/screenshot6.png)

![暗色 · 湖山](screenshots/screenshot7.png)

![暗色 · 湖山](screenshots/screenshot8.png)

## 安装

1. 将 `manifest.json` 与 `theme.css` 放到库目录：`<vault>/.obsidian/themes/Haze/`。
2. 在「设置 → 外观 → 主题」中选择 **Haze**。
3. 若在 macOS 使用，建议同时打开「半透明窗口」。

## 自定义

安装 [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) 后，可在插件面板里调整 Haze：

| 设置 | 说明 |
|---|---|
| 色调预设 | Haze（默认）、Clear、Midnight Blue、Obsidian Smoke、Amethyst、Emerald Dusk、Ember、Deep Ocean |
| 色调 | 任意颜色（默认 `#B8A6F3`）；表面、悬停、标签、选区跟随。仅在预设为 Haze 时生效 |
| 窗口不透明度 | 半透明主平面 0～0.8（默认 0，最通透） |
| 浮层不透明度 | 半透明时菜单 / 模态 / 命令面板 / 预览，0.75～0.95（默认 0.9） |
| 设置面板不透明度 | 仅设置窗，0.4～0.97（默认 0.4）；半透明时不会低于「浮层不透明度」 |
| 浮层模糊 | 0～48 px（默认 0）；仅在关闭半透明窗口时生效 |
| 强调色 | 跟随 Obsidian，或 Ice blue / Soft lilac / Warm amber |
| 正文字体 | Sans、Serif、Editorial（衬线标题） |
| 行宽 / 行高 | 行宽 560～1000 px（默认 740）；行高 1.4～1.9 |
| 文件夹着色等 | 图标 / 缩进默认开，文件夹名默认关；折叠图标可选文件夹字形或箭头 |
| 侧栏图标强调色 / 文件类型图标 | 默认关 |
| 弱化非活动窗格、自动隐藏状态栏、截断文件名 | 默认开 |
| 隐藏库名 | 默认关 |
| 高亮当前行 / 代码语言标签 | 默认开 |
| 彩色标题 / 彩虹标签 | 默认关 |
| 扩展交替复选框 | 默认关 |

笔记属性里可加辅助 class，例如：

```yaml
---
cssclasses:
  - cards
  - table-lines
  - row-alt
---
```

## 许可

MIT。
