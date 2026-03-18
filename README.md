# daily-log-by-git

根据 git 提交记录自动生成指定日期的工作日报（Markdown 格式）。

## 功能

- 支持自然语言日期：`昨天`、`今天`、`3月15日`、`2026-03-15`
- 支持指定单一仓库路径，或自动扫描默认路径下所有仓库
- 分析提交信息和代码 diff，按主题分组生成结构化日报
- 输出为 Markdown 文件，不编造无数据支撑的内容

## 使用示例

```bash
/daily-log-by-git 昨天
/daily-log-by-git 3月15日
/daily-log-by-git /Users/lyb/Desktop/LinRun/code/linrun/mg-data-service 3月14日
```

## 安装

```bash
# 第一步：添加 marketplace（已添加过可跳过）
/plugin marketplace add LaiYongBin/skills-chinese-marketplace

# 第二步：安装插件
/plugin install daily-log-by-git@skills-chinese-marketplace
```
