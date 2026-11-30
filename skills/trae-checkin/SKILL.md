---
name: trae-checkin
description: 执行 Trae CN（字节 Trae IDE）每日自动签到并汇报结果：调用脚本读取本机 Trae 客户端登录态，向官方签到接口领取当日积分，报告每个账号的签到状态、今日获得积分和积分余额。只要用户提到 Trae 签到、领积分、打卡、看看今天签了没、补签、登录态过期重新登录，或询问 Trae 签到记录/积分余额，都应该使用本技能；即使用户没说"签到"二字，例如只说"把 trae 的积分领一下"、"trae 今天跑了吗"也应触发。如果用户问的是 WorkBuddy/CodeBuddy 的签到，用 workbuddy-checkin 而不是本技能。
---

# Trae 自动签到

本技能封装了 `scripts/checkin_trae.py`，通过读取本机 Trae CN 客户端落盘的登录态，直接调用官方 HTTP 签到接口完成签到，不需要打开客户端。

## 运行环境说明

- Claude Code / Trae 下直接用 `python3` 即可（需已安装 `pycryptodome`）。
- WorkBuddy 下注意两点：自带的 `python3` 可能缺 `Crypto`，改用 `/Library/Frameworks/Python.framework/Versions/3.13/bin/python3`；脚本结尾的"按回车键退出"在伪终端下会挂住，非交互执行时须重定向 stdin（`< /dev/null`）。

## 正常签到流程

1. 先查状态（只读，不消耗领取机会，适合用户只是问"签了没"）：

   ```bash
   python3 scripts/checkin_trae.py --status-only --no-delay
   ```

   输出里 `(status-only) 今日已签到，积分 100` 表示当天已领过，此时**不需要**再跑签到。

2. 若状态显示`今日尚未签到`，或用户明确要求领取，执行签到：

   ```bash
   python3 scripts/checkin_trae.py --no-delay
   ```

3. 读取 `scripts/accounts.md` 获取结构化账号状态，据此汇报。

## 汇报格式

简洁表格或列表，默认不贴完整日志：

- 每个账号：昵称、今日是否签到、今日获得积分、当前积分余额（剩余/总额）
- 结尾一行合计：`成功 N / M 个账号`，以及余额合计

用户只问"签到了没"时，一两行结论即可。

## 限流是正常的，不要据此判定失败

Trae 的领取接口在高频时段会返回错误码 **9074**（"当前参与用户太多"）。脚本每次请求都用全新的随机设备号和机器码，命中限流后按 7s → 16s → 25s 递增等待并重试，通常第 2~4 次就成功。整个流程可能耗时 30~90 秒。

因此：

- 看到连续 9074 日志不代表失败，等脚本跑完再判断结果
- 签到命令给足超时（建议 ≥300 秒），不要中途打断或重复启动第二个实例
- 只有当脚本最终输出`完成：成功 0 / N`才算失败

## 常见状态与处理

| 现象 | 处理方式 |
|---|---|
| `ERROR: 没有可用登录态` | 本机 Trae 客户端没有登录态。请用户打开 Trae CN 客户端登录一次，或运行 `--login` 走浏览器 OAuth 登录 |
| 日志提示`登录态已过期` | Trae **不支持脚本自动续期**（续期需要设备证明）。让用户打开一次 Trae 客户端（客户端会自动续期，脚本下次运行自动抓取），或运行 `--login` |
| 一直 9074 不成功 | 换个时段再试，如仍失败可用于确认是否当天额度已满 |
| `ModuleNotFoundError: Crypto` | `pip3 install pycryptodome`，装到当前使用的 python3 上 |
| 扫不到账号 | 确认 `/Applications/Trae CN.app` 已安装、`~/Library/Application Support/Trae CN/User/globalStorage/storage.json` 存在；必要时用 `EXTRA_PATHS` 手动指定 |

## 其他可用参数（按需使用，不要主动跑）

- `--list`：只列出已捕获账号，不签到
- `--capture`：只抓取登录态，不签到
- `--login`：打开浏览器走 OAuth 登录新账号（会等待最多 5 分钟回调）
- `--forget <账号>`：删除账号并加入忽略列表
- `--watch [分钟]`：监听登录态变化，自动捕获期间登录/切换的账号

## 注意

- `scripts/accounts.json` 含明文 token，属于敏感文件；不要打印内容，也不要提交到版本库。
- 脚本只读客户端文件，不修改客户端数据；签到接口幂等，重复运行不会重复扣减。
- 这是用户本人的账号签到工具，仅在用户本机使用。
