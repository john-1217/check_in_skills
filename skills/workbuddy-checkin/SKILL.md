---
name: workbuddy-checkin
description: 执行 WorkBuddy（腾讯 CodeBuddy 系产品）每日自动签到并汇报结果：调用脚本读取本机登录态，向官方签到接口领取当日积分，然后报告每个账号的签到状态、连续天数、积分余额。只要用户提到 WorkBuddy 签到、领积分、打卡、看看今天签了没、补签、token 过期续期，或询问签到记录/积分余额，都应该使用本技能；即使用户没有明确说"签到"二字，例如只说"帮我把 workbuddy 的积分领一下"、"今天的签到跑了吗"也应触发。
---

# WorkBuddy 自动签到

本技能封装了 `scripts/checkin_workbuddy_mac.py`（macOS 版），通过读取 WorkBuddy 客户端落盘的登录态，直接调用官方 HTTP 签到接口完成签到，不需要打开客户端。

## 运行环境说明

- 脚本依赖 `requests` 和 `cryptography`（`pip3 install requests cryptography`）。
- 在 WorkBuddy 这类伪终端环境下执行时，建议重定向 stdin（`< /dev/null`），避免脚本结尾的等待输入挂住会话。

## 正常签到流程

1. 运行脚本（统一用 `--no-delay`，避免脚本内部的随机等待让技能看起来"卡住"）：

   ```bash
   python3 scripts/checkin_workbuddy_mac.py --no-delay
   ```

2. 脚本会输出类似这样的日志：

   ```
   [WorkBuddy] [@昵称 uid前缀] (API) 今日已签到（连续 9 天，累计 900 积分）
   [WorkBuddy] [@昵称 uid前缀] 当前积分余额 3079.32 / 3200
   [WorkBuddy] 完成：成功 1 / 1 个账号
   ```

   注意"今日已签到"表示当天已经领过（不是失败），签到接口是幂等的，重复运行不会重复扣减或报错。

3. 读取 `scripts/accounts.md` 获取结构化的账号状态表，用其中的数据向用户汇报。

## 汇报格式

用简洁的表格或列表汇报，默认不贴完整日志：

- 每个账号：昵称、今日是否签到成功、连续签到天数、本次签到获得积分、当前积分余额（剩余/总额）
- 结尾一行合计：`成功 N / M 个账号`，以及所有账号的余额合计

如果用户只是想确认"签到了没"，一两行结论即可。

## 常见状态与处理

| 现象 | 处理方式 |
| --- | --- |
| 退出码 1，日志提示 `没有可用登录态` | 本机没有可用的 WorkBuddy 登录态。请用户先在终端运行 `codebuddy` 并用 `/login` 登录一次（约 1 分钟），然后运行 `--capture`，再重新签到 |
| 日志提示 token 即将过期或签到失败后自动续期仍未成功 | 运行 `python3 scripts/checkin_workbuddy_mac.py --refresh` 强制续期；若续期失败，说明 refreshToken 也失效了，需要用户重新 `/login` |
| `ModuleNotFoundError: requests` 或 `cryptography` | 提示用户 `pip3 install requests cryptography`，不要自动安装 |
| 提示某些账号"没有可用 token" | 说明登录态只存在于新版加密格式里，需要用 `--list` 查看详情；按提示在同一账号的明文产品里登录一次后 `--capture` |
| 日志文件写的路径不对/找不到 accounts.md | 脚本的 `BASE_DIR` 是脚本所在目录，即 `scripts/`；日志写在技能目录根下的 `checkin.log` |

## 其他可用参数（按需使用，不要主动跑）

- `--list`：只列出已捕获账号和本机登录过的账号，不签到
- `--capture`：只抓取当前登录态，不签到（用于登记新登录的账号）
- `--refresh`：只续期所有账号 token，不签到

## 注意

- `scripts/accounts.json` 内含明文 token，属于敏感文件；不要在对话中打印其内容，也不要提交到版本库。
- 脚本只读取登录态文件，不修改 WorkBuddy 客户端数据；签到是官方接口的幂等操作，偶发重复运行是安全的。
- 这是用户本人的账号签到工具，仅在用户本机使用。
