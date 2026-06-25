# 灵感泡泡 — Reasonix 适配版

基于 [Win1011/ideabubble.skill](https://github.com/Win1011/ideabubble.skill) 改造，适配 **Windows + Reasonix + DeepSeek + Typora** 工作流。

## 适配内容

| 原始 | 适配后 |
|------|--------|
| `python3` | `python` |
| `ls` / `grep` | Python 一行式 |
| `open` / `xdg-open` | `start`（Windows） |
| Obsidian | Typora |
| vault 默认 `~/灵感泡泡/` | 工作区相对 `灵感泡泡/` |
| 自动触发短语 | `/skill 灵感泡泡` 显式激活 |

## 安装

```powershell
# 1. 克隆到 Reasonix skills 目录
git clone <本仓库地址> "$env:USERPROFILE\.reasonix\skills\灵感泡泡"

# 或者放到项目级 skills
git clone <本仓库地址> .reasonix\skills\灵感泡泡
```

安装后在 Reasonix 对话中输入 `/skill 灵感泡泡` 激活。

## 依赖

- Python 3（仅标准库，无需 pip install）
- Typora（浏览和编辑泡泡）
- 任意浏览器（查看图谱）

## 使用

```
灵感泡泡/          ← 泡泡库（自动创建在工作区根目录）
├── *.md           ← 泡泡文件
├── 图谱.html       ← 生成的可交互图谱
└── 导出/           ← 导出文件
```

## 许可

MIT License，继承自原项目。
