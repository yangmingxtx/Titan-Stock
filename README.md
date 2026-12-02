# Titan-Stock
擎天智投是一款面向A股的自动交易软件，由 “擎天智选” 与 “擎天智投” 两大中枢构成：擎天智选是智能选股策略中枢，负责挖掘并筛选交易标的；擎天智投是智能交易逻辑中枢，负责把选股结果转化为可执行的买卖决策。选股与交易两端打通，形成从 “选什么” 到 “自动买” 的闭环。
"Qingtian Zhitou" is an automated trading software tailored for A-shares, consisting of two core components: "Qingtian Zhixuan" and "Qingtian Zhitou". "Qingtian Zhixuan" serves as the intelligent stock selection strategy hub, responsible for exploring and filtering trading targets; "Qingtian Zhitou" acts as the intelligent trading logic hub, tasked with transforming stock selection results into executable buy and sell decisions. The integration of stock selection and trading forms a closed loop, transitioning from "selecting what" to "automatically buying".


面向 A 股与场内 ETF 的个人量化交易辅助客户端。

软件以自定义板块文件（`.blk`）作为信号源，通过 Windows 界面自动化驱动同花顺 PC 独立交易端（F1 买入 / F2 卖出）完成委托，并内置网格交易、做 T、止盈止损监控、持仓管理、定时任务与验证码识别，形成「选股 → 信号 → 下单 → 风控 → 记录」的完整闭环。

软件简介：
https://www.52so.vip/zdjy/

------------软件下载-[4选1]------------

【百度网盘】
https://pan.baidu.com/s/1FrVm8O-GolpLLFX7AyVdgQ?pwd=javs

【夸克网盘】
https://pan.quark.cn/s/392a518ba5c6

【小飞机网盘】
https://share.feijipan.com/s/zkfiWBTM

【移动云盘】
https://yun.139.com/shareweb/#/w/i/2yA8Xux08z1rz

软件列表：
https://52so.vip/zdjy/soft.php


> ⚠️ 本项目仅供个人学习与研究使用，不构成任何投资建议。实盘交易风险由使用者自行承担，请遵守所在券商、交易所及当地法律法规的要求。

---

## 目录

