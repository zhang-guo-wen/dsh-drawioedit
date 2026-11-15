---
description: "在 DeepSeek Harness 侧栏里用离线 draw.io 编辑器直接改 .drawio"
kind: "plugin-readme"
---

# dsh-drawioedit

[English](<README.en.md>)

## 背景

**在侧栏里直接改图。**

改 `.drawio` 通常要开 draw.io、导出、再替换文件。这个插件把裁剪过的上游 draw.io 编辑器装进 Web 侧栏，打开文件就能改，改完自动写回原文件。

## 截图

![侧栏编辑器里的 .drawio 图](<docs/example.png>)

## 安装

```sh
npx @deepseek-ai/dsh plugin --profile web add @guowenzhang/dsh-drawioedit
```

装完重启宿主，从文件树打开 `.drawio` 文件即进入编辑器。

## 特点

1. **侧栏就地编辑**：接上 DSH 文件树与标签页，中文文件名正常显示，不用上传到在线编辑器。
2. **自动保存回原文件**：改动自动写回，也可以 `Ctrl+S` 手动保存、另存为或导出副本。
3. **保存有保护**：遵守会话权限并校验文件版本，别人或模型改过同一文件会报冲突而不是静默覆盖。
4. **离线可用**：编辑器资源随包分发、关掉云集成，启动不连第三方服务。
5. **图形够日常用**：常规图形、箭头、流程图、ER、UML、BPMN、手绘都保留；云与网络专用图形包裁掉。
