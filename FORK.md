# FORK.md：二创约定

本仓库 fork 自 [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)，在它的基础上做二次开发，并持续合并上游更新。

**硬约束：尽量少改上游文件，让每次同步上游时不冲突或少冲突。**

新增的文件永远不会和上游冲突，冲突只出在双方都改过的文件上。所以二创代码全部放在自己的命名空间里；必须改上游文件时，只留一行接入点。

本文件、`backend/internal/mok/`、`frontend/src/mok/` 等都是 fork 独有的，上游没有，可以随意修改。

## 1. 命名空间：`mok`

| 位置 | 约定 |
|---|---|
| 后端代码 | `backend/internal/mok/` 及其子包 |
| 后端同包扩展 | 在上游包里新建 `<原文件名>_mok.go`，测试文件为 `<原文件名>_mok_test.go` |
| 前端代码 | `frontend/src/mok/`，测试放在 `__tests__/` 里，和上游一致 |
| 数据库迁移 | `backend/migrations/mok_NNN_<描述>.sql`，并发索引照旧用 `_notx.sql` 后缀 |
| 数据库表 | 表名以 `mok_` 开头 |
| HTTP 接口 | 管理端 `/api/v1/admin/mok/...`，用户端 `/api/v1/mok/...`，见 4.1 |
| 配置 | 配置文件中的 `mok:` 段，对应环境变量 `MOK_*` |
| 前端文案 | key 统一放在 `mok.` 下 |
| CI | `.github/workflows/mok-*.yml` |

不要用 `custom` 作前缀，上游已经有 `custom_admin_keys`、`custom_menu_items` 等同名概念。

## 2. 接入点规则

必须修改上游文件时：

1. 只加调用，不搬动、不重排、不格式化上游原有的代码，逻辑写在 fork 自己的文件里。
2. 每个接入行都打标记：Go/TS/JS 用 `// [mok]`，Vue 模板和 HTML 用 `<!-- [mok] -->`，YAML、Shell、Dockerfile 用 `# [mok]`。接入点是多行代码块时，在第一行打标记。
3. 能写成一行就写成一行，例如 `price = mokAdjustPrice(ctx, price) // [mok]`。
4. 尽量加在上游不常改动的位置，比如函数末尾、单独一行，不要夹在上游经常增删的列表中间。
5. 新增或删除接入点时，同步更新下面的接入点清单。

列出当前所有接入点：

```bash
git grep -n "\[mok\]"
```

### 接入点清单

| 上游文件 | 接入内容 | 用途 |
|---|---|---|
| `backend/cmd/server/wire.go` | 导入 `internal/mok`；`wire.Build` 里的 `server.ProviderSet,` 改为 `server.ProvideRouter, mok.ServerProviderSet,` | 把 fork 后端模块接入依赖注入，并注册它的路由，见 4.1 |
| `backend/cmd/server/wire_gen.go` | 生成文件，内容随 `wire.go` 变化 | 不要手改；按 4.1 的命令重新生成 |
| `frontend/src/main.ts` | 第一行导入 `installMok`；在 `await initI18n()` 之后调用 `await installMok(app)` | fork 前端入口 |
| `frontend/src/views/admin/AccountsView.vue` | 导入 `@/mok/accounts`；在 `allColumns` 的 `return c` 前调用 `mokAddAccountColumns(c, t)`；加 `#cell-mok_claude_plan` 插槽 | 账号管理的「Claude 套餐」列，见第 11 节 |
| `backend/internal/service/affiliate_service.go` | `AccrueInviteRebateForOrder` 里算出 `rebateRatePercent` 后加一段 `mokTieredRebateRatePercent` 调用；`GetAffiliateDetail` 的 `EffectiveRebateRatePercent:` 一行改为调用 `mokEffectiveRebateRatePercent`；`AdminGetUserOverview` 里加一行 `mokTieredDisplayRatePercent`；`BindInviterByCode` 里查到邀请人之后加一段 `mokCheckInviterInScope` 调用；`listInvitees` 里的 `maskEmail(...)` 改为 `mokInviteeEmail(...)` | 阶梯返利的计算和比例展示；消耗返利模式下、或邀请人不在开启范围内时 `mokTieredRebateRatePercent` 返回 0，充值不返利；不在开启范围内的用户的邀请码不绑定；邀请返利页的已邀请用户显示完整邮箱。见第 11 节 |
| `backend/internal/repository/affiliate_repo.go` | 常量 `affiliateCodeLength` 从 12 改为 4 | 系统生成的邀请码长度，见第 11 节 |
| `frontend/src/views/admin/SettingsView.vue` | 在「专属用户管理」注释上方加 `<MokAffiliateSettings />`；在「邮件与短信」标签页（上游叫「邮件设置」）末尾（`<!-- /Tab: Email -->` 上一行的 `</div>` 之前）加 `<MokSmsSettings />`；「账号限额通知」卡片里，通知邮箱那段 `</div>` 下面加 `<MokAccountQuotaSmsPhones v-if="form.account_quota_notify_enabled" />`；在「充值优惠阶梯」注释上方加 `<MokPaymentQuickAmounts v-if="form.payment_enabled" />`；`AppLayout` 那行 import 下面导入 `mokSaveAccountQuotaSms`；`saveSettings()` 里 `await adminSettingsStore.fetch(true);` 下面加一行 `await mokSaveAccountQuotaSms();` | 系统设置里的「返利方式」（含消耗返利明细）和「阶梯返利」两张卡片；「邮件与短信」标签页里的「短信通知」卡片和账号限额告警的通知手机号（跟着页面的「保存设置」保存）；支付设置里的「充值快捷金额」卡片。见第 11 节 |
| `backend/internal/service/update_service.go` | `NewUpdateService` 的 `buildType:` 一行改为调用 `mokUpdateServiceBuildType`；`CheckUpdate` 里的 `fetchLatestRelease` 改为 `mokFetchLatestRelease`；`PerformUpdate` 和 `fetchRollbackCandidates` 开头各加一段 `mokRejectOnlineUpdate` 检查；`getFromCache` 里加一段 `mokCheckCachedRelease` 检查；`compareVersions` 开头加一段 `mokCompareVersions` | 后台版本徽章检查 fork 自己的发布，不显示发布页链接、不提示上游版本，禁用在线更新和在线回退，见第 9 节 |
| `frontend/src/views/user/AffiliateView.vue` | 在统计卡片下方加 `<MokAffiliateUserPanel />` | 用户邀请返利页的阶梯进度卡片、消耗返利卡片和「未对你开启」的提示；消耗返利模式下改写页面上讲充值返利的两句话 |
| `frontend/src/components/admin/user/UserEditModal.vue` | 在 `<UserAttributeForm … />` 下面加 `<MokUserAffiliateSwitch :user-id="user?.id" />` | 用户编辑弹窗里的「邀请返利」开关，见第 11 节 |
| `backend/internal/service/balance_notify_service.go` | `dispatchBalanceLowEmail` 开头加一行 `mokSendBalanceLowSMS`；`CheckAccountQuotaAfterIncrement` 开头加一行 `mokCheckAccountQuotaSMS` | 余额不足提醒和账号限额告警的短信，见第 11 节 |
| `backend/internal/service/ops_alert_evaluator_service.go` | `evaluateOnce` 里 `eventsCreated++` 下面加一行 `mokSendOpsAlertSMS` | 运维告警的短信，见第 11 节 |
| `frontend/src/components/user/profile/ProfileBalanceNotifyCard.vue` | 在 `v-if="notifyEnabled"` 那段的 `</template>` 下面加 `<MokSmsNotifyPhone />` | 余额不足提醒卡片里「通知邮箱」下面的「短信提醒」，见第 11 节 |
| `frontend/src/views/user/ProfileView.vue` | 在 `<ProfileTotpCard />` 上面加 `<MokSmsNotifyPhone v-if="user && !balanceLowNotifyEnabled" standalone />` | 管理员关掉余额不足提醒时，个人资料页单独显示「短信提醒」卡片，用于订阅到期提醒 |
| `frontend/src/views/admin/ops/components/OpsSettingsDialog.vue` | `opsAPI` 那行 import 下面导入 `mokSaveOpsAlertSms`；`saveAllSettings()` 的 `try {` 里第一行加 `await mokSaveOpsAlertSms()`；「评估报告配置」注释上方加 `<MokOpsAlertSms />` | 运维监控设置里、邮件「预警配置」下面的「短信告警」，跟着弹窗的「保存」保存，见第 11 节 |
| `frontend/src/views/user/PaymentView.vue` | `<AmountInput>` 的 `:amounts="[10, 20, ...]"` 一行改为 `($mokQuickAmounts ?? ((amounts) => amounts))([10, 20, ...])` | 充值页的快捷金额按钮改用后台设置的金额，见第 11 节 |
| `frontend/src/components/layout/AppSidebar.vue` | 在 `vue-router` 和 `vue-i18n` 两行 import 之间导入 `mokFilterNavItems`；`finalizeNav()` 里的 `applyFeatureFlags(items)` 外面包一层 `mokFilterNavItems(...)` | 按用户决定是否显示侧边栏的「邀请返利」入口，见第 11 节 |

