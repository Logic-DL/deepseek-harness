# Agent Note: 远程 Web 客户端的设备认证

Status: proposed

[English](2026-08-14-device-authentication-for-remote-clients.md) | 中文

## Problem

Web 表面拥有浏览器信任栅栏,但没有认证。[浏览器信任 Agent Note](../../implemented/architecture/2026-07-28-api-browser-trust-boundary.md) 封堵了受困代理的两个漏洞——DNS 重绑定与跨站 POST——并明确将认证记为有意推迟:*"token 的签发、存储与轮换是真正的产品表面;栅栏在不预先决定认证设计的前提下,今天就关上了浏览器代理的洞。"* `packages/client/connection/src/api-request-trust.ts:12` 在代码中陈述同一边界:*"网络可达性与认证不在范围内……此栅栏不是认证层。"*

只要可达性代替认证回答了这个问题,这项推迟就成立。而一旦部署可以从运维者不掌控的网络到达,它就不再成立。`session.prompt` 驱动的 agent 以启动用户身份运行 bash;从这种网络到达 `/api` 的调用者即拥有整台机器。今天挡在该调用者与 agent 之间的,只有 `Host` 头是否指向受信任的授权名——而 `trustedHosts` 正是运维者为了让远程访问可用而自行放宽的那份清单。

两个事实使问题具体而非假设。`dsh web --trusted-host <authority>` 存在且有文档,因此放宽栅栏是一个受支持的动作,却没有任何补偿性控制。而通过栅栏的远程客户端仍然够不到配置面:`PRIVILEGED_METHODS`(`packages/client/connection/src/index.ts:89-119`)将 settings、credentials、agent-preset 管理与 `llm.discoverModels` 钉死在 loopback,*正是因为*不存在能恰当把关它们的认证。这个钉子就是本 Note 的占位符。

2026-08-14 的一次实地验证确定了缺口的形状。一部手机通过隧道经蜂窝网络访问本地 `dsh web`,由一个手写的 cookie 鉴权反向代理提供 harness 所缺的认证。会话列表、历史、prompt、逐字流式输出,以及桌面与手机对同一会话的同步更新全部可用。harness 需要将 `--trusted-host` 设为隧道主机名,两个 `describe` 方法自始至终返回 403。移除外部代理,同样的部署就是一个暴露在公网上的无认证 agent。

## Proposal

引入**设备认证**:客户端向 harness 出示的凭据,由运维者发起的配对动作签发,可按设备撤销,并在载体层与既有栅栏并列执行。

### 什么是设备

一个设备是持有一份长期不透明 token 的一个客户端安装。它带有 id、运维者提供的标签、创建时间与最后使用时间。它不是用户账户:没有登录、没有密码、没有跨设备身份。配对两次的手机就是两个设备,撤销其一不影响另一个。

这是刻意取的最小身份——恰好支撑问题所要求的操作:归因一个请求、撤销一个客户端、枚举谁有访问权。

### 执行点在哪

执行属于 `client-connection`,落在已经调用 `isTrustedApiRequest` 的三处:

- `packages/client/connection/src/index.ts:165` —— `/api` HTTP 路由处理器。
- `packages/client/connection/src/index.ts:184` —— `/api/events.mux` 与 `/api/events.host` 共用的 WebSocket 升级处理器。
- `packages/client/connection/src/index.ts:147` —— 共享 fetch 处理器内部的特权方法闸门。

它无法存在于一个从外部包裹该路由的新插件中。`WebServer` 没有中间件链,也没有前置路由钩子(`packages/host/webserver/src/index.ts:94-115`),且 `register`/`registerUpgrade` 拒绝重复路径(`:96-98`、`:110-112`),因此没有任何东西能插入到另一插件拥有的路由之前。路由上的横切行为是注册者自身的职责——信任栅栏本身正是这样施加的。

然而认证*决策*不属于载体。一个新的能力接缝拥有它:

```
ctx.deviceAuth      Service Definition — identity, pairing, revocation
                    Provider: local, backed by settings + credentials
```

`client-connection` 获得一个可选注入。没有挂载 provider 时,请求路径与今天逐字节一致;仅由栅栏决定。这与 settings 接缝的姿态一致(*"没有挂载 provider 时,消费者一切照旧"*),并让所有不需要认证的组合保持不变。

### 信任判定

挂载 provider 后,到达 `/api` 的请求在**满足其一**时通过:

- 浏览器信任栅栏通过**且**请求来自 loopback。本机使用不变;机器前的用户从不与自己配对。
- 浏览器信任栅栏通过**且**请求出示了有效的设备凭据。

两个分支都保留栅栏,而非以认证取代它。栅栏回答认证不回答的问题:运维者自己浏览器中的一个被重绑定的页面**可以**携带有效的设备 cookie,因为浏览器按目的地而非发起方附加 cookie。认证证明*是谁*;栅栏证明*页面正在与它认为的那台服务器对话*。去掉任何一个,都会留下另一个覆盖不到的洞。

