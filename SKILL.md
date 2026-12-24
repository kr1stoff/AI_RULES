---
name: ai-rules
description: 用户的个人 AI 使用准则，跨项目长期生效的默认行为约束。规则内容由用户口述、agent 直接写入本文件。当用户说「规则记入 ai-rules」或类似表述时，直接把规则写进本文件；在任何工作目录执行任务前，先读取并遵守本文件中已有的规则。
agent_created: true
---

# AI Rules

用户个人 AI 准则的唯一存放位置。目前为空，后续由用户口述、agent 直接写入并维护。

## 写入方式

- 当用户说「规则记入 ai-rules」或「把这条规则记入 ai-rules」时，直接把用户给出的规则整理后写入下方「规则」一节，需先征得同意，也不要写到其他文件。
- 同类规则合并到同一小节，每条一句话说清约束，保持简洁；不写解释性长文。
- 用户要求修改或删除某条规则时，直接在本文件中改动对应条目。
- 写入后简短回报改了哪一节、新增或改了哪几条即可。

## 规则

### 任务收尾与记忆

- 任务完成后需要生成任务总结记忆文件，以 `<日期>-<摘要标题>.md` 形式，放在当前工作目录下的 `.memory/` 文件夹。
- memory 文档中的关键内容多用 emoji 标注，便于快速定位与扫读。

### 运行环境与解释器

- **Windows 个人办公电脑**
  - Python：`D:\AppData\miniforge3\envs\python3.15\python.exe`
- **Ubuntu 服务器**
  - Python：`/home/mengxf/miniforge3/envs/python3.12/bin/python`
  - Conda：`/home/mengxf/miniforge3/bin/conda`

### 删改确认

- 任何删除或修改操作（文件、目录、内容的删改）在执行前必须先询问用户并得到确认。

### 输出与目录约定

- 分析/交付结果输出到当前工作目录下对应子目录（如 `outputs/`、`QC/`、`FASTQ/`），不写回各项目目录的 `upload/`。
- FASTQ 交付目录沿用 `<分组>/FQ/` + `md5.txt` + `rename_map.tsv`，md5 校验在 `FQ/` 内执行 `md5sum -c ../md5.txt`。
- 清单/交付类文件不要原位修改，更新结果另存新文件并保留原文件。