## 3. 先看能不能零代码

- 管理后台的系统设置里可以直接改：站点名称、Logo、副标题、首页内容、文档链接、联系方式、自定义菜单（以 iframe 嵌入外部页面），以及一些界面元素的隐藏开关。
- 内嵌前端会优先返回运行目录下 `data/public/` 里的同路径文件（见 `backend/internal/web/embed_on.go`），可以用来替换前端构建产物里已有的静态文件。
- 上游的插件系统（`.s2plugin`，见 `docs/PLUGIN_DEVELOPMENT.md`）目前只开放了 `openai.oauth.outbound_transport.v1` 这一种能力，只适合定制 OpenAI OAuth 账号的出站传输。

## 4. 后端

### 4.1 路由与依赖注入

新模块放在 `backend/internal/mok/`，导出一个 wire `ProviderSet`。根对象 `mok.Module` 的 provider 接收 `*gin.Engine` 和所需的上游依赖，在构造时注册自己的路由。这样 `router.go`、`http.go`、`handler.go` 都不用改。实际写法见 `backend/internal/mok/module.go`：

- 管理端接口挂在 `/api/v1/admin/mok` 下，必须在 `/api/v1/admin/` 里面：上游按路径给管理密钥授权（`internal/pkg/adminaccess/catalog.go` 的 `RouteAllowed`），全权密钥只能调用 `/api/v1/admin/` 开头的接口。2026-11-24 之前 fork 用的是 `/api/v1/mok/admin`，管理密钥一律被拒（403「管理密钥未获此操作权限」），只有管理员登录和旧版单一管理密钥能用。
- 中间件链和上游 `/api/v1/admin` 一致（管理员鉴权、审计、合规确认）；
- 受限范围的管理密钥调不了 fork 接口：上游的权限目录里没有 fork 的接口，`RouteAllowed` 直接拒绝；`module.go` 里的 `rejectRestrictedAdminKeys` 再挡一次，因为 fork 接口没有实现上游按账号做的范围校验。
- 用户端接口挂在 `/api/v1/mok` 下，中间件链和上游登录后的用户接口一致。
- 两组路由都由 `module.go` 的 `registerRoutes` 注册；`admin_routes_test.go` 把上游的管理端路由和 fork 路由注册到同一个引擎上，检查路由不冲突、每个 fork 管理端接口都能用全权管理密钥调用、受限密钥被拒。新加管理端接口时不用改这个测试。

`mok.Module` 是这样被构建出来的，`wire.go` 里只改了一行：把 `server.ProviderSet,` 换成 `server.ProvideRouter, mok.ServerProviderSet,`。

- `mok.ServerProviderSet` 里的 `mok.ProvideHTTPServer` 包装了上游的 `server.ProvideHTTPServer`，并以 `*mok.Module` 为参数。所以 wire 会先构建 fork 模块（注册路由），再创建 HTTP server。
- 这样做不需要往上游的 `Application` 结构体和 `wire.Struct(...)` 那一行加字段。那两处每次上游给 `Application` 加字段都会改，而 `server.ProviderSet` 自 2025-12 起就没变过。
- 如果上游往 `server.ProviderSet` 里新增了 provider，要把它补到 `wire.go` 那一行里。重新生成 `wire_gen.go` 时，wire 会直接报出缺少的 provider，不会悄悄出错。
- fork 的后台任务在 `NewModule` 里启动；`mok.ProvideHTTPServer` 用 `srv.RegisterOnShutdown(m.Stop)` 让它们在 HTTP server 优雅退出时停止，同样不用碰上游的 `Application`。新的后台任务在 `Module.Stop()` 里加上停止调用即可。

新功能要接入时，往 `mok.ProviderSet` 里加 provider，再把 handler 挂到 `NewModule` 上就行，不用再改 `wire.go`。

用上游过去 180 天的真实提交做过合并模拟：`wire.go`（18 次提交）、`main.ts`（2 次）、`AccountsView.vue`（44 次）上的接入点都能干净合并。

改了依赖注入之后，在 `backend` 目录下重新生成 `wire_gen.go`：

```bash
go run github.com/google/wire/cmd/wire@v0.7.0 gen ./cmd/server
```

不要用 `go generate ./cmd/server`：上游的 `go.sum` 缺少 wire 命令行工具的依赖，`main.go` 里的那条 generate 指令会直接失败。而 `wire_gen.go` 里那条带 `-mod=mod` 的指令会改写 `go.mod` 和 `go.sum`。上面这条命令在模块之外运行 wire，不改动任何上游文件。

接口必须挂在 `/api/` 下面。内嵌前端的中间件（`internal/web/embed_on.go` 中的 `shouldBypassEmbeddedFrontend`）只放行 `/api/`、`/v1/` 等少数前缀，其他路径一律返回前端的 `index.html`。

依赖注入里可以直接拿到的常用依赖有：`*ent.Client`、`*sql.DB`、`*redis.Client`、`*config.Config`、各个上游 service，以及 `middleware` 包里的鉴权中间件。

### 4.2 配置

不要往 `internal/config/config.go` 的 `Config` 结构体里加字段，它是上游改得最频繁的文件之一。上游用全局 viper 加载配置，`viper.Unmarshal` 会忽略不认识的段，所以 fork 在配置文件里加一个 `mok:` 段不影响上游。

读取方式：先 `viper.SetDefault("mok.xxx", 默认值)`，再用 `viper.GetString("mok.xxx")` 这类方法读取，配置文件和环境变量（`mok.xxx` 对应 `MOK_XXX`）都会生效。读配置的 provider 要以 `*config.Config` 为参数，保证在上游加载完配置之后才执行。不要用 `viper.Sub("mok")`，配置文件里没有 `mok:` 段时它会返回 nil。

### 4.3 数据库

- 迁移执行器（`internal/repository/migrations_runner.go`）把 `backend/migrations/*.sql` 按文件名排序，执行所有还没记录在 `schema_migrations` 里的文件，不检查编号格式。
- fork 的迁移命名为 `mok_001_<描述>.sql`、`mok_002_<描述>.sql`。字母排在数字后面，所以在新建的库上，它们总是在全部上游迁移之后执行。
- 迁移一旦执行过就不能再改（有 SHA256 校验）。需要改动就新增一个迁移。
- 优先建 `mok_` 前缀的扩展表，用上游表的 ID 关联，不要 `ALTER` 上游的表。
- 不要往 `backend/ent/schema` 加实体。`ent/client.go`、`ent/mutation.go` 这类汇总型生成文件，会和上游每次 schema 变更冲突。fork 的表有两种做法：
  - 用原生 SQL，`*sql.DB` 可以直接注入；
  - 在 `backend/internal/mok/ent/` 单独生成一套 ent。这套 ent 和上游实体之间建不了 edge，用普通的 ID 字段关联。

### 4.4 修改上游行为

计费、网关转发这类逻辑都在上游最热的文件里，见第 8 节。改的时候只在上游函数里加一行调用，逻辑写进同一个包下的新文件 `xxx_mok.go`。同包可以直接访问未导出的成员。

### 4.5 依赖

尽量不往 `backend/go.mod` 加新依赖。必须加时，冲突以上游版本为准，再用 `go get` 补回 fork 的依赖，然后执行 `go mod tidy`。

## 5. 前端

### 5.1 入口

fork 代码放在 `frontend/src/mok/`：

```text
frontend/src/mok/
├── index.ts      # installMok(app)：fork 前端入口
├── i18n/         # fork 文案 zh.ts / en.ts，合并逻辑，mt() / mokKey()
├── api/          # fork 接口封装
├── accounts/     # 账号管理页的扩展（Claude 套餐列）
├── affiliate/    # 邀请返利的扩展（返利方式、阶梯返利）
└── __tests__/    # fork 自己的测试
```

`frontend/src/main.ts` 有 2 处接入。import 放在文件第一行，因为上游加 import 都加在 import 块的末尾，放第一行可以避开：

```ts
import { installMok } from './mok' // [mok] fork features, see FORK.md

// bootstrap() 中，紧跟在 await initI18n() 之后、app.use(router) 之前：
  await installMok(app) // [mok] fork features, see FORK.md
```

