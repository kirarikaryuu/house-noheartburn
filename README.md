# 地产不烧心 · 天津十区二手房成交行情

一个低成本、静态优先的成交数据项目：

- **公开端**：Next.js 静态导出，部署到 GitHub Pages，展示小区/板块/区的聚合结果，以及小区内不含来源身份的已去重历史成交。
- **本地端**：FastAPI + SQLite + 本地工作台，保存图集原图、单套成交、自动审核和异常处理记录。
- **发布方式**：本地生成 `public-data/` 聚合 JSON，推送 GitHub；Actions 校验后重建 Pages。
- **默认范围**：和平、河东、河西、南开、河北、红桥、东丽、西青、津南、北辰；趋势窗口为近 24 个月，小区详情保留全部已审核成交。产权查询状态仅作为可选标签，不阻断公开统计。

GitHub Pages 不能接收运行时写入请求。采集端不是直接“写入 Pages”，而是提交聚合数据到仓库，触发静态重建。

## 目录

```text
backend/            本地 API、SQLite、OCR、自动审核、产权查询、聚合与发布
apps/web/           Next.js 静态站点
public-data/        唯一允许公开的数据包
contracts/          公共数据 JSON Schema
scripts/            公共数据 Schema、隐私字段和哈希校验
.github/workflows/  CI 与 GitHub Pages 部署
var/                本地数据库、浏览器 profile 和原始素材（已忽略）
```

## 本地运行

要求：Python 3.10+、Node.js 20+。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e "backend[dev]"
Copy-Item backend\.env.example backend\.env
npm install

# 终端 1：启动本地后台，默认只监听 127.0.0.1:8787
.\.venv\Scripts\python.exe -m app.cli serve

# 终端 2：启动静态站开发服务器
npm run dev
```

打开 `http://127.0.0.1:8787/` 进入本地工作台。正常记录自动入库，人工只需要处理价格冲突和严重异常。原始图片、SQLite 和浏览器登录态都存放在 `var/`，不会进入公开仓库。

如需查看有数据时的前端、图表和小区页，可生成隔离的合成预览数据：

```powershell
.\.venv\Scripts\python.exe scripts\dev_seed.py
$env:MARKET_DATA_DIR = "$PWD\var\demo\public-data"
npm run dev
```

合成数据只写入 `var/demo/`，不要把它当作真实行情发布。

### OCR

不安装 OCR 也能完成全流程：上传图片后，在识别任务中粘贴 TSV 表头和数据即可人工录入。

如需本地表格 OCR：

```powershell
.\.venv\Scripts\python.exe -m pip install -e "backend[ocr]"
```

可选的视觉模型兜底使用 OpenAI-compatible 接口，在 `backend/.env` 中配置 `HOUSE_VISION_BASE_URL`、`HOUSE_VISION_API_KEY`、`HOUSE_VISION_MODEL`。未配置或仍无法形成有效行时，记录进入异常队列。

PaddleOCR 首次运行会下载中文识别模型，CPU 推理可能较慢。Windows 上默认关闭 MKL-DNN（`HOUSE_PADDLE_ENABLE_MKLDNN=false`）以避开部分 oneDNN 运行时错误。

如需 GPU 批量识别，可安装 CUDA 12.9 版 Paddle 与 cuDNN 9，然后配置：

```powershell
.\.venv\Scripts\python.exe -m pip install paddlepaddle-gpu==3.3.1 --index-url https://www.paddlepaddle.org.cn/packages/stable/cu129/
.\.venv\Scripts\python.exe -m pip install nvidia-cudnn-cu12==9.10.2.21 nvidia-cublas-cu12==12.9.2.10
```

```dotenv
HOUSE_PADDLE_DEVICE=gpu:0
HOUSE_PADDLE_TEXT_DETECTION_MODEL=PP-OCRv5_mobile_det
HOUSE_PADDLE_TEXT_RECOGNITION_MODEL=PP-OCRv5_mobile_rec
HOUSE_PADDLE_USE_TEXTLINE_ORIENTATION=false
```

程序会自动注册 pip 安装的 NVIDIA DLL 目录；未配置 `HOUSE_PADDLE_DEVICE` 时仍使用默认 CPU 推理。

### 抖音图集采集

抖音上的“视频”多数实际是图文轮播。采集器会读取轮播中的全部图片，按页面顺序下载并导入本地后台；不会破解登录、验证码或访问限制。首次使用会打开可见 Chromium，你只需完成正常登录；登录态仅保存在本机 `var/browser-profile/`，不会导出或上传。

