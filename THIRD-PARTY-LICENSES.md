# 第三方开源软件授权说明 (Third-Party Licenses)

本文档列明了 TodoCMS 及其默认主题、后台管理与工具模块中实际包含或引用的第三方开源组件及其授权协议，并提供商业分发合规评估。

## 1. 项目授权概述

TodoCMS 核心代码及其专有功能采用 **Proprietary（私有商业）** 授权协议。本软件中包含的第三方开源组件均保留其原始版权声明，并严格遵循各自适用的开源协议进行分发。

---

## 2. 第三方组件清单（本地打包）

### 2.1 后台管理与公共前端库
位于 `admin/assets/` 与 `public/` 目录下。

| 组件名称 | 版本 | 授权协议 | 所在路径 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| **jQuery** | v3.6.0 / v3.7.0 | MIT | `admin/assets/js/jquery-3.6.0.min.js`<br>`public/static/common/js/jquery.min.js` | OpenJS Foundation。 |
| **jQuery UI** | v1.13.2 | MIT | `admin/assets/js/jquery-ui.min.js`<br>`admin/assets/css/jquery-ui.css` | OpenJS Foundation，文件头明确标注 MIT。 |
| **jQuery UI Touch Punch** | v0.2.3 | **双重授权 MIT / GPL v2** | `admin/assets/js/jquery.ui.touch-punch.min.js` | Dave Furfero。**本项目明确选择 MIT 协议使用。** |
| **Bootstrap** | v5.1.3（精简本地版） | MIT | `public/static/common/css/bootstrap.min.css` | Twitter, Inc. / Bootstrap Authors。 |
| **layer** | v3.5.1 | MIT | `public/plugins/layer-v3.5.1/` | Web 通用弹出层组件（PC 及移动端）。 |
| **MathJax** | v3（精简本地版） | Apache 2.0 | `admin/assets/js/mathjax.js` | The MathJax Consortium。 |

### 2.2 UEditor 富文本编辑器及附属组件
位于 `admin/assets/js/ueditor/` 目录下。

| 组件名称 | 版本 | 授权协议 | 备注 |
| :--- | :--- | :--- | :--- |
| **UEditor** | 1.4.x | MIT | 百度 FEX 开源富文本编辑器。 |
| **Tangram** | — | BSD | 百度开源基础库（位于 `dialogs/tangram.js`）。 |
| **jQuery** | v3.7.0（文件名 `jquery-1.10.2.min.js`） | MIT | OpenJS Foundation。 |
| **SyntaxHighlighter** | v3.0.83 | **双重授权 MIT / GPL** | Alex Gorbatchev（内含 XRegExp v1.5.1，MIT）。**本项目明确选择 MIT 协议使用。** |
| **WebUploader** | v0.1.2 | MIT | 百度开源文件上传组件。 |
| **Video.js** | v4.3.0 | Apache 2.0 | Brightcove, Inc. 开源视频播放器。 |
| **ZeroClipboard** | v2.0.0-beta.5 | MIT | Jon Rohan, James M. Greene。 |
| **CodeMirror** | v2.2 | MIT | Marijn Haverbeke 代码编辑器。 |
| **xss.js** | — | MIT | XSS 内容过滤工具。 |

> **Highcharts 商业授权说明**：UEditor 原始发行包中的 `third-party/highcharts/`（采用非商用 CC BY-NC 3.0 协议）**已从本项目彻底移除，未包含任何 Highcharts 源码或分发文件**。

### 2.3 默认主题前端库（PC 端 / 移动端）
位于 `content/themes/default/` 目录下。

| 组件名称 | 版本 | 授权协议 | 所在路径 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| **jQuery** | v3.6.0 | MIT | `content/themes/default/pc/assets/js/jquery-3.6.0.min.js` | OpenJS Foundation。 |
| **Tailwind CSS** | v2.2.19 | MIT | `content/themes/default/pc/assets/css/tailwind-atomic.min.css` | Tailwind Labs（内含 `modern-normalize v1.1.0`，MIT）。 |
| **Motion One** | — | MIT | `content/themes/default/pc/assets/js/motion.min.js` | 轻量级 Web Animations 动画库。 |
| **Swiper** | v6.4.15 | MIT | `content/themes/default/mobile/assets/js/swiper-bundle.min.js`<br>`content/themes/default/mobile/assets/css/swiper-bundle.min.css` | Vladimir Kharlampidi。 |
| **WeUI / weui.js** | v1.1.1 / v1.0.0 | MIT | `content/themes/default/mobile/assets/css/weui.min.css`<br>`content/themes/default/mobile/assets/js/weui.min.js` | Tencent, Inc. / WeChat UI Team。 |
| **Zepto.js**（含 `detect` / `touch`） | v1.x | MIT | `content/themes/default/mobile/assets/js/zepto.min.js`<br>`detect.js` / `touch.js` | Thomas Fuchs。 |

