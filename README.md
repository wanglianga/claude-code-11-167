# 建设企业合同条款协商平台

面向建设工程合同的多角色条款协商与文书交换系统：采购经办起草、法务记录内部风险与修改意见（私域）、
业务批准人批准后才能把正式回稿发给对方模拟账号；对方在本地收件模拟端理解并处理
**整稿（FULL）** 与 **变更包（DELTA）** 两种规范，可提条款修改、整稿接受或拒绝。
系统以**稳定条款 id** 为条款身份、以**具名变量**和**显式条款引用标记**组织合同，
提供内容差异 + 受影响引用同屏对照、原子化多操作回包、双方同稿接受快照绑定、
历史接受完整稿还原、撤回/退出与完整事实时间线。

> 边界声明：平台内全部合同条款、主体、金额、期限与交易安排均为**虚构商业约定**，
> 不推断任何真实法律效力；系统不接入、不调用任何电子签服务。数据存储于本机 SQLite，
> 内置四个本地模拟账号，不连接外部网络业务系统（仅安装依赖时使用配置的镜像源）。

---

## 一、一键启动

### 方式 A：Docker Compose（推荐，交付物已包含 Dockerfile / docker-compose.yml）

```bash
# 在项目根目录（含 Dockerfile 与 docker-compose.yml）执行
docker compose up --build
# 浏览器打开
http://localhost:8000
```

- 容器内多阶段构建：Node 22 构建 React+TS 前端 → Python 3.12 + FastAPI 运行；
  FastAPI 直接托管 `frontend/dist`，单端口 8000 提供页面与 `/api`。
- SQLite 数据与协商事实持久化在宿主机 `./data/platform.db`（compose 卷挂载 `/app/data`）。
- 容器自带健康检查 `GET /api/health`。
- 停止：`docker compose down`（数据保留在 `./data`）；彻底重置：`rm -f data/platform.db*` 后重新启动。

### 方式 B：本地开发/运行（容器内已预装指定运行时）

```bash
# 一键脚本：建 venv、装依赖、类型检查+构建前端、启动 FastAPI（监听 0.0.0.0:8000）
bash scripts/start_local.sh
# 然后访问 http://localhost:8000
```

或手动分步：

```bash
# 后端（Python 3.12）
cd backend
/opt/python-3.12/bin/python3 -m venv .venv
.venv/bin/pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
.venv/bin/uvicorn app.main:app --app-dir . --host 0.0.0.0 --port 8000

# 前端（另开终端；Node 22）
cd frontend
/opt/node-22/bin/npm install --registry=https://registry.npmmirror.com \
  --cache /tmp/cc-npm-cache --no-audit --no-fund
/opt/node-22/bin/npm run typecheck   # 可选：TS 严格检查
/opt/node-22/bin/npm run build       # 产出 dist，由 FastAPI 托管
# 开发热更新模式：npm run dev（Vite 5173，已把 /api 代理到 127.0.0.1:8000）
```

> 本环境 npm 默认缓存 `/home/node/.npm` 对当前用户只读时，安装请加 `--cache /tmp/cc-npm-cache`。

启动后：

- 平台首页（React）：<http://localhost:8000/>
- FastAPI 自动 OpenAPI 文档（本项目为全栈，非强制，但已附带）：<http://localhost:8000/docs>
- 健康检查：<http://localhost:8000/api/health>

---

## 二、测试账号（本地模拟，密码统一 `demo1234`）

