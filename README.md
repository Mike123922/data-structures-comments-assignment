# 数据结构作业2：模拟抖音评论系统

这是一个基于 C 语言的命令行评论系统，使用**多叉树**表示评论与回复之间的嵌套关系。
系统中的每条主评论是一棵树的根节点，多条主评论共同组成评论森林；每条评论可以拥有任意
多个直接回复，回复还可以继续被回复。

项目按照《模拟抖音评论系统实现》文档的十个阶段实现，核心代码位于
[`comments/comment_system.c`](comments/comment_system.c)。

## 功能

### 评论管理

- 添加主评论：录入评论内容和作者，作为一棵新评论树的根节点；
- 添加回复：指定父评论 ID，把新评论挂到任意评论下，自动维护父子指针和嵌套深度；
- 显示所有评论：按前序遍历递归显示全部主评论与回复，每深入一层增加两个空格缩进；
- 删除评论：按 ID 删除指定评论，并使用后序递归级联删除它的全部后代；
- 点赞评论：按 ID 查找评论并增加点赞数。

### 查询与统计

- 按 ID 查找：在整个评论森林中进行深度优先查找；
- 按作者查找：递归收集该作者发表的全部评论，并显示匹配数量；
- 统计信息：主评论数、总评论数、平均每条主评论的回复数、最大嵌套高度。

### 嵌套限制

主评论的 `depth` 为 `0`，它的直接回复为 `1`，继续回复依次为 `2`、`3`。
`MAX_DEPTH = 3`，因此允许主评论下的第 1、2、3 层回复；尝试回复深度为 `3` 的节点会被拒绝。
统计信息中的“嵌套高度”按日常计数方式显示，主评论本身算第 1 层，因此最深可显示为 4 层。

## 目录结构

```text
数据结构作业2/
├── .gitignore
├── README.md
└── comments/
    └── comment_system.c
```

`comment_system.c` 的内部结构：

```text
comment_system.c
├── 头文件和宏定义
├── 数据结构定义
│   ├── CommentNode（多叉树节点）
│   └── CommentSystem（评论森林）
├── 输入辅助与边界校验
├── 树的基本操作
│   ├── createCommentNode
│   ├── addReply
│   ├── initCommentSystem
│   └── addRootComment
├── 树的遍历
│   ├── displayComment（前序遍历）
│   ├── postOrderTraverse（后序遍历）
│   └── displayAllComments
├── 查找操作
│   ├── findCommentById
│   ├── findCommentInSystem
│   └── findCommentsByAuthor
├── 删除操作
│   ├── removeFromParent
│   ├── deleteComment
│   └── deleteCommentFromSystem
├── 统计和辅助功能
│   ├── countAllComments
│   ├── countTotalComments
│   ├── getTreeDepth
│   ├── likeComment
│   └── inputCommentInfo
├── 菜单和交互处理
│   ├── showMainMenu
│   └── showSearchMenu
└── main 主循环与资源释放
```

## 编译与运行

### Linux / macOS / Git Bash

```bash
cd comments
gcc comment_system.c -o comment_system
./comment_system
```

推荐同时开启警告：

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 comment_system.c -o comment_system
./comment_system
```

### Windows

在 Dev-C++ 终端、PowerShell 或 CMD 中：

```powershell
cd comments
gcc comment_system.c -o comment_system.exe
.\comment_system.exe
```

源码为 UTF-8 编码。如果 Windows 控制台使用 GBK 代码页，可生成 GBK 输出的可执行文件：

```powershell
gcc comment_system.c -o comment_system.exe -fexec-charset=GBK
```

## 使用说明

主菜单：

```text
========== 评论系统 ==========
1. 添加主评论
2. 添加回复
3. 显示所有评论
4. 查找评论
5. 删除评论
6. 点赞评论
7. 统计信息
0. 退出程序
================================
```

查找子菜单：

```text
========== 查找评论 ==========
1. 根据ID查找
2. 根据作者查找
0. 返回主菜单
================================
```

一个完整流程：

1. 选择 `1` 添加主评论，依次输入评论内容和作者；
2. 记住显示的评论 ID，选择 `2`，输入父评论 ID 后添加回复；
3. 选择 `3`，通过缩进观察多叉树层次；
4. 选择 `4`，按 ID 或作者查找；
5. 选择 `6` 给评论点赞，多次点赞会累加；
6. 选择 `5` 删除评论，其所有后代会被一起删除；
7. 选择 `7` 查看统计信息；
8. 选择 `0` 退出，程序释放所有节点及动态数组。

输入约定：

- 评论内容和作者名称均为必填字段，空字符串或全空白输入会被拒绝；
- 评论内容最长 511 个字节，作者名称最长 63 个字节（中文按实际编码字节计算）；
- 超长输入会被完整丢弃，不会残留到下一次读取；
- 菜单和 ID 使用 `fgets` + `strtol` 解析，字母、小数、溢出整数和空行不会造成死循环；
- 评论 ID 从 1 开始递增；因超出深度或分配失败而未加入系统的评论不会占用 ID；
- 输入流结束（EOF）时，程序会正常释放全部动态内存后退出。

示例评论树：

```text
[小明] 这个视频太棒了！ (点赞: 0, ID: 1)
  [小王] 我也觉得！ (点赞: 3, ID: 3)
    [小李] +1 (点赞: 0, ID: 4)
      [小赵] 确实很赞 (点赞: 1, ID: 5)
  [小王] 确实不错 (点赞: 0, ID: 6)
    [小周] 同意 (点赞: 0, ID: 7)
