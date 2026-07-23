# Glass Core Substrates (GCS): Semiconductor Packaging Supply Chain and Roadmap

The semiconductor packaging industry is undergoing a paradigm shift as the transition from conventional organic substrates to **Glass Core Substrates (GCS)** moves from technology validation into active commercial lines.

Driven by massive AI computing demands, glass is poised to replace traditional organic laminates, such as FC-BGA, and challenge silicon interposers in high-performance computing (HPC).

---

## 1. The Technological Revolution: Why Glass?

Conventional organic substrates rely on materials like epoxy resins, which are hitting physical limits in the AI and chiplet era. Glass offers substantial core advantages:

- **Exceptional flatness and rigidity:** Glass provides extreme dimensional stability, which prevents the sub-surface warpage common in large organic packages. This allows for ultra-precise, large-scale panel lithography and ultra-fine pitch interconnect alignment.
- **Coefficient of thermal expansion (CTE) matching:** The CTE of specialized glass is highly aligned with silicon. This minimizes thermal stress, reducing interface cracks and mechanical failures when high-power processors cycle heat.
- **Superior interconnect density:** Glass enables a **10× increase in interconnect density** over organic boards, allowing thousands of more signals to pass through via layouts.
- **Electrical performance:** Glass core substrates reduce power consumption by up to half while boosting data speed and signal integrity by up to **40%** compared with organic alternatives.
---

## 2. Industry Supply Chain Architecture

The glass substrate ecosystem is structured across several critical layers, primarily dominated by deep-tech industrial firms across the United States, Japan, Europe, and South Korea.

```text
[ Raw Materials ]
       ↓
[ Equipment / TGV ]
       ↓
[ Substrate Fab ]
       ↓
[ Platforms / Customers ]
```

### Layer 1: Glass Material Supply

Specialty glass manufacturers supply ultra-thin, low-CTE, and dimensionally stable raw glass panels, typically **30 to 100 micrometers** thick:

- Corning (USA)
- Schott AG (Germany)
- AGC Inc. (Japan)
- Nippon Electric Glass (NEG) (Japan)

### Layer 2: Core Manufacturing Equipment

Manufacturing glass substrates introduces structural brittleness challenges, which require advanced sub-micron processing equipment:

- **Through-Glass Via (TGV) drilling:** *LPKF Laser & Electronics* (Germany) and *Shibuya Corporation* (Japan) provide high-precision laser-induced etching and drilling systems to punch millions of micro-vias without fracturing the glass core.
- **Metallization and plating:** *Lam Research* (USA) provides chemical etching and copper electroplating/sputtering tools required to route conductive paths cleanly through ultra-smooth via sidewalls.
- **Lithography and bonding:** *SUSS MicroTec* and *EV Group (EVG)* deliver temporary bonding, debonding, and panel alignment tools.
- **Dicing, metrology, and inspection:** *DISCO Corporation* handles ultra-precise glass dicing. *KLA Corporation* and *Onto Innovation* deliver automated defect-inspection tools designed for sub-nanometer glass surfaces.
### Layer 3: Substrate Fabricators — The Midstream Race

Substrate providers are aggressively deploying pilot lines to establish volume production and transition into high-yield commercial runs:

- **Absolics** — An SKC subsidiary in South Korea, actively leading near-term commercial execution with an operational advanced line in Georgia, USA.
- **Samsung Electro-Mechanics (SEMCO)** — Running pilot validation at its Sejong facility, shipping prototypes to global hyperscalers, and actively collaborating with *Sumitomo Chemical*.
- **LG Innotek** — Building lines at its Gumi plant with target mass-production pipelines.
- **AT&S** — Exploring massive glass panel format scaling through specialized European packaging competence centers.
- *Other key fabricators include Dai Nippon Printing (DNP) and Toppan.*

### Layer 4: Platform and End Customers

The technology is integrated by major system architecture gatekeepers looking to fuel next-generation data infrastructure, advanced packaging platforms, and chiplet designs:

- **Foundries / OSATs:** *TSMC*, *Intel*, and *Samsung Electronics*.
- **Fabless design leaders:** *NVIDIA*, *AMD*, and *Broadcom*, integrating GCS into high-bandwidth AI accelerators and high-performance computing modules.

---

## 3. Application Roadmap: The Multi-Application Beta

Rather than relying on a single market cycle, the glass substrate ecosystem follows a compounding multi-application roadmap:

1. **Wave 1 — Current focus: AI accelerators and HPC data servers**  
   Solves the immediate thermal and physical warpage limits of multi-chiplet processing footprints.

2. **Wave 2 — Mid-term pipelines: HBM4 integration and co-packaged optics (CPO)**  
   Acts as an optimized 2.5D/3D universal interposer for high-bandwidth memory stacks.

3. **Wave 3 — Long-term horizons: photonic integration**  
   Mounts electronic ICs and photonic ICs (PICs) onto a unified glass layout to bring fiber-optic network pipelines directly into the silicon core.

---

## Key Considerations

- What is the expected mass-production timeline for Samsung and Intel glass substrates?
- How does LPKF's laser technology facilitate TGV creation?
- What are the primary yield-rate bottlenecks in glass substrate fabrication?
- How will glass substrates impact the market share of organic materials like Ajinomoto Build-up Film?
---

