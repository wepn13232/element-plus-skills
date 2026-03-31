---
name: element-plus-watermark
description: Element Plus Watermark component (el-watermark) API documentation. Triggers when user wants to use, implement, or asks about el-watermark or Watermark component.
---

# Watermark 组件 API

## Attributes

| Name    | Description                                                                                     | Type                         | Default                    |
| ------- | ----------------------------------------------------------------------------------------------- | ---------------------------- | -------------------------- |
| width   | The width of the watermark, the default value of `content` is its own width                     | ^[number]                    | 120                        |
| height  | The height of the watermark, the default value of `content` is its own height                   | ^[number]                    | 64                         |
| rotate  | When the watermark is drawn, the rotation Angle, unit `°`                                       | ^[number]                    | -22                        |
| z-index | The z-index of the appended watermark element                                                   | ^[number]                    | 9                          |
| image   | Image source, it is recommended to export 2x or 3x image, high priority                         | ^[string]                    | —                          |
| content | Watermark text content                                                                          | ^[string]/^[array]`string[]` | Element Plus               |
| font    | Text style                                                                                      | [Font](#font)                | [Font](#font)              |
| gap     | The spacing between watermarks                                                                  | ^[array]`[number, number]`   | \[100, 100\]               |
| offset  | The offset of the watermark from the upper left corner of the container. The default is `gap/2` | ^[array]`[number, number]`   | \[gap\[0\]/2, gap\[1\]/2\] |

## Slots

| Name    | Description                    |
| ------- | ------------------------------ |
| default | container for adding watermark |

## 参考

- 官方文档: https://element-plus.org/en-US/component/watermark.html
