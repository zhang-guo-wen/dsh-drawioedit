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

装完重启宿主，在会话中从 DSH 文件树打开 `.drawio` 文件。也可与下面任一插件装在同一个 Web profile：

- [Better Sidebar](https://github.com/omdsh-dev/DSH-better-sidebar)（上游 `dsh-better-sidebar` 0.32.1）：从它的右侧文件树点击 `.drawio`，通过 DSH 原生标签页交给 DrawEdit。参见[兼容与推荐议题](https://github.com/omdsh-dev/DSH-better-sidebar/issues/1244)。
- [Workspace Explorer](https://github.com/Jiyr0119/dsh-workspace-explorer)（`@jiyr0119/dsh-workspace-explorer`，0.10.0 起）：右键 `.drawio`，选「在侧栏预览」。文件名前的眼睛仍是该插件自己的文本预览，不会打开 DrawEdit。参见[兼容与推荐议题](https://github.com/Jiyr0119/dsh-workspace-explorer/issues/2)。

这两条入口复用 DSH 原生文件类型注册表，不需要插件间依赖。在 DSH Web 0.2.2-rc.5 中，已与上述版本联装实测：打开图形画布、修改文字并按 `Ctrl+S` 保存回原文件。

## 特点

1. **侧栏就地编辑**：接上 DSH 文件树与标签页，中文文件名正常显示，不用上传到在线编辑器。
2. **自动保存回原文件**：改动自动写回，也可以 `Ctrl+S` 手动保存、另存为或导出副本。
3. **保存有保护**：遵守会话权限并校验文件版本，别人或模型改过同一文件会报冲突而不是静默覆盖。
4. **离线可用**：编辑器资源随包分发、关掉云集成，启动不连第三方服务。
5. **图形够日常用**：常规图形、箭头、流程图、ER、UML、BPMN、手绘都保留；云与网络专用图形包裁掉。
