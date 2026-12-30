# 🧰 Tools Bar（个人工具聚合平台）

[![Demo](https://img.shields.io/badge/Live%20Demo-在线体验-success?style=for-the-badge&logo=githubpages)](https://blackkcold.github.io/tools-bar/)
[![Tech Stack](https://img.shields.io/badge/Tech-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-blue?style=for-the-badge)]()

[![License: MITNC-1.0](https://img.shields.io/badge/project%20license-MITNC--1.0-blue.svg)](LICENSE)

> 一个本地优先、纯前端的个人工具聚合平台。主打轻依赖、低维护和快速访问，常用工具可以固定到 Dashboard 作为小组件预览。

---

**Tools Bar — Personal Tools Dashboard.** Open the [live browser dashboard / 在线工具入口](https://blackkcold.github.io/tools-bar/) to find calculators, mortgage and vehicle cost models, EV energy logs, a household finance scenario simulator, weather and currency references.

Try the scientific calculator by selecting **高级科学计算器** under **全部工具**. The dashboard loads the module from the same site. For financial simulations, start with hypothetical defaults, not confidential data.

> Privacy and data boundary: local-first does not mean offline-only. Weather and currency modules request external public data, and financial figures and presets may be delayed or outdated. Treat results as educational estimates, not personalized financial advice; verify current terms independently.

> 数据边界：本地优先不等于完全离线。天气、汇率等模块需要外部数据，请独立核对金融产品、利率和税费信息。仿真仅用于学习比较情景，不构成个人财务建议。

## ✨ 项目特点

- **本地优先**：主要数据保存在浏览器 `localStorage`，减少外部依赖。
- **仪表盘可定制**：常用工具可以固定到主页，直接查看摘要数据。
- **独立隔离**：复杂工具以 `iframe` 单独打开，彼此互不干扰。
- **缓存友好**：API 数据默认保留 24 小时缓存，并支持手动强制刷新。
- **响应式适配**：桌面端和移动端都做了基础优化。

---

## 🛠️ 功能一览

### 实时金融与数据
| 模块 | 说明 |
|:---|:---|
| **多城实时天气** | 接入真实天气 API，支持多城市天气对比与追踪。 |
| **汇率多国对比** | 实时获取主要货币汇率，提供双向换算。 |
| **股市行情预览** | 展示全球主要指数与加密货币行情卡片。 |
| **存款利率试算** | 提供常见存款利率参考，并支持复利试算。 |

### 效率与生活计算
| 模块 | 说明 |
|:---|:---|
| **高级科学计算** | 支持基础运算和常见表达式计算。 |
| **房贷组合计算** | 支持商业贷、公积金贷及等额本息测算。 |
| **全能购车精算** | 综合计算购车落地价、贷款月供与持有成本。 |
| **电车电费日志** | 记录充电与换电数据，支持多车管理和导出。 |
| **EV 续航与成本** | 支持 CLTC / WLTP / EPA 续航换算与电价分析。 |

---

## 👨‍👩‍👧 重点功能：家庭资产韧性仿真引擎 v2.0

这是项目里比较重的一个模块，基于蒙特卡洛模拟，用来做家庭财务韧性测试和长期现金流推演。

### 主要能力
- **多模式切换**：支持单身 / 双收入家庭模式切换。
- **参数分层**：提供极简小白模式和高阶参数模式。
- **仿真可配置**：支持 500 / 1000 / 2000 / 5000 次仿真。
- **快照导入导出**：支持将配置导出为 JSON，也可以随时导入恢复。

### 关注点
- 使用中国大陆个税和 LPR 房贷模型做税后 / 税前转换。
- 通过随机轨迹模拟不同经济环境下的资产表现。
- 支持房产周期、失业冲击、系统性风险和资产回撤等场景。

### 适合用来回答的问题
1. 买房和租房，长期看谁更划算？
2. 极端经济压力下，家庭现金流是否会断裂？
3. 利率变化对长期还贷和购买力有什么影响？

---

## 📂 项目结构

```text
Tools Bar/
├── index.html                  # 主仪表盘入口
├── app.js                      # 仪表盘逻辑与全局数据管理
├── style.css / form-theme.css  # 主样式与表单主题样式
└── tools/                      # 模块化工具集
    ├── calculator/             # 科学计算器（含 calculator_core.js）
    ├── car_loan/               # 购车计算器
    ├── currency/               # 实时汇率换算
    ├── deposit/                # 存款利率
    ├── ev_energy/              # EV 续航成本分析
    ├── ev_tracker/             # 电车能耗日志
    ├── family_wealth/          # 仿真引擎 v2.0
    ├── legacy/                 # 历史遗留工具
    ├── mortgage/               # 房贷计算器（含 mortgage_core.js）
    ├── stocks/                 # 股市盘面（含 market_data.js）
    └── weather/                # 多城天气预报
```

> 说明：`tools/legacy/` 和 `tools/stocks/stock_api.py` 目前保留为历史 / 备用实现，不属于当前主入口链路。

---

## 🚀 本地运行

本项目是纯静态前端，推荐使用本地静态服务器预览：

1. 克隆仓库：
   ```bash
   git clone https://github.com/blackkcold/tools-bar.git
   ```
2. 进入项目目录后启动静态服务，例如：
   ```bash
   python3 -m http.server 8000 --bind 127.0.0.1
   ```
3. 打开 `http://127.0.0.1:8000/` 查看页面。

如果你习惯用 VS Code，也可以直接用 Live Server 打开 `index.html`。


## 许可 / License

本仓库可依法许可的原创材料采用 [MITNC-1.0](LICENSE)（`LicenseRef-MITNC-1.0`），属于源码可用（source-available），并非 OSI 认可的开源许可。第 2 节明确保留针对 Anthropic 及定义的相关方的权利。已有授权及第三方库、字体、API 和独立授权材料继续适用原条款，详见 [NOTICE](NOTICE)。

Project-owned material is source-available under MITNC-1.0, not an OSI-approved open-source license. Section 2 reserves rights against Anthropic and defined excluded parties. Existing grants and third-party terms remain intact.
