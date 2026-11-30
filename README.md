<div align="center">

# check_in_skills

把「每日签到」封装成 Agent 技能：装进 Claude Code / WorkBuddy / Trae 等
支持 [Agent Skills](https://code.claude.com/docs/en/skills) 规范的 Agent，
用一句自然语言就能签到——"帮我把 Trae 的积分领一下"、"看看今天签了没"。

**macOS · 纯本地运行 · 账号数据不上传**

![Platform](https://img.shields.io/badge/platform-macOS-000000?logo=apple&logoColor=white)
![Python](https://img.shields.io/badge/python-3.9%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

脚本直接读取本机客户端落盘的登录态，调用官方签到接口领取积分——不模拟点击、
不需要一直开着客户端；账号、token、日志全部留在本机，不会进入版本库。

## 技能列表

| 技能 | 产品 | 能力 |
| --- | --- | --- |
| [`skills/trae-checkin/`](skills/trae-checkin/SKILL.md) | Trae CN（字节） | 查状态、签到、9074 限流自动重试、浏览器 OAuth 登录 |
| [`skills/workbuddy-checkin/`](skills/workbuddy-checkin/SKILL.md) | WorkBuddy（腾讯 CodeBuddy 系） | 签到、token 自动续期、连续天数与余额汇报 |

## 安装

```bash
git clone https://github.com/john-1217/check_in_skills.git
cp -r check_in_skills/skills/trae-checkin ~/.claude/skills/
cp -r check_in_skills/skills/workbuddy-checkin ~/.claude/skills/
```

装完后对 Agent 说"把 Trae 的积分领一下"即可触发；也可以直接跑脚本：

```bash
python3 ~/.claude/skills/trae-checkin/scripts/checkin_trae.py --no-delay
python3 ~/.claude/skills/workbuddy-checkin/scripts/checkin_workbuddy_mac.py --no-delay
```

## 依赖

| 技能 | 依赖 |
| --- | --- |
| trae-checkin | `pip3 install pycryptodome`；本机装有已登录的 Trae CN 客户端 |
| workbuddy-checkin | `pip3 install requests cryptography`；本机登录过 WorkBuddy / codebuddy |

WorkBuddy 环境下若自带 `python3` 缺依赖，改用
`/Library/Frameworks/Python.framework/Versions/3.13/bin/python3`；
非交互执行建议追加 `< /dev/null` 防止脚本结尾的等待输入挂住会话。

## 首次添加账号

- **Trae**：`checkin_trae.py --login` 走浏览器 OAuth，或登录一次客户端让脚本自动捕获登录态。
- **WorkBuddy**：终端运行 `codebuddy` 用 `/login` 登录后，跑一次 `--capture`。

账号与状态保存在各技能 `scripts/accounts.json`（含明文 token，**已加入 .gitignore**，
不会提交），人类可读的状态表生成在 `scripts/accounts.md`。

## 设计说明

- **幂等**：签到接口重复调用不会重复领取；"今日已签到"是正常状态不是失败。
- **限流友好**：Trae 领取接口高峰期返回 9074，脚本按 7s → 16s → 25s 递增重试，整轮 30~90 秒属正常。
- **自动续期**：WorkBuddy token 剩余不足 2 天自动刷新；Trae 由客户端续期或重新 `--login`。
- **最小权限**：脚本只读客户端文件，不修改客户端数据。

## 免责声明

仅供个人学习与效率实践。请遵守 Trae / WorkBuddy 的服务条款，
不要用于账号买卖、商业代签或大规模滥用；使用风险由使用者自行承担。

## 相关项目

Windows（计划任务 + 切号 + 邮件日报）完整版：[edrin09/checkin](https://github.com/edrin09/checkin)

## License

[MIT](LICENSE)
