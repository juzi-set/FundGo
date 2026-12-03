# FundGo（本地 AI 记账）· 飞牛 NAS（fnOS）Docker 部署指南

> **版本 1.7 ｜ 文档更新 2026-12-03 ｜ 离线构建 · 数据本地留存 · 无需联网调用 AI**
>
> 一套跑在自己 NAS 上的本地记账系统：Excel/CSV 导入、分类管理、收支仪表盘、逐笔流水、自然语言问答。全部数据存放在 `data/ledger.db`（SQLite 单文件），不上传任何第三方服务。

---

## 一、本版更新要点（2026-11 ~ 2026-12）

| 模块 | 更新内容 |
| --- | --- |
| **移动端** | 顶部导航铺满整屏、5 项一行等分；账户头像/账户/退出与品牌同行且字号更小；趋势图月份自动缩短为 `01月`…`12月` 并按组距缩字号，12 个标签不再堆叠；流水表隐藏长文本列并强制核心列不折行（`tx-mobile-nowrap-2026-12`）。 |
| **智能问答** | 「交通」等简称可命中「交通出行」；命中一级分类时图表按二级分类（交通方式/构成项）拆解；回答、饼图、明细三处金额统一 `ABS(amount)` 口径；明细按金额降序取前 60 笔，可「查看全部 N 笔」；**点击扇区/图例即可下钻逐笔明细**。 |
| **流水** | 分页注明「本页 X 笔 · 共 Y 笔」、图表统计全部筛选结果；关键词与正式分类一字之差时提示「按分类查看全部」；新增「批量操作」弹窗，可批量改为收入/支出或删除。 |
| **导入** | 导入分类自动注册进分类表；方向无信号时默认按支出；重导同一文件按业务主键 upsert，不产生重复、可修正历史脏数据。 |
| **部署可靠性** | 静态资源 `no-store` + `?v=` 版本号双保险，`/api/health` 返回 `build_rev`，避免 NAS 上「重建了却还在看旧界面」。 |

---

## 二、本次更新 UI 截图

> 以下均为**实跑截图**（本地服务 + 演示账本，非设计稿）。桌面 1440px，手机 375px。图片位于 `docs/screenshots/`，随交付包一并提供。

### 桌面端

**1. 仪表盘** — 今年汇总卡、近 12 个月收支趋势、支出/收入分类占比；左侧为鼠标悬停展开的导航栏。

![桌面仪表盘](docs/screenshots/01-dashboard-desktop.png)

**2. 流水页 · 分类提示** — 搜索「乡下建设」时，系统识别到正式分类是「乡村建设」，给出「按分类查看全部」按钮；汇总行注明全部筛选结果与每页 50 笔的口径。

![流水页分类提示](docs/screenshots/02-transactions-hint.png)

**3. 批量操作弹窗** — 勾选多笔后点「批量操作」，可选「改为收入 / 改为支出 / 删除选中」；改方向时金额正负会同步翻转、绝对值不变。

![批量操作弹窗](docs/screenshots/03-batch-direction.png)

**4. 智能问答 · 回答与构成图** — 问「最近12个月乡村建设支出多少」，回答给出总额/笔数/占比，环形图按二级分类（辅材、植物、人工、机械）构成，并提供「查看全部 72 笔」。

![智能问答回答](docs/screenshots/04-qa-answer.png)

**5. 智能问答 · 逐笔明细** — 明细按金额从大到小排列，与回答金额口径一致。

![问答逐笔明细](docs/screenshots/05-qa-detail-table.png)

**6. 智能问答 · 点击下钻** — 点任意扇区/图例弹出该构成项的逐笔明细（笔数、合计、占本次构成比例）。

![问答明细下钻弹窗](docs/screenshots/06-qa-drilldown.png)

### 手机端（375px）

**7. 手机仪表盘** — 黑色导航铺满整屏、5 项一行；品牌「本地 AI 记账」与 admin / 账户 / 退出同行且账户区更小；趋势图月份标签清晰分离。

![手机仪表盘](docs/screenshots/07-mobile-dashboard.png)

**8. 手机流水表** — 方向 / 日期 / 分类 / 金额 / 操作一屏可见且不折行；「账户」「交易对方」「备注」在窄屏自动收起，无横向滚动、无错位。

![手机流水表](docs/screenshots/08-mobile-transactions.png)

---

## 三、部署前准备

1. 飞牛 NAS 已在「应用中心」安装并启用 **Docker**（fnOS 自带 Docker / Compose 管理界面）。
2. 架构不限：`x86_64` 与 `aarch64` 的离线 wheel 都已随包提供，Dockerfile 会按容器实际架构自动挑选。
3. 解压 `fund-go-1.7-docker.zip`，得到如下目录（**请保持结构，不要只传 compose 文件**）：

```
fund-go-1.7-docker/
├── README.md                  # 本文档
├── docs/screenshots/          # 上文 8 张 UI 截图
├── Dockerfile                 # 离线构建定义
├── docker-compose.yml         # 一键编排，默认端口 8010
├── requirements.txt
├── .dockerignore
├── .env                       # 账户名 / 密码（隐藏文件，务必改）
├── wheels/                    # 48 个离线依赖包（双架构，构建不需联网）
└── app/                       # FastAPI 后端 + 静态前端
```

