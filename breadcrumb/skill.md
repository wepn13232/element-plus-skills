---
name: element-plus-breadcrumb
description: Element Plus Breadcrumb component (el-breadcrumb) API documentation. Triggers when user wants to use, implement, or asks about el-breadcrumb or Breadcrumb component.
---

# Breadcrumb 组件 API

## Breadcrumb Attributes

| Name           | Description                      | Type                     | Default |
| -------------- | -------------------------------- | ------------------------ | ------- |
| separator      | separator character              | ^[string]                | /       |
| separator-icon | icon component of icon separator | ^[string] / ^[Component] | —       |

## Breadcrumb Slots

| Name    | Description               | Subtags         |
| ------- | ------------------------- | --------------- |
| default | customize default content | Breadcrumb Item |

## BreadcrumbItem Attributes

| Name    | Description                                               | Type                                    | Default |
| ------- | --------------------------------------------------------- | --------------------------------------- | ------- |
| to      | target route of the link, same as `to` of `vue-router`    | ^[string] / ^[object]`RouteLocationRaw` | ''      |
| replace | if `true`, the navigation will not leave a history record | ^[boolean]                              | false   |

## BreadcrumbItem Slots

| Name    | Description               |
| ------- | ------------------------- |
| default | customize default content |

## 参考

- 官方文档: https://element-plus.org/en-US/component/breadcrumb.html
