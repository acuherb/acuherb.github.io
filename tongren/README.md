# 3D 针灸铜人经络图谱 · 观颐斋适配版

一个可独立部署的静态 3D 针灸学习工具：以三维方式展示十四经脉循行与 413 个腧穴定位，点击穴位可在下方知识库中查看该穴位的考据、定位、刺灸法与禁忌。

## 来源与致谢

本项目脱胎于 **本草笔记（thetcm.org）** 的公开作品：

- 原作页面：<https://thetcm.org/cn/tools/3d-acupuncture/>
- 站点：<https://thetcm.org>（「本草笔记」，中医经典与针灸学习站点）
- 原始技术栈：Astro + Starlight + React（Astro Islands）+ three.js / OrbitControls + Draco 压缩 glTF + Orama 搜索

本目录中的 3D 查看器组件（`_astro/AcupunctureViewer3D.*.js` 等）、`models/` 三维模型、`draco/` 解码器，以及 `kb/` 中穴位知识库页面的内容结构与条目文本，均源自上述原作。感谢原作者将这份工具公开分享，使中医学习者能够直观理解经络与腧穴的立体定位。

在保留原作核心内容与结构的前提下，本站（**观颐斋**，<https://acuherb.xyz>）做了以下适配，使其可作为独立学习工具发布：

1. **品牌替换**：`favicon.ico`、`favicon.svg`、`apple-touch-icon.png` 替换为观颐斋博客自身的图标（取自 `/home/debian/acuherb-blog/static/`）。加载 3D 模型时占位处那个形似「州」字的原站波形 logo，也已换成博客图标：入口页 SSR 占位的 2 处 SVG 与 `_astro/LoadingSpinner.DEv_fuNp.js` 中的组件均改为渲染 `/favicon.svg`，并加了轻微的呼吸动画（`prefers-reduced-motion` 下关闭）。
2. **单一语言**：移除繁体入口 `index-tw.html` 与整套 `kb-tw/`（约 13 MB）及页面中的简繁切换逻辑，只保留简体，体积减少约 13 MB。
3. **剧院模式修复**：修复了从分享穴位链接（`?point=BL1` 形式）打开时组件自动进入剧院模式、必须手动退出才能正常全屏显示的问题（见下文「已知修复」）。
4. **深链收敛**：分享链接定位穴位后不再把 `?point=` 写回地址栏，避免重复触发组件内部的深链逻辑。
5. **来源声明**：在页面左下角增加了一个默认折叠的极小「来源」入口，不影响主界面观感，同时在 HTML 注释中保留完整致谢。
6. **移除原站专属服务**：删除了指向原站的 Cloudflare Web Analytics 统计脚本、sitemap 引用与 RSS 外链，避免独立发布后仍向原站上报数据。

本项目为学习交流用途的适配版本，并非原作官方发布渠道。如需引用原始内容，请以原站为准。

## 目录结构

```
.
├── index.html                  # 唯一入口（简体，已适配 /tongren/ 子路径）
├── favicon.svg / favicon.ico / apple-touch-icon.png
├── _astro/                     # 构建产物：JS 分包与 Starlight 样式
├── models/                     # tcm_human.gltf + tcm_human.bin（Draco 压缩模型）
├── draco/gltf/                 # Draco 解码器（js/wasm）
└── kb/acupuncture/             # 简体穴位知识库（444 个穴位页 + 分类索引）
```

## 本地运行与部署

本包是**已构建的静态产物**，不能双击 `index.html` 直接打开，必须经 HTTP 服务访问。

### 部署到 Hugo 博客的 `/tongren/` 子路径（当前状态）

本目录已放在博客的 `static/tongren/`，并完成了子路径适配：所有原本指向站点根的绝对路径都已加上 `/tongren` 前缀，涉及：

- `index.html`：`/_astro/*`、`/favicon.*`、`/apple-touch-icon.png` → `/tongren/...`；`astro-island` 的 `component-url`/`renderer-url` 同样已加前缀。
- `_astro/AcupunctureViewer3D.*.js`：模型 `/models/tcm_human.gltf`、解码器 `/draco/gltf/`、加载图标 `/favicon.svg` → 加 `/tongren` 前缀。
- `_astro/LoadingSpinner.*.js`：加载图标 `src` → `/tongren/favicon.svg`。
- `index.html` 中知识库 iframe 的 `base` 变量自动取当前路径前缀（`/tongren`），`kbRoot` 保持 `/kb/acupuncture`，两者拼出 `/tongren/kb/acupuncture/...`。**注意不要给 `kbRoot` 再加 `/tongren`，否则会出现 `/tongren/tongren/` 重复前缀。**
- `kb/*/index.html` 的样式用相对路径 `../../../_astro/...`，在子路径下自动解析为 `/tongren/_astro/...`，无需改动。