| 角色 | 用户名 | 密码 | 显示名/身份 | 主要权限 |
| --- | --- | --- | --- | --- |
| 采购经办 | `officer` | `demo1234` | 王立业 · 华晟建设采购部 | 起草/编辑条款与变量、提交审核、发送正式稿、撤回提案、采纳回稿、我方接受、定稿 |
| 法务 | `legal` | `demo1234` | 李慎言 · 法务部 | 记录**内部私域**风险与修改意见、出具法务结论；不可见/不进入外部文书 |
| 业务批准人 | `approver` | `demo1234` | 赵宏图 · 工程管理中心 | 批准/要求修改（批准绑定工作代次+内容哈希）、确认定稿 |
| 对方模拟账号 | `counterparty` | `demo1234` | 陈慕白 · 宏基建设集团（本地收件模拟端） | 查看来件、回读核验、原子应用整稿/变更包、构建回稿、接受/拒绝、清除基线/请求补整稿、还原接受稿 |

登录页提供四张角色卡片，点击即可一键登录；前端把 `account_id` 存于 localStorage 并以
`X-Account-Id` 请求头标识会话（纯本地模拟，无真实鉴权体系）。

**建议人工走查路径**：用 `officer` 打开种子合同《宏基建设产业园一期工程施工合同（协商稿）》
（8 条示范条款，含“违约期限 ↔ 交付日定义”联动与一条预置法务备注）→ 提交审核 →
换 `legal` 记录风险并清风险 → 换 `approver` 批准 → 回 `officer` 发送整稿/变更包 →
换 `counterparty` 进入「对方收件模拟端」应用、查看差异、发起回稿或接受 →
双方接受同一哈希稿 → `approver/officer` 在「定稿预览」确认定稿并还原历史接受。
也可直接进入顶部「演示与自检」页一键复现全部规定场景。

---

## 三、题目要求的落实方式（对照）

### 1. 稳定条款身份、显式引用与具名变量

- 每条条款有合同内稳定 `id`（如 `cl_breach`、`ip_c4`，新建条款可用 UUID/自定义 id）；
  页面上的“第 N 条”永远由**当前顺序**推导。中间插条、上下移、重排都不改旧 id。
- 正文只认两种显式标记，结构化解析，**不做全文同义词搜索猜测**：
  - 变量：`⟦v:key⟧`，渲染为“值+单位”。`amount`/`term` 变量在模型与校验中保证
    **只有一个明确值与单位**（数值校验、单位必填）；所有使用位置由标记解析并列出来源条款。
  - 引用：`⟦r:条款id⟧`，渲染为“第N条《标题》”，N 实时按顺序计算；重排后标签变化被显式列为受影响引用。
- 删除被引用定义不会静默清理引用：残留 `⟦r:已删id⟧` 产生 `E_DANGLING_REF`，
  提交审核/发送被 `INTEGRITY_BLOCKED` 阻断；必须改写引用或恢复定义后才能生效。

### 2. 两种文书交换规范（`app/protocol.py`）

- **整稿包 `format=full`**：自足携带规范化完整 Doc（标题/双方/全部变量/全部条款）+
  `document_hash`（规范化 JSON 的 sha256）。对方无需旧文件即可核全文；代价是每轮重复未改段落，
  对照页会逐字符给出实际差异，可发现夹带的未列变化。
- **变更包 `format=delta`**：只携带 `baseline{content_hash, clause_ids, variable_keys}` 与
  稳定操作 `ops`（`add/update/delete/reorder/var_set`）及 `result_hash`。
  应用时在深拷贝上执行并收集**全部**问题；基线哈希不符、目标缺失、重排集合不一致、
  结果哈希不符或校验失败 → 返回 `ATOMIC_APPLY_FAILED(422)` 并列全部问题，
  **原稿与基线不变，绝不应用半份组合**。
- 首轮发送强制整稿建立共同基线；对方清除基线后增量被 `E_BASELINE_MISSING` 拦截，
  必须补送自足完整稿（规模场景中为 10000 字）并回读核验后才能继续。
- 所有包都经过“真实生成 → 序列化 → 重新解析 → 应用/重建 → 哈希比对”的回读核验。

### 3. 审核闸门与私域隔离

- 状态机：`drafting → negotiating → ready_to_finalize（双方同哈希接受齐备）→ finalized`，
  另有 `terminated`（任一方退出）。