调用位置有两个要求：

- 必须在 `initI18n()` 之后，原因见 5.3。
- 必须在 `app.use(router)` 之前。路由器在 `app.use(router)` 时开始首次导航，fork 的路由如果注册晚了，直接打开 fork 页面的地址会匹配不到。

以后新增的 fork 前端功能都在 `installMok` 里接入，不用再改 `main.ts`。

**往上游页面里插组件**：在 `installMok` 里用 `app.component('MokXxx', defineAsyncComponent(...))` 注册成全局异步组件，再到 `src/mok/components.d.ts` 的 `GlobalComponents` 里声明类型。这样上游模板里只要加一行 `<MokXxx />`，不用在上游文件的 `<script>` 里加 import；import 区是上游经常改的地方，容易冲突。上游的单元测试不认识这个组件，Vue 会打印一条 resolve 警告，测试照常通过。

**往上游模板里要一个值**：组件塞不进属性里时，在 `installMok` 里用 `app.config.globalProperties.$mokXxx = ...` 注册一个全局函数，在 `components.d.ts` 的 `ComponentCustomProperties` 里声明类型，上游模板里只改那一个属性。写成 `($mokXxx ?? ((value) => value))(上游原值)`：上游自己的单元测试挂载页面时不会跑 `installMok`，这样写能退回上游原值，测试照常通过（Vue 会打印一条属性未定义的警告）。标记写在表达式里的注释中，例如 `/* [mok] ... */`。现有的例子是充值页的 `$mokQuickAmounts`。

### 5.2 路由

在 `installMok` 里用 `router.addRoute()` 注册，不改 `router/index.ts`。路由守卫照常生效：`meta.requiresAuth` 默认为 true，管理员页面另加 `meta.requiresAdmin: true`。页面组件自己在外层套 `<AppLayout>`，和上游页面一样。

`addRoute` 遇到同名路由时会先删掉旧的再添加，所以不改上游文件也能整体替换一个上游页面。代价是这个页面以后拿不到上游的更新，只在改动很大时才这样做。

### 5.3 文案（i18n）

不要往 `src/i18n/locales/` 里加 key。fork 的文案放在 `src/mok/i18n/zh.ts` 和 `en.ts`，全部挂在顶层 `mok` 下，两种语言的 key 要一一对应。

语言包是懒加载的：`loadLocaleMessages()` 用 `setLocaleMessage` 整体覆盖该语言的全部文案。所以 fork 的文案必须等语言包加载完再合并。`installMokI18n()` 已经处理好了：

1. 先对当前语言合并一次；
2. 再监听 locale，切换语言后重新合并。`setLocale()` 是先加载语言包、再切换 locale，所以监听触发时，新的语言包已经加载好了。

引用文案时有个坑：上游的 `src/i18n/__tests__/localeKeyCompleteness.spec.ts` 会扫描 `src/` 下所有 `.ts` / `.vue` 文件（连注释也扫），找出 `t('…')`、`$t('…')`、`i18n.t('…')`，以及 `titleKey` / `descriptionKey` / `keypath` 后面跟的字面量。凡是上游语言包里没有的 key 都会报错，而 `pnpm build` 会先跑这个测试。所以 fork 代码遵守这几条：

- 组件里用 `useMokI18n()` 返回的 `mt('claudePlan.column')`，它会读 `mok.claudePlan.column`；
- 需要完整 key 的地方（比如上游组件里的 `t`、路由 meta 的 `titleKey`）用 `mokKey('claudePlan.column')`，不要直接写 `'mok.xxx'` 字面量；
- 注释里也别写出上面那几种调用形式。

fork 自己的 key 由 `src/mok/__tests__/i18n.spec.ts` 检查：zh 和 en 的 key 一一对应、没有空值，所有 `mt('…')` / `mokKey('…')` 引用的 key 都存在。

**改写上游页面上的文案**：不改上游语言包，把新句子写在 fork 里，运行时用 `mergeLocaleMessage` 盖到上游的 key 上，需要时再换回原句。现有的例子是 `src/mok/i18n/affiliateUsageWording.ts` 和 `setAffiliateUsageWording()`。`i18n.spec.ts` 会检查被改写的 key 在上游语言包里还存在、占位符（如 `{rate}`）和上游一致；上游改了这些 key 的名字或占位符时，这个测试会失败。

### 5.4 侧边栏菜单

菜单写死在 `src/components/layout/AppSidebar.vue` 里，加菜单项需要接入：

- 用户端在 `finalizeNav()` 里，
- 管理端在 `adminNavItems` 的 `applyFeatureFlags(baseItems)` 处，

把菜单列表交给 fork 的函数，由它插入或去掉条目。

用户端这一处已经接入：`finalizeNav()` 把上游按功能开关筛过的列表交给 `mokFilterNavItems`（`src/mok/affiliate/access.ts`）。以后要在用户菜单里加条目或隐藏条目，改这个函数就行，不用再动 `AppSidebar.vue`。

这个文件上游改得比较多。接入位置是用上游过去一年的提交做合并模拟选出来的：import 放在 `vue-router` 和 `vue-i18n` 两行之间，逻辑放在 `finalizeNav()` 里，两处一年内都没有冲突。文件顶部的 `vue` import 那一行、以及 `const flagXxx = makeSidebarFlag(...)` 那一组常量，上游经常改或在旁边加行，不要把接入点放在它们旁边。

### 5.5 依赖

尽量不加 npm 依赖。必须加时：

1. `pnpm-lock.yaml` 冲突时，取上游的版本；
2. 手工合并 `package.json`；
3. 重新运行 `pnpm install`，生成新的锁文件。

CI 用 `--frozen-lockfile` 安装，锁文件必须提交。

## 6. 不要直接改的文件

| 文件 | 原因 | 替代做法 |
|---|---|---|
| `.gitignore` | 上游经常改 | 只在本机忽略的写进 `.git/info/exclude`；要提交被忽略的文件，用 `git add -f` |
| `backend/go.mod` 的 `module` 路径 | 会牵动所有 import | 保持 `github.com/Wei-Shaw/sub2api` |
| `backend/cmd/server/VERSION` | 上游每次发版都由机器人修改 | fork 的版本号通过 ldflags 注入，见第 9 节 |
| `README*.md`、`DEV_GUIDE.md` | 上游经常改 | fork 的说明写在本文件里 |
| 生成文件（`wire_gen.go`、`backend/ent/**`） | 重新生成时会被覆盖 | 改源头，再重新生成 |
| `internal/config/config.go`、`src/i18n/locales/**`、`src/types/index.ts` | 上游热点 | 见 4.2、5.3 |

上游 `.gitignore` 里有不少不带路径的规则，在任何层级都会生效，例如 `scripts`、`tests`、`build/`、`dist/`、`release/`、`tmp/`、`output/`。fork 的目录不要用这些名字。此外，`CLAUDE.md`、`.claude/`、`AGENTS.md`、根目录的 `docs/*` 和 `/plugins/` 也都被忽略了。提交前可以这样确认某个路径有没有被忽略：

```bash
git check-ignore -v <路径>
```

## 7. 同步上游

新克隆的仓库先配置一次：

```bash
git remote add upstream https://github.com/Wei-Shaw/sub2api.git
```

```bash
git config remote.upstream.fetch '+refs/heads/main:refs/remotes/upstream/main'
```

```bash
git config remote.upstream.tagOpt --no-tags
```

```bash
git config rerere.enabled true
```

- 只拉 `main`，不拉上游的 tag，免得把上游的 tag 推到 fork 上触发 `release.yml`。
- rerere 会记住冲突的解决方式，同一处冲突以后会自动按记下的方式解决。

日常同步用 merge，不要用 rebase，免得改写已经推送过的历史：

```bash
git fetch upstream
```

```bash
git merge upstream/main
```

### 冲突处理

| 文件 | 处理方式 |
|---|---|
| `backend/cmd/server/wire_gen.go` | 用 `git checkout --theirs` 取上游版本；修好 `wire.go` 的接入点后，在 `backend` 下运行 `go run github.com/google/wire/cmd/wire@v0.7.0 gen ./cmd/server` |
| `backend/ent/**` | fork 不改这里，正常不会冲突。万一冲突，取上游版本后运行 `go generate ./ent` |
| 带 `[mok]` 标记的接入行 | 取上游版本，再对照接入点清单把接入行加回去 |
| `go.mod`、`go.sum` | 取上游版本，用 `go get` 补回 fork 的依赖，再运行 `go mod tidy` |
| `pnpm-lock.yaml` | 取上游版本，手工合并 `package.json` 后运行 `pnpm install` |
| `backend/cmd/server/VERSION` | 一律取上游版本 |

