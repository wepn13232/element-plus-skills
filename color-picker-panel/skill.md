---
name: element-plus-color-picker-panel
description: Element Plus ColorPickerPanel ^(beta) component (el-color-picker-panel) API documentation. Triggers when user wants to use, implement, or asks about el-color-picker-panel or ColorPickerPanel ^(beta) component.
---

# ColorPickerPanel ^(beta) 组件 API

## Attributes

| Name                       | Description                                | Type                                                                                                  | Default                                                                      |
| -------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| model-value / v-model      | binding value                              | ^[string]                                                                                             | —                                                                            |
| border                     | whether the color picker panel is bordered | ^[boolean]                                                                                            | true                                                                         |
| disabled                   | whether to disable the color picker        | ^[boolean]                                                                                            | false                                                                        |
| show-alpha                 | whether to display the alpha slider        | ^[boolean]                                                                                            | false                                                                        |
| color-format               | color format of v-model                    | ^[enum]`'rgb' \| 'prgb' \| 'hex' \| 'hex3' \| 'hex4' \| 'hex6' \| 'hex8' \| 'name' \| 'hsl' \| 'hsv'` | ^[enum]`'hex' (when show-alpha is false) \| 'rgb' (when show-alpha is true)` |
| predefine                  | predefined color options                   | ^[array]`string[]`                                                                                    | —                                                                            |
| validate-event ^(2.11.7)   | whether to trigger form validation         | ^[boolean]                                                                                            | true                                                                         |
| hue-slider-class ^(2.13.6) | class names will be passed to hue-slider   | ^[object]`string \| string[] \| Record<string, boolean>`                                              | —                                                                            |
| hue-slider-style ^(2.13.6) | styles will be passed to hue-slider        | ^[string] / ^[object]`StyleValue`                                                                     | —                                                                            |

## Slots

| Name   | Description                       |
| ------ | --------------------------------- |
| footer | content to append after the Input |

## Exposes

| Name             | Description           | Type                     |
| ---------------- | --------------------- | ------------------------ |
| color            | current color object  | ^[object]`Color`         |
| inputRef         | custom input ref      | ^[object]`InputInstance` |
| update ^(2.11.4) | update sub components | ^[Function]`() => void`  |

## 参考

- 官方文档: https://element-plus.org/en-US/component/color-picker-panel.html
