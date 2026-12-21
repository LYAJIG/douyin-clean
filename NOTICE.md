# 来源与开发参与说明

## 原始脚本

- 原作者：**ROOOOOYczx**（https://github.com/ROOOOOYczx）
- 原项目：https://github.com/ROOOOOYczx/Better-Web-Tiktok
- 原脚本名称：**抖音桌面端：全宽视频 + 悬浮侧栏**
- 本项目起点：用户提供的 1.8.0 油猴脚本。
- 关系：在该脚本基础上修改、增加设置和界面规则，并迁移为独立 Chrome / Edge 扩展；不是从零原创的脚本。
- 原项目采用 MIT 许可，本仓库 LICENSE 保留 Copyright (c) 2026 ROOOOOYczx。

## 参考项目

- 项目：**BewlyCat**
- 作者：**keleus**
- 地址：https://github.com/keleus/BewlyCat
- 参考范围：悬浮导航、搜索栏与分类的视觉和交互思路、设置组织及部分选项设计。
- 针对抖音独立适配，未复制其 Vue 组件、图标资源或 B 站接口；本项目不是 BewlyCat 官方版本或分支。具体对应记录见 SOURCE-MAPPING.md。
- BewlyCat 的代码与资源权利及许可归原项目所有，本项目的 MIT 许可不改变其许可。

## 人与 AI 的分工

LYAJIG 提出需求、功能取舍和参考样式，并提供使用反馈。

Codex（OpenAI AI）协助完成扩展迁移、设置面板与存储通信、悬浮导航与排序、视频列表及顶栏布局、分类和播放器精简规则、检查与测试脚本、文档整理。原作者脚本和 BewlyCat 的成果不归为 AI 原创。

欢迎通过本仓库 Issues 反馈问题和建议。后续结合反馈继续修复与适配，不承诺固定更新周期。验证范围和已知限制见 VALIDATION.md。

## 3.x 参考

工具栏弹窗、分组和单项设置参考 insin 的 [Control Panel for Twitter](https://github.com/insin/control-panel-for-twitter)。Codex 协助实现抖音页面的独立规则、设置状态和本地验证。

## 3.3.1

扩展图标由 OpenAI 图像生成工具制作，用于本项目。设置面板的分组图标沿用 3.3.0。
