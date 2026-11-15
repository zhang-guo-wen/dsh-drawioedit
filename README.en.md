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

Restart the host, then open a `.drawio` file from the file tree.

## Features

1. **Edit in place**: wired to the DSH file tree and sidebar tabs; Chinese file names display correctly and nothing is uploaded to an online editor.
2. **Saves back to the file**: changes are written automatically, and `Ctrl+S`, Save As and Export are available too.
3. **Protected saves**: writes respect the session's permissions and check the file version, so a concurrent change is reported instead of overwritten.
4. **Offline**: editor resources ship with the package and cloud integrations are disabled, so start-up loads no third-party service.
5. **Everyday shapes**: general shapes, arrows, flowcharts, ER, UML and BPMN are kept; specialist cloud and network stencil packs are trimmed.