- 发送正式稿的硬闸门：① 工作稿完整性无 error；② 存在与**当前 `work_revision` + 当前内容哈希**
  匹配的 `decision=approved` 审核轮次（提交→法务结论→批准）。批准后任何编辑使代次/哈希变化，批准自动失效。
- 法务备注/审核记录只在内部详情接口返回；对方视角接口只含交换包、公开接受/拒绝与外部事实时间线；
  文书包载荷、快照文档、下载内容在生成侧就不含备注。`scripts/verify_http.py` 用对方账号做了
  全表面标记扫描与越权 403 验证。

### 4. 接受绑定确定稿、历史可还原、改稿另开协商

- 接受必须指向一方持有的、哈希自洽且校验通过的完整快照；下载/查看包只写 `package_downloaded` 事实，
  不产生接受；没有“同意某评论即接受全约”的路径。
- 就绪判定取合同最新快照哈希 `H*`，要求 A、B 两侧都存在对 `H*` 的接受；齐备才置 `ready_to_finalize`。
- 任一方之后发送新版/回稿（产生新哈希）或采纳回稿并编辑，状态回到 `negotiating`；
  旧接受行保留并标记 `superseded`，事实时间线不删轮、不伪装一直同意。
- 定稿记录绑定 `a_acceptance_id`、`b_acceptance_id`、定稿文档哈希；定稿后编辑/发包被冻结。
- 「定稿预览」页列出全部接受记录，每条可凭 `snapshot_id` 打开当时的完整合同并做哈希核验。

### 5. 并发与撤回/退出

- 发包接口用 `BEGIN IMMEDIATE` + 合同 `work_revision` 乐观锁（请求带 `base_revision`）：
  两个会话同时出具正式版时恰好一个成功，另一个收到 `409 WORK_REVISION_CONFLICT`，只产生一份发包事实。
- 双方未齐备接受时，我方州可撤回 outbound 提案（`withdrawn`）；已发送事实、对方已应用/已回应全部保留，
  已撤回包不能再应用。
- 任一账号可退出协商（填写原因），合同 `terminated` 后所有写操作冻结，历史只读可查。

### 6. 规定规模与字数口径（真实计量，非估算）

规模电池用 100 条、每条 Python 码点长度恰好 100 的语料，五轮每轮改两条（新文本仍恰好 100 字）：

| 路径 | 初稿 | 五轮 | 条款文字合计 | 包元数据 |
| --- | --- | --- | --- | --- |
| 整稿 FULL | 10000 字（1 个自足包） | 每轮整稿 10000 字 ×5 | **60000 字** | 每轮序列化包约 15550 字符（含结构/哈希，单独统计） |
| 增量 DELTA | 10000 字整稿 | 每轮仅 2 条改文 200 字 ×5 = **1000 字** | **11000 字** | 每轮变更包约 1730 字符（含 100 个基线 id/操作信封，单独统计） |

另测：清除基线后增量被阻 → 补送 **10000 字**整稿回读通过 → 原增量原子应用且结果哈希一致。
报告中每个包都有 `payload_chars`（`canonical_json` 序列化字符数）与条款文字量两个口径。

### 7. 页面交付

- `Login` 四角色登录；`Contracts` 工作台/新建（故事/百条/空白模板）与状态总览。
- `Editor`：稳定条款列表（序号/稳定 id/变量引用角标/悬空标记、上下移、删除确认）、
  条款编辑与标记插入工具栏、实时 token 渲染预览、变量表与使用位置跳转、
  引用边图与校验问题、法务私域备注、交换记录与撤回、差异对照弹窗、
  发送弹窗（格式选择/闸门提示/并发冲突处理/结果计量）、退出。
