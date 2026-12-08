# 🤖 Embodied Radar（具身雷达）

> **状态：已暂停（2026-12-07）。** 每日运行已关闭，不再发邮件；网站和历史数据保留。恢复方法见下方 [暂停与恢复](#暂停与恢复)。

每天从 arXiv、Hugging Face 和 GitHub 里挑一个具身智能（机器人 + AI）的新进展，用大白话讲清楚，并说明**没有机器人、只有一台笔记本**能不能上手。

- 公开网站（英文）：https://you615074-png.github.io/embodied-radar/
- 每日邮件（中文）：精选 + 私人学习笔记 + 新术语 + X 推文和 thread 草稿

## 数据源
| 来源 | 内容 | 热度信号 |
|---|---|---|
| arXiv `cs.RO` | 最近 3 天的机器人论文 | 有没有代码 / 项目页 |
| Hugging Face 每日论文 | 社区推荐的论文（只留具身相关） | 点赞数 |
| Hugging Face Hub | LeRobot 数据集、robotics 模型 | trending 分 |
| GitHub | 具身相关 topic 和关键词的新仓库 + trending | 每日新增 star |

## 流程
采集 → 规则过滤（去掉列表、教程、近期已上榜的）→ DeepSeek 打分（重要性、讲得清、惊喜感、无硬件可玩、开放程度、学习价值 + 热度）→ Top 5（同一类型、同一主题最多 2 个）→ 从全部打过分的内容里归纳"现在最热的技术"（`radar/trend.py`，要求至少 3 条独立内容支撑，记录连续上榜天数）→ 生成内容 → 更新网站 → 发邮件。

只用 GitHub 自带的定时任务（每小时一个触发点，实际一天跑一两次，会晚几个小时）。只在 DeepSeek 谷时开跑，同一期只生成一次，一期从 UTC 10:00（北京 18:00）算起；邮件通常在太平洋时间上午到中午之间送达（见 `radar/offpeak.py`）。

## 配置
仓库 Settings → Secrets and variables → Actions：

| 名称 | 类型 | 说明 |
|---|---|---|
| `DEEPSEEK_API_KEY` | Secret | DeepSeek API key |
| `GMAIL_ADDRESS` | Secret | 发信和收信的 Gmail 地址 |
| `GMAIL_APP_PASSWORD` | Secret | Gmail 应用专用密码 |
| `X_HANDLE` | Variable（可选） | 网站上显示的 X 账号 |

## 本地调试
```bash
uv venv -p 3.12 .venv && uv pip install -p .venv/bin/python -r requirements.txt
LLM_BACKEND=dsh .venv/bin/python -m radar.main --dry-run --limit 10
```

## 暂停与恢复

### 恢复我自己的这份（you615074-png/embodied-radar）
密钥（`DEEPSEEK_API_KEY`、`GMAIL_ADDRESS`、`GMAIL_APP_PASSWORD`）暂停时没有删，还在仓库里，恢复只要一条命令：

```bash
gh workflow enable embodied-radar -R you615074-png/embodied-radar
```

恢复后它会按定时任务自己跑，下一个落在 DeepSeek 谷时的触发会生成新一期并发邮件。想马上跑一次（峰时会自动跳过，不花钱）：

```bash
gh workflow run daily.yml -R you615074-png/embodied-radar
```

如果恢复后收到"运行失败"邮件，或者一直收不到邮件，先查这三件事：
- DeepSeek 余额是否用完，或 API key 是否失效：去 DeepSeek 后台充值或换 key，再 `gh secret set DEEPSEEK_API_KEY -R you615074-png/embodied-radar`
- Gmail 应用专用密码是否失效（改过 Google 密码会失效）：到 https://myaccount.google.com/apppasswords 新建一个，再 `gh secret set GMAIL_APP_PASSWORD -R you615074-png/embodied-radar`
- DeepSeek 是否改了峰谷时段或模型名：改 `radar/offpeak.py` 里的 `PEAK_HOURS_UTC`，或 `radar/config.py` 里的模型名

### 暂停
```bash
gh workflow disable embodied-radar -R you615074-png/embodied-radar
```

### 别人想自己跑一份
1. Fork 这个仓库（或 Use this template）
2. 在自己的仓库里设三个密钥：`DEEPSEEK_API_KEY`、`GMAIL_ADDRESS`、`GMAIL_APP_PASSWORD`（Gmail 需要先开两步验证，再建应用专用密码）。邮件会发到 `GMAIL_ADDRESS` 自己
3. Settings → Pages → Source 选 **GitHub Actions**
4. Actions 页面启用工作流（fork 的仓库默认关闭定时任务），然后手动运行一次
5. 可选：在 Settings → Variables 里设 `X_HANDLE`，网站上会显示你的 X 账号

## 许可证

MIT，见 [LICENSE](LICENSE)。
