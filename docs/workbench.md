# 本地工作台：安装、启动与排错

AmesChronicle 的主流程是在本机同时跑两条进程：Python 分析与估值 API，以及七页交互工作台。图表读的是仓库里已经算好的 JSON；只有第 7 页的房产估值会在后端在线时改走实时接口。

`README.md` 里的 `./run_workbench.sh` 只覆盖 macOS / Linux，而且假定依赖已经装好、分析 JSON 已经存在。下面是在 Windows、macOS、Linux 上从零跑通同一条流程的说明。

## 先准备这些

| 工具 | 版本 | 用途 |
| :--- | :--- | :--- |
| Python | 3.10 或更高 | 特征工程流水线、FastAPI、测试。代码使用 `list[Path] \| None` 这类写法，3.9 及更早版本无法导入。 |
| Node.js | 18 或更高（建议 20） | Vite 开发服务器。随 Node 一起提供 `npm`。 |
| 浏览器 | 当前版本的 Chrome、Edge 或 Firefox | 工作台页面。宽屏（约 1280px 以上）能同时看清顶栏章节名和图表。 |

命令都在项目根目录执行。根目录是同时包含 `src/`、`web/`、`data/` 和 `requirements.txt` 的那一层。Python 用相对路径读 `data/raw` 和 `data/processed`，换到别的目录再启动会找不到数据。

## 一次性安装

### Windows（PowerShell）

```powershell
cd $HOME\Desktop\ml-model-data-analysis-main
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
cd web
npm install
cd ..
```

如果 `Activate.ps1` 被执行策略拦住，在当前窗口执行一次 `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`，然后重新运行激活命令。也可以不改策略，改用 `.\.venv\Scripts\python.exe` 代替激活后的 `python`。

`py -3.10` 不可用时，用 `py -0p` 查看已安装的版本，换成其中任意 3.10 以上的启动器，或直接使用 `python`（先用 `python --version` 确认）。

### macOS / Linux

```bash
cd /path/to/ml-model-data-analysis-main
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
cd web && npm install && cd ..
```

`requirements.txt` 里的包就是运行 API、流水线和 `pytest` 所需的全部依赖。估值计算在 scikit-learn 与 NumPy 上完成，不需要单独安装 SHAP、LightGBM 或 XGBoost。

## 每次启动

需要两个终端，并且两个终端都先激活同一个虚拟环境、都停在项目根目录。

**终端 A — API（端口 8000）**

```powershell
.\.venv\Scripts\Activate.ps1
python -m uvicorn src.server:app --host 127.0.0.1 --port 8000
```

看到 `Uvicorn running on http://127.0.0.1:8000` 后保持这个窗口不要关。

**终端 B — 工作台（端口 5173）**

```powershell
cd web
npm run dev -- --host 127.0.0.1 --port 5173
```

