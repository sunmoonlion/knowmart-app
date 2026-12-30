# knowmart 提供的契约

本目录是 knowmart 对外契约的唯一可改真源（SDD 0027）。调用方在自己父仓的 `contracts/` 放一份锁（契约名、主版本、schema 路径、sha256），升级时对比摘要。

## 分身清单 `knowbot/v2`（SDD 0043 第三、四节）

- schema：`knowbot/v2/knowbot-manifest.schema.json`，摘要见同目录 `contract-manifest.json`；生成：`python -m app.domain.knowbots.schema 2`，后端测试核逐字一致
- 清单 v2 = 逻辑 + 作者挑选的数据（2026-10-28，decisions ⑭）：`bindings` 是作者挑选、交付时冻结的数据引用（资料、版本、摘要，要读法的钉读法，凭 `expert:<专家>@<版本>`），数据本身留在 knowbase；**没有数据需求声明**（每件委托要什么数据，由委托第 0 步用户自己的模型按专家逻辑和用户问题提出、用户确认，形状是 knowbase 的 `data-request/v1`，不进清单）；没有 `data_bindings`
- 跨字段规则以交付时的校验为准：同一份资料的同一版只绑一次；一份清单的绑定只冻结给一个专家版本
- 只管**外层**：格式标识 `schema`、名字与说明、版本、运行方、`bindings`、`rule_sources`（每条判断规则出自用户原文还是用户确认过的改写，`C-L1`）。`pack` 是可执行部分（步骤、验收、底稿的形状），由执行方工作台拥有、按自己的模型完整校验，这里只要求它是带 `pack_id`、`version`、非空 `workflow` 的对象，且 `pack.version` 等于外层 `version`；外层规范 JSON 不超过 1 MB
- 摘要是外层规范 JSON（键排序、紧凑分隔、UTF-8）的 sha256，写作 `sha256:<十六进制>`；同一分身同一版本只认一份内容
- 工作台试跑消费 v3。已存清单的摘要按原交付记录核对。
- 不兼容的改动开新主版本目录

## 交付请求 `knowbot-delivery/v1`（0032 待定第一项、0043 第 4.3 节）

- schema：`knowbot-delivery/v1/knowbot-delivery.schema.json`，摘要见同目录 `contract-manifest.json`；生成：`python -m app.domain.knowbots.schema delivery`（真源 `app/domain/knowbots/delivery.py`），后端测试核逐字一致；knowlab 锁 `knowlab-app/contracts/knowmart-delivery-v1-lock.json`
- 字段：`delivery_id`、`owner_subject`、`knowbot_ref`、`manifest`（清单 v2）、`request_public`、`category`
- `category`：平台人员在 knowlab 交付时按方法内容选的二级类目，取值是 `app/domain/knowbots/catalog.py` 的类目表去掉「未分类」；带了就记在专家上，不带的不动（新专家照旧未分类，不能公开）
- 收清单时硬查所绑数据（清单 v2 的 `bindings`）：问 knowbase `POST /api/internal/v2/user-data/service/expert-bindings/check`（服务关系 `knowbase:user-data-purchase`），每份带凭的 `expert:<专家>@<版本>`，knowbase 连冻结时的许可一起核（签请专家的授权看的是冻结的那一档）。自用要每份还在、作者还能用（「只许本人用」的也可以）；公开要每份都「可以经专家给别人用」以上。不行回 409，`code` 是 `binding_gone`、`binding_disabled`、`binding_deleted`、`binding_not_shareable` 之一；knowbase 没配、连不上回 503
- 自用转公开：同一版、同一份清单，换一个交付单号再交一次带 `request_public: true`，重查许可过了就放开给别人；已经放开了的同一份再来当重放回 200（knowlab 超时重试）；内容不一样照旧 409 `knowbot_version_exists`
- 在售那一版所绑数据失效（删、禁用、许可改低）：后台每 10 分钟核一次（`app.tasks.market.check_bindings`），转「待处理」（版本状态 `held`，原因同上四个代码），别人请不了、主人照样能请，作者在小店「我的专家」里看得到原因；数据好了自动回在售

## 调用方的锁

本仓现在不锁别家的契约（2026-10-28 起清单 v2 不再带数据需求声明，原来锁 knowbase `knowbot-data-needs/v2` 的那把删了）。