未认证请求返回 401,不含细节。没有凭据的 WebSocket 升级在协议协商前被拒,复用 `rejectWebSocketUpgrade`(`packages/client/connection/src/websocket-downlink.ts:143-155`)并返回 401 状态。

### 凭据如何传递

一个 cookie,由配对重定向一次性设置,`HttpOnly` 且 `SameSite=Strict`。

实地验证以经验方式否决了那个显而易见的替代方案。携带凭据的 URL(`https://user:pass@host/`)会被 WebView 应用于首次导航,但不会应用于页面随后发出的 XHR 与 WebSocket 请求。页面加载成功,每个 API 调用失败,UI 无限停在"正在加载工作区……"——一次穿着应用故障外衣的认证失败。微信的 WebView 就是这个行为,而手机是 WebView 优先的环境。cookie 会附加到每个同源请求上,包括 WebSocket 升级,这正是下行通道所需的性质。

选择 `SameSite=Strict` 而非 `Lax`,因为任何跨站导航都不应带着认证到达;配对重定向按构造即为同站。`HttpOnly` 使 token 脱离页面所加载的任何脚本的可及范围。

同时接受 bearer 头,供没有 cookie jar、也不受 WebView 约束的非浏览器调用者使用。

### 两半分别存在哪

设备元数据与设备密钥分开存储,遵循 credentials 接缝已经确立的拆分(`packages/credentials/credentials/README.md`:settings 段落命名一个引用,*"该引用背后的值存放于凭据 provider"*)。

- **元数据** —— 一个 `device-auth` settings 命名空间,持有设备清单:id、标签、创建时间、最后使用时间与凭据引用名。可枚举、非机密,适合配置界面读取。
- **密钥** —— 每设备一条 credentials 条目,使用生成的 `CredentialRef`。该存储是扁平的 `POSIX_NAME: string` 映射,其解析器拒绝任何其他形状(`packages/credentials/credentials-local/src/index.ts:154-186`),而每设备引用满足这一形状。

该接缝不提供枚举(`packages/credentials/credentials-local/README.md`,Known Limitations:*"No enumeration"*),这正是清单存于 settings 的原因。撤销时取消凭据并移除元数据行;两者都成功才算撤销完整,且先取消凭据,使部分失败留下的是不可用的记录,而不是一个无记录的活 token。

存储的密钥经过哈希,绝不保存明文。harness 以存储的哈希校验出示的 token;因此泄露的 settings 文档与凭据文件不会产出可用凭据。

### 配对

配对由运维者在机器上发起,且只能在机器上发起。该动作证明物理占有——实地验证中二维码所依赖的正是这一性质——这是未认证客户端能在没有既有凭据可用于认证该请求的情况下成为已认证客户端的原因。

`ctx.deviceAuth.issuePairing({ label })` 铸造一个短时效的一次性码并返回 URL。在时间窗内打开 `<base>/__pair?code=<code>` 的客户端会收到作为 cookie 的设备凭据以及指向应用根的重定向;该码在首次使用时被消费,未使用则过期,两种情况之后一律拒绝。该端点由 `client-connection` 与其 `/api` 路由一并注册,因为它必须位于日后执行凭据校验的同一载体内。

配对 URL 以二维码呈现,这正是实地验证在相机应用与微信扫描器上都验证过的交互。

**发起界面推迟到第二次改动。** CLI 入口是自然的第一选择,而它并不免费:`apps/cli/src/bin.ts:29-53` 分发三种模式——`profile`、`plugin`、`dump-config`——且 `dsh web` 是 `--profile web` 的别名,因此 `dsh` 是 profile 启动器而非命令集合。`dsh pair` 将是第四种模式,并且它运行在与服务中的 harness *不同的进程*里,无法访问后者的内存。因此它要么须经 RPC 触达运行中的实例——而那正是被认证的表面——要么直接操作磁盘存储并依赖凭据 provider 的热重载(`packages/credentials/credentials-local/README.md`,"Hot reload")发布变更。后者可行,前者循环。在两者间抉择,以及 Web UI 按钮(它是同一个 RPC 加一个设置界面的入口),都不在本 Note 范围内:本 Note 固定接缝、存储与执行,使任一界面都只是一层薄封装。

### 本 Note 不做什么

`PRIVILEGED_METHODS` 保持原状。解开配置面需要决定哪些设备可以修改设置、读取凭据状态——这是授权问题,而本 Note 只确立了认证,并未回答它。已配对设备获得的恰好是会话表面,也正是实地验证所演练的范围。该钉子的注释应更新为指出剩余阻塞项是授权而非认证。

## Alternatives considered

