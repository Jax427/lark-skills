---
name: offer-summary
description: 汇总飞书人事机器人的接受offer情况并发送。当用户提到"offer汇总"、"offer情况"、"今天的offer"、"接受offer"、"offer summary"时触发此skill。
---

# 接受Offer汇总

搜索飞书人事机器人的"接受offer提醒"消息，去重汇总后通过机器人发送给用户。

## 执行步骤

### Step 1: 确定时间范围

- 默认查询**今天**的数据（当天 00:00:00 起）
- 如果用户指定了时间范围（如"昨天"、"这周"、"最近3天"），按用户要求计算起止时间
- 时间格式为 ISO 8601，如 `2026-04-03T00:00:00Z`（注意转换为 UTC）

### Step 2: 搜索消息

```bash
lark-cli im +messages-search --query "接受offer提醒" --start "<起始时间>" --format json
```

如果指定了结束时间，加上 `--end "<结束时间>"`。

### Step 3: 解析与去重

从搜索结果中提取每条消息的 `content` 字段，解析以下信息：
- 姓名
- 岗位
- 部门
- 入职日期
- 人员类型（正式/实习）
- 招聘HR

按**姓名去重**（同一人可能有多条消息：飞书人事原始通知 + 用户转发）。

### Step 4: 获取当前用户 ID

通过以下命令动态获取当前登录用户的 open_id：

```bash
lark-cli auth status
```

从返回的 JSON 中取 `userOpenId` 字段作为发送目标。

### Step 5: 发送汇总

通过飞书机器人发送给当前用户：

```bash
lark-cli im +messages-send --as bot --user-id <当前用户的userOpenId> --markdown "<汇总内容>"
```

如果用户指定了群，则用 `--chat-id <chat_id>` 替代 `--user-id`。

## 输出格式

```markdown
**[时间范围]接受Offer汇总（MM月DD日）**

共 **N人** 接受offer：

**1. 姓名** — 岗位（人员类型）
- 部门：xxx
- 入职日期：yyyy-mm-dd
- 招聘HR：xxx

**2. 姓名** — 岗位（人员类型）
- 部门：xxx
- 入职日期：yyyy-mm-dd
- 招聘HR：xxx

> 数据来源：飞书人事机器人"接受offer提醒"
> 汇总时间：YYYY-MM-DD 由AI助手自动生成
```

如果没有数据，发送：
```
**[时间范围]接受Offer汇总**
该时间段内无新增接受offer人员。
```
