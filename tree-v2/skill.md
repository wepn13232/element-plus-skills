---
name: element-plus-tree-v2
description: Element Plus <ElBadge value="beta">Tree V2 virtualized tree</ElBadge> component (el-tree-v2) API documentation. Triggers when user wants to use, implement, or asks about el-tree-v2 or <ElBadge value="beta">Tree V2 virtualized tree</ElBadge> component.
---

# <ElBadge value="beta">Tree V2 virtualized tree</ElBadge> 组件 API

## TreeV2 Attributes

| Name                          | Description                                                                                                                                  | Type                                                                        | Default |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ------- |
| data                          | tree data                                                                                                                                    | ^[array]`Array<{[key: string]: any}>`                                       | —       |
| empty-text                    | text displayed when data is void                                                                                                             | ^[string]                                                                   | —       |
| [props](#props)               | configuration options, see the following table                                                                                               | ^[object]                                                                   | —       |
| highlight-current             | whether current node is highlighted                                                                                                          | ^[boolean]                                                                  | false   |
| expand-on-click-node          | whether to expand or collapse node when clicking on the node, if false, then expand or collapse node only when clicking on the arrow icon.   | ^[boolean]                                                                  | true    |
| check-on-click-node           | whether to check or uncheck node when clicking on the node, if false, the node can only be checked or unchecked by clicking on the checkbox. | ^[boolean]                                                                  | false   |
| check-on-click-leaf ^(2.9.6)  | whether to check or uncheck node when clicking on leaf node (last children).                                                                 | ^[boolean]                                                                  | true    |
| default-expanded-keys         | array of keys of initially expanded nodes                                                                                                    | ^[array]`Array<string \| number>`                                           | —       |
| show-checkbox                 | whether node is selectable                                                                                                                   | ^[boolean]                                                                  | false   |
| check-strictly                | whether checked state of a node not affects its father and child nodes when `show-checkbox` is `true`                                        | ^[boolean]                                                                  | false   |
| default-checked-keys          | array of keys of initially checked nodes                                                                                                     | ^[array]`Array<string \| number>`                                           | —       |
| current-node-key              | key of initially selected node                                                                                                               | ^[string] / ^[number]                                                       | —       |
| filter-method                 | this function will be executed on each node when use filter method. if return `false`, tree node will be hidden.                             | ^[Function]`(query: string, data: TreeNodeData, node: TreeNode) => boolean` | —       |
| indent                        | horizontal indentation of nodes in adjacent levels in pixels                                                                                 | ^[number]                                                                   | 16      |
| icon                          | custom tree node icon component                                                                                                              | ^[string] / ^[Component]                                                    | —       |
| item-size ^(2.2.33)           | custom tree node height                                                                                                                      | ^[number]                                                                   | 26      |
| scrollbar-always-on ^(2.10.4) | always show scrollbar                                                                                                                        | ^[boolean]                                                                  | false   |
| height                        | height of the tree                                                                                                                           | ^[number]                                                                   | 200     |

## TreeV2 Events

| Name               | Description                                          | Parameters                                                                                                                              |
| ------------------ | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| node-click         | triggers when a node is clicked                      | `(data: TreeNodeData, node: TreeNode, e: MouseEvent)`                                                                                   |
| node-drop ^(2.8.3) | triggers when drag something and drop on a node      | `(data: TreeNodeData, node: TreeNode, e: DragEvent)`                                                                                    |
| node-contextmenu   | triggers when a node is clicked by right button      | `(e: Event, data: TreeNodeData, node: TreeNode)`                                                                                        |
| check-change       | triggers when the selected state of the node changes | `(data: TreeNodeData, checked: boolean)`                                                                                                |
| check              | triggers after clicking the checkbox of a node       | `(data: TreeNodeData, info: { checkedKeys: TreeKey[],checkedNodes: TreeData, halfCheckedKeys: TreeKey[], halfCheckedNodes: TreeData,})` |
| current-change     | triggers when current node changes                   | `(data: TreeNodeData, node: TreeNode)`                                                                                                  |
| node-expand        | triggers when current node open                      | `(data: TreeNodeData, node: TreeNode)`                                                                                                  |
| node-collapse      | triggers when current node close                     | `(data: TreeNodeData, node: TreeNode)`                                                                                                  |

## TreeV2 Slots

| Name           | Description                       | Type                                              |
| -------------- | --------------------------------- | ------------------------------------------------- |
| default        | custom content for tree nodes     | ^[object]`{ node: TreeNode, data: TreeNodeData }` |
| empty ^(2.9.0) | custom content when data is empty | —                                                 |

## 参考

- 官方文档: https://element-plus.org/en-US/component/tree-v2.html