merge 时 `--theirs` 指上游，`--ours` 指 fork。rebase 时两者正好相反，这也是不用 rebase 的原因之一。

### 同步后检查

1. 运行 `git grep -n "\[mok\]"`，对照接入点清单，确认接入点都还在。
2. 后端（在 `backend` 目录下）：

   ```bash
   go build ./...
   ```

   ```bash
   go test -tags=unit ./...
   ```

3. 前端（在 `frontend` 目录下）：

   ```bash
   pnpm install
   ```

   ```bash
   pnpm run typecheck
   ```

   ```bash
   pnpm run build
   ```

4. fork 的测试：

   ```bash
   go test -tags=unit ./internal/mok/
   ```

   ```bash
   npx vitest run src/mok
   ```

   第一条在 `backend` 下运行，第二条在 `frontend` 下运行。

Windows 上没有 make。重新生成 ent 代码在 `backend` 下运行 `go generate ./ent`；重新生成 wire 用 4.1 里的命令。

## 8. 上游热点文件

截至 2026-11-07，上游最近 90 天里改动最频繁的文件如下（括号内是提交次数），fork 尽量不碰：

- 后端：
  - `backend/internal/service/openai_gateway_forward.go`（62）
  - `backend/internal/handler/openai_gateway_handler.go`（59）
  - `backend/internal/service/openai_gateway_passthrough.go`（55）
  - `backend/internal/service/billing_service.go`（44）
  - `backend/cmd/server/wire_gen.go`（39）
  - `backend/internal/config/config.go`（39）
- 前端：
  - `frontend/src/i18n/locales/{zh,en}/admin/accounts.ts`（各 58）
  - `frontend/src/components/account/EditAccountModal.vue`（48）
  - `frontend/src/components/account/CreateAccountModal.vue`（41）
  - `frontend/src/types/index.ts`（40）

改动少、适合放接入点的文件：

- `frontend/src/main.ts`（0）
- `frontend/src/i18n/index.ts`（0）
- `backend/cmd/server/main.go`（1）
- `backend/internal/server/http.go`（1）
- `backend/cmd/server/wire.go`（7）

重新统计：

```bash
git log upstream/main --since="90 days ago" --name-only --pretty=format: | grep -v '^$' | sort | uniq -c | sort -rn | head -30
```

## 9. 发版

fork 的 Docker 镜像由 fork 自己的 `.github/workflows/mok-release.yml` 构建：

- 先跑 fork 的前后端测试，通过后构建 amd64 + arm64 双架构镜像，推到 `ghcr.io/mokself/sub2api`。
- 镜像推送成功后，再为这个 tag 发布一个 GitHub Release（标题是版本号，正文是 tag 说明、镜像名、更新命令和上一次发版以来的提交）。后台的检查更新读的就是这些 Release，见下面的「后台的版本徽章」。
- 上游的 `release.yml` 不用它。原因是它由 `v*` tag 触发，发版成功后还会往默认分支推一个修改 `backend/cmd/server/VERSION` 的提交，以后每次同步上游都会在这个文件上冲突。

### 发一个版本

在要发布的提交上打 tag 并推送。tag 格式是 `mok-v<上游版本>.<fork 序号>`：

```bash
git tag mok-v0.2.20.1
```

```bash
git push origin mok-v0.2.20.1
```

- 推送后会得到两个镜像标签：`0.2.20-mok.1` 和 `latest`。后台显示的版本号是 `0.2.20-mok.1`。
- 同一个上游版本上再发版就递增序号，比如 `mok-v0.2.20.2`；同步到上游 0.2.21 之后序号从 1 重新开始，即 `mok-v0.2.21.1`。
- 不要打 `v` 开头的 tag，那会触发上游的 `release.yml`。
- 想重新构建已有的 tag：进入 Actions → mok release image → Run workflow，在 "Use workflow from" 里选中那个 tag。

版本号由工作流通过构建参数 `VERSION` 传给 Dockerfile，再用 ldflags 注入程序，所以不需要修改 `VERSION` 文件。

### 第一次使用前（在 GitHub 网页上操作）

1. **启用 Actions。** GitHub 默认不运行 fork 里的工作流。打开仓库的 Actions 页，点 "I understand my workflows, go ahead and enable them"。
2. **停用两个上游工作流（建议）。** 启用后，上游的 `release.yml` 和 `cla.yml` 也会一起启用。在 Actions 页选中它们，点右上角 "…" → Disable workflow，不要删文件。上游的 CI 和 Security Scan 可以留着，每次推送都会帮你跑一遍测试。
3. **确认镜像能匿名拉取。** 2026-11-08 第一次构建（`mok-v0.2.20.1`）之后验证过：仓库是公开的，`ghcr.io/mokself/sub2api` 不登录就能拉取。如果以后把仓库或镜像包改成私有，就要在服务器上用一个有 `read:packages` 权限的 token 先执行 `docker login ghcr.io`。镜像包的可见性在 GitHub 个人主页 → Packages → sub2api → Package settings 里调整。

### 服务器上的部署

在部署目录的 `docker-compose.override.yml` 里，把镜像换成 fork 的：

```yaml
services:
  sub2api:
    image: ghcr.io/mokself/sub2api:latest
```

以后的更新和用上游镜像时一样：

```bash
docker compose pull
```

```bash
docker compose up -d
```

- 想固定版本、方便回滚，就把 `latest` 换成具体的标签，比如 `0.2.20-mok.1`。
- 更新一律走「推 tag → `docker compose pull`」这条路。上游的「在线更新」和「在线回退」会下载上游的程序，覆盖掉 fork 的功能，所以 fork 镜像里已经禁用了，见下一节。

### 后台的版本徽章

后台左上角的版本徽章会检查更新。上游查的是 Wei-Shaw/sub2api 的 Release；fork 镜像改为查 `mokself/sub2api` 的 Release，也就是上面发版时自动发布的那些。

- **判断依据**：版本号里带 `-mok.` 的是 fork 构建（发版工作流打出来的镜像都是）。fork 构建才走下面的逻辑；不带的（本地 `go run`、上游自己的测试）保持上游原样。
- **版本比较**：先比上游版本，再比 fork 序号，`0.2.21-mok.10` 比 `0.2.21-mok.9` 新；只有上游版本号的当作序号 0。
- **有新版本时**：徽章上出现提示点，下拉里显示「最新版本: v0.2.21-mok.5」，下面提示「在服务器上运行 `docker compose pull && docker compose up -d`」。没有「立即更新」按钮，也没有指向任何 GitHub 页面的链接（后端只把版本号传给前端，不传发布页地址和更新说明）。
- **不提示上游版本**：fork 构建不再查上游的 Release。升级前旧版本存进 Redis 的上游检查结果，fork 构建读到时会当作没有缓存、重新查 fork 的 Release，所以升级后也不会短暂显示上游的版本或链接。
- **回退**：下拉里的「版本回退」只显示提示：把 `docker-compose.yml` 里的镜像标签改成旧版本再重启。
- **接口**：`POST /api/v1/admin/system/update` 和 `/rollback`（指定版本时）、`GET /api/v1/admin/system/rollback-versions` 对 fork 构建一律拒绝，错误码 `MOK_ONLINE_UPDATE_UNAVAILABLE`，不会下载任何东西。
- **做法**：后端在 `backend/internal/service/update_service_mok.go`；fork 构建向前端报告的构建类型是 `source`，所以前端走上游现成的「源码构建」界面，只是把那两句提示换成了 Docker 的说法（`frontend/src/mok/i18n/upstreamOverrides.ts`）。前端没有改上游文件。
- **注意**：
  - `mok-v0.2.23.1` 之前的 tag 没有 Release。第一个带这项改动的版本发布后，检查更新才有东西可查；在那之前查不到 Release，徽章显示「已是最新版本」。
  - 检查结果在 Redis 里缓存 20 分钟，刚发版时可以点下拉右上角的刷新按钮立即重查。
  - 发版工作流仍然会发布 GitHub Release，检查更新要靠它；只是后台不再链接过去。
  - 仓库名写死在 `update_service_mok.go` 的 `mokGitHubRepo` 里，换仓库要改这里。仓库如果改成私有，未登录的 GitHub API 查不到 Release，徽章会一直显示「已是最新版本」。

## 10. 本地开发注意事项

- **前端依赖用 pnpm 9 安装。** 上游 CI 用的是 pnpm 9；更新版本的 pnpm 对 `pnpm.overrides` 的校验不同，`--frozen-lockfile` 会报错。本机 pnpm 版本更高时，在 `frontend` 下运行：

  ```bash
  npx -y pnpm@9 install --frozen-lockfile
  ```

  不要为了让安装通过去改 `pnpm-lock.yaml`。
