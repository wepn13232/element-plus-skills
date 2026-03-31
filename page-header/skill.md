---
name: element-plus-page-header
description: Element Plus Page Header component (el-page-header) API documentation. Triggers when user wants to use, implement, or asks about el-page-header or Page Header component.
---

# Page Header 组件 API

## Attributes

| Name    | Description                                                   | Type                     | Default |
| ------- | ------------------------------------------------------------- | ------------------------ | ------- |
| icon    | icon component of page header                                 | ^[string] / ^[Component] | Back    |
| title   | main title of page header, default is Back that built-in a11y | ^[string]                | ''      |
| content | content of page header                                        | ^[string]                | ''      |

## Events

| Name | Description                         | Type                    |
| ---- | ----------------------------------- | ----------------------- |
| back | triggers when right side is clicked | ^[Function]`() => void` |

## Slots

| Name       | Description           |
| ---------- | --------------------- |
| icon       | content as icon       |
| title      | content as title      |
| content    | content               |
| extra      | extra                 |
| breadcrumb | content as breadcrumb |
| default    | main content          |

## 参考

- 官方文档: https://element-plus.org/en-US/component/page-header.html
