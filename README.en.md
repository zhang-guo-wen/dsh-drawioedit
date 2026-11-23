---
description: "Edit .drawio diagrams in the DeepSeek Harness Web Sidebar with a bundled offline draw.io editor"
kind: "plugin-readme"
---

# dsh-drawioedit

English | [中文](<README.md>)

## Background

**Edit diagrams right in the Sidebar.**

Changing a `.drawio` file usually means opening draw.io, exporting and replacing the file. This plugin brings a trimmed upstream draw.io editor into the Web Sidebar: open the file, edit it, and changes are saved back automatically.

## Screenshots

![A .drawio diagram in the Sidebar editor](<docs/example.png>)

## Install

```sh
npx @deepseek-ai/dsh plugin --profile web add @guowenzhang/dsh-drawioedit
```

Restart the host, then open a `.drawio` file from the DSH file tree in a session. You can also install either of these plugins in the same Web profile:

- [Better Sidebar](https://github.com/omdsh-dev/DSH-better-sidebar) (upstream `dsh-better-sidebar` 0.32.1): click a `.drawio` file in its right-hand file tree to hand it off to DrawEdit in a native DSH tab. See the [integration and recommendation issue](https://github.com/omdsh-dev/DSH-better-sidebar/issues/1244).
- [Workspace Explorer](https://github.com/Jiyr0119/dsh-workspace-explorer) (`@jiyr0119/dsh-workspace-explorer`, 0.10.0+): right-click a `.drawio` file and choose **Preview in sidebar**. The eye button still opens Workspace Explorer's own text preview, not DrawEdit. See the [integration and recommendation issue](https://github.com/Jiyr0119/dsh-workspace-explorer/issues/2).

Both entry points use DSH's native file-type registry without a dependency between plugins. With the versions above installed together on DSH Web 0.2.2-rc.5, both opened the diagram canvas, let us edit a label, and saved it back to the original file with `Ctrl+S`.

## Features

1. **Edit in place**: wired to the DSH file tree and sidebar tabs; Chinese file names display correctly and nothing is uploaded to an online editor.
2. **Saves back to the file**: changes are written automatically, and `Ctrl+S`, Save As and Export are available too.
3. **Protected saves**: writes respect the session's permissions and check the file version, so a concurrent change is reported instead of overwritten.
4. **Offline**: editor resources ship with the package and cloud integrations are disabled, so start-up loads no third-party service.
5. **Everyday shapes**: general shapes, arrows, flowcharts, ER, UML and BPMN are kept; specialist cloud and network stencil packs are trimmed.