- **`pnpm build` 会清空 `backend/internal/web/dist/`，包括其中被 git 跟踪的 `.keep`。** 只想检查能否构建时，把产物输出到别处：

  ```bash
  npx vite build --outDir <临时目录> --emptyOutDir
  ```

- **Windows 的 Docker Desktop 上跑集成测试**，testcontainers 的 Ryuk 清理容器可能起不来（报错 `reaper: ... unexpected container status "removing"`）。本地运行时先设置环境变量：

  ```bash
  TESTCONTAINERS_RYUK_DISABLED=true go test -tags=integration ./internal/mok/
  ```

- **不开 Docker 也能跑 fork 的集成测试。** 把 `MOK_TEST_POSTGRES_DSN` 设成一个本地 PostgreSQL 的连接串（`postgres://` URL 格式，用户要有建库权限），测试会在上面为每个用例建一个临时库、跑完全部迁移、结束后删掉：

  ```bash
  MOK_TEST_POSTGRES_DSN='postgres://postgres:postgres@127.0.0.1:5432/postgres?sslmode=disable' go test -tags=integration ./internal/mok/
  ```

- **上游自带会失败的单元测试。** 下面两个 `internal/service` 里的测试用纯上游代码跑也会失败，和 fork 无关。全量跑单元测试看到它们失败时不用排查，同步上游后再看是否已修复：
  - `TestOllamaProbeCallback_StaleLongDoesNotOverrideNewShort`：2026-11-09（`6b4b37db4`）、2026-11-11（`530c5e3a4`）、2026-11-18（`2af3f1e15`）和 2026-11-22（`328db26f4`，0.2.24）都会失败。2026-11-30（`f53641e53`，0.2.26）起时好时坏：纯上游代码单独跑 6 次失败 4 次，用 `-count=5` 在同一进程里连跑则每次都失败，fork 合并后的表现相同；2026-12-03（`874e1b337`，0.2.27）纯上游单独跑仍是 6 次失败 4 次；2026-12-09（`87d122ded`，0.2.28）纯上游单独跑 6 次失败 5 次；2026-12-20（`fd2cd2e02`，0.2.30）纯上游单独跑仍是 6 次失败 5 次；
  - `TestCommandCodeGatewayPassesThroughCatalogProtocols`：2026-11-11（`530c5e3a4`）起，全量跑时时好时坏，单独跑能通过。它用了全局的模型协议缓存，应该是和并行的其他测试互相影响；2026-11-18 那次纯上游跑通过、fork 跑失败，测试本身和 fork 代码无关；2026-11-22（0.2.24）全量跑又失败一次，单独跑通过。
- **上游自带时好时坏的前端测试**：`src/views/auth/__tests__/MCPOAuthAuthorizeView.spec.ts`（MCP 授权页，fork 不碰这个页面）2026-12-20 同步 0.2.30 后全量跑时失败了两个用例，单独跑这个文件 24 个全过，紧接着再全量跑一次也全过。看到它失败时，先单独跑一次再判断。
- **fork 的测试在不在 CI 里：**
  - 后端测试打了 `unit` / `integration` 构建标签，会跟着上游 CI 的 `make test-unit` / `make test-integration` 一起跑；
  - 前端的 CI 只跑根目录 `Makefile` 里列出的关键测试，fork 的前端测试不在其中，需要本地运行 `npx vitest run src/mok`。lint 和类型检查在 CI 里覆盖了 fork 代码。

## 11. 已实现的二创功能

### Claude 套餐列（2026-11-08）

在账号管理列表里新增「Claude 套餐」列，位于「平台/类型」之后，显示 Claude OAuth 账号的套餐档位。数据来自 `GET https://api.anthropic.com/api/oauth/profile` 返回的 `organization_type`、`rate_limit_tier`、`seat_tier`、`subscription_status`。

- **显示规则**：
  - 套餐名称按 `rate_limit_tier` 里的倍数决定：`max_20x` 显示为 Ultra，`max_5x` 显示为 Max，其他倍数显示为 `Max Nx`。没有倍数时按 `organization_type` 显示 Pro / Max / Team / Enterprise / Free。
  - 这套对应关系集中在 `frontend/src/mok/accounts/claudePlan.ts` 的 `MAX_MULTIPLIER_BADGES` 和 `ORGANIZATION_TYPE_BADGES` 里，要改名改这两处。
  - 悬停可以看到四个原始字段和更新时间。`subscription_status` 有值且不是 `active` / `trialing` 时，会额外用琥珀色显示状态。
- **哪些账号会获取**：只有平台为 anthropic、类型为 oauth 的账号；其他账号显示 `-`。授权里缺少 `user:profile` 权限的账号同样显示 `-`，悬停提示需要重新授权。
- **获取与缓存**：
  - 后端：
    - `backend/internal/service/claude_reset_credits_mok.go` 复用上游 `ClaudeResetCreditService` 的账号检查、令牌、代理和请求头去调用 profile 接口；
    - 结果存在 `mok_claude_plan_tiers` 表（迁移 `mok_001_claude_plan_tiers.sql`）。
  - 缓存策略：
    - 成功结果缓存 12 小时；
    - 失败后 10 分钟内不自动重试，并保留上次成功的套餐；
    - 全局最多同时发起 8 个 profile 请求。
  - 前端：
    - 列表加载后，把当前页的 Claude OAuth 账号按每批 20 个合并请求 `GET /api/v1/admin/mok/claude-plan-tiers?ids=…`；
    - 单元格上的刷新按钮会带 `refresh=true` 强制重新获取。
- **代码位置**：后端在 `backend/internal/mok/`，前端在 `frontend/src/mok/accounts/` 和 `frontend/src/mok/api/claudePlan.ts`。

### 阶梯返利（2026-11-09）

邀请返利原来是固定比例，现在邀请人的返利比例会随「累计推广额」提高。在后台「系统设置 → 功能开关 → 邀请返利」里，全局返利比例下方的「阶梯返利」卡片里配置，例如「累计推广额达到 $50,000 → 12%，达到 $100,000 → 15%」。

- **累计推广额**：邀请人本人加上名下所有直接被邀请人的累计充值。包括：
  - 已完成、未退款的在线支付订单：余额充值按到账金额、不含充值赠送，订阅按订单金额；有退款申请但还没退的仍然计入，已退款和部分退款的不计入；
  - 已使用的余额兑换码（不含支付订单自动生成的 `PAY-` 兑换码，避免重复计算）。

  管理员在后台直接加的余额不计入累计额，但这笔充值本身照常按当前档位返利。被邀请人的被邀请人不算在内。累计额每次从订单表和兑换码表实时汇总，不另外存表，所以上线前的历史充值和之后的退款都会自动反映出来。
- **计算规则**：
  - 判断档位用的累计额包含本笔充值；达到某一档后，这一笔整笔按该档比例返利。
  - 低于第一档时按「全局返利比例」。
  - 设了专属比例的邀请人继续用专属比例，不走阶梯。
  - 单人返利上限、返利有效期、冻结期照常生效。
  - 不配置任何档位时，行为和上游完全一样。
- **展示**：
  - 用户的邀请返利页：顶部「我的返利比例」和「使用说明」都显示当前档位的比例；下方新增阶梯进度卡片，显示累计推广额、离下一档还差多少和完整阶梯。设了专属比例的用户不显示这张卡片。
  - 管理端「邀请返利 → 记录」里的用户概览，也显示当前档位的比例。
- **存储与接口**：
  - 阶梯存在 `settings` 表的 `mok_affiliate_rebate_tiers` 键里（JSON 数组），不需要迁移。
  - 管理端：`GET` / `PUT /api/v1/admin/mok/affiliate-rebate-tiers`，最多 20 档，比例 0–100，门槛大于 0 且不能重复；`PUT` 会记入操作审计。
  - 用户端：`GET /api/v1/mok/affiliate/rebate-tiers`。
- **出错时**：查询累计额失败时，这笔返利会返回错误：在线支付订单会走上游原有的重试流程，不会按全局比例少返；只用于展示的地方查询失败时退回显示全局比例。
- **代码位置**：
  - 后端：计算在 `backend/internal/service/affiliate_service_mok.go`，累计额 SQL 在 `backend/internal/repository/affiliate_repo_mok.go`，接口在 `backend/internal/mok/affiliate_tiers_handler.go`。
  - 前端：组件在 `frontend/src/mok/affiliate/`，接口封装在 `frontend/src/mok/api/affiliateTiers.ts`。