访问地址：`https://acuherb.xyz/tongren/`

### 本地预览

```bash
# 模拟博客路径：在 static/ 目录起服务
cd /home/debian/acuherb-blog/static
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080/tongren/
```

> 若把本目录单独放到站点根提供服务，则需要把上述 `/tongren` 前缀全部去掉（即恢复为根目录版本）。工作区中的原始副本 `/home/debian/下载/3D针灸铜人-完整/` 即为根目录版本，可直接使用。

## 使用说明

- 鼠标拖拽旋转铜人、滚轮缩放；点击模型上的经脉或穴位查看详情。
- 「查看知识库」会在下方全屏区域打开对应穴位的知识库页面。
- 分享穴位：在详情面板点击分享按钮会生成 `?point=BL1` 形式的链接；打开该链接会直接定位并选中对应穴位。
- 键盘：`T` 切换剧院模式，`F` 切换全屏，`Esc` 退出面板。
- 主题按钮在右上角，明暗主题写入 `localStorage`（键名 `starlight-theme`）。

## 移动端适配

原构建在手机上的主要问题是全屏补丁混用了 `100vh` 与 `100dvh`，并开启了强制滚动吸附（`scroll-snap-type: y mandatory` + `scroll-snap-stop: always`）。手机地址栏伸缩会改变视口高度，两屏高度随之错配，强制吸附又会把页面在 3D 区与知识库区之间来回拽，表现为跳屏、底部被遮挡和滚动卡顿。

本次修订：

- 桌面端保留整屏磁吸（`scroll-snap-type: y mandatory`），滚动只会停在 3D 区或知识库区，不会出现「一半 3D 一半知识库」；触屏设备通过 `@media (hover:none) and (pointer:coarse)` 降级为自由滚动，避免地址栏伸缩时跳屏；
- 3D 区、全屏态、知识库区统一用 `100dvh`，并覆盖组件的 `min-h-[560px]` / `max-h-[760px]` / `h-screen`，横屏矮视口也不再溢出；
- viewport meta 增加 `viewport-fit=cover`，让底部面板的安全区留白生效；
- 小屏顶栏压缩间距，来源角标缩小并降低层级，避免遮挡底部穴位卡；
- 共享样式中为知识库页增加窄屏溢出保护（表格可横向滚动、长文本换行）。

已在 Chromium 实测：桌面 1280×800 下磁吸生效（滚到 200/400 回弹到 0、滚到 600 吸附到 800）；手机竖屏 390×844 与横屏 844×390 下 3D 画布均精确等于视口尺寸，磁吸关闭、可停在任意位置，知识库区无横向溢出，分享链接定位穴位正常且不再进入剧院模式。

## 已知修复

**分享链接误入剧院模式**：原组件把「有 `?point=` 参数」作为开启剧院模式的条件，导致从分享链接打开时界面进入剧院布局，需要手动退出才能正常全屏。现已将 `_astro/AcupunctureViewer3D.BUV61xA3.js` 中两处深链初始化逻辑改为不再自动开启剧院模式：

- 状态初始化 `(()=>t?!0:...get('point'))` → `(!1)`
- 深链副作用 `t&&(Ne(!0),setTimeout(()=>Y(t),500))` → `t&&setTimeout(()=>Y(t),500)`

用户仍可通过界面按钮或 `T` 键手动进入剧院模式。

## 发布前建议

- `index.html` 中的 `canonical`、`og:url` 与 JSON-LD 里的 `url`/`@id` 目前仍指向原作 `thetcm.org`。正式以独立作品发布到 `acuherb.xyz` 前，建议替换为博客实际工具页地址，避免搜索引擎把权重判给原站。
- 本工具中的腧穴定位、刺灸法等内容仅供中医学习参考，不构成医疗建议；临床操作请遵循专业医师指导。

## 许可

原作的版权归「本草笔记」（thetcm.org）所有；本目录仅记录在本站适配、部署与学习使用过程中形成的改动说明。转载、再分发或商业使用前，请自行确认原站的授权条款并尊重原作者权益。博客主站内容采用 CC BY-NC-SA 4.0，本站适配版本的发布许可可据此自行约定。
