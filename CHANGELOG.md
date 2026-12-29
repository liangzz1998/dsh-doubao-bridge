# Changelog

## 0.7.4 — 2026-12-29

- 清理 sendToConversation 合并后冗余的外层兜底（submit({steer:true}) 已自带确认清空 / 发送键兜底 / reload 抛错）；删除不再使用的 composerDraftLength()。行为不变，只是少一层重复检查和 1.5s 等待。

## 0.7.3 — 2026-12-29（合并 PR #3 by @BBleae）

### 修复（适配 2026-11 新版豆包客户端）

- **图生图报「没找到豆包的文件上传入口」**：新版页面上没有常驻的 `input[type=file]`，上传入口改成了输入框左边「+」菜单里的「上传文件或图片」，
  点了才临时挂出文件框。现在先点开菜单再上传，用 `Page.setInterceptFileChooserDialog` 拦下系统文件框（拦不下、页面上又没有现成的文件框时直接报错，不去点菜单，免得弹出系统对话框把流程卡住）；菜单项只在弹出的菜单层里找，
  全页兜底只认一模一样的「上传文件或图片」，不会点到侧边栏里的对话。
- 上传前关掉右侧工作台的页签（最多 3 个）并收起工作台（开着时参考图会被它接走，进不了聊天输入框）；上传后核对缩略图真的挂进了输入框，旧版客户端没有这个标记时照旧版的做法。
- **回车没发出去时不再干等三分钟**：发完核对输入框清空了没有，没清空就点发送键（可点时才点，最多两次、中间隔 5 秒），带参考图时多等一会儿；
  还是不行就重载页面清掉草稿，给出一句明确的报错。读不到输入框（不在聊天页）不算发出去，同样重载并报错。
- 页面被别的窗口挡住时仍按有焦点处理（`Emulation.setFocusEmulationEnabled`）；上一条生成还没完时先停掉它；输入框里留着上一次没发出去的附件时先重载页面清掉。
  不再调用 `Page.bringToFront`，不抢用户桌面的焦点。
- 生成图地址：同时看 `src`、`srcset`、`currentSrc`，只认带 `~tplv-` 模板的可下载地址；缩略图太小时试一次去掉模板的原图地址。
- **报错不再附带页面文字**：以前超时、失败的报错会带上 `document.body` 最后几百字，那里常是侧边栏，也就是用户自己的豆包对话标题，
  会原样进 agent 的上下文。判断「生成完成 / 生成失败 / 额度用完」只看这次发送之后新出现的消息，并去掉自己的提示词（不然上一次的拒画、提示词里的字都会被误当成结果）；批量的「额度用完」只认豆包报出的「额度不足 / 次数已用完」。

## 0.7.2 — 2026-12-29

- GitHub 仓库更名：`dsh-doubao-painter` → `dsh-doubao-bridge`（包名 / 目录暂仍为 `dsh-doubao-painter`）
- README / package.json 定位更新为「生图 + 双向桥」；GitHub description / topics 更新
- 补记 f2e10c9（2026-12-28）：DSH → 豆包消息默认 Ctrl+Enter「引导」（steer），900ms 后草稿仍在则普通 Enter 兜底；生图流程保持普通 Enter

## 0.7.1 — 2026-12-24

- 约定（用户确认）：豆包↔DSH 经桥互发消息**默认 steer**；steer 不可用（空闲 / 回合收尾 / `session/steer-unavailable`）自动退回 queue
- `POST /send`：不传 mode 就是 steer；steer 失败自动 `queue` 重试一次（响应含 `requestedMode` / `mode` / `fellBack`）
- `POST /share/send` 投到 DSH 会话：按目标 `running` 选 steer / queue，steer 失败退回 queue（`deliveredMode`）
- dsh-bridge.ps1（豆包侧，豆包改）：send 默认 steer，`-Queue` 显式排队，steer 类错误自动 queue 重试；SKILL.md 同步
- 插件不生成 dsh-bridge.ps1（无模板），重载不会覆盖线上脚本

## 0.7.0 — 2026-12-24

### 新增

- `/send` 支持 `mode: 'steer' | 'queue'`（缺省 queue）：steer 走 `agent.steer()` 插进下一步，不等当前回合结束
  - `dsh-bridge.ps1 send ... -Steer`
- `/send` 支持 `images: ["C:\\path\\a.png", ...]` 图片附件（本地路径 → base64 → `{type:'image', mediaType, data, name}`）
  - `dsh-bridge.ps1 send ... -Images "a.png","b.jpg"`