### 消耗返利（2026-11-09；2026-11-12 改为每小时结算并增加明细）

返利方式可以在「充值返利」和「消耗返利」之间切换，在后台「系统设置 → 功能开关 → 邀请返利」的「返利方式」卡片里操作，切换前会弹窗确认。默认是充值返利，和上游一样。

- **充值返利**：被邀请人充值时按比例返利，即上游原有方式，叠加上面的阶梯返利。
- **消耗返利**：
  - 充值不再返利；每小时结算一次，按每个被邀请人上一个小时的**余额消耗**给邀请人返利。
  - 余额消耗 = `usage_logs` 里计费方式为余额（`billing_type = 0`）的 `actual_cost` 之和；订阅套餐内的用量不算。
  - 比例和充值返利一样按「专属比例 → 阶梯 → 全局比例」确定，阶梯仍按累计充值（推广额）定档，按结算时的档位计算。
  - 单人返利上限、返利有效期（从被邀请人绑定邀请关系时算起）、冻结期照常生效；返利额度记进上游的 `aff_quota` 等字段，和充值返利共用提现、转余额流程。
  - 某个小时结算时邀请返利功能是关闭的，这个小时会记为「已跳过」，不返利，之后再打开也不补。
- **结算时间**：
  - 结算时段是服务器时区（`TZ`）的整点小时。每个整点过 5 分钟后结算上一个小时；后台任务每分钟检查一次，启动 1 分钟后第一次检查。
  - 切换返利方式的那个小时不满一小时：从切换时刻到下一个整点，或从整点到切换时刻。
  - 服务停机期间漏掉的小时会在恢复后补结算；每次检查最多处理 744 个小时（31 天），更多的积压在后面几次检查里接着补。
  - 多实例部署时用 Redis 锁（`mok:affiliate_usage_rebate`）保证同一时间只有一个实例在结算。
- **切换的边界**：
  - 切到消耗返利时记下切换时刻（`mok_affiliate_usage_rebate_since`），只结算这之后的消耗。
  - 切回充值返利时记下结束时刻（`mok_affiliate_usage_rebate_until`），结束之前的消耗照常在下一次结算时结算完，之后的不再结算。
  - 再次切到消耗返利时，起点重新记为新的切换时刻，结束时刻清空。切回充值返利后，如果没等最后一个时段结算完（最长约 1 小时 5 分钟）就又切到消耗返利，那段还没结算的消耗不会再结算。
- **不会重复返利**：每个「被邀请人 + 时段」只结算一次。结算记录和返利额度在同一个事务里写入，中途失败会整体回滚，下次重试。
- **明细和展示**：
  - 管理端「返利方式」卡片：当前方式、起止时刻、已结算到的时刻，最近 14 天按天汇总（被邀请人数、消耗额、返利额）。点「查看明细」打开全部结算记录：时段、邀请人、被邀请人、消耗、比例、返利，可以按邮箱或用户名搜索。
  - 用户的邀请返利页：多一张「消耗返利」卡片，显示最近一笔，并能打开自己的明细；被邀请人显示完整邮箱（见「已邀请用户显示完整邮箱」）。消耗返利模式下这张卡片一直显示；切回充值返利后，有过记录的用户仍然能看到。
  - 用户的邀请返利页上，「我的返利比例」下的说明和「使用说明」第 2 条改为讲消耗返利；阶梯进度卡片里加一句说明。
  - 上游管理端的「返利记录」里，每条消耗返利也各占一行（订单相关的列显示 `-`）。
- **存储与接口**：
  - 方式和起止时刻存在 `settings` 表的 `mok_affiliate_rebate_mode`（`recharge` / `usage`）、`mok_affiliate_usage_rebate_since`、`mok_affiliate_usage_rebate_until` 三个键里。
  - 结算明细在 `mok_affiliate_usage_rebate_items` 表（每个被邀请人每个时段一行），时段汇总在 `mok_affiliate_usage_rebate_periods` 表。迁移 `mok_003_affiliate_usage_rebate_periods.sql` 建这两张表，并把 `mok_002` 时期按天结算的记录搬过来，一天作为一个时段。
  - `mok_002` 的两张表：`mok_affiliate_usage_rebate_days` 在 `mok_003` 里删除；`mok_affiliate_usage_rebates` 保留，里面只留「升级时某一天结算到一半」的记录，正常情况下是空的。按小时结算时会跳过这些被邀请人的那一天，避免再返一次。
  - 管理端：
    - `GET` / `PUT /api/v1/admin/mok/affiliate-rebate-mode`，`PUT` 的请求体是 `{"mode": "usage"}`，会记入操作审计；
    - `GET /api/v1/admin/mok/affiliate-usage-rebates`，参数 `page`、`page_size`（最大 100）、`search`。
  - 用户端：
    - `GET /api/v1/mok/affiliate/usage-rebates`，参数 `page`、`page_size`，只返回自己作为邀请人的记录；
    - `GET /api/v1/mok/affiliate/rebate-tiers` 多返回一个 `rebate_mode` 字段。
- **升级注意**：
  - 从按天结算的版本（`0.2.20-mok.2`、`0.2.21-mok.1`）升级时，`mok_003` 在启动时自动执行。按小时结算从最后一个已结算的日子结束处接着算，升级当天已经过去的小时会在启动后一次补齐。
  - 升级后不要回滚到按天结算的旧镜像：旧版本找不到被删掉的 `mok_affiliate_usage_rebate_days` 表，消耗返利会停止结算并在日志里报错。这样设计是为了回滚后不会把已经按小时结算过的日子再按天返一次。
- **代码位置**：
  - 后端：结算逻辑在 `backend/internal/service/affiliate_usage_rebate_mok.go`，SQL 在 `backend/internal/repository/affiliate_usage_rebate_repo_mok.go`，接口在 `backend/internal/mok/affiliate_mode_handler.go`。
  - 前端：`frontend/src/mok/affiliate/` 下的 `AffiliateRebateModeSettings.vue`（管理端卡片）、`AffiliateUsageRebateRecords.vue`（两端共用的明细弹窗）、`AffiliateUserPanel.vue`（用户端卡片）；接口封装在 `frontend/src/mok/api/affiliateMode.ts` 和 `affiliateUsageRebates.ts`；页面文案改写在 `frontend/src/mok/i18n/affiliateUsageWording.ts`。

### 4 位邀请码（2026-11-12）

系统生成的邀请码（邀请返利页上的那串码）从 12 位改成 4 位，方便口头告诉别人或手动输入。

- **生成规则**：字符集不变，仍是 `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`（没有容易看错的 I、O、0、1），4 位一共约 105 万个码。新注册用户和管理员「重置」出来的邀请码都是 4 位。管理员手动设置的专属邀请码不受影响，仍然可以是 4–32 位。
- **已有用户**：迁移 `mok_004_affiliate_codes_4_chars.sql` 在升级后第一次启动时执行，把系统生成的旧码全部换成随机的 4 位码，互不重复。下面两种不动：
  - 管理员手动设置过的专属邀请码；
  - 本来就是 4 位的码。
- **影响**：
  - 换码之后，之前发出去的旧邀请码和旧邀请链接全部失效，需要用户重新分享新的。
  - 邀请关系（谁邀请了谁）按用户 ID 记录，不受影响，已有的返利照常。
  - 访客浏览器里记住的旧邀请码，注册时绑定不上邀请人，注册本身不受影响。
- **容量**：码用得越多，生成新码时撞上已有码的机会越大，系统会重试最多 12 次。用户数在十几万以内基本不会重试失败；到几十万以上应该把长度调大。迁移时如果用户数超过可用的码数，多出来的用户保留旧码。
- **同步上游时**：`affiliate_repo.go` 里那一行如果冲突，保留 4。`backend/internal/repository/affiliate_code_mok_test.go` 会在生成的码不是 4 位时失败，也会在上游把绑定校验的最小长度调到 4 以上时失败。
- **代码位置**：上游文件 `backend/internal/repository/affiliate_repo.go` 的一行常量；迁移 `backend/migrations/mok_004_affiliate_codes_4_chars.sql`；测试 `backend/internal/repository/affiliate_code_mok_test.go` 和 `backend/internal/mok/affiliate_codes_integration_test.go`。

### 邀请返利只对部分用户开启（2026-11-13）

上游的邀请返利只有「全部开启」和「全部关闭」。现在多了一个中间状态：总开关开着，但只对管理员指定的用户开启。