项目已内置来源“天津房产成交数据”（[抖音主页](https://www.douyin.com/user/MS4wLjABAAAA3YP_otAbVzPJ_OM_DU2KFnQSs5VZ2IRWVvyw6tW9AMIxzwzgR--CKdGAAbB522UR)）。`source-id` 可省略，采集器会按帖子作者主页自动匹配或创建来源：

```powershell
.\.venv\Scripts\python.exe -m pip install -e "backend[collector]"
.\.venv\Scripts\python.exe -m playwright install chromium
.\.venv\Scripts\python.exe -m app.cli capture --url "https://www.douyin.com/note/..."
```

命令会显示作者、页数和导入进度。页面出现“当前页/总页数”时会核对总页数，并检查每张图片的真实尺寸；占位图、已发现的漏页或尺寸异常会停止导入，不进入 OCR。默认需要按 Enter 确认，自动化测试可加 `--yes`，已保存登录态时可加 `--headless`。

如需保留一份调试用原图：

```powershell
.\.venv\Scripts\python.exe -m app.cli capture --url "https://www.douyin.com/note/..." --keep-slides .\var\slides
```

少数确实是视频的帖子仍可使用旧版 `frames` 命令配合 ffmpeg；正常图集流程不需要 ffmpeg。抖音页面结构变化时，也可以在“采集导入”页逐张上传人工保存的图集页。

“采集导入”页的“列位置模板”按钮可以按来源保存 0–1 的相对列坐标；有表头时仍优先使用自动识别，无表头或固定机位时使用模板。

### 一键更新（采集 → OCR → 自动审核 → 发布）

首次使用时，把浏览器导出的抖音 Cookie JSON 数组保存为：

```text
var/douyin-cookies.json
```

该文件等同于抖音登录态，不要分享或提交；它已被 `.gitignore` 忽略，不会进入 Git。然后双击项目根目录的：

```text
一键更新数据.cmd
```

脚本会自动完成：

1. 启动或复用 `127.0.0.1:8787` 本地后台；
2. 检查并自动补齐 Playwright Chromium，避免依赖升级后缺浏览器；
3. 扫描内置抖音账号的全部十区图文作品，按 `aweme_id` 去重；
4. 只下载尚未入库的新图片；
5. 运行 PaddleOCR 和自动审核，只有严重价格偏离或冲突会留在异常队列；
6. 生成并校验 `public-data/`；
7. 同步到 `var/public-repo/public-data`，有变化时提交并推送 `main`；
8. 由 Netlify 和 GitHub Pages 自动重建线上站点。

没有新作品时会正常返回 `no_updates`，不会启动 OCR、不会生成公共数据，也不会产生 Git 提交。Cookie 过期时脚本会报错并保留已有数据，重新导出 Cookie 覆盖 `var/douyin-cookies.json` 即可。

常用参数：

```powershell
# 只扫描和处理，不生成公共数据
.\update-data.ps1 --no-publish

# 生成并校验公共数据，但不提交、不推送
.\update-data.ps1 --no-push

# 确认 Chromium 已安装、不想再联网检查时跳过浏览器安装
.\update-data.ps1 --skip-playwright-install

# 没有新成交也强制重建公共数据（例如修复页面后重发）
.\update-data.ps1 --force-publish

# 指定 Cookie、数据目录或后台端口
.\update-data.ps1 --cookie-file .\var\douyin-cookies.json `
  --data-dir .\var\live-test-20261108b\data `
  --api-url http://127.0.0.1:8787
```

运行状态写入 `var/run/data-update-status.json`，完整日志在 `var/run/data-update-logs/`。如需每天自动运行，Windows 计划任务应直接调用 `update-data.ps1`，不要调用带 `pause` 的 `.cmd`：

```powershell
schtasks /Create /SC DAILY /ST 09:00 /TN "house-noheartburn-update" `
  /TR "powershell.exe -NoProfile -ExecutionPolicy Bypass -File E:\Code\house-noheartburn\update-data.ps1"
```

### 自动审核与产权查询

- OCR 完成后立即自动审核，不等待人工逐行确认。
- 正常记录直接写入成交库；同一成交跨页/跨来源出现时合并证据。
- 户型按 OCR 原值记录，作为去重辅助字段；格式异常不会单独阻断审批。
- 轻微单价误差自动按 `成交价 ÷ 面积` 修正。默认偏差超过 `max(5%, 1000 元/㎡)` 才进入异常队列。
- 默认采用“数据优先”：总价/单价超范围、日期或面积缺失、区域/小区无法识别等记录保留在待复核队列，不自动删除；只有人工明确拒绝，或启用 `HOUSE_AUTO_REJECT_INVALID_DATA=true` 时才会进入拒绝状态。近似重复但价格不同仍进入冲突队列，避免重复计数。
- 产权查询默认关闭（`HOUSE_PROPERTY_LOOKUP_ENABLED=false`），不会阻塞 OCR、审核或发布。如需补充标签，可显式开启后查询房天下和安居客；明确的“住宅/商业/商铺/写字楼”会落库，安居客验证码不会被绕过。未查询或查询失败的记录仍进入公开统计，并显示“产权待核”。
- 现有待处理记录可重新跑自动审核：

```powershell
cd backend
..\.venv\Scripts\python.exe -m app.cli auto-review
```

## 数据口径

- 只纳入十个目标行政区和已审核成交。产权性质未知或商业用途不会阻断入表，但会在公开页面标记。
- 金额存为人民币元，面积存平方米；按实际成交日期归月。
- 正常价格必须满足 `单价 ≈ 成交价 ÷ 面积`；允许范围内自动修正，超过严重偏离阈值才进入异常队列。
- 户型按识别结果记录，用于辅助去重，不参与价格或发布阻断。
- 同一成交跨页、跨帖子、跨中介出现时合并证据；关键字段相同但价格不同进入冲突队列。
- 小区身份按“归一化名称 + 板块”归并：同板块跨区同名视为同一小区，保留成交更多的一侧作为主记录；不同板块的同名小区仍分开。
- 小区名中的“哥说房、彪哥、津彪、彭哥说、说房”等水印词在入库时自动剥离；“津南、河西”等区级泛称板块会归入同名小区的具体板块。
- 历史数据可用下面的脚本清洗和合并，脚本默认只预览，加 `--apply` 才写入，并会自动备份数据库：

```powershell
.\.venv\Scripts\python.exe scripts\merge_duplicate_communities.py `
  --data-dir var\live-test-20261108b\data

.\.venv\Scripts\python.exe scripts\merge_duplicate_communities.py `
  --data-dir var\live-test-20261108b\data --apply
```

- 区和板块当月至少 5 笔才显示聚合价格；小区有 1 笔以上成交即可显示“最新成交参考价和区间”，但只有达到 3 笔才生成趋势线。低样本会明确标注，不插值。
- 小区详情公开全部已去重、已审核成交的日期、户型、面积、楼层、总价和单价；不公开来源链接、中介身份、截图或审核日志。
- 小区身份按“规范化小区名 + 板块”判定；同名不同板块分开保留，空板块只在同一行政区内兜底。每次自动更新和发布前都会执行身份重复门禁，发现同一身份多条记录时停止发布。
- 历史成交表支持按楼型筛选：洋房（总层数 1–11）、小高层（12–18）、大高层（19 层以上）和未知。无法从原始楼层可靠解析总层数的记录归入“未知”，不会从统计中删除。
- 首页小区表默认每页 30 个，小区历史成交表默认每页 20 笔；筛选条件变化时自动回到第一页，避免一次渲染全部记录。
- 24 个月只限制趋势图，不限制小区详情的历史成交表；更早的已审核成交仍会保留在详情页，但不进入趋势计算。
- 公开指标是成交中位单价、成交中位总价、四分位数和样本量，不是官方网签均价。

## 发布与 GitHub Pages

自动审核完成后：

```powershell
cd backend
..\.venv\Scripts\python.exe -m app.cli publish
```

这一步只生成 `public-data/`。确认后，启用实际推送：

```env
HOUSE_PUBLISH_PUSH_ENABLED=true
HOUSE_PUBLISH_REPO_DIR=E:/Code/house-noheartburn
HOUSE_PUBLISH_BRANCH=main
HOUSE_PUBLISH_REMOTE=origin
```

然后执行：

```powershell
cd backend
..\.venv\Scripts\python.exe -m app.cli publish --push
```

GitHub 侧设置：

1. 仓库必须可公开使用 Actions 和 Pages；原始素材永远不要提交。
2. `Settings → Pages → Build and deployment → Source` 选择 **GitHub Actions**。
3. 使用仅对该仓库有写权限的 deploy key 推送提交。
4. `Deploy GitHub Pages` 工作流会在 `main` 更新后校验数据、构建并部署。

项目页默认位于 `https://<user>.github.io/<repo>/`。工作流会把 Pages 的 `base_path` 传给 Next.js；若使用自定义域名，应在 Pages 配置完成后以空 base path 构建。

## 数据门禁

```powershell
npm run validate:data
```

该命令会执行：

- JSON Schema 校验；
- 十区、24 个月、样本门槛等结构约束；
- 禁止来源链接、中介名称、原始素材和审核字段的隐私扫描；
- `manifest.content_sha256` 原始字节哈希校验；
- 公共文件白名单校验。

备份：将 `var/` 中的 SQLite 数据库和 `media/` 一起做加密备份；它们不能进入 Git。

本地后台的所有写接口要求 `X-Local-Admin: 1` 请求头。管理页和采集代理已自动设置；自行写脚本调用上传或审核接口时也要带上，避免普通网页跨站提交文件。

## 测试

```powershell
cd backend
..\.venv\Scripts\python.exe -m pytest

cd ..
npm run typecheck
npm run validate:data
npm run build
```

测试覆盖单位归一、户型记录、单价公式、19 行合成表格解析、自动审核、产权查询解析、重复合并、价格冲突、小样本、产权不阻断统计、历史成交保留、发布隐私门禁和本地 API 闭环。

## 已知限制

- 数据来自中介公开发布内容，无法保证一手真实性或全市场完整性。
- 同一来源可能转载同一张表；来源数不等于独立核验。
- 抖音页面结构和懒加载策略变化可能使 Playwright 图集采集失效，此时使用“采集导入”页人工上传原图。
- 安居客可能按访问频率返回验证码；系统不会绕过验证码。房天下结果明确时可先行判定，安居客结果仅作佐证记录。
- GitHub Pages 在中国大陆的访问速度可能不稳定；纯静态产物可迁移到国内 OSS/CDN。
- 使用本项目采集和发布数据前，请自行确认平台条款、内容版权与数据使用授权。
