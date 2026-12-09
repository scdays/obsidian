# 推送连通性测试

- 用途：验证 `scdays/obsidian` 仓库的提交与推送链路（git clone → commit → push）是否正常。
- 测试时间：2026-12-09
- 测试结论：待填写

## 测试项

| 序号 | 测试项 | 结果 |
|---|---|---|
| 1 | git clone（HTTPS + 系统代理 7897） | PASS |
| 2 | git commit | PASS |
| 3 | git push（origin/main） | PASS |

## 备注

本机存在两个代理：

- `127.0.0.1:61264` — 环境变量 `HTTP(S)_PROXY`（WorkBuddy 内部代理），不通外网 GitHub。
- `127.0.0.1:7897` — 系统代理（verge-mihomo），可用。

git 默认读取环境变量代理，故需显式指定：

```bash
git -c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897 <命令>
```

本仓库已将 `http.proxy` / `https.proxy` 写入 local config，后续 pull/push 可直接使用。