```

## 数据结构设计

`CommentNode` 同时保存数据域和树结构域：

- `id`、`content`、`author`、`timestamp`、`likeCount` 保存评论数据；
- `parent` 指向父评论，主评论为 `NULL`，便于删除时从父节点移除；
- `children` 是动态指针数组，每个元素指向一个直接回复；
- `childCount` 和 `childCapacity` 分别表示已用长度和当前容量；
- `depth` 表示相对根节点的嵌套深度，用于在 `addReply` 中限制继续嵌套。

`children` 与 `rootComments` 都在容量不足时通过 `realloc` 按两倍扩容。扩容时先保存
`realloc` 的返回值到临时指针，确认分配成功后再覆盖原指针，避免分配失败导致原数组丢失。

## 核心算法

### 前序遍历

`displayComment` 先输出当前节点，再按从左到右的顺序递归输出子节点，因此父评论总是显示在
其回复之前，子节点通过缩进体现层级。

### 后序遍历与级联删除

`postOrderTraverse` 先递归访问所有子节点，最后访问当前节点。
`deleteComment` 从最后一个子节点向前递归释放，随后释放自身的 `children` 数组和节点内存。
由于每个回复节点都被其父节点的 `children` 数组拥有，递归释放整棵子树不会重复释放或泄漏。

删除主评论时，`deleteCommentFromSystem` 先从 `rootComments` 中前移后续元素并减少
`rootCount`，然后调用 `deleteComment`。删除回复时则只由 `deleteComment` 通过 `parent`
自动从父节点中移除，无需扫描整个系统。

### 深度优先查找

`findCommentById` 先比较当前节点，再依次递归搜索各子树，时间复杂度为 `O(n)`。
`findCommentInSystem` 对所有根节点调用 `findCommentById`。
`findCommentsByAuthor` 同样采用前序 DFS，并把所有匹配节点写入结果数组。

### 统计

- `countAllComments` 用递归汇总子树节点数；
- `countTotalComments` 汇总所有主评论树；
- `getTreeDepth` 返回树的最大节点层数：空树为 0，只有根节点时为 1；
- 平均每条主评论回复数等于 `(总评论数 - 主评论数) / 主评论数`，空系统显示 `0.00`。

## 相比文档伪代码的健壮性完善

在保持文档模块划分、函数命名和菜单行为的基础上，实现还处理了以下问题：

- `createCommentNode` 统一检查空指针、空内容和无效 ID，并确保复制字符串不会越界；
- `addReply` 在扩容前检查深度限制和整数溢出，扩容失败时保持原父子关系和原数组不变；
- 被深度限制拒绝的回复节点会被立即释放，不占用评论 ID；
- `deleteComment` 释放节点后不再访问它，子节点按倒序删除，避免前移导致遗漏；
- 按作者查找时按当前评论总数动态分配结果数组，不会在评论超过固定上限时截断结果；
- `likeComment` 检查空指针和 `INT_MAX` 上界；
- 退出、正常 EOF 和子菜单 EOF 均经过统一清理逻辑。

## 已完成的验证

- 使用 GCC 9.2（TDM-GCC-64）以
  `-std=c11 -Wall -Wextra -Wpedantic -Werror -O2` 严格编译，零警告；
- 按 UTF-8 和 `-fexec-charset=GBK` 两种字符集均成功编译；
- 数据结构单元测试通过：节点创建、非法参数、根数组与子节点数组多次扩容、
  父子关系、四层嵌套及超深拒绝、前序/后序访问顺序、按 ID/作者查找、
  点赞计数、叶子/子树/根节点级联删除、统计与整棵森林释放；
- UTF-8 与 GBK 版本各通过 41 项端到端断言；
- 额外边界测试通过：空输入、空白内容、超长内容、超长作者、非法 ID、
  超出整数范围输入、删除后重新添加、EOF 清理和正常退出。

