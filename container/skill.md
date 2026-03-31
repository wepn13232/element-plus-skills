---
name: element-plus-container
description: Element Plus Container component (el-container) API documentation. Triggers when user wants to use, implement, or asks about el-container or Container component.
---

# Container 组件 API

## Container Attributes

| Name      | Description                         | Type                                | Default                                                                    |
| --------- | ----------------------------------- | ----------------------------------- | -------------------------------------------------------------------------- |
| direction | layout direction for child elements | ^[enum]`'horizontal' \| 'vertical'` | vertical when nested with `el-header` or `el-footer`; horizontal otherwise |

## Container Slots

| Name    | Description               | Subtags                                    |
| ------- | ------------------------- | ------------------------------------------ |
| default | customize default content | Container / Header / Aside / Main / Footer |

## Header Attributes

| Name   | Description          | Type      | Default |
| ------ | -------------------- | --------- | ------- |
| height | height of the header | ^[string] | 60px    |

## Header Slots

| Name    | Description               |
| ------- | ------------------------- |
| default | customize default content |

## Aside Attributes

| Name  | Description               | Type      | Default |
| ----- | ------------------------- | --------- | ------- |
| width | width of the side section | ^[string] | 300px   |

## Aside Slots

| Name    | Description               |
| ------- | ------------------------- |
| default | customize default content |

## Main Slots

| Name    | Description               |
| ------- | ------------------------- |
| default | customize default content |

## Footer Attributes

| Name   | Description          | Type      | Default |
| ------ | -------------------- | --------- | ------- |
| height | height of the footer | ^[string] | 60px    |

## Footer Slots

| Name    | Description               |
| ------- | ------------------------- |
| default | customize default content |

## 参考

- 官方文档: https://element-plus.org/en-US/component/container.html