- `Review`：审核轮次、法务结论与备注、业务批准/要求修改（绑定代次哈希）。
- `Inbox`（角色自适应）：对方端基线状态/清基线/补全请求、来件阅读与回读核验、
  原子应用、应用后差异、接受/拒绝、可视化回稿操作构建器（add/update/delete/var_set + 格式选择）；
  我方侧 inbound 包对照、**稳定 id 三方合并采纳**（保留插条、同改冲突上报）或整份替换、拒绝。
- `Compare`：任意两快照选择对照，渲染实际字符级差异、增删、序号重排表、变量变更与使用位置、受影响引用。
- `Final`：双方接受卡片、就绪/定稿横幅、权威完整合同渲染、全部历史接受与一键还原。
- `Demo`：一键运行 64 项后端检查、双路计量卡片、八场景逐项检查明细与演示合同跳转、单场景执行。

---

## 四、验证方式与**实际执行结果**

本仓库交付前已在当前容器内实际执行以下验证（结论只描述实际跑过的结果）：

1. **后端进程内协议/场景电池**
   ```bash
   cd backend && .venv/bin/python -m app.verifier
   # 结果：overall_ok=True，64/64 checks 通过，8 个场景全部 PASS，退出码 0
   ```
   覆盖：规模双路字数与回读/基线补全（20）、偷换交付日定义+原子反例（8）、
   删定义悬空拦截与解决（6）、插条旧位置稳定合并（7）、并发出具乐观锁（3）、
   泄露扫描与越权（5）、接受后再改/还原/再定稿（10）、撤回与退出（5）。
   原始报告可在 `POST /api/demo/verify` 的 JSON 中查看（页面「演示与自检」按钮同一入口）。

2. **HTTP 端到端（对运行中的 uvicorn，含真实外部视角）**
   ```bash
   # 先启动后端（见上），再：
   /opt/python-3.12/bin/python3 scripts/verify_http.py http://127.0.0.1:8000
   # 结果：26/26 PASS，HTTP_VERIFY_ALL_PASS，退出码 0
   ```
   含：健康检查、无账号 401、四账号登录与错误密码 401、`/api/demo/verify` 64/64、
   以 `counterparty` 账号扫描泄露演示合同的详情/列表/全部包/下载原文均无 `LEAK-MARKER`、
   对方写法务备注/改条款 403、SPA 与构建资源托管 200。

3. **前端工程**
   ```bash
   cd frontend && npm run typecheck   # tsc --noEmit，退出码 0
   cd frontend && npm run build       # vite build 成功：index.js ~272 kB(gzip 88 kB)，CSS ~22.6 kB
   ```
   构建产物由 FastAPI 托管并经 curl 验证 `/`、深链 `/contract/<id>/edit`（SPA 回退 200）、
   `/assets/index-*.js`（200）可访问。

4. **后端编译**：`python -m compileall backend/app` 通过；Docker Compose 配置为标准 v3 兼容语法
   （本评测容器内无 docker 二进制，未在本机执行 `docker compose build`；Dockerfile 按
   Node 22 Alpine + Python 3.12 Slim 多阶段编写，依赖源已按环境约束配置镜像）。

> 说明：当前工作区 `data/platform.db` 保留了一次完整自检后的数据库（含干净种子示范合同
> `CT-2026-001` 与各演示场景合同）；在「演示与自检」页运行全部自检会重置并重建带
> `demo_tag` 的场景合同，不影响种子合同与手工创建的合同。删除 `data/platform.db*` 重启即恢复仅种子状态。

---

## 五、目录结构