- **怎么用**：
  1. 在「用户管理」里编辑用户，弹窗底部有「邀请返利」开关，点一下立即生效，不用点「更新」。
  2. 在「系统设置 → 功能开关 → 邀请返利 → 开启范围」里选「仅指定用户」。卡片上会列出已经开启的用户，也可以在这里逐个关闭。
  - 开启范围默认是「全部用户」，和上游一样；这时每个用户的开关不起作用，可以先把人选好再切换范围。
  - 总开关关闭时，对所有人都关闭，和上游一样。
- **对已开启的用户**：一切照常，能看到邀请返利页，邀请码有效，能拿充值返利或消耗返利。
- **对没开启的用户**（范围是「仅指定用户」时）：
  - 侧边栏没有「邀请返利」入口；直接打开页面地址会看到「暂未对你的账号开启」的提示。
  - 别人填他的邀请码注册：注册照常成功，但不绑定邀请关系，和填了无效邀请码一样。
  - 他以前已经邀请到的人之后充值或消耗，不给他返利；重新对他开启后，从那之后的充值和消耗恢复返利，关闭期间的不补。
  - 已有的返利额度不受影响，仍然可以转入余额。还有返利额度（含冻结中的）没转走的用户，入口会保留，转完之后入口消失。
- **按邀请人判断**：返利给谁、邀请码是谁的，就看谁有没有被开启。被邀请人自己有没有开启，不影响邀请人拿返利。
- **存储与接口**：
  - 范围存在 `settings` 表的 `mok_affiliate_scope` 键里（`all` / `selected`）；被开启的用户在 `mok_affiliate_selected_users` 表里，迁移是 `mok_005_affiliate_selected_users.sql`。
  - 管理端：
    - `GET` / `PUT /api/v1/admin/mok/affiliate-scope`，`PUT` 的请求体是 `{"scope": "selected"}`；
    - `GET /api/v1/admin/mok/affiliate-users`，已开启的用户，参数 `page`、`page_size`；
    - `GET` / `PUT /api/v1/admin/mok/affiliate-users/:user_id`，`PUT` 的请求体是 `{"selected": true}`。
    - 两个 `PUT` 都会记入操作审计。
  - 用户端：`GET /api/v1/mok/affiliate/access` 返回 `allowed`（是否对自己开启）和 `has_quota`（没开启但还有返利额度）；`GET /api/v1/mok/affiliate/rebate-tiers` 多返回一个 `allowed` 字段。
- **前端的入口判断**：`src/mok/affiliate/access.ts` 在用户登录后请求一次 `access` 接口，结果按用户缓存在浏览器的 `localStorage` 里（键 `mok_affiliate_access`），所以刷新页面时入口不会闪一下。管理员改了某个用户的开关之后，那个用户下次刷新页面或打开邀请返利页时入口才会更新。接口请求失败且没有缓存时，入口照常显示，页面里的提示仍然准确。
- **代码位置**：
  - 后端：判断逻辑在 `backend/internal/service/affiliate_scope_mok.go`，SQL 在 `backend/internal/repository/affiliate_scope_repo_mok.go`，接口在 `backend/internal/mok/affiliate_scope_handler.go`。充值返利通过原有的 `mokTieredRebateRatePercent` 接入点生效，消耗返利在 `affiliate_usage_rebate_mok.go` 的结算里跳过范围外的邀请人。
  - 前端：`frontend/src/mok/affiliate/` 下的 `AffiliateScopeSettings.vue`（设置页卡片）、`UserAffiliateSwitch.vue`（用户编辑弹窗里的开关）、`access.ts`（侧边栏入口）、`AffiliateUserPanel.vue`（用户页提示）；接口封装在 `frontend/src/mok/api/affiliateScope.ts`。

### 已邀请用户显示完整邮箱（2026-11-17）

上游在用户的邀请返利页上把「已邀请用户」表格里的邮箱打码（如 `a***@g***.com`）。现在改为显示完整邮箱；用户名上游本来就不打码，没设用户名的显示 `-`。同一页「消耗返利明细」里的被邀请人邮箱也一样完整显示。

- 只影响邀请人看自己邀请的用户；管理端本来就显示完整邮箱。
- 改动是上游 `backend/internal/service/affiliate_service.go` 的 `listInvitees` 里一行：`maskEmail(...)` 换成 fork 的 `mokInviteeEmail(...)`（在 `affiliate_service_mok.go`，原样返回邮箱）。上游的 `maskEmail` 函数和它的测试原样保留，fork 用 `var _ = maskEmail` 引用一次，避免 lint 报「未使用」。
- 想恢复打码：把 `mokInviteeEmail` 改成 `return maskEmail(email)` 即可，两处列表一起恢复。

### 短信通知（2026-11-18）

上游的通知只发邮件。现在加了一个短信通道，用腾讯云短信发送。短信和邮件相互独立：邮件只发给通知邮箱，短信只发给手机号。用户只绑手机号就只收短信，只加邮箱就只收邮件，两样都有就都收。

- **哪些通知发短信**：
  - **余额不足提醒**：发到用户绑定的手机号。触发点和邮件相同（余额第一次降到阈值以下），沿用上游的总开关、用户自己的开关和阈值。每人每天最多一条。
  - **订阅到期提醒**：发到用户绑定的手机号，到期前 7、3、1 天各一条。由 fork 自己的后台任务发送，每 10 分钟检查一次。开关在短信设置里，和上游的「启用订阅到期提醒」（邮件）互不影响，也不需要配置 SMTP。
  - **运维告警**：在告警规则触发、产生新的告警事件时发送。遵守告警静默设置。和规则上的「邮件通知」开关无关。
    - 设置在「运维监控 → 设置」弹窗里，邮件的「预警配置」下面的「短信告警」：开关、预警接收手机号（最多 10 个）、最低级别（和邮件一样：全部、严重、警告、信息；P0 算严重，P1 算警告，其余算信息）。没有手机号时开关自动关闭，和上游的告警邮件一样。
    - 跟着弹窗底部的「保存」一起保存：上游的 `saveAllSettings()` 先调用 `mokSaveOpsAlertSms()`，短信部分保存失败时弹窗报错、不关闭，上游的设置也不保存。
  - **账号限额告警**：触发规则和邮件相同：账号里设的告警阈值，并且要打开上游的「账号限额通知」总开关。每个账号的每种限额每天最多一条。
    - 接收手机号在「邮件与短信」标签页的「账号限额通知」卡片里，「通知邮箱」下面的「通知手机号」，和邮箱一样每个号码有自己的开关；总开关关着时不显示。
    - 跟着页面右下角的「保存设置」一起保存：上游的 `saveSettings()` 在自己的设置保存成功后调用 `mokSaveAccountQuotaSms()`；号码不对或保存失败时页面报错，不提示「设置保存成功」。
  - **不发短信**：充值成功、订阅购买成功，以及风控的三种通知（违规警告、账号停用、网络安全政策通知）。
- **用户绑定手机号**：在个人资料 →「余额不足提醒」卡片 →「通知邮箱」下面的「短信提醒」里操作。
  - 只能绑一个中国大陆手机号（+86），用短信验证码绑定，绑定后可以暂停或解绑。
  - 管理员关掉了上游的余额不足提醒时，余额卡片不显示；个人资料页会单独显示一张「短信提醒」卡片，只讲订阅到期提醒。
  - 管理员没配置好短信（没启用、没填验证码模板，或者余额不足和订阅到期两种提醒都没开）时，用户看不到这部分。
  - 验证码：6 位，5 分钟有效，60 秒内不能重发；每人每天最多 5 条，每个号码每天也最多 5 条；猜错 5 次作废。
- **管理员设置**：在系统设置 →「邮件与短信」标签页最下面的「短信通知」卡片里。卡片用自己的「保存短信设置」按钮保存，页面右下角的「保存设置」不管这张卡片。管理员接收告警的手机号不在这里，见上面运维告警和账号限额告警两条。
  - 这个标签页上游叫「邮件设置」，因为放了短信卡片，fork 把名字改成「邮件与短信」（英文 Email & SMS）。改名只是运行时覆盖上游文案 `admin.settings.tabs.email`，写在 `frontend/src/mok/i18n/upstreamOverrides.ts` 里，没改上游的语言包。
  - 腾讯云配置：SecretId、SecretKey、SDK AppID、短信签名、地域。SecretKey 保存后不再返回给页面，留空表示不修改。
  - 五个模板 ID：验证码、余额不足、订阅到期、运维告警、账号限额。每个都附有建议模板文字和变量顺序。余额不足和订阅到期在这里各有一个开关；运维告警和账号限额告警只在这里填模板 ID，开关和手机号在各自的地方。
  - 每天上限：默认 10，0 为不限。用户通知按每个用户计，管理员告警按每个号码计；验证码和测试短信不计入。
  - 「仅记录不发送」：只写发送记录，不真正发出。不填腾讯云配置也能走通全流程，验证码会显示在发送记录里。
  - 「发送测试短信」：用已保存的设置，把所选模板填上示例值，发到指定号码。没启用短信通知也能测。
  - 「发送记录」：最近 90 天的短信，可以按手机号或用户邮箱搜索；失败的会显示腾讯云返回的错误码。
