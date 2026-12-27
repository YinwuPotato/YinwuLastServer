# YinwuLastServer · 记忆上次子服

[下载最新版本](https://github.com/YinwuPotato/YinwuLastServer/releases/latest) · **1.1.1** · Velocity 4.2.0 · Java 25 · [LGPL-3.0](LICENSE)

玩家重新登录时，优先送回上次成功进入的子服。目标服下线或拒绝登录时，插件尝试送玩家回默认大厅。玩家已有落脚点且转服失败时，默认只显示提示，保留原连接。

插件使用 Velocity 事件和代理提供的依赖，无需额外安装其他插件，也不解析客户端游戏数据包。

## 1.1.1 更新

- 登录探活改为异步等待，代理事件线程可以继续处理其他请求。默认仍等待最多 1,500 毫秒，迟到的成功响应不会覆盖已选定的大厅。
- 定时保存与关服保存依次执行。插件先写同目录的临时文件，再替换正式记录。写入失败时保留待保存状态，正常关服最多等待 5 秒。

## 兼容与冲突

如有其他插件也会指定登录首站或改写转服失败事件，请明确由哪个插件负责各项路由。没有历史记录时，仍沿用 Velocity 的 `try` 和 `[forced-hosts]`。

## 安装与升级

1. 确认 `velocity.toml` 的 `[servers]` 已登记大厅和各子服，默认大厅名为 `lobby`。若部署环境另有认证桥（例如 MirrorBridge），按照该环境的启动顺序先启动认证服务。
2. 停止代理，备份已有数据目录 `plugins/yinwu-lastserver/`，将旧版 JAR 移出 `plugins/`。
3. 将 `velocity-lastserver-1.1.1.jar` 放到代理的 `plugins/`，启动代理，检查日志中的 `[lastserver] 已启用` 和载入记录数。
4. 首次启动自动生成 `plugins/yinwu-lastserver/config.properties`。修改后重启代理。旧配置缺少 `stay-on-failed-transfer` 时默认启用。

发布文件 SHA-256 为 `613B4B971C32FC7101BBC441111DEEDF2DBFA167ACE9617A84FB45C3B8C7C069`。

## 路由规则

| 场景 | 插件行为 |
| --- | --- |
| 玩家没有历史记录 | 沿用 Velocity 的 `try` 顺序及 `[forced-hosts]` 分流 |
| 上次子服已登记且探活成功 | 直接指定该服作为首站 |
| 子服已移除、探活超时或拒绝连接 | 选择 `default-server` |
| 玩家尚未进入任何子服，登录时被目标服拒绝 | 尝试重定向到默认大厅，并显示说明 |
| 大厅未登记或大厅本身拒绝登录 | 交回 Velocity，避免循环重定向 |
| 已在某服，切换目标服时连接失败 | 默认提示玩家并留在原服，可用 `stay-on-failed-transfer` 关闭 |
| 已连接的子服在会话中途踢人或断开 | 按 Velocity 原有的断线回退策略处理 |

转服保护只处理 `kickedDuringServerConnect()` 为真的事件。玩家已有连接时使用 `KickedFromServerEvent.Notify`，尚无落脚点时使用 `RedirectPlayer`。插件不提供负载均衡或子服恢复后的自动重连。

## 配置与数据

[默认配置](src/main/resources/config.properties) 中的五项参数均可修改。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `default-server` | `lobby` | 与代理登记的大厅名称保持一致 |
| `ping-timeout-millis` | `1500` | 有记录时登录处理最多等待的探活毫秒数。设为 `0` 或负数可关闭预检 |
| `remember-default-server` | `false` | 默认跳过大厅，回大厅后退出仍保留原子服。设为 `true` 则也记录大厅 |
| `stay-on-failed-transfer` | `true` | 转服失败时提示并留在原服。关闭后由 Velocity 决定如何处理 |
| `data-file` | `last-server.properties` | 存在插件数据目录中的记录文件名 |

成功连上子服后，插件在内存中按 UUID 更新记录。每 30 秒检查一次，有变更时写入 `UUID=子服名`，正常关闭代理时再尝试保存。首次有变更并保存后才会出现数据文件。

## 验收与回滚

建议在测试代理中按以下顺序验证，假设测试子服名为 `survival`。

1. 首次登录，进入 `survival`，退出后重连，确认直接返回该服。
2. 保留子服登记并停止它，重新登录，确认进入大厅且日志显示「当前不可达」。
3. 在大厅尝试 `/server survival`，确认只收到提示且仍在大厅。
4. 保持 `remember-default-server=false`，在大厅退出，恢复子服后重连，确认返回原子服。
5. 从测试代理配置移除该子服并重启，重连时确认回到大厅，日志显示「已不在 [servers] 中」。

需要回滚时，停代理并将本插件 JAR 移出 `plugins/`，保留数据目录后重启。首站选择将恢复为 Velocity 默认策略。

## 构建

使用 **JDK 25**，运行 `mvn clean package`，生成 `target/velocity-lastserver-1.1.1.jar`。Velocity 4.2.0 的类文件版本为 69，旧版编译器无法读取。插件本身通过 `--release 17` 输出 Java 17 字节码，运行代理仍须满足代理的 Java 要求。

Windows 用户也可以将 `PROXY_JAR` 环境变量指向本地的 `velocity-4.2.0-30.jar`，运行 `build-javac.bat` 离线编译。脚本默认在相邻的 `velocity/` 目录查找代理 JAR，产物位于项目根目录。