- `/share/*` 授权共享：`preview`（取 excerpt + shareId）→ `approve`（用户确认后）→ `send`（发给豆包对话或 DSH 会话）
  - 账本 `~/.dsh/doubao-bridge/shares.json`，15 分钟过期；未 approve 的 send 403；发送后删 excerpt 留 digest
  - 只取 user/assistant 的 text 块，不带 reasoning / 工具调用；可指定 fromSeq/toSeq
- `/shares` 查看授权账本

## 0.6.0 — 2026-12-20

### 新增：双向桥（豆包 ↔ DSH）

- 新增 `lib/bridge-server.mjs`：本地 HTTP 桥，只绑 `127.0.0.1:47890`，token 在 `~/.dsh/doubao-bridge/token.txt`。
  - `GET /sessions` 用 `ctx.sessionController.list` + `sessionQuery.readTitle` 列 DSH 会话（标题/sessionId/running/cwd）
  - `POST /send` 用 `ctx.sessionController.prompt()` 往任意 DSH 会话投消息（会唤醒那个 agent）
  - `POST /bind` / `GET /bindings` 绑定表；`GET /state` / `GET /tail` 看会话状态与最后几条事件
  - `bridgeRequireBinding`（默认 false）可将「只有绑定过的会话才收豆包主动消息」打开
- 新增工具 `doubao_conversations`（列豆包全部对话：id + 标题）与 `doubao_send`（按 id 或标题片段给指定豆包对话发消息）
- 新增豆包侧脚本 `~/.dsh/doubao-bridge/dsh-bridge.ps1`（list / send / tail / bind / health）与豆包技能
  `dsh-bridge`（写进 `%LOCALAPPDATA%\Doubao\User Data\Default\.doubao\agent_mode\workspace\.skills\dsh-bridge\SKILL.md`）
- 新增 `tools/send.mjs`（`--list` / `--id` / `--match`）
- 实测：DSH → 豆包 OK（豆包收到并回复）；豆包 → DSH OK（`POST /send` 后目标会话被唤醒并回复）
- ⚠️ 已知限制：豆包 2.40.20 的普通对话里不能执行 PowerShell（2.33.5 时可以），
  豆包侧「自己跑脚本调桥」还需要她那边有本地执行能力；目前可由用户手动跑脚本

## 0.5.1 — 2026-10-31

### 修复

- **冷启动后第一张图偶尔拿到上一张旧图**：豆包刚被拉起、或插件刚 `Page.navigate` 跳回固定会话时，
  历史消息是异步渲染进 DOM 的。原来的基线（`beforeKeys`）抓得太早，之后才渲染出来的旧图会被
  误判成「这次的新图」。
  - 新增 `waitForImagesStable()`：抓基线前先等页面上的生成图数量稳定下来（连续 1.2s 不变）。
  - 提交后再采样一次基线，把「发送之后才渲染出来的历史图」一并计入，避免误伤本次结果。
  - `generateBatch` 每一张投递前同样先等图片数量稳定。
- 实测：杀掉豆包冷启动 → 第一张图即为本次 prompt（0.5.0 下这一步会抓到 10-28 的旧图）。

### 文档

- README 新增「让豆包常驻调试端口（推荐）」：改一次快捷方式（`TargetPath` 指向
  `D:\Doubao\app\Doubao.exe`，`Arguments` 加 `--remote-debugging-port=9225`），
  以后不用每次退出豆包。
- 排障表补充「冷启动拿到旧图」一条。

## 0.5.0 — 2026-10-28

- 批量出图：一次投 2~6 条 prompt，同一对话排队跑，跑完归档一次。
- 默认单会话复用（记住 conversation id，直接跳回，不再每次点新对话）。
- `projectName` 改为可选项，默认不归档。
- 摸清豆包本地 112 个技能，`tools/video.mjs`、`tools/skill.mjs` 直接调脚本不走 UI。
- AI 抠图（u2netp）。

## 0.4.0 — 2026-10-27

- 出图改走普通对话（约 30 秒一张，原来项目工作台要 1~2 分钟）。
- 出图后自动归档进「DSH 和豆包的秘密画室」项目（可关闭）。
- 新增 `tools/video.mjs`：下 B站/YouTube/TikTok 视频并转 mp3。
- 新增 `tools/skill.mjs`：把豆包本地技能脚本挂出来直接跑。
- 修复 webp 扩展名、新对话切换、归档重试。
