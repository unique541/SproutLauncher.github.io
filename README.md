---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 3b8ddf290b7a1c33bf8fdf1e3c983246_432d475debe811f1961f525400f8a581
    ReservedCode1: YZREb8qPfUmPn6UYXfJZ1iFgHByd00nvKR1RG9vTOm9OSBY21G6PrZjQtSbwAoU/1eZx+3X5kCXDhNRsDvS99V/VXQrsK2vvXM2X3LR/+7hJFyNxOnL95mD2GYEs5CAU8uk0qnlFNbttgl79etzMXe4DV2A8yeps4Ny8W8Ef5tBm7ZpZOe6XdYQOfOI=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 3b8ddf290b7a1c33bf8fdf1e3c983246_432d475debe811f1961f525400f8a581
    ReservedCode2: YZREb8qPfUmPn6UYXfJZ1iFgHByd00nvKR1RG9vTOm9OSBY21G6PrZjQtSbwAoU/1eZx+3X5kCXDhNRsDvS99V/VXQrsK2vvXM2X3LR/+7hJFyNxOnL95mD2GYEs5CAU8uk0qnlFNbttgl79etzMXe4DV2A8yeps4Ny8W8Ef5tBm7ZpZOe6XdYQOfOI=
---



# Sprout Launcher 官网

纯静态官网，零构建、零外部依赖（无 CDN、无 npm），双击 `index.html` 即可预览，也可以直接托管到 GitHub Pages。

## 目录结构

```
sprout-site/
├─ index.html            首页
├─ dl-only.html          仅下载区（隐藏导航/首屏/其他区块，可作活动页或嵌入页）
├─ 404.html              GitHub Pages 404 页
├─ assets/
│  ├─ css/style.css      全部样式与动画（主题变量「新芽 / 夜幕」）
│  ├─ js/main.js         全部交互脚本 + GitHub Release 版本同步
│  └─ img/
│     ├─ icon-512.png    启动器图标（导航 / 首屏 / 页脚 / favicon 共用）
│     ├─ icon-180.png    apple-touch-icon
│     ├─ favicon-32.png / favicon-64.png
│     ├─ logo.svg        SVG 版 logo（新芽配色，备用）
│     └─ favicon.svg     SVG 版 favicon（备用）
└─ README.md
```

## 本地预览

直接双击 `index.html`；或用任意静态服务器：

```bash
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 上传 GitHub 并开启 Pages

### 方式一：网页上传（最简单）

1. 在 GitHub 新建仓库，例如 `sprout-launcher-site`（公开仓库才能免费开 Pages）。
2. 进入仓库 → `Add file` → `Upload files`，把 `sprout-site` 目录里的**全部内容**（不是整个文件夹）拖进去，提交。
3. 仓库 → `Settings` → 左侧 `Pages` → `Build and deployment`
   - Source：`Deploy from a branch`
   - Branch：`main` / 目录 `/(root)`
4. 等待 1~2 分钟，访问 `https://你的用户名.github.io/sprout-launcher-site/`。

> 说明：仓库名若为 `你的用户名.github.io`，站点直接挂在 `https://你的用户名.github.io/` 根路径。

### 方式二：命令行

```bash
cd sprout-site
git init
git add .
git commit -m "feat: sprout launcher website"
git branch -M main
git remote add origin https://github.com/你的用户名/sprout-launcher-site.git
git push -u origin main
```

推送后在 `Settings → Pages` 按上面第 3 步开启即可。

## 版本号与下载直链如何保持最新

页面不再硬编码版本信息。`assets/js/main.js` 末尾的 `releaseSync()` 在页面加载时请求：

```
https://api.github.com/repos/unique541/Sprout-Launcher/releases/latest
```

取出 `tag_name`、安装包资产名、字节数与 `browser_download_url`，再刷新页面内的占位节点：

| 占位属性 | 刷新内容 | 出现位置 |
| --- | --- | --- |
| `data-gh-version` | `v0.3.3` 形式的版本号 | 首屏徽标、下载卡说明 |
| `data-gh-file` | 安装包文件名 | 下载卡文件名 |
| `data-gh-size` | 体积（约 xx MB） | 首屏 meta、下载卡文件名行 |
| `data-gh-download` | 安装包 `href` | 下载按钮 |
| `data-gh-updated` | 发布日期 | 下载区数据来源说明 |

规则说明：

- 结果按 `10 分钟` 写入 `localStorage`（键 `sprout:release:latest`），过期后下次页面可见时重新拉取，避免频繁触发 GitHub 未授权接口限流（60 次/小时/IP）。
- 接口失败（断网、限流、仓库异常）时静默回退到 HTML 内的静态兜底值，不弹框、不影响浏览。
- 静态兜底值需随大版本更新手动同步：搜 `SproutLauncher-Setup-` 与 `data-gh-size`，以及 `main.js` 里的 `FALLBACK` 常量。
- 页面根元素会写入 `data-release="0.3.3"` 属性，便于外部脚本 / 埋点读取当前展示版本。

## 主题配色

主题变量定义在 `assets/css/style.css` 顶部，与启动器保持一致：

| 变量 | 浅色「新芽」 | 深色「夜幕」 |
| --- | --- | --- |
| 页面底色 | `#F5F6F4` | `#101214` |
| 卡片 / 表面 | `#FFFFFF` | `#181B1D` |
| 主色 accent | `#2F7A57` | `#57AF83` |
| 主色浅底 | `#E4EFE8` | — |
| 描边 | `#DFE2DC` | `rgba(255,255,255,.08)` |
| 正文 / 次要 / 弱化 | `#14191B` / `#4B5459` / `#8A9398` | 浅色反转 |


## 内置动画一览

- 背景：canvas 星点缓慢漂移 + 三个渐变光斑 26~38s 循环 + 鼠标视差
- 首屏：标题逐字 3D 翻转入场、渐变文字、打字机、窗口示意浮动与下载进度条循环
- 全站：滚动入场（位移+模糊+错峰）、顶部滚动进度条、鼠标柔光跟随
- 卡片：3D 倾斜、光晕跟随指针、图标微动、按钮光泽扫过与磁吸
- 功能区：Tab 指示器滑动 + 自动轮播（悬停暂停）
- 流程区：滚动点亮进度线与节点
- FAQ：平滑展开手风琴
- 无障碍：`prefers-reduced-motion` 下自动关闭大动效
- 主题：深色 / 浅色一键切换，localStorage 记忆

## 说明

版本号、安装包体积与下载直链由 GitHub Release 接口在运行时获取，无需手工改页面；更新日志与功能描述为概括性整理，发版后可在此文件与 `index.html` 的 `#changelog` 区块补充细节。
*（内容由AI生成，仅供参考）*
*（内容由AI生成，仅供参考）*
