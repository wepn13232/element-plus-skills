---
name: element-plus-affix
description: Element Plus Affix component (el-affix) API documentation. Triggers when user wants to use, implement, or asks about el-affix or Affix component.
---

# Affix 组件 API

## Attributes

| Name                 | Description                                                                                    | Type                            | Default |
| -------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------- | ------- |
| offset               | offset distance                                                                                | ^[number]                       | 0       |
| position             | position of affix                                                                              | ^[enum]`'top' \| 'bottom'`      | top     |
| target               | target container (CSS selector)                                                                | ^[string]                       | —       |
| z-index              | `z-index` of affix                                                                             | ^[number]                       | 100     |
| teleported ^(2.13.0) | whether affix element is teleported, if `true` it will be teleported to where `append-to` sets | ^[boolean]                      | false   |
| append-to ^(2.13.0)  | which element the affix element appends to                                                     | ^[CSSSelector] / ^[HTMLElement] | body    |

## Events

| Name   | Description                       | Type                                                                |
| ------ | --------------------------------- | ------------------------------------------------------------------- |
| change | triggers when fixed state changed | ^[Function]`(fixed: boolean) => void`                               |
| scroll | triggers when scrolling           | ^[Function]`(value: { scrollTop: number, fixed: boolean }) => void` |

## Slots

| Name    | Description               |
| ------- | ------------------------- |
| default | customize default content |

## Exposes

| Name       | Description                 | Type                    |
| ---------- | --------------------------- | ----------------------- |
| update     | update affix state manually | ^[Function]`() => void` |
| updateRoot | update rootRect info        | ^[Function]`() => void` |

## 参考

- 官方文档: https://element-plus.org/en-US/component/affix.html
