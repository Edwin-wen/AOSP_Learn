# 锚点校验报告（_audit.md）

> 由 `docs/flow/verify_anchors.py` 机械生成，未使用 LLM。
> 校验方式：读取每个 `文件:行号` 的第 N 行，检查是否包含声明的符号标识符。

## 汇总

| 文档 | 锚点数 | 通过 | 失败 | 备注 |
| --- | ---: | ---: | ---: | --- |
| 01-boot-init.md | 53 | 53 | 0 |  |
| 02-zygote-process.md | 79 | 79 | 0 |  |
| 03-activity-launch.md | 85 | 85 | 0 |  |
| 04-binder-ipc.md | 74 | 74 | 0 |  |
| 05-display-render.md | 74 | 74 | 0 |  |
| 06-input.md | 47 | 47 | 0 |  |
| 07-build-image.md | 73 | 73 | 0 | 另 2 条需人工复核 |
| **合计** | **485** | **485** | **0** | — |

**通过率：100.0%**（485/485）

另有 **2** 条中文描述性锚点（非符号名），无法机械校验，未计入统计。

## 失败明细

全部锚点校验通过，未发现编造行号。

## 跳过的描述性锚点

这些锚点声明的是中文标签而非代码符号，需人工复核：

| 文档 | 标签 | 位置 |
| --- | --- | --- |
| 07-build-image.md | $(BUILT_SYSTEMIMAGE): $(FULL_SYSTEMIMAGE_DEPS) ... | `build/make/core/Makefile:3479` |
| 07-build-image.md | $(INSTALLED_BOOTIMAGE_TARGET): $(MKBOOTIMG) $(AVBTOOL) ... | `build/make/core/Makefile:1359` |