小店调 knowbase `user-data/v2`（SDD 0043 第 4.3 节）：写知识条目时凭用户本人令牌读 `GET /api/internal/v2/user-data/columns/knowmart`（用户在 knowbase 总栏交给 knowmart 的资料），成交后以服务关系 `knowbase:user-data-purchase` 调 `POST /api/internal/v2/user-data/purchases` 给买家建使用权（不复制）。
交易记录和按本人请求号查交付时，沿同一服务关系向 `POST /api/internal/v2/user-data/service/purchases/check` 送买卖双方、原资料、成交行、版本与摘要。每批最多 200 行，按原顺序核对。仅将当前一方有效的持有编号用于资料定位，空值表示本行不可用。核查失联或回执残缺时保留原单待核，不重买。登录回程重查本人持有，不在链接传买卖双方、交易依据或摘要。请求和回复的结构由 [KnowBase 契约锁](knowbase-user-data-lock.json) 固定。

## 交付与停用（内部接口，服务关系 `knowmart:deliver`）

knowlab 调，只认 knowlab 的服务身份（SDD 0027、0037 第十八之二节）：

- `POST /internal/v1/knowmart/deliveries`：交一版过了两道门的专家（请求体是契约 `knowbot-delivery/v1`，见上一节）。按交付单号幂等：同一单号内容一样（含申请公开与否、类目）回 200，不一样回 409。版本号按清单里的记（knowlab 测试通过时定，可以有空号）。可带 `request_public: true`（knowlab 运营审核定了公开）：只有这样交来的版本才给别人看、给别人请，没带的那一版只给主人（Fable 评审 P2-2）；卖家发布主体与类目资质都过的，这一位进上架审核；没进的回包 `listing_status` 照实写为什么：`category_needed`（卖家还没在 knowmart 选类目）、`not_qualified`（资质没过）、`shop_suspended`（卖家小店被平台暂停）。
- `POST /internal/v1/knowmart/owners/{owner}/knowbots/{knowbot_id}/versions/{version}/stop`：knowlab 停用某一版（那边用户或运营停的）。只认这个所有者的、knowlab 交来的（引用以 `knowlab-` 开头），别的与没有的都是 404；停过的再停照样 204。
- `POST /internal/v1/knowmart/owners/{owner}/knowbots/{knowbot_id}/versions/{version}/withdraw-public`：knowlab 收回某一版的公开（自用转公开撤回撞上已收下时调）。只撤掉这一版的 `public_allowed`，保留作者的自用上架；这一位没有别的可公开版本且条目非平台下架时，一并退回自用（`listing_status='self'`、`visibility='private'`）；撤过的再撤照样 204。

- `GET /internal/v1/knowmart/owners/{owner}/sources/{knowbot_ref}/versions`：knowlab 取回它交来的各版现在怎样（`version`、`status` 为 active / held / stopped、`held_reason`、`public_allowed`），在 knowlab 专家栏照实写待处理与原因；只收 `knowlab-` 开头的引用，别人的回空。
- `PUT /internal/v1/knowmart/owners/{owner}/sources/{knowbot_ref}/unlisted/{version}`，body `{"outcome": "declined" | "rejected"}`，只收 `knowlab-` 开头的引用：knowlab 交来没上架的那一版的结局（用户不要 / 运营审核没过），详情页写明空号那一版。按版本逐条写，结局是终态，重发、乱序都无害（Astra 评审 F08）；这个引用已交付过而主人不是这个人的回 409。


## 工作台调用的目录、资格与需求接口

以下路径相对 `/api/internal/v1/knowmart`，请求均使用 POST。

- 工作台用 `knowmart:summon` 访问 `/formal-methods/directory-labels`、`/formal-methods/planning-window`、`/formal-methods/eligible` 与 `/formal-methods/incubation-tools`，按用途查类目、候选、资格和可用于孵化的工具。
- 本人确认发布后，工作台用 `knowmart:demand` 调用 `/owners/{owner}/demands`，在本人名下发需求。
- 返回原委托时按正式方法的上架记录核对指定版本。返回操作本身不登记旧版成交。

# WP-10 动态方法清单（开发中，未发布）

新增 `knowbot/v3/`，由后端 `KnowbotManifestV3` 生成，入口 `python -m app.domain.knowbots.schema 3`。v3 要求 `pack.runtime_contract = knowbench/dynamic-methods/v1`、非空 `method_units` 与 `planning`，拒绝混入固定 workflow。完整目录规则由 knowbench 拥有，商城继续只核外层与最小骨架，保留原授权与不可变交付流程。

v2 schema 逐字不变，旧清单规范 JSON 与摘要保持兼容；v1 继续拒绝。knowlab 与 knowbench 同步持有 v3 消费锁。当前动态执行尚未接通，不把清单可以存取当作业务验收通过。

WP-10 方法引用（开发契约，未发布）：v3 外层允许运行契约 `knowbench/dynamic-methods/v2`，要求非空 `method_sources`；v1 不接受引用字段。商城完整冻结清单、保持交付摘要，不编辑方法来源或重新编译。语义编译由 knowlab 负责，运行校验由 knowbench 负责，旧固定 v2 摘要不变。
