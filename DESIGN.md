# Subtask 3 设计说明

## status 到底在比较什么

本版新增 `status`、`branch`、`rm-branch`。在 [Commands.cpp](src/Commands.cpp) 中，`Repo::status` 先复制当前提交的完整快照，用 `state.added` 覆盖相应条目，再删掉 `state.removed` 中的文件名。得到的 `expected` 表示“如果现在提交，下个快照会是什么样”。它只在内存里存在。

| 要回答的问题 | 怎么算 |
| --- | --- |
| 当前在哪个分支？哪些文件已暂存？ | 合并本地与跟踪分支名，给当前分支加星号。接着分别列 `added` 和 `removed`。 |
| 暂存以后工作文件又变了吗？ | 对 `expected` 逐项检查。工作文件缺失就标 `(deleted)`，存在但字节的 SHA-1 不同就标 `(modified)`。 |
| 哪些工作文件还没被跟踪？ | `workFiles()` 枚举根目录普通文件并排序。列出在 `expected` 之外且未被忽略的文件，也列出暂存删除后又出现的同名文件。 |

举例来说，文件是 A 时执行 `add`，再手工改为 B。`status` 会在已暂存栏列出文件名，也会在未暂存修改栏列出它。前一栏说明 A 已准备提交，后一栏提醒 B 还在工作区。执行 `status` 本身不会改变其中任何一份。

## 分支只需要一个名字和一个 ID

`branch dev` 在 `state.branches` 中把 `dev` 指向当前头，当前分支名保持原值。`rm-branch dev` 检查名字存在且不是当前分支，再移除那个名字。磁盘上的提交对象继续保留。建删分支会写回 `.gitlite/state`。工作文件、`blobs/` 和 `commits/` 都无需复制。`status` 读取同一份状态和当前工作区。[工作区枚举与忽略规则](src/Storage.cpp) · [状态结构](include/Gitlite.h)

编译后，在 `testing/` 下运行 `python3 tester.py samples/3-*.in`。
