---
name: element-plus-skeleton
description: Element Plus Skeleton component (el-skeleton) API documentation. Triggers when user wants to use, implement, or asks about el-skeleton or Skeleton component.
---

# Skeleton 组件 API

## Skeleton Attributes

| Name     | Description                                                                                                                                                                                                                                 | Type                                                                              | Default |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ------- |
| animated | whether showing the animation                                                                                                                                                                                                               | ^[boolean]                                                                        | false   |
| count    | how many fake items to render to the DOM                                                                                                                                                                                                    | ^[number]                                                                         | 1       |
| loading  | whether showing the real DOM                                                                                                                                                                                                                | ^[boolean]                                                                        | false   |
| rows     | numbers of the row, only useful when no template slot were given                                                                                                                                                                            | ^[number]                                                                         | 3       |
| throttle | rendering delay in milliseconds. Numbers represent delayed display, and can also be set to delay hide, for example `{ leading: 500, trailing: 500 }`. When needing to control the initial value of loading, you can set `{ initVal: true }` | ^[number] / ^[object]`{ leading?: number, trailing?: number, initVal?: boolean }` | 0       |

## Skeleton Slots

| Name     | Description                            | Type                       |
| -------- | -------------------------------------- | -------------------------- |
| default  | real rendering DOM                     | ^[object]`$attrs`          |
| template | content as rendering skeleton template | ^[object]`{ key: number }` |

## SkeletonItem Attributes

| Name    | Description                         | Type                                                                                             | Default |
| ------- | ----------------------------------- | ------------------------------------------------------------------------------------------------ | ------- |
| variant | the current rendering skeleton type | ^[enum]`'p' \| 'text' \| 'h1' \| 'h3' \| 'caption' \| 'button' \| 'image' \| 'circle' \| 'rect'` | text    |

## 参考

- 官方文档: https://element-plus.org/en-US/component/skeleton.html
