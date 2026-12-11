# MEMORY

## 习惯

1. 读入当前 `AI_RULES` 后，在当前工作目录新建 `AGENTS.md`，如存在则跳过
2. 工作目录生成一个 `.memory` 文件夹，每次执行完任务后的记录按天来登记进 `<当前日期>.md`，避免都写进 `AGENTS.md` 太大难加载
3. `.md` 文件中重要的点, 前面加上 Emoji 表情或加粗/斜体/下划线/高亮
4. 每次执行完分析都总结后追加更新到工作目录下的 `.gitignore` 文件, 如果不存在则新建, 规则是忽略掉大于5M的文件
5. `Python` 表格处理优先用 `pandas`, 作图用 `seaborn` 和 `matplotlib`, 无法实现或提示词有明确指定库情况除外

## 解释器地址

1. Windows 个人办公电脑  
    - Python: D:\AppData\miniforge3\envs\python3.15\python.exe
2. Ubuntu 服务器  
    - Python: /home/mengxf/miniforge3/envs/python3.12/bin/python
    - Conda: /home/mengxf/miniforge3/bin/conda