- **模板变量**：顺序固定，模板里的变量个数必须一致，否则腾讯云返回 `TemplateParamSetNotMatchApprovedTemplate`。每个变量最多 20 个字，超出部分发送前会截掉。
  - 验证码：验证码、有效分钟数。
  - 余额不足：当前余额、提醒阈值。
  - 订阅到期：订阅名称、到期时间、剩余天数。
  - 运维告警：规则名称、级别、当前值、阈值。
  - 账号限额：账号名称、限额类型、剩余额度、额度上限。
  - 模板要先在腾讯云短信控制台申请并通过审核。建议模板的原文在 `frontend/src/mok/sms/sms.ts` 的 `smsSuggestedTemplates` 里。
- **防重复和上限**：
  - 每条短信在调用腾讯云之前，先在 `mok_sms_logs` 写一行。带去重键的通知对同一个号码只发一次，多实例部署也不会重复。去重键：余额不足按用户和日期，订阅到期按订阅和剩余天数，运维告警按告警事件，账号限额按账号、限额种类和日期。
  - 超出每天上限的记为「超出每天上限」，之后不会补发。
  - 发送失败不重试，也不计入上限。
- **存储与接口**：
  - 配置分三个 `settings` 键（都是 JSON）：`mok_sms_config`（短信卡片）、`mok_sms_ops_alert`（运维告警的开关、手机号、最低级别）、`mok_sms_account_quota`（账号限额告警的手机号）。2026-11-18 第一版把两种管理员告警共用的手机号存在 `mok_sms_config` 的 `admin_phones` 里；两个新键还没保存过时，从这些旧字段读出来，保存短信卡片前先写进新键，所以升级不会丢号码。表有 `mok_sms_phones`（绑定的手机号）、`mok_sms_codes`（待验证的验证码，只存哈希）、`mok_sms_logs`（发送记录，保留 90 天），迁移是 `mok_006_sms.sql`。
  - 管理端：
    - `GET` / `PUT /api/v1/admin/mok/sms/config`；
    - `GET` / `PUT /api/v1/admin/mok/sms/ops-alert`，请求体 `{"enabled": true, "phones": ["..."], "min_level": "warning"}`；
    - `GET` / `PUT /api/v1/admin/mok/sms/account-quota`，请求体 `{"phones": [{"phone": "...", "disabled": false}]}`；
    - 这两个接口的返回还带 `ready`：短信卡片是否已经启用、并填了对应的模板 ID，页面据此提示「短信还不能发出」。
    - `POST /api/v1/admin/mok/sms/test`，请求体 `{"phone": "...", "event": "balance_low"}`；
    - `GET /api/v1/admin/mok/sms/logs`，参数 `page`、`page_size`、`search`。
  - 用户端：
    - `GET /api/v1/mok/sms/phone`：查看绑定状态，以及短信是否可用；
    - `POST /api/v1/mok/sms/phone/code`，请求体 `{"phone": "..."}`：发送验证码；
    - `POST /api/v1/mok/sms/phone`，请求体 `{"phone": "...", "code": "..."}`：绑定；
    - `PUT /api/v1/mok/sms/phone`，请求体 `{"enabled": false}`：暂停或恢复；
    - `DELETE /api/v1/mok/sms/phone`：解绑。
  - 调用腾讯云用的是上游已经依赖的 `tencentcloud-sdk-go/tencentcloud/common`，通过通用客户端调用 `SendSms`（2021-01-11 版），没有新增 Go 依赖。
- **代码位置**：
  - 后端：
    - 上游 service 包里的接入函数在 `backend/internal/service/sms_notify_mok.go`。它定义了 `MokSMSNotifier` 接口，fork 模块启动时用 `MokSetSMSNotifier` 装上实现。
    - 短信服务在 `backend/internal/mok/` 下：`sms_service.go`（发送、绑定、订阅到期任务）、`sms_config.go`、`sms_store.go`、`sms_tencent.go`、`sms_handler.go`。
  - 前端：`frontend/src/mok/sms/` 下的 `SmsSettings.vue`、`SmsLogs.vue`、`SmsNotifyPhone.vue`、`OpsAlertSms.vue`（运维监控设置里的短信告警）、`AccountQuotaSmsPhones.vue`（账号限额卡片里的通知手机号）、`adminAlerts.ts`（这两处的状态和给上游保存函数调用的 `mokSaveOpsAlertSms` / `mokSaveAccountQuotaSms`）和 `sms.ts`；接口封装在 `frontend/src/mok/api/sms.ts`。
- **接入点的合并模拟**：用上游过去一年的提交回放。
  - `balance_notify_service.go` 的两处、`ops_alert_evaluator_service.go`、`ProfileBalanceNotifyCard.vue`、`SettingsView.vue` 的接入点都能干净合并。唯一的例外是 `CheckAccountQuotaAfterIncrement` 开头那处：2026-04 上游修改这个函数签名的那次提交会冲突一次。
  - 实际同步时的冲突：2026-12-09 同步 0.2.28 时，上游给 `dispatchBalanceLowEmail` 加了 `deductionKey` 参数，紧挨在签名下面的 `mokSendBalanceLowSMS` 那一行冲突。按「取上游版本，再把接入行加回去」处理即可：签名用上游的，下一行仍是 `s.mokSendBalanceLowSMS(ctx, user, newBalance, threshold)`。接入点放在函数第一行的，上游一改签名就会这样冲突一次。
  - 同一次更新里，上游的余额不足邮件改为按扣费去重（同一天余额回升后再次跌破阈值会再发一封）；短信仍按用户和日期去重，每人每天最多一条。
  - `ProfileView.vue` 在 2026-04 上游重做个人资料页时会冲突两次，接入点放在这个文件的任何位置都避不开。
  - 2026-11-20 把管理员告警移出短信卡片时新加的接入点：`OpsSettingsDialog.vue` 的三处、`SettingsView.vue` 的三处，回放上游一年的提交都没有冲突。保存函数里的调用用的是普通 import，没用 `await import(...)`：上游的运维设置测试点了保存后马上检查上游接口有没有被调用，动态 import 多等的那一下会让它失败。

### 充值快捷金额（2026-11-19）

上游充值页上的快捷金额按钮是写死的：10、20、50、100、200、500、1000、2000、5000。现在可以在后台改。

- **怎么用**：系统设置 → 支付设置，「充值优惠阶梯」上方的「充值快捷金额」卡片（打开支付后才显示）。卡片单独保存，页面右下角的「保存设置」不管这张卡片。
  - 填一串金额，用逗号或空格分隔，例如 `30, 50, 100, 200, 500`。最多 12 个，每个大于 0、不超过 1000000、最多两位小数；保存后去重、按从小到大排列。
  - 卡片上有预览。清空后保存，或点「恢复默认」，就回到上游的 9 档。
- **和上游功能的关系**：超出支付方式单笔最低、最高金额的按钮照样隐藏；充值优惠阶梯的价签照常显示在对应按钮上；自定义金额输入框不受影响。
- **用户这边**：充值页第一次渲染时请求一次列表，结果缓存在浏览器的 `localStorage` 里（键 `mok_payment_quick_amounts`），所以再打开页面不会先闪一下默认按钮。管理员改了之后，用户刷新页面就能看到。
- **存储与接口**：
  - 存在 `settings` 表的 `mok_payment_quick_amounts` 键里（JSON 数组），没有新的迁移。
  - `GET` / `PUT /api/v1/admin/mok/payment/quick-amounts`，`PUT` 的请求体是 `{"amounts": [30, 50, 100]}`，`[]` 表示恢复默认；用户端 `GET /api/v1/mok/payment/quick-amounts`。
- **代码位置**：后端 `backend/internal/mok/payment_quick_amounts.go`；前端 `frontend/src/mok/payment/` 下的 `quickAmounts.ts`（全局函数 `$mokQuickAmounts`、解析、缓存）和 `PaymentQuickAmounts.vue`（设置卡片），接口封装在 `frontend/src/mok/api/paymentQuickAmounts.ts`。
- **接入点的合并模拟**：用上游过去一年的提交回放。`PaymentView.vue` 那一行在 2026-04 上游两次重做支付页时会冲突，之后的 40 次提交都能干净合并；`SettingsView.vue` 的接入点没有冲突。
