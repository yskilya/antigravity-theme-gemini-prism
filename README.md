<div align="center">

<img src="assets/logo.svg" alt="Gemini Prism Logo" width="88" height="88" />

# Gemini Prism

**复刻 Gemini iOS 生图流光特效的 Antigravity 极简深浅双模式主题插件**  
*Minimalist Dark & Light paired Antigravity UI theme inspired by the Gemini iOS image-generation prism shader.*

![Antigravity Theme](https://img.shields.io/badge/Antigravity-Theme%20Plugin-4285F4?style=flat-square)
![Modes](https://img.shields.io/badge/Modes-Dark%20%26%20Light-7C3AED?style=flat-square)
![Resolution](https://img.shields.io/badge/Wallpapers-2K%20Vector%2060%20FPS-10B981?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-64748B?style=flat-square)

</div>

---

## 预览 / Preview

| 深色模式 · Dark Mode | 浅色模式 · Light Mode |
| :---: | :---: |
| ![Gemini Prism Dark](docs/preview-dark.gif) | ![Gemini Prism Light](docs/preview-light.gif) |

## 特性亮点 / Features

- **原生 2K / 4K 无限锐利矢量动效（超低 GPU 占用）**：纯 SVG + 原生 CSS `@keyframes`（单张仅 ~31 KiB，0 个 `feGaussianBlur` 模糊滤镜、0 个路径形变、仅 1 层静态点阵遮罩，无脚本），在 2K/4K 高分屏下保持丝滑 60 FPS 与极低硬件负载。
- **四角弧形流体波纹 + 3D 棱镜 RGB 色散**：8 道弧形丝绸波纹从左上、右上、右下、左下四个角按无重复路径交替向外扩散（左右/上下完全均衡，无单向重复感），将冷蓝尾迹、银绿核心与珊瑚粉前缘色散直接融入多层径向渐变，透过 3D 曲面弯曲微粒点阵叠加互质周期的顶部四色慢速循环极光。
- **深浅双模式同名配对**：共享 `Gemini Prism` 预设名，随外观自动切换——深色曜石丝缎 RGB 棱镜 / 浅色柔珠纯白丝绸微粒。
- **高对比度阅读与代码高亮**：正文、按钮、链接、代码及注释均通过 WCAG AA 对比度校验（4.8:1 – 17.8:1），聊天区壁纸额外调校柔和渐变，确保长时间阅读与写代码清晰舒适。

---

## 一键安装 / Installation

### Windows (PowerShell)

```powershell
git clone https://github.com/yskilya/antigravity-theme-gemini-prism.git "$HOME\.gemini\config\plugins\gemini-prism-theme"
```

### macOS / Linux

```bash
git clone https://github.com/yskilya/antigravity-theme-gemini-prism.git ~/.gemini/config/plugins/gemini-prism-theme
```

### 手动安装（无 Git）/ Manual Install (ZIP)

1. 点击本仓库右上角 **Code → Download ZIP** 并解压；
2. 将解压后的文件夹重命名为 `gemini-prism-theme`，放入：
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\gemini-prism-theme`
   - **macOS / Linux**：`~/.gemini/config/plugins/gemini-prism-theme`
3. 确保 `plugin.json` 直接位于该目录第一层（不要多套一层嵌套文件夹）。

---

## 启用方式 / How to Apply

1. 打开 Antigravity，进入 **Settings > Appearance > Preset**（或在 **Plugins / 插件** 页打开 **Gemini Prism**）；
2. 选择 **Gemini Prism** 并点击 **Apply**（如果刚放入目录尚未刷新，重启一次客户端即可显示）；
3. 切换 **Dark / Light** 外观即可分别体验深色与浅色两套专属动态壁纸。

---

## 同步更新 / Updating

```bash
cd ~/.gemini/config/plugins/gemini-prism-theme && git pull
```

Windows PowerShell：

```powershell
git -C "$HOME\.gemini\config\plugins\gemini-prism-theme" pull
```

---

## 仓库结构 / Structure

```text
gemini-prism-theme/
├── plugin.json                   # Plugin manifest
├── README.md                     # Documentation
├── LICENSE                       # MIT License
├── themes/
│   ├── gemini-prism-dark.json    # Dark palette + Prism syntax + wallpapers
│   └── gemini-prism-light.json   # Light palette + Prism syntax + wallpapers
├── assets/
│   ├── logo.svg                  # Frameless 3D faceted crystal prism logo
│   ├── home-dark.svg             # 2K 60 FPS dark Home wallpaper
│   ├── chat-dark.svg             # 2K 60 FPS dark Chat wallpaper
│   ├── home-light.svg            # 2K 60 FPS light Home wallpaper
│   └── chat-light.svg            # 2K 60 FPS light Chat wallpaper
└── docs/
    ├── preview-dark.gif
    └── preview-light.gif
```

## License

[MIT](./LICENSE) © 2026 [Ilya (yskilya)](https://github.com/yskilya)