4. 在飞牛「**文件管理**」里选一个存储池目录（建议非系统盘），新建英文文件夹，例如
   `/vol1/1000/Docker/fund-go`，右键「查看详细信息 → 复制原始路径」记下这个路径。
5. 把解压目录里的**全部内容**上传到该文件夹。`Dockerfile`、`docker-compose.yml`、`wheels/`、`app/`、
   `.env` 必须在**同一层**；`data/` 不用手动建，首次启动会自动生成。

> ⚠️ 最常见失败原因：只上传了 `docker-compose.yml`，没上传 `wheels/` 和 `app/`，构建时报
> `ERROR: /app/wheels 为空或不存在！`。请整目录上传。

---

## 四、飞牛图形界面部署（推荐）

### 步骤 1 · 改密码

打开 `.env`，把默认弱密码改掉：

```ini
LEDGER_USERNAME=admin
LEDGER_PASSWORD=改成你的强密码
```

> 飞牛「文件管理」可能不显示 `.env` 这类隐藏文件。若看不到/改不了，直接用下面的**方案 B**（把账号密码写进 compose），或通过 SSH 用 `vi .env` 修改。
> **安全提醒**：若密码环境变量为空，系统会进入「开放模式」（不拦截请求）——只建议在内网调试时使用，切勿这样暴露到公网。

### 步骤 2 · 新建 Compose 项目

在飞牛桌面打开 **Docker → 项目 / Compose → 新增项目**（不同 fnOS 版本可能显示为「Compose」或「项目」）：

| 填写项 | 值 |
| --- | --- |
| 项目名称 | `fund-go`（英文、小写） |
| 存放路径 | 上一步复制的原始路径，如 `/vol1/1000/Docker/fund-go` |
| 配置方式 | 上传 `docker-compose.yml`，或把内容粘贴进编辑框 |
| 部署方式 | 点「**立即构建 / 部署**」（本项目是 `build` 型，不是拉现成镜像） |

构建日志出现 `>>> 检测到容器架构: x86_64 -> 选用 x86_64 架构 wheel` 即表示离线依赖安装正常；容器状态变为「运行中」即可访问。

### 步骤 3 · 访问

浏览器打开 `http://<飞牛NAS的IP>:8010`，用 `.env` 里的账户名 / 密码登录。

---

### 方案 A：直接使用随包 `docker-compose.yml`（推荐）

```yaml
services:
  ledger:
    build:
      context: .
      args:
        PY_BASE: docker.1panel.live/library/python:3.11-slim
    image: fund-go:1.7
    container_name: fund-go
    ports:
      - "8010:8000"
    volumes:
      - ./data:/data
    environment:
      - LEDGER_DB=/data/ledger.db
      - PORT=8000
      - LEDGER_PASSWORD=${LEDGER_PASSWORD}
      - LEDGER_USERNAME=${LEDGER_USERNAME}
    env_file:
      - .env
    restart: unless-stopped
```

前提是 `.env` 与 compose 同级且已上传。基础镜像走 `docker.1panel.live` 代理，是为了绕开飞牛默认代理拦截 `docker.io` 时的 401；若你的 NAS 能直连 Docker Hub，删掉 `args.PY_BASE` 即可用官方 `python:3.11-slim`。

### 方案 B：GUI 粘贴版（不依赖 `.env`）

如果飞牛界面不方便处理隐藏文件，把下面内容整段粘贴进「新建项目」编辑框，**把密码换成你自己的**（不再需要 `.env` 和 `${...}` 变量插值）：

```yaml
services:
  ledger:
    build:
      context: .
      args:
        PY_BASE: docker.1panel.live/library/python:3.11-slim
    image: fund-go:1.7
    container_name: fund-go
    ports:
      - "8010:8000"
    volumes:
      - ./data:/data
    environment:
      - LEDGER_DB=/data/ledger.db
      - PORT=8000
      - LEDGER_USERNAME=admin
      - LEDGER_PASSWORD=改成你的强密码
    restart: unless-stopped
```

---

## 五、命令行部署 / 升级（可选）

开启飞牛 SSH 后，也可以直接用命令：

```bash
cd /vol1/1000/Docker/fund-go      # 换成你的实际路径

# 首次部署
docker compose up -d --build
docker compose logs -f              # 看构建日志，Ctrl+C 退出

# 更新代码后强制重建（重要：不要只 restart）
docker compose down
docker compose up -d --build
```

在飞牛图形界面里对应操作是：进入项目 → 「**重建 / 强制重新构建**」，并确认镜像重新 build 过。