浏览器打开终端里打印的本地地址，通常是 [http://127.0.0.1:5173](http://127.0.0.1:5173)。

macOS / Linux 把激活命令换成 `source .venv/bin/activate`，其余相同。依赖和 JSON 都已就绪时，也可以在 Git Bash、WSL 或 Unix 上执行 `./run_workbench.sh`。该脚本在 `data/processed/ames_analytics_payload.json` 已存在时会跳过流水线，只拉起上述两个进程；它不能在 PowerShell 里直接运行。

## 确认两条链路都通了

1. 浏览 [http://127.0.0.1:8000/api/health](http://127.0.0.1:8000/api/health)。正常响应是 JSON，其中 `"status": "ok"`，并带有 `dataset_rows` 和 `r2_final`。交互式接口说明在 [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)。
2. 打开工作台后，在浏览器开发者工具的 Network 面板里看对 `/api/health` 的请求。状态码应为 200。这个请求由 Vite 转发到 8000，页面自己不会写死后端地址。
3. 进入第 7 页，拖动估值滑块。Network 里应出现 `POST /api/simulate`，状态码 200。请求失败时，页面仍用浏览器里的同一套公式出数，瀑布图不会空白，所以不能只看画面判断后端是否在线。

当前七页顶栏不显示引擎状态。`TopNavHeader.tsx` 里有「FastAPI 实时推理引擎已连接 / 内置校准 SHAP 引擎就绪」文案，但 `App.tsx` 没有挂载该组件。以 Network 面板或上面的 health 地址为准。

## 七页怎么用

顶栏圆点或底部胶囊可以切页。键盘在焦点不在输入框、滑块或下拉框里时生效：

| 按键 | 作用 |
| :--- | :--- |
| `←` / `→` | 上一页 / 下一页 |
| `Space` 或 `Enter` | 推进当前页内部的推导步骤（讲稿节拍） |

| 页 | 做什么 |
| :--- | :--- |
| 01 总览 | 看六步特征工程各自削减了多少误差。点击流水线节点预览该步的分析结论。 |
| 02 诊断 | 拖动 Cook's Distance 阈值，观察回归斜率变化。点击缺失字段，对比「有该设施」和「字段为 NA」的成交均价。 |
| 03 偏态 | 播放或拖动 Raw → Box-Cox 变形，对照直方图、核密度和 Q-Q 图。 |
| 04 发现 | 切换 Mission 01–05。每个任务对应一张实证图和右侧三步因果说明。 |
| 05 拓扑 | 拖动 3D 响应曲面。右侧在特征血缘桑基图和相关性热力矩阵之间切换。 |
| 06 社区 | 点选社区气泡，对照雷达图。在平行坐标上刷选，把样本收窄到某一带。 |
| 07 验证 | 勾选或取消 6 个特征工程模块，看六种模型的交叉验证误差如何插值变化。点四个房源预设（顶豪庄园、标准改善、老城精翻、待修缮刚需），再用滑块改面积、品质、房龄、社区、卫浴、车库、厨房、翻新、地块和壁炉。瀑布图按美元拆开每一项对估价的加减。 |

第 1–6 页以及第 7 页的消融沙盒只读前端打包进来的 `web/src/data/ames_analytics_payload.json`。它们不访问 API。只有估值模拟在 `/api/health` 成功之后改为 `POST /api/simulate`。

估值请求的合法范围与 `src/server.py` 中的模型一致。超出范围时接口返回 422，页面会留下浏览器本地算出的结果：

| 字段 | 范围 |
| :--- | :--- |
| `total_sf` | 500–7500 |
| `overall_qual` | 1–10 的整数 |
| `house_age` | 0–130 |
| `total_bath` | 1.0–6.0 |
| `garage_cars` | 0–4 的整数 |
| `fireplaces` | 0–4 的整数 |
| `lot_area` | 1300–60000 |
| `is_remodeled` | 0 或 1 |
| `kitchen_qual` | `Ex`、`Gd`、`TA`、`Fa`、`Po` |
| `neighborhood` | 数据集中的社区缩写，例如 `CollgCr`、`NoRidge`、`OldTown`、`Edwards` |

## 重新生成分析 JSON

改了 `src/` 里的特征、消融或估值逻辑之后，在项目根目录执行：

```powershell
.\.venv\Scripts\Activate.ps1
python -m src.pipeline
```

流水线会做离群处理、缺失填补、偏态变换、特征合成、社区目标编码，以及六种模型的分阶段交叉验证。机器慢时可能要几分钟。结束时终端打印交易条数，以及基线到最终的 \(R^2\) 和 RMSE 降幅。

同一次运行会覆盖两个文件，内容相同：

- `data/processed/ames_analytics_payload.json` — API 启动时读这个文件并缓存在内存里
- `web/src/data/ames_analytics_payload.json` — Vite 在构建页面时打进前端

写完 JSON 之后：

1. 停掉终端 A 的 uvicorn，再按上一节重新启动。进程会一直沿用第一次读到的 payload，只替换磁盘文件不会让已启动的 API 改口。
2. 让终端 B 的 Vite 重新编译。保存 JSON 后开发服务器通常会自动刷新；页面数字仍是旧的，就停掉 `npm run dev` 再开一次。

`payload.meta.generated_at` 在代码里固定为 `2026-11-04`，不能用它判断这次有没有重算。用终端里的完成日志，或文件的修改时间。

如果 `data/raw/ames_housing_full.csv` 不在，加载器会依次向两个 jsDelivr 镜像拉取 Ames Housing 数据，每个请求超时 12 秒，合并去重后写入该 CSV。已经有这份不少于 1460 行且含 `SalePrice` 的文件时，不会再访问网络。

不要在 JSON 缺失时靠「先打开网页」来触发计算。API 发现 `data/processed/ames_analytics_payload.json` 不存在，会在第一次请求里同步跑完整流水线，health 检查会挂起很久。先运行 `python -m src.pipeline`，再启动 uvicorn。

## 测试

在项目根目录、已激活的虚拟环境中：

```powershell
python -m pytest -v
```

`tests/test_server.py` 会请求 `/api/health`、`/api/payload` 和 `/api/simulate`。测试客户端会导入 `src.server`，因此同样必须在项目根目录运行。

数学推导的阅读材料在 `notebooks/ames_feature_engineering_study.ipynb`。Notebook 不是启动工作台的必要步骤，仓库也没有把它列为 `requirements.txt` 的依赖。要用 Jupyter 打开时再单独安装 `jupyter`。

## 排错

**`python` 或 `py` 不是内部或外部命令。**  
安装 Python 3.10+ 并勾选 “Add python.exe to PATH”，重开终端。已安装但命令名不同时，用 `py -0p` 找到解释器，创建虚拟环境时写出完整路径。

**`No module named 'src'` 或 `No module named 'uvicorn'`。**  
当前目录不是项目根，或终端没有使用装过依赖的虚拟环境。先 `cd` 到根目录，再执行 `.\.venv\Scripts\Activate.ps1`（Unix 为 `source .venv/bin/activate`），然后 `python -m pip install -r requirements.txt`。

**`Unable to load Ames Housing dataset from local cache or CDN mirrors.`**  
`data/raw/ames_housing_full.csv` 缺失或行数不够，并且两台镜像都失败。检查网络、代理和防火墙后重试 `python -m src.pipeline`。有现成的 Ames CSV 时，可把它放到 `data/raw/ames_housing.csv` 或 `data/raw/ames_kaggle_train.csv`，加载器会读本地文件并写出合并结果。

**浏览器打得开页面，但 `/api/health` 失败，第 7 页没有 `POST /api/simulate`。**  
API 没启动、崩了，或端口不是 8000。Vite 只把以 `/api` 开头的请求代理到 `http://127.0.0.1:8000`（见 `web/vite.config.ts`）。直接双击打开构建出的 HTML、或用一个没有这份代理配置的静态服务器，健康检查都会失败。页面仍可浏览，估值使用浏览器内的校准公式。

**`Address already in use` 或端口绑定错误。**  
8000 或 5173 上一次的进程还在。在 PowerShell 中查看并结束后重开：

```powershell
Get-NetTCPConnection -LocalPort 8000,5173 -ErrorAction SilentlyContinue |
  Select-Object LocalPort, OwningProcess
Stop-Process -Id <OwningProcess> -Force
```

把 `<OwningProcess>` 换成上一行输出的进程号。只结束你确认是上次留下的 `python` 或 `node`。

**流水线或第一次 health 检查长时间没有输出。**  
交叉验证正在跑，这是正常耗时，不是死锁。等它打印 `[AmesChronicle] Pipeline completed` 或 uvicorn 的启动行。不要同时开两个流水线去写同一对 JSON。

**改了 Python 或 JSON，网页上的 \(R^2\)、RMSE 仍是旧数字。**  
前端图表来自 `web/src/data/ames_analytics_payload.json`，API 来自 `data/processed/` 里的副本和进程内存。确认 `python -m src.pipeline` 已成功结束，然后重启 uvicorn 和 Vite。

**`POST /api/simulate` 返回 422。**  
请求体超出上一节的范围，或字段类型不对（例如把 `overall_qual` 写成小数）。用 `/docs` 里的示例对照。四个页面预设都在合法范围内。

**`npm` 不是内部或外部命令，或 Vite 报 Node 版本过低。**  
安装 Node.js 20 LTS，重开终端，在 `web/` 里重新 `npm install`。

**PowerShell 里执行 `./run_workbench.sh` 没有反应或语法错误。**  
那是 Bash 脚本。在 Windows 上按本文「每次启动」用两个终端即可。若已安装 Git Bash，可以在项目根目录运行 `bash ./run_workbench.sh`，但前提仍是当前 shell 能找到已安装依赖的 `python3` 和 `npm`。虚拟环境里的解释器通常不会自动叫 `python3`，所以 Windows 上更稳妥的是手动启动两个进程。
