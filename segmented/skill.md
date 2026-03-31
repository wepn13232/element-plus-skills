---
name: element-plus-segmented
description: Element Plus Segmented component (el-segmented) API documentation. Triggers when user wants to use, implement, or asks about el-segmented or Segmented component.
---

# Segmented 组件 API

## Attributes

| Name                     | Description                                    | Type                                           | Default    |
| ------------------------ | ---------------------------------------------- | ---------------------------------------------- | ---------- |
| model-value / v-model    | binding value                                  | ^[string] / ^[number] / ^[boolean]             | —          |
| options                  | data of the options                            | ^[array]`Option[]`                             | []         |
| [props](#props) ^(2.9.8) | configuration options, see the following table | ^[object]                                      | —          |
| size                     | size of component                              | ^[enum]`'' \| 'large' \| 'default' \| 'small'` | ''         |
| block                    | fit width of parent content                    | ^[boolean]                                     | false      |
| disabled                 | whether segmented is disabled                  | ^[boolean]                                     | false      |
| validate-event           | whether to trigger form validation             | ^[boolean]                                     | true       |
| name                     | native `name` attribute                        | ^[string]                                      | —          |
| id                       | native `id` attribute                          | ^[string]                                      | —          |
| aria-label ^(a11y)       | native `aria-label` attribute                  | ^[string]                                      | —          |
| direction ^(2.8.7)       | display direction                              | ^[enum]`'horizontal' \| 'vertical'`            | horizontal |

## Events

| Name   | Description                                                                   | Type                            |
| ------ | ----------------------------------------------------------------------------- | ------------------------------- |
| change | triggers when the selected value changes, the param is current selected value | ^[Function]`(val: any) => void` |

## Slots

| Name    | Description     | Type                        |
| ------- | --------------- | --------------------------- |
| default | option renderer | ^[object]`{ item: Option }` |

## 参考

- 官方文档: https://element-plus.org/en-US/component/segmented.html
