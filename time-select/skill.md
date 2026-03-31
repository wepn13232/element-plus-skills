---
name: element-plus-time-select
description: Element Plus TimeSelect component (el-time-select) API documentation. Triggers when user wants to use, implement, or asks about el-time-select or TimeSelect component.
---

# TimeSelect 组件 API

## Attributes

| Name                      | Description                                                                                        | Type                                                                                             | Default     |
| ------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ----------- |
| model-value / v-model     | binding value                                                                                      | ^[string]                                                                                        | —           |
| disabled                  | whether TimeSelect is disabled                                                                     | ^[boolean]                                                                                       | false       |
| editable                  | whether the input is editable                                                                      | ^[boolean]                                                                                       | true        |
| clearable                 | whether to show clear button                                                                       | ^[boolean]                                                                                       | true        |
| include-end-time ^(2.9.3) | whether `end` is included in options                                                               | ^[boolean]                                                                                       | false       |
| size                      | size of Input                                                                                      | ^[enum]`'large' \| 'default' \| 'small'`                                                         | default     |
| placeholder               | placeholder in non-range mode                                                                      | ^[string]                                                                                        | —           |
| name ^(2.13.3)            | same as `name` in native input                                                                     | ^[string]                                                                                        | —           |
| effect                    | Tooltip theme, built-in theme: `dark` / `light`                                                    | ^[string] / ^[enum]`'dark' \| 'light'`                                                           | light       |
| prefix-icon               | custom prefix icon component                                                                       | ^[string] / ^[Component]                                                                         | Clock       |
| clear-icon                | custom clear icon component                                                                        | ^[string] / ^[Component]                                                                         | CircleClose |
| start                     | start time                                                                                         | ^[string]                                                                                        | 09:00       |
| end                       | end time                                                                                           | ^[string]                                                                                        | 18:00       |
| step                      | time step                                                                                          | ^[string]                                                                                        | 00:30       |
| min-time                  | minimum time, any time before this time will be disabled                                           | ^[string]                                                                                        | —           |
| max-time                  | maximum time, any time after this time will be disabled                                            | ^[string]                                                                                        | —           |
| format                    | set format of time                                                                                 | ^[string] see [formats](https://day.js.org/docs/en/display/format#list-of-all-available-formats) | HH:mm       |
| empty-values ^(2.7.0)     | empty values of component, [see config-provider](./config-provider.md#empty-values-configurations) | ^[array]                                                                                         | —           |
| value-on-clear ^(2.7.0)   | clear return value, [see config-provider](./config-provider.md#empty-values-configurations)        | ^[string] / ^[number] / ^[boolean] / ^[Function]                                                 | —           |
| popper-class ^(2.11.4)    | custom class name for TimeSelect's dropdown                                                        | ^[string]                                                                                        | ''          |
| popper-style ^(2.11.4)    | custom style for TimeSelect's dropdown                                                             | ^[string] / ^[object]                                                                            | —           |

## Events

| Name           | Description                                                       | Type                                     |
| -------------- | ----------------------------------------------------------------- | ---------------------------------------- |
| change         | triggers when user confirms the value                             | ^[Function]`(value: string) => void`     |
| blur           | triggers when Input blurs                                         | ^[Function]`(event: FocusEvent) => void` |
| focus          | triggers when Input focuses                                       | ^[Function]`(event: FocusEvent) => void` |
| clear ^(2.7.7) | triggers when the clear icon is clicked in a clearable TimeSelect | ^[Function]`() => void`                  |

## Exposes

| Method | Description               | Type                    |
| ------ | ------------------------- | ----------------------- |
| focus  | focus the Input component | ^[Function]`() => void` |
| blur   | blur the Input component  | ^[Function]`() => void` |

## 参考

- 官方文档: https://element-plus.org/en-US/component/time-select.html
