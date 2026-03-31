---
name: element-plus-steps
description: Element Plus Steps component (el-steps) API documentation. Triggers when user wants to use, implement, or asks about el-steps or Steps component.
---

# Steps 组件 API

## Steps Attributes

| Name           | Description                                                                   | Type                                                             | Default    |
| -------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------- | ---------- |
| space          | the spacing of each step, will be responsive if omitted. Supports percentage. | ^[number] / ^[string]                                            | ''         |
| direction      | display direction                                                             | ^[enum]`'vertical' \| 'horizontal'`                              | horizontal |
| active         | current activation step                                                       | ^[number]                                                        | 0          |
| process-status | status of current step                                                        | ^[enum]`'wait' \| 'process' \| 'finish' \| 'error' \| 'success'` | process    |
| finish-status  | status of end step                                                            | ^[enum]`'wait' \| 'process' \| 'finish' \| 'error' \| 'success'` | finish     |
| align-center   | center title and description                                                  | ^[boolean]                                                       | —          |
| simple         | whether to apply simple theme                                                 | ^[boolean]                                                       | —          |

## Steps Events

| Name   | Description                           | Parameters                                            |
| ------ | ------------------------------------- | ----------------------------------------------------- |
| change | triggers when the active step changes | ^[Function]`(newVal: number, oldVal: number) => void` |

## Steps Slots

| Name    | Description               | Subtags |
| ------- | ------------------------- | ------- |
| default | customize default content | Step    |

## Step Attributes

| Name        | Description                                                              | Type                                                                   | Default |
| ----------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------- | ------- |
| title       | step title                                                               | ^[string]                                                              | ''      |
| description | step description                                                         | ^[string]                                                              | ''      |
| icon        | step custom icon. Icons can be passed via named slot as well             | ^[string] / ^[Component]                                               | —       |
| status      | current status. It will be automatically set by Steps if not configured. | ^[enum]`'' \| 'wait' \| 'process' \| 'finish' \| 'error' \| 'success'` | ''      |

## Step Slots

| Name        | Description      |
| ----------- | ---------------- |
| icon        | custom icon      |
| title       | step title       |
| description | step description |

## 参考

- 官方文档: https://element-plus.org/en-US/component/steps.html
