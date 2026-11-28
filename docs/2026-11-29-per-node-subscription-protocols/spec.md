# 订阅支持按节点独立配置可用协议

日期：2026-11-29。

## 1. 背景与动机

此前订阅仅支持全局单一的 `protocols` 白名单：同一条订阅中所有节点都会导出相同范围的协议端点。当某台跨境节点同时收编或启用了 `http` / `socks5` / `https`（裸代理或无强抗审查特征）与 `hysteria2` / `vless`（REALITY）时，若订阅允许全协议导出，Clash `url-test` 自动测速组会在测速时持续探测明文代理端口，增加整机 IP 被封风险；而将整条订阅全局锁死为单一协议，又无法满足其他节点保留多协议备选的需求。

## 2. 设计方案

1. **数据模型与优先级**：
   - 在 `model.Subscription` 中新增 `NodeProtocols map[string][]string`（JSON 字段 `node_protocols`）。
   - `protocols` 继续作为订阅级默认白名单（空数组表示允许全部受支持协议）。
   - 若某节点 ID 存在于 `node_protocols` 中，渲染 Clash YAML 时使用 `node_protocols[node_id]` 覆盖默认 `protocols`（覆盖范围涵盖 `proxies`、`🌍 代理`、`⚡ 通用`、`GLOBAL` 以及 `Claude` / `ChatGPT` / `Google` 专属分流组）；未在 `node_protocols` 中配置的节点自动沿用默认 `protocols`。
   - 当开启 `custom: true` 的专属分流组所绑定节点被 `node_protocols` 过滤后无可用端点时，保持输出 `["REJECT"]`，绝不回退到其他节点或 `DIRECT`。
2. **持久化与清理联动**：
   - SQLite `subscriptions` 表新增 `node_protocols TEXT NOT NULL DEFAULT '{}'` 列，并通过 `ensureSubscriptionColumns` 为存量数据库自动执行 `ALTER TABLE` 迁移。
   - 删除或拉黑节点时，`purgeNodeFromSubscriptions` 同步清理所有订阅 `node_protocols` 中的对应节点键，保证后续编辑保存不报错。
3. **控制台交互**：
   - 订阅弹窗在「默认协议范围」下方增加「单节点可用协议」面板，按当前订阅引用的节点（通用池与专属分流）逐台切换「跟随默认」或「独立指定」，并自动按节点当前上报端点预填推荐安全协议组合。

## 3. 验证范围

- `internal/clash/render_test.go`：`TestPerNodeProtocolOverrides` 覆盖默认回退、单节点覆盖与专属分流全过滤 `REJECT` 兜底。
- `internal/manager/server_test.go`：`TestInvalidSelectionAndEndpoints` 覆盖非法节点/空数组/未知协议校验；`TestSiteRoutesPersistenceNodeDeletionAndLegacyMigration` 覆盖旧表自动迁移与删节点清理联动。
- `GOTOOLCHAIN=auto make build && GOTOOLCHAIN=auto make test && GOTOOLCHAIN=auto make check` 全量构建、单测与门禁检查。
