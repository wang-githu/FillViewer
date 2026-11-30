# 更新记录

## v0.2.0（2026-11-30）

复核报告四项整改 + 自签证书信任 + 离线兜底：

- **写值接入一次性 token**：变量数据页写值前先取 `/api/write/token`，`POST /api/write` 带上 `t`；过期/缺失时返回 403 并提示刷新页面。
- **安全配置口径统一**：`sec()` 同时支持扁平键与 `security{}` 嵌套写法；`config.example.json` 改为扁平键并补充 `restSkipHostname`、`runtime.autostartMode`。
- **写值白名单说明对齐代码**：`data/write_allow.json` 注释改为真实顺序（`readOnly` 全拒 → `names` 命中直接放行 → 否则要求 vartable `w=1`）。
- **工具脚本去默认口令/绝对路径**：`set_config.py`、`rest_selftest.py`、`new_system.ps1`、postman 环境不再内置默认账号与口令（改为空值或环境变量）；默认安装路径改为脚本自身目录；「启用服务级自启.cmd」改 `%~dp0..`。
- **自签证书**：新增 `security.restSkipHostname`（校验证书链但跳过主机名）+ `POST /api/rest/trust` 一键抓取并保存证书；`restCaFile` 失效时自动回落到 `certs/wincc-rest.pem`。
- **离线兜底**：REST 不通时运行画面改报「当前显示离线数据」，不再误报「N 个变量没取到值」；缺变量告警增加 6 s 启动宽限与连续 3 轮判定。

## v0.1.0

- 首个公开版本：绑定 / 展板 / 管道流动 / 变量数据页 / 版本历史 / 运行选项