# 中文版：玻璃核心基板（GCS）半导体封装供应链与路线图

随着 **玻璃核心基板（Glass Core Substrates，GCS）** 从技术验证阶段进入实际商业生产线，半导体封装行业正在经历一次范式转变。

在庞大的人工智能计算需求推动下，玻璃有望在高性能计算（HPC）领域取代传统有机层压基板，例如 FC-BGA，并对硅中介层形成挑战。

---

## 1. 技术革命：为什么选择玻璃？

传统有机基板依赖环氧树脂等材料，但在人工智能和小芯片（chiplet）时代，这些材料正逐渐触及物理极限。玻璃具备以下显著核心优势：

- **卓越的平整度与刚性：** 玻璃具有极高的尺寸稳定性，可避免大型有机封装中常见的亚表面翘曲问题。这使其能够支持超精密的大尺寸面板光刻以及超细间距互连对准。
- **热膨胀系数（CTE）匹配：** 专用玻璃的热膨胀系数与硅高度匹配，可最大限度降低热应力，并在高功率处理器经历热循环时减少界面裂纹和机械失效。
- **更高的互连密度：** 相比有机板，玻璃可实现约 **10 倍** 的互连密度提升，使更多信号能够通过通孔布局传输。
- **电气性能：** 与有机替代材料相比，玻璃核心基板可将功耗最高降低一半，同时将数据速度和信号完整性提升最高约 **40%**。
---

## 2. 产业供应链架构

玻璃基板生态系统由多个关键层级构成，主要由美国、日本、欧洲和韩国的深科技工业企业主导：

```text
[ 原材料 ]
    ↓
[ 设备 / TGV ]
    ↓
[ 基板制造 ]
    ↓
[ 平台 / 客户 ]
```

### 第 1 层：玻璃材料供应

特种玻璃制造商供应超薄、低热膨胀系数且尺寸稳定的原始玻璃面板，通常厚度为 **30 至 100 微米**：

- 康宁（Corning，美国）
- 肖特集团（Schott AG，德国）
- AGC Inc.（日本）
- 日本电气硝子（Nippon Electric Glass，NEG，日本）

### 第 2 层：核心制造设备

玻璃基板制造面临结构脆性挑战，因此需要先进的亚微米级加工设备：

- **玻璃通孔（TGV）钻孔：** 德国 LPKF Laser & Electronics 和日本 Shibuya Corporation 提供高精度激光诱导蚀刻与钻孔系统，可在不破坏玻璃核心的情况下形成数百万个微通孔。
- **金属化与电镀：** 美国 Lam Research 在化学蚀刻、铜电镀和溅射工具方面占据重要地位，这些工具用于在超光滑通孔侧壁中形成清洁的导电路径。
- **光刻与键合：** SUSS MicroTec 和 EV Group（EVG）提供临时键合、解键合以及面板对准工具。
- **切割、计量与检测：** DISCO Corporation 负责超精密玻璃切割；KLA Corporation 和 Onto Innovation 提供面向亚纳米级玻璃表面的自动缺陷检测工具。
### 第 3 层：基板制造商（中游竞争）

基板供应商正在积极部署试验产线，以建立量产能力，并推动向高良率商业化生产过渡：

- **Absolics**（韩国 SKC 子公司）：凭借其位于美国佐治亚州的先进运营产线，正积极推动近期商业化落地。
- **三星电机（Samsung Electro-Mechanics，SEMCO）：** 在世宗工厂进行试验验证，向全球超大规模云服务商交付原型产品，并与住友化学积极合作。
- **LG Innotek：** 正在其龟尾工厂建设产线，目标是形成量产管线。
- **AT&S**（奥地利）：依托欧洲专业封装能力中心，探索大尺寸玻璃面板格式的规模化应用。
- *其他关键制造商包括 Dai Nippon Printing（DNP）和 Toppan。*

### 第 4 层：平台与终端客户

该技术由主要系统架构把关者进行集成，用于支撑下一代数据基础设施、先进封装平台和小芯片设计：

- **晶圆代工厂 / OSAT：** TSMC、Intel 和 Samsung Electronics。
- **无晶圆厂设计领导者：** NVIDIA、AMD 和 Broadcom 正将 GCS 集成到高带宽 AI 加速器和高性能计算模块中。

---

## 3. 应用路线图：多应用贝塔

玻璃基板生态系统并不依赖单一市场周期，而是遵循复合型的多应用路线图：

1. **第一波：当前重点 — AI 加速器与 HPC 数据服务器**  
   解决多小芯片处理封装尺寸带来的即时热管理和物理翘曲限制。

2. **第二波：中期管线 — HBM4 集成与共封装光学（CPO）**  
   作为面向高带宽内存堆栈的优化型 2.5D/3D 通用中介层。

3. **第三波：长期方向 — 光子集成**  
   将电子 IC 与光子 IC（PIC）安装到统一玻璃布局上，使光纤网络通道能够直接进入硅核心。

---

## 关键考虑事项

- 三星和英特尔玻璃基板的预期量产时间表是什么？
- LPKF 的激光技术如何促进 TGV 的形成？
- 玻璃基板制造中的主要良率瓶颈是什么？
- 玻璃基板将如何影响 Ajinomoto Build-up Film 等有机材料的市场份额？