- [功能特性](#功能特性)
- [技术栈](#技术栈)
- [运行环境](#运行环境)
- [快速开始](#快速开始)
- [打包发布](#打包发布)
- [目录结构](#目录结构)
- [配置说明](#配置说明)
- [常见问题](#常见问题)
- [免责声明](#免责声明)
- [第三方组件与许可](#第三方组件与许可)

---

## 功能特性

### 自动交易

- **板块驱动**：读取通达信 / 同花顺自定义板块文件作为买卖信号，支持 6 位裸码与 7 位 `【1xxxxxx】` 格式，兼容 GBK / UTF-8 编码。
- **四类板块独立开关**：买入板块、卖出板块、自动打板、做 T 买 / 卖，可分别启用。
- **毫秒级下单**：通过窗口消息直投 F1 / F2 按键完成委托，配合弹窗清理与焦点守卫，避免窗口被抢焦点。
- **交易控制**：平均分配仓位 / 指定金额、单笔买卖上限、预估资金校验、可用余额与可买数量校验、当日交易去重、买入涨幅区间过滤、可配置股票代码前缀排除。
- **委托结果处理**：从剪贴板读取合同编号；未取到合同编号时不做重复重试，直接处理下一笔，避免重复下单。
- **日志留痕**：逐笔交易日志与统计面板，支持按日查看。

### 网格交易

独立标签页，针对个股或场内 ETF 做区间网格：

- 以添加标的时的当日涨幅为基准，按相对涨跌幅触发买入 / 卖出，避免"越卖越少"的比例失真。
- 卖出比例按「股票余额 + 冻结数量」计算，保证每次卖出数量稳定。
- 高级参数：
  - **移动止盈（Trailing Stop）**：从最高点回撤超过阈值自动锁利，支持跨日重置
  - **ATR 动态间距**：按平均真实波幅自适应调整买卖阈值
  - **趋势过滤**：按均线偏离与斜率决定暂停 / 仅买入 / 仅卖出
  - **定时重置基准**：按设定周期重新锚定基准涨幅
  - **多级网格**：分层设置买卖档位
  - **止盈止损**：支持单标的与全局两级
  - **资金风控**：可用资金低于阈值时暂停买入或停止全部交易
  - 最小保留持仓、买卖次数上限、涨停不卖、价格来源（现价 / 买一~卖五 / 涨停 / 跌停）

### 做 T（T+0 日内回转）

- 在 T+1 制度下通过「先卖后买」或「先买后卖」完成日内回转。
- 独立的做 T 买入 / 卖出板块与交易比例，价格来源可选买一~买五、卖一~卖五或现价。
- 本地持仓与冻结数量同步更新，并记录做 T 流水。

### 止盈止损监控

- **高位止盈**：持仓涨幅达到阈值自动卖出，支持检测间隔、冷却时间与排除名单。
- **回撤止损**：跌幅达到阈值自动卖出，支持绝对值与分钟级对比两种模式。

### 持仓与资金

- 从同花顺客户端复制持仓与可用资金数据，自动识别验证码，结果落入本地持仓快照。
- 买入 / 卖出后同步增减股票余额、可用余额与冻结数量。
- 持仓变化实时反映到界面表格。

### 定时任务

- **定时清仓**：设定时间点，到点自动刷新持仓并把可卖标的写入卖出板块。
- **定时启动**：设定时间点自动开启自动交易。
- **跨日维护**：自动清理当日交易记录与计数。

### 行情、信号与图表

- 实时行情与涨跌停价、盘口数据。
- 内置均线突破、MACD 金叉/死叉、RSI 超买/超卖、量价齐升/齐跌等策略信号。
- K 线图查看（日线 / 分时）。

### 验证码识别

- 内置 `ths_captcha_lib`，对同花顺验证码做截图定位与识别。
- 支持字符模板库匹配、图像处理识别，以及可选的模型 / 大模型 API 识别方案。

### 辅助工具

`tdx_trader_module/` 提供独立小工具：同花顺进程管理与关闭、一键清仓图形界面。

---

## 技术栈

| 分类 | 组件 |
| --- | --- |
| 语言 / 运行时 | Python 3.13（Windows 64 位） |
| 图形界面 | PyQt5、qframelesswindow（可选无边框） |
| 数据处理与绘图 | pandas、numpy、matplotlib |
| 行情数据 | 内置 `adata`（东方财富 / 腾讯 / 新浪 / 百度 / 同花顺多源聚合）、新浪行情、腾讯行情、东方财富搜索、easyquotation、akshare（兜底） |
| Windows 自动化 | pywinauto、pywin32、keyboard、psutil |
| 验证码识别 | OpenCV、Pillow、字符模板库；可选 torch / transformers / scikit-learn / 大模型 API |
| 本地服务 | Tornado（内置 `trest` 框架） |
| 打包 | PyInstaller（单文件 onefile） |

---

## 运行环境

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows 10 / 11 64 位 |
| Python | 3.13（源码运行） |
| 交易客户端 | 同花顺 PC 独立交易端 `xiadan.exe`，需**已启动并登录**券商账户 |
| 屏幕 | 建议 1920×1080 及以上，100%~125% 缩放；窗口初始 1302×1082，可自由拖拽调整 |
| 权限 | 建议与同花顺交易端使用相同权限运行（若交易端以管理员启动，本程序也需一致） |
| 网络 | 启动时需联网完成版本校验 |

---

## 快速开始

### 方式一：使用发行版

1. 在仓库的 **Releases** 页面下载最新版 `擎天智投.exe`。
2. 双击运行（单文件模式，首次启动解压稍慢属正常现象）。
3. 按界面提示完成首次配置（见下方「首次配置」）。

### 方式二：源码运行

```bat
python -m venv .venv
.venv\Scripts\activate

pip install PyQt5 qframelesswindow pandas numpy matplotlib requests lxml beautifulsoup4 ^
            pywin32 pywinauto psutil keyboard easyquotation

python strategy_generator.py
```

说明：

- `adata` 行情库已随仓库放置在 `adata-main/`，无需单独安装，但运行前该目录必须存在。
- 若需要验证码深度学习识别，请另行安装 `ths_captcha_lib/requirements.txt` 中的可选依赖（体积较大，且会引入 torch）。
- 主程序为单文件模块脚本，请直接以脚本方式运行，不要通过 `import` 调用。

### 首次配置

1. 启动同花顺独立交易端并登录账户。
2. 打开软件「设置」，选择 `xiadan.exe` 所在路径。
3. 设置自定义板块文件目录（通达信 / 同花顺的 `T0002\blocknew`）。
4. 设置买入 / 卖出板块名称与仓位、比例参数后保存配置。
5. 点击「开始自动交易」或使用全局热键（默认 `Ctrl+5` 启动、`Ctrl+6` 停止）。

---

## 打包发布

项目使用 PyInstaller 单文件模式打包：

```bat
python -m PyInstaller --noconfirm --clean "擎天智投.spec"