```
/workspace/167
├── Dockerfile                 # 多阶段构建（前端 build + FastAPI 运行）
├── docker-compose.yml         # 一键启动 + 数据卷 + 健康检查
├── .dockerignore / .gitignore
├── README.md
├── scripts/
│   ├── start_local.sh         # 本地一键启动（venv+npm+build+uvicorn）
│   └── verify_http.py         # HTTP 端到端验证（stdlib，零额外依赖）
├── data/                      # SQLite 事实库（运行时生成，compose 卷挂载）
├── backend/
│   ├── requirements.txt       # fastapi / uvicorn[standard] / pydantic
│   └── app/
│       ├── main.py            # FastAPI 路由、异常处理、SPA 托管、/docs
│       ├── db.py              # SQLite schema、连接、账号与种子
│       ├── protocol.py        # 协议引擎：标记/校验/渲染/diff/包生成/原子应用/三方合并/规模语料
│       ├── services.py        # 业务状态机、权限闸门、事务、角色塑形、接受/定稿
│       └── verifier.py        # 64 项自检电池（8 场景 + 双路计量）
└── frontend/
    ├── package.json / vite.config.ts / tsconfig.json / index.html
    └── src/
        ├── main.tsx / App.tsx / auth.tsx / api.ts / protocol.ts / download.ts / types.ts / styles.css
        ├── components/        # ui、DiffView、Toast
        └── pages/             # Login Contracts Editor Review Inbox Compare Final Demo
```

---

## 六、主要 API（完整契约见 `/docs` OpenAPI）

- 认证：`GET /api/accounts`、`POST /api/auth/login`、`GET /api/me`（请求头 `X-Account-Id`）
- 合同：`GET/POST /api/contracts`、`GET /api/contracts/{id}`（按角色塑形）、
  `POST /api/contracts/{id}/exit`、`GET .../timeline`、`GET .../readiness`、`GET .../acceptances`
- 编辑：`POST /api/contracts/{id}/clauses`、`PATCH/DELETE /api/contracts/{id}/clauses/{clid}`、
  `POST .../clauses/{clid}/move`、`POST .../clauses/reorder`、
  `POST/PATCH/DELETE /api/.../variables[...]`、`GET .../validation`、`GET .../working-diff`
- 审核私域：`POST .../review/submit`、`POST .../notes`、`PATCH /api/notes/{nid}`、
  `POST /api/reviews/{rid}/legal-decide`、`POST /api/reviews/{rid}/approve`
- 交换：`POST .../packages`（body `{format:"full|delta", base_revision, note}`）、
  `GET /api/packages/{pid}`、`GET /api/packages/{pid}/download`、`POST /api/packages/{pid}/apply`、
  `POST .../inbox/clear-baseline`、`POST .../baseline-request`、
  `POST .../counter-reply`、`POST .../full-reply`、`POST /api/packages/{pid}/reject`、
  `POST /api/packages/{pid}/adopt`、`POST .../withdraw/{pid}`
- 接受/定稿：`POST .../accept`（body 可带 `snapshot_id`）、`POST .../finalize`
- 版本：`GET .../snapshots`、`GET /api/snapshots/{sid}`、`GET .../compare/{left}/{right}`
- 自检：`POST /api/demo/reset`、`POST /api/demo/verify`、`POST /api/demo/scenario/{name}`

错误响应统一为 `{ok:false,error:{code,message,details}}`，典型状态码：401 未登录、403 角色越权/
批准缺失、404 不存在、409 并发冲突/基线缺失/状态冲突/双方已接受、422 完整性阻断或原子应用失败
（`details.problems` 列出全部问题）。

---

## 七、故障排查

- **8000 端口被占**：`pkill -f "uvicorn app.main:app"` 或换端口 `bash scripts/start_local.sh 8010`。
- **npm EACCES（/home/node/.npm 属主 root）**：所有 npm 命令加 `--cache /tmp/cc-npm-cache`。
- **pip 慢**：已按环境配置使用清华源；Dockerfile 内通过 `PIP_INDEX_URL` 指定。
- **想重置全部演示数据**：页面「演示与自检」→ 运行全部自检（只清 `demo_tag` 合同）；
  或停止服务后删除 `data/platform.db*`，重启自动建表并播种四个账号与种子故事合同。
- **前端开发模式跨域**：`npm run dev` 的 Vite 已配置 `/api → http://127.0.0.1:8000` 代理；
  生产模式由 FastAPI 同源托管，无跨域问题。