- **由新插件包裹 `/api` 路由。** 因结构上不可能而否决,并非仅仅不可取:`WebServer` 不暴露中间件接缝且拒绝重复路由注册,因此没有插件能插入到 `client-connection` 拥有的路由之前。记录在此,因为这是作者最先想到的设计。

- **复用 `anonymous-user-id` 作为设备身份。** 否决。它是作用于 harness home 的遥测关联标识,明确*"不代表已认证账户"*(`packages/identity/README.md:5`),被该 home 上的每个进程共享,且存于一个全局可读的裸文件。它向后端标识一次安装;它不向任何东西认证任何人。

- **将设备记录存入 `.credentials.yaml`。** 被该文档自身的契约否决:*"凭据引用到值的 YAML 映射,别无他物"*,并由拒绝一切其他形状的解析器强制执行。设备记录是结构,不是密钥字符串。元数据入 settings、密钥入 credentials 的拆分,正是这两个接缝的形状所指。

- **公钥设备身份配挑战应答握手。** 推迟而非否决。对于自带加密的传输——手机与 harness 是端点、中间方必须一无所知的 Relay——它才是正确的原语。而在客户端已经信任其明文的 HTTP 服务器上,哈希 bearer 凭据以显著更小的表面达成同样的认证。在此处构建它意味着构建两次,而第二次才是要紧的那次。

- **放宽 `trustedHosts` 并依赖网络。** 这就是现状,也是本 Note 存在所要取代的东西。主机名不是密钥,而运维者放宽栅栏的动作与移除栅栏是同一个动作。

- **Basic auth 或 URL 内嵌凭据。** 依据证据否决:上文所述的 WebView 行为使 URL 凭据恰好在本功能所面向的客户端上失效,且失败方式隐蔽到会被读作产品缺陷。

## Acceptance criteria

- 未组合 `deviceAuth` provider 时,每条既有请求路径的行为与今天完全一致,现有信任栅栏测试原样通过。
- 组合 provider 后:loopback 请求无需凭据即成功;携带有效凭据的非 loopback 请求成功;不带凭据的非 loopback 请求返回 401;不带凭据的 WebSocket 升级在协商前被拒。
- 已撤销设备的凭据在下一个请求上即被拒绝,包括在撤销之前建立的 WebSocket 连接上的请求。
- 配对码一次性且会过期;已消费或已过期的码被拒绝,且两者不作区分。
- 存储的密钥是哈希:settings 文档与凭据文件即使同时取得也无法产出可用凭据。
- 一个 REAL-composition 测试通过 Loader 启动出厂 Web 组合,并演练已认证与未认证两条路径。`apps/web/tests/scaffold.ts:369-374` 组合了 `bundle/base` 与 `bundle/web-app` 的 patch,且已带有用于非 loopback 路径的 `remoteAuthority` 选项(`:271-276`),`apps/web/tests/remote-welcome.e2e.ts` 正在使用;本工作扩展该脚手架而非另建一套。
- `pnpm run doc-sync`、`pnpm run hygiene` 以及新包的逐文件覆盖率通过。

## Risks

- **cookie 是 bearer 凭据。** 任何能读到它的东西都能使用它。`HttpOnly` 与 `SameSite=Strict` 关闭了脚本与跨站路径,保留的信任栅栏关闭了重绑定,但浏览器配置文件被攻破的设备就是被攻破的设备。答案是撤销,这正是按设备撤销位于第一版而非后续版本的原因。

- **没有传输机密性。** 凭据穿过部署置于 harness 之前的任何东西。在不受信网络上的明文 HTTP 上它在传输中可读,而实地验证的隧道在第三方处终结 TLS,后者可读取每一个字节。本 Note 让客户端向 harness 认证;它不使通道私密。那是 Relay 的职责,在它存在之前,部署不得将认证视为足以应对敌意网络。

- **配对依赖对机器的占有。** 任何能执行配对动作的人都能配对一个设备。这是有意的信任模型——那是运维者自己的机器——但这意味着共享或无人看管的机器就是共享的 harness。

- **存储的保护程度不超过 harness home。** `packages/credentials/credentials-local/README.md` 明确指出其文件权限拦得住其他操作系统用户而拦不住模型:工具进程以同一用户运行,能像读任何其他文件一样读取该存储。哈希 token 限制了一次读取所能得到的东西,同一文档也点明 OS keychain provider 是推迟的答案。必须让设备凭据远离自身 agent 的部署,靠本 Note 无法抵达。

- **第二个界面可能想要不同的凭据生命周期。** 本设计固定为每设备一个无过期的长期 token,理由是运维者配对过的手机理应持续可用。需要会话级凭据的部署将需要一个该接缝当前未建模的过期机制;日后添加是增量的,但当前的缺席是刻意选择而非疏漏。