> ⚠️ **从旧项目名升级到 `fund-go` 时**：旧容器仍占用 `8010` 端口，且账目数据存放在旧项目目录的 `./data/ledger.db`。
> 请先**停止并删除旧项目/容器**（不要删 `data/`），把旧目录里的 `data/` 整个复制到新的 `fund-go` 项目目录，再部署新项目；
> 或者干脆沿用原来的项目目录、只把 `docker-compose.yml` 换成新版（容器名改为 `fund-go` 不影响数据）。
> 部署后用「数据 → 导入页」核对历史流水是否还在，`/api/health` 的 `db` 必须是 `/data/ledger.db`。

---

## 六、确认部署的是哪一版

```bash
curl http://<飞牛NAS的IP>:8010/api/health
```

返回示例：

```json
{"ok":true,"version":"1.7","build_rev":"... + qa-drilldown-2026-11 + tx-mobile-nowrap-2026-12 + rename-fund-go-2026-12 + version-bump-1.7-2026-12",
 "openpyxl":"3.1.2","db":"/data/ledger.db","username":"admin"}
```

- `version` = `1.7`；
- `build_rev` 末尾应包含 **`qa-detail-consistency-2026-11 + qa-drilldown-2026-11 + tx-mobile-nowrap-2026-12 + rename-fund-go-2026-12 + version-bump-1.7-2026-12`**；
- `db` 应为 `/data/ledger.db`（确认卷挂载生效，数据不会丢）；
- 导入页底部也会显示 `服务端 v1.7`。

前端资源已带 `no-store` 与 `?v=20261203a` 版本号；若重建后界面仍是旧样子，请**硬刷新**（Ctrl/Cmd + Shift + R），微信内置浏览器请关闭页面重新打开。

---

## 七、数据与备份

| 项目 | 说明 |
| --- | --- |
| 数据文件 | 宿主机 `./data/ledger.db`（SQLite 单文件），容器里映射为 `/data/ledger.db` |
| 备份 | 在飞牛「文件管理」直接复制整个 `data/` 目录；也可停容器后拷贝 `.db` 文件 |
| 迁移 | 把 `data/` 放到新机器同一位置，重新部署即可，无需导入导出 |
| 升级 | 重建镜像**不会**删除 `./data`，账目持久保留 |
| 改端口 | 改 `docker-compose.yml` 里 `ports: "8010:8000"` 的**左侧**；避开 fnOS 占用的 80/443/22 |
| 公网访问 | 建议走飞牛反向代理 + HTTPS，并务必设置强密码；不建议把 8010 直接端口转发到公网 |

---

## 八、常见问题排查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 构建报 `ERROR: /app/wheels 为空或不存在！` | 漏传 `wheels/` 目录 | 把整个解压目录（含 wheels、app、Dockerfile）传到项目路径，与 compose 同级 |
| 拉基础镜像 401 / timeout | 飞牛默认代理拦截 docker.io | 项目已默认用 `docker.1panel.live`；仍失败则在 **Docker → 镜像仓库 → 仓库设置** 添加 `https://docker.1panel.live` 或 `https://docker.1ms.run`，然后重启 Docker 服务 |
| 重建后界面还是旧的 | 浏览器缓存 / 旧镜像未重建 | `down` + `up -d --build` 强制重建 → 核对 `/api/health` 的 `build_rev` → 硬刷新 |
| 手机导航右侧一大块留白、导航挤成三行 | 旧版 CSS 的 `:hover` 粘滞 | 本版已修（`nav-hover-sticky-fix-2026-11`）；升级 + 清缓存 |
| 手机流水表日期/分类竖排折行 | 窄屏列过多、中文被逐字换行 | 本版已修（`tx-mobile-nowrap-2026-12`）：隐藏账户/交易对方/备注，核心列不换行 |
| 打开是空白 / 接口 401 | 未登录或会话过期；或 `.env` 未生效 | 重新登录；检查 `/api/me` 与容器环境变量 `LEDGER_PASSWORD` |
| 数据「没进来」 | 容器读的不是挂载卷里的库 | 看 `/api/health` 的 `db` 字段是否为 `/data/ledger.db`，核对 volumes 映射 |
| 导入后分类板块没出现新分类 | 旧版导入不写分类表 | 本版导入会自动注册；历史数据点分类页「从交易同步分类」 |
| ARM 机器能装吗 | — | 能。Dockerfile 按 `uname -m` 自动选 `aarch64` wheel |

---

## 九、功能速览

- **仪表盘**：近 12 个月收支趋势（生长动画、悬停气泡）、支出/收入占比、Top10 排行、月度堆叠；点扇区/图例可看逐笔明细。
- **流水**：多条件筛选、分页、显示列开关、行内编辑删除、**批量操作**（改方向 / 删除）、分类构成图。
- **导入**：Excel/CSV 解析预览、关键词自动归类、方向识别、重复导入幂等 upsert。
- **分类**：一级/二级分类贴纸式管理、增删改、从交易同步分类。
- **智能问答**：自然语言问金额/笔数/结余，回答 + 构成图 + 降序明细 + 点击下钻（本地规则解析，不联网、不调用外部大模型）。

---

> 交付包：`fund-go-1.7-docker.zip`（含本文档与 8 张截图）。
> 部署后如有「界面与文档不一致」，先核对 `/api/health` 的 `build_rev`，再排查浏览器缓存。