### 2.4 后端 PHP 依赖（Composer）
位于 `vendor/` 目录下。

| 组件名称 | 授权协议 | 备注 |
| :--- | :--- | :--- |
| **Composer Autoloader** | MIT | Nils Adermann, Jordi Boggiano（`vendor/composer/`）。 |

> 经审计，`composer.json` 仅声明 PHP 版本要求（`>=7.4 <8.6`），未引入任何外部 PHP 第三方依赖包，`vendor/` 目录仅包含 Composer 官方类自动加载器（MIT）。

---

## 3. 外部 CDN / 在线服务引用

以下组件未打包在本地代码库中，仅在特定后台页面或生成模板时通过外部 URL 按需加载：

| 组件 / 服务 | 授权协议 / 条款 | 引用位置 | 商业使用说明 |
| :--- | :--- | :--- | :--- |
| **Chart.js** | MIT | `admin/pages/order/order-statistics.php`<br>`admin/pages/shop/stats.php` | 通过 jsDelivr CDN 加载，MIT 协议可免费商用。 |
| **Font Awesome Free** | v6.5.1（代码 MIT / 字体 SIL OFL 1.1 / 图标 CC BY 4.0） | `admin/ajax/theme-studio-handler.php`（AI 主题生成参考） | 免费版可商用；需注意勿混用 Font Awesome Pro 付费图标。 |
| **17TRACK 物流查询脚本** | 第三方在线服务条款 | `core/classes/class-shipping-manager.php` | 通过 `https://www.17track.net/externalcall.js` 调用，商业高频使用须遵守 17TRACK 服务条款。 |

---

## 4. 商业授权陷阱与 Copyleft 风险评估

经对全仓库（`core/`、`includes/`、`admin/`、`api/`、`content/`、`public/`、`vendor/`、`tools/`）进行完整协议与文件头审计，结果如下：

| 检查维度 | 审计结果 | 风险等级 | 说明 |
| :--- | :--- | :--- | :--- |
| **核心 PHP 代码含 GPL / AGPL / LGPL** | ✅ 未发现 | 无风险 | 全库无外部 PHP 依赖包，无 Copyleft 传染性代码。 |
| **UEditor Highcharts 商业授权陷阱** | ✅ 已移除 | 无风险 | `third-party/highcharts/` 已删除，不存在 CC BY-NC 非商用代码分发。 |
| **双重授权组件（MIT / GPL）** | ⚠️ 2 处 | **低风险（已合规）** | `SyntaxHighlighter v3.0.83` 与 `jQuery UI Touch Punch v0.2.3`，均已明确选择 **MIT 协议**集成。 |
| **全量前端开源库（jQuery / Bootstrap / Tailwind / Swiper / WeUI / Zepto / layer / Motion / Video.js / Chart.js）** | ✅ 均为 MIT / Apache 2.0 / BSD | 无风险 | 全部属于商业友好的宽松开源协议，允许闭源商用，保留原始版权声明即可。 |
| **自定义图标字体 `todofont`（`public/static/common/css/iconfont.*`）** | ⚠️ 需人工核验来源 | **中/低（需确认）** | 该字体来自阿里 Iconfont 项目（Project ID `5203992`）。平台图标由不同作者上传，商业发行前请确认所选图标均为自绘原创或具备免费商用授权（如 CC0 / MIT / 官方开源图标库）。 |

**综合结论：TodoCMS 代码库中不存在 GPL/AGPL 传染性风险或 Highcharts 等开源商业收费陷阱，无需强制开源任何专有代码。**

---

## 5. 双重授权协议选择声明

对于同时提供 MIT 与 GPL 双重授权的第三方组件，TodoCMS 均明确选择以 **MIT 协议**进行集成与分发：

1. **SyntaxHighlighter v3.0.83**（Copyright © 2004-2010 Alex Gorbatchev）  
   该组件采用 MIT 与 GPL 双重授权。**本项目明确选择 MIT 协议使用该组件。**
2. **jQuery UI Touch Punch v0.2.3**（Copyright © 2011-2014 Dave Furfero）  
   该组件采用 MIT 与 GPL v2 双重授权。**本项目明确选择 MIT 协议使用该组件。**

---

*审计更新日期：2026-12-24*  
*审计范围：全仓库 `core/`、`includes/`、`admin/`、`api/`、`content/`、`public/`、`vendor/`、`tools/` 中的全部 `.php`、`.js`、`.css`、`.json`、字体文件及外部 CDN 引用。*
