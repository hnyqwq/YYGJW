# 云影工具屋 YYGJW

微信小程序项目，提供应用下载引导、网页内嵌浏览等工具类功能。

## 项目简介

- **小程序链接**：#小程序://云影工具屋/kXqBinCJbQiLnru
- **应用名称**：云影工具屋
- **导航栏配色**：`#A2B5D6`（浅蓝紫）
- **支持多语言**（i18n，含 iOS / Android 平台名称配置）
- **组件框架**：glass-easel，启用按需注入（lazyCodeLoading）

## 项目结构

```
.
├── app.js                    # 小程序全局逻辑（启动日志记录、wx.login 登录）
├── app.json                  # 全局配置（页面注册、窗口样式）
├── app.wxss                  # 全局样式
├── pages/
│   ├── index/                # 首页
│   ├── webview/              # 网页浏览页（通过 URL 参数加载指定网页）
│   └── logs/                 # 启动日志页
├── utils/
│   └── util.js               # 工具函数（日期格式化 formatTime）
├── images/                   # 图片资源
├── i18n/
│   └── base.json             # 多语言资源
├── project.config.json       # 微信开发者工具项目配置
├── project.miniapp.json      # 小程序配置
└── sitemap.json              # 小程序索引配置
```

## 功能说明

### 首页（pages/index）

- 提供 App 下载引导：将应用市场链接（华为应用市场）复制到剪贴板，并弹窗提示用户到浏览器中打开下载
- 支持转发分享，自定义分享标题与路径

### 网页浏览页（pages/webview）

- 通过 `url` 参数接收地址并加载网页，可接收 H5 页面回传的消息

### 日志页（pages/logs）

- 展示小程序启动记录

## 开发

1. 使用微信开发者工具导入本项目目录
2. 填写自己的小程序 AppID（可在 `project.config.json` 中修改）
3. 编译预览即可

## 相关配置

- `project.config.json` — 项目配置（已提交）
- `project.private.config.json` — 个人本地配置（因含个人差异，未纳入版本控制）
- `.gitignore` — 忽略 IDE、系统文件等无关内容

## 目录约定

- 新增页面放在 `pages/` 下，并在 `app.json` 的 `pages` 中注册
- 多语言文案统一维护在 `i18n/base.json`

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。
