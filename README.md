# 格物实验室 · 鲁教版初中化学 / 物理 3D 交互课件

把课本里看不见的过程，做成**能动手、算得对、断网能放**的 3D 实验课件。

![课件封面：对蜡烛及其燃烧的探究](courses/chem-exp/thumbs/candle-step.jpg)

- **在线总入口（39 门）**：<https://chaojibai.github.io/gewu-lab/>
- **化学分入口（16 门）**：<https://chaojibai.github.io/gewu-lab/courses/chem-exp/>
- **物理分入口（23 门）**：<https://chaojibai.github.io/gewu-lab/courses/physics-exp/>
- **许可**：CC BY-NC 4.0 —— 可教学、可分享、可署名改编，**不可商用、不可售卖**

> ⚠️ **非官方声明 · 请知悉**
> 本项目与**山东教育出版社**及**鲁教版教材**无任何合作、授权或隶属关系；
> 所做 3D 演示均为自制教学演示，**均非官方版本**，亦非官方配套资源。
> 「鲁教版」仅用于说明课件所参照的教材册次、章节顺序与课程标准，不代表出版社立场或背书。

---

## 这是什么

一个面向初中化学、物理课堂与自学的 **three.js 交互课件库**。每门课件是**一个独立的 HTML 文件**，内联了 three.js 运行库和全部几何、材质、交互逻辑；不请求 CDN、不依赖服务器，下载后断网双击即可打开。

课件解决的不是"把教材搬到屏幕上"，而是三类课本难以呈现的东西：

1. **看不见的微观过程** —— 电解水时气体体积比、钠原子与氯原子的电子转移、氯化钠在水中的扩散、水的天然循环；
2. **做不了或难以重复的实验** —— 蜡烛火焰分层测温、白磷与红磷的燃烧条件对比、鸡蛋壳碳酸钙定量测定、电磁感应条件；
3. **读数与现象的关系** —— 电流表/电压表/弹簧测力计/温度计等读数由场景中的模型实时计算，**不是预先录好的时间线脚本**。

仓库共收录 **39 门**：化学 16 门 + 物理 23 门。根目录 `index.html` 是二者合一的总入口，支持搜索、筛选、沉浸预览与上一课/下一课连续浏览。

---

## 一览：39 门怎么分布

| 学科 | 册次 | 门数 | 构成 |
|---|---|---:|---|
| 化学 | 八年级全一册 | 6 | 5 个学生必做实验 + 1 个跨学科实践 |
| 化学 | 九年级上册（六三制） | 6 | 5 个单元探究 + 1 个必做实验 |
| 化学 | 九年级下册 | 4 | 4 个学生必做实验 |
| **化学小计** | **三册** | **16** | **10 必做实验 + 5 单元探究 + 1 跨学科实践** |
| 物理 | 八上（五四制） | 8 | 7 个课标实验 + 1 个拓展课件 |
| 物理 | 八下 | 5 | 5 个课标实验 |
| 物理 | 九上 | 8 | 7 个课标实验 + 1 个拓展课件 |
| 物理 | 九下 | 2 | 2 个课标实验 |
| **物理小计** | **四册** | **23** | **21 个课标必做实验 + 2 个跨学科拓展** |
| **合计** | **7 个册次** | **39** | 化学部分合计 **127 个分步演示** |

> 说明：三处入口的课件数均为实际索引数——总入口 39、化学 16、物理 23。旧版 README 中的 "15 / 21" 为早期统计，已按仓库现状更正。

---

## 编写依据与编排逻辑

### 一、化学：按教材单元 + 学生实验序列

化学课件以鲁教版初中化学三册为主序列，以教材单元标题和"学生实验"编号为锚点：

| 册次 | 编排依据 | 覆盖内容 |
|---|---|---|
| 八年级全一册 | 学生实验 1–5 + 跨学科实践活动 1 | 基本技能、水的组成、氧气、二氧化碳、燃烧条件、简易净水器 |
| 九年级上册 | 2024 版六三制教材第一至第三单元 + 学生实验 3 | 蜡烛燃烧、氯化钠的形成、水的天然循环、溶解微观过程、溶液配制 |
| 九年级下册 | 学生实验 7–10 | 粗盐提纯、酸碱性质、金属性质、鸡蛋壳中碳酸钙含量测定 |

> 五四制九年级对应的是全一册，单元顺序与六三制不同；总入口按六三制单元顺序展示，并在册次说明中标注了这一差异。

### 二、物理：按课标实验编号 4.1.x / 4.2.x

物理课件按鲁教版（五四制）四册编排，每门课件在元数据中标注课标实验编号：

| 编号段 | 类别 | 门数 | 对应实验 |
|---|---|---:|---|
| 4.1.1 – 4.1.9 | **测量类** | 9 | 质量、密度、温度、长度与时间、速度、力、电流、电压、电阻 |
| 4.2.1 – 4.2.12 | **探究类** | 12 | 沸腾、摩擦、液体压强、浮力、杠杆、反射、平面镜、凸透镜、螺线管磁场、电磁感应、串并联、欧姆定律 |
| 拓展 1 / 拓展 2 | **跨学科实践** | 2 | 眼睛与眼镜、制作调光台灯 |

### 三、跨学科实践（3 门）

| 课件 | 所属 | 真实任务 |
|---|---|---|
| 自制简易净水器 | 化学 · 八年级全一册 | 卵石 / 石英砂 / 活性炭 / 蓬松棉分层装填，过滤吸附后"澄清 ≠ 可饮用" |
| 眼睛与眼镜 | 物理 · 八上第三章 | 眼球剖面、凹/凸透镜与光路，在视网膜上成像 |
| 制作调光台灯 | 物理 · 九上第十五章 | 电源、开关、滑动变阻器、小灯泡与电表的实际接线与调节 |

---

## 课件清单（按册次）

点课件名进入在线交互版本；每个文件名对应仓库中一个可单独下载的 `*-step.html`。

### 化学 · 八年级全一册（6 门）

| 章节 | 课件 | 看点 | 分步 |
|---|---|---|---:|
| 学生实验 1 · 基本技能训练 | [化学实验基本技能训练](https://chaojibai.github.io/gewu-lab/courses/chem-exp/luhe-skill-step.html) | 药品取用、酒精灯加热、仪器洗涤 | 6 |
| 学生实验 2 · 水的组成 | [水的组成及变化的探究](https://chaojibai.github.io/gewu-lab/courses/chem-exp/luhe-water-step.html) | 电解水、氢气与氧气、体积比 2:1 | 8 |
| 学生实验 3 · 氧气 | [氧气的实验室制取与性质](https://chaojibai.github.io/gewu-lab/courses/chem-exp/luhe-o2-step.html) | 高锰酸钾制氧、排水集气、带火星木条复燃 | 8 |
| 学生实验 4 · 二氧化碳 | [二氧化碳的实验室制取与性质](https://chaojibai.github.io/gewu-lab/courses/chem-exp/luhe-co2-step.html) | 大理石 + 稀盐酸、向上排空气、石灰水检验 | 8 |
| 学生实验 5 · 燃烧条件 | [燃烧条件的探究](https://chaojibai.github.io/gewu-lab/courses/chem-exp/luhe-burn-step.html) | 白磷与红磷、燃烧三要素、灭火 | 8 |
| 跨学科实践活动 1 | [自制简易净水器](https://chaojibai.github.io/gewu-lab/courses/chem-exp/waterfilter-step.html) | 分层过滤、吸附、澄清与可饮用的区别 | 8 |

### 化学 · 九年级上册（6 门）

| 章节 | 课件 | 看点 | 分步 |
|---|---|---|---:|
| 第一单元 第二节 体验化学探究 | [对蜡烛及其燃烧的探究](https://chaojibai.github.io/gewu-lab/courses/chem-exp/candle-step.html) | 火焰三层、外焰最热、产物检验、熄灭白烟 | 8 |
| 第二单元 第一节 原子 | [氯化钠的形成](https://chaojibai.github.io/gewu-lab/courses/chem-exp/nacl-step.html) | 钠原子与氯原子的电子转移、离子与晶格 | 10 |
| 第三单元 第一节 运动的水分子 | [水的天然循环](https://chaojibai.github.io/gewu-lab/courses/chem-exp/watercycle-step.html) | 蒸发、降水、三态变化 | 9 |
| 第三单元 第三节 物质在水中的溶解 | [氯化钠溶于水的微观过程](https://chaojibai.github.io/gewu-lab/courses/chem-exp/dissolved-step.html) | 溶解、水合离子、扩散 | 8 |
| 第三单元 溶液组成的定量表示 | [配制一定溶质质量分数的溶液](https://chaojibai.github.io/gewu-lab/courses/chem-exp/peizhi-step.html) | 称量、量取、溶解、装瓶 | 8 |
| 学生实验 3 | [配制一定溶质质量分数的氯化钠溶液](https://chaojibai.github.io/gewu-lab/courses/chem-exp/luhe-peizhi-step.html) | 100 g 6% 氯化钠溶液的必做实验版 | 8 |

### 化学 · 九年级下册（4 门）

| 章节 | 课件 | 看点 | 分步 |
|---|---|---|---:|
| 学生实验 8 | [粗盐中难溶性杂质的去除](https://chaojibai.github.io/gewu-lab/courses/chem-exp/luhe-cuyan-step.html) | 溶解、过滤、蒸发 | 8 |
| 学生实验 7 | [常见酸、碱的化学性质](https://chaojibai.github.io/gewu-lab/courses/chem-exp/luhe-acidbase-step.html) | 指示剂、酸与金属、中和、氧化物 | 8 |
| 学生实验 9 | [常见金属的物理性质和化学性质](https://chaojibai.github.io/gewu-lab/courses/chem-exp/luhe-metal-step.html) | 金属活动性、与酸反应、置换 | 7 |
| 学生实验 10 | [测定鸡蛋壳中碳酸钙的含量](https://chaojibai.github.io/gewu-lab/courses/chem-exp/luhe-eggshell-step.html) | 盐酸反应、排水量气、质量分数计算 | 7 |

### 物理 · 八上（8 门）

| 章节 | 课件 | 编号 |
|---|---|---|
| 第四章 第一节 质量及其测量 | [用托盘天平测量物体的质量](https://chaojibai.github.io/gewu-lab/courses/physics-exp/tianping-step.html) | 课标 4.1.1 |
| 第四章 第三节 测量物质的密度 | [测量固体和液体的密度](https://chaojibai.github.io/gewu-lab/courses/physics-exp/density-step.html) | 课标 4.1.2 |
| 第一章 第四节 | [用刻度尺测量长度，用表测量时间](https://chaojibai.github.io/gewu-lab/courses/physics-exp/length-time-step.html) | 课标 4.1.4 |
| 第一章 第三节 速度的测量 | [测量物体运动的速度](https://chaojibai.github.io/gewu-lab/courses/physics-exp/speed-step.html) | 课标 4.1.5 |
| 第三章 第二节 光的反射 | [探究光的反射定律](https://chaojibai.github.io/gewu-lab/courses/physics-exp/reflection-step.html) | 课标 4.2.6 |
| 第三章 第三节 平面镜成像 | [探究平面镜成像的特点](https://chaojibai.github.io/gewu-lab/courses/physics-exp/plane-mirror-step.html) | 课标 4.2.7 |
| 第三章 第五节 凸透镜成像 | [探究凸透镜成像的规律](https://chaojibai.github.io/gewu-lab/courses/physics-exp/convex-lens-step.html) | 课标 4.2.8 |
| 第三章 跨学科实践 | [眼睛与眼镜](https://chaojibai.github.io/gewu-lab/courses/physics-exp/eye-glasses-step.html) | 拓展 1 |

### 物理 · 八下（5 门）

| 章节 | 课件 | 编号 |
|---|---|---|
| 第六章 第二节 弹力 | [用弹簧测力计测量力](https://chaojibai.github.io/gewu-lab/courses/physics-exp/spring-step.html) | 课标 4.1.6 |
| 第六章 第四节 摩擦力 | [探究滑动摩擦力大小与哪些因素有关](https://chaojibai.github.io/gewu-lab/courses/physics-exp/friction-step.html) | 课标 4.2.2 |
| 第七章 第二节 液体压强 | [探究液体压强与哪些因素有关](https://chaojibai.github.io/gewu-lab/courses/physics-exp/liquid-pressure-step.html) | 课标 4.2.3 |
| 第八章 第二节 阿基米德原理 | [探究浮力大小与哪些因素有关](https://chaojibai.github.io/gewu-lab/courses/physics-exp/buoyancy-step.html) | 课标 4.2.4 |
| 第九章 第一节 杠杆 | [探究杠杆的平衡条件](https://chaojibai.github.io/gewu-lab/courses/physics-exp/lever-step.html) | 课标 4.2.5 |

### 物理 · 九上（8 门）

| 章节 | 课件 | 编号 |
|---|---|---|
| 第十一章 第一节 温度及其测量 | [用常见温度计测量温度](https://chaojibai.github.io/gewu-lab/courses/physics-exp/thermometer-step.html) | 课标 4.1.3 |
| 第十四章 第一节 电流 | [用电流表测量电流](https://chaojibai.github.io/gewu-lab/courses/physics-exp/ammeter-step.html) | 课标 4.1.7 |
| 第十四章 第三节 电压 | [用电压表测量电压](https://chaojibai.github.io/gewu-lab/courses/physics-exp/voltmeter-step.html) | 课标 4.1.8 |
| 第十五章 第三节 电阻的测量 | [用电流表和电压表测量电阻](https://chaojibai.github.io/gewu-lab/courses/physics-exp/resistance-step.html) | 课标 4.1.9 |
| 第十一章 第三节 汽化与液化 | [探究水在沸腾前后温度变化的特点](https://chaojibai.github.io/gewu-lab/courses/physics-exp/boiling-step.html) | 课标 4.2.1 |
| 第十四章 第二 / 四节 | [探究串联电路和并联电路中电流、电压的特点](https://chaojibai.github.io/gewu-lab/courses/physics-exp/series-parallel-step.html) | 课标 4.2.11 |
| 第十五章 第一节 | [探究电流与电压、电阻的关系](https://chaojibai.github.io/gewu-lab/courses/physics-exp/ohm-step.html) | 课标 4.2.12 |
| 第十五章 跨学科实践 | [制作调光台灯](https://chaojibai.github.io/gewu-lab/courses/physics-exp/dimmer-lamp-step.html) | 拓展 2 |

### 物理 · 九下（2 门）

| 章节 | 课件 | 编号 |
|---|---|---|
| 第十八章 第二节 电生磁 | [探究通电螺线管外部磁场的方向](https://chaojibai.github.io/gewu-lab/courses/physics-exp/solenoid-step.html) | 课标 4.2.9 |
| 第十八章 第五节 磁生电 | [探究导体在磁场中运动时产生感应电流的条件](https://chaojibai.github.io/gewu-lab/courses/physics-exp/induction-step.html) | 课标 4.2.10 |

---

## 每门课件里有什么

以 [`candle-step.html`](https://chaojibai.github.io/gewu-lab/courses/chem-exp/candle-step.html) 为例：8 个步骤从「先看蜡烛」→「点燃看火焰」→「外焰最热」→「产物一：水」→「产物二：二氧化碳」→「熄灭与白烟」→「得出结论」→「迁移思考」，每步都同时改变 3D 场景、读数区与引导文字。

**化学器材库**（`ChemKit.SPEC` 元数据契约）

每件器材发布 `id / title / size_m / size_u / origin / palette / triangles` 等元数据：真实米制尺寸与场景尺寸分离，摆放只用场景尺寸，读数与板书用米制尺寸。已建模的器件包括：烧杯 100 mL、锥形瓶 250 mL、酒精灯、试管 20×200 mm、漏斗 + 滤纸、蒸发皿 90 mm、水槽、集气瓶 250 mL、量筒 50 mL、铁架台、分液漏斗、玻璃棒。分子模型采用 CPK 配色、原子半径与键长键角数据。

**物理仪器与场景**

托盘天平（含砝码）、量筒、刻度尺、停表与斜面小车、激光笔与平面镜、光具座与凸透镜、弹簧测力计与钩码、压强计、溢水杯、杠杆与支架、实验室温度计与体温计、电流表、电压表、滑动变阻器、螺线管与小磁针、蹄形磁铁与灵敏电流计。

**读数与"诚实标注"**

所有读数与现象由模型计算，界面明确标注"以上数值由示意模型算出，用于比较高低、远近、快慢，不是实测数据"。这一说明刻意常驻，避免把示意值误认为实验测量值。

**交互与教学细节**

- 分步演示：上一步 / 下一步 / 步骤圆点，步骤切换时器材与视角做补间过渡，不会瞬移；
- 逐步机位：步骤声明 `cam` 时镜头平滑推移，用户一拖动/滚轮就立即中断补间，控制权交还给人；
- 随堂检测：部分步骤带选项与「换一题」，答错可重试；
- 手机适配：步骤面板改为底部抽屉，默认只露把手与标题，不遮挡 3D 主体；
- 目录页：搜索课题/章节/探究问题、学科与册次筛选、深浅色切换、卡片内沉浸预览（`iframe`）、上一课 / 下一课、返回顶部。

---

## 操作

**课件内**

| 操作 | 效果 |
|---|---|
| 拖动空白处 / 单指拖动 | 旋转视角 |
| 滚轮 / 双指捏合 | 缩放 |
| `←` / `→` | 上一步 / 下一步 |
| 「上一步」「下一步」按钮、步骤圆点 | 分步演示 |
| 「重置视角」 | 回到当前步骤声明的机位 |
| 选项按钮、「换一题」 | 随堂检测 |
| 手机端点底部把手 | 展开 / 收起步骤面板 |

**目录页**：点击卡片在本页预览，右上角按钮在新窗口打开；卡片上的「下载」按钮把单个 HTML 存到本地。

---

## 技术说明

- **单文件 HTML**：每门课件约 0.9 MB，内联 three.js **r147**（Copyright 2010–2022 Three.js Authors，MIT 声明保留在文件内）与全部几何/材质；无 CDN、无外部字体、无外部图片请求。
- **本地可用**：课件本体双击即可离线打开；目录页本体同样可直接 `file://` 打开，化学封面图随仓库 `thumbs/` 目录一起下载即可。
- **目录页体积**：总入口约 57 KB，化学分入口约 36 KB，物理分入口约 18 KB。
- **渲染约定**：不用自定义 `ShaderMaterial`（r147 下一次材质编译失败会中断渲染循环）；透明材质使用 `MeshPhysicalMaterial` 的 `transmission / thickness / attenuation` 语义，配合 `PMREMGenerator`。
- **目录索引**：总入口内嵌 `BOOKS` 数据（册次 → 课程 → 章节、引导问题、步骤数、封面、配色），三个入口页面共用同一套课件链接。
- **历史文件**：`courses/physics-exp/` 下保留少量早期简版页面（如 `ammeter.html`）与 `style.css`；总入口只索引 `*-step.html`。

---

## 目录结构

```text
.
├── index.html                    # 总入口：化学 + 物理，39 门
├── LICENSE                       # CC BY-NC 4.0 许可全文与署名要求
├── NOTICE.md                     # 第三方参考与许可声明
├── courses/
│   ├── chem-exp/
│   │   ├── index.html            # 化学分入口：16 门
│   │   ├── *-step.html           # 16 个化学课件（单文件）
│   │   └── thumbs/               # 化学封面图
│   └── physics-exp/
│       ├── index.html            # 物理分入口：23 门
│       ├── *-step.html           # 23 个物理课件（单文件）
│       ├── *.html                # 早期简版页面（非总入口索引）
│       ├── style.css
│       └── thumbs/               # 物理封面图
```

---

## 怎么用

### ① 在线浏览 / 下载

打开 <https://chaojibai.github.io/gewu-lab/>，用搜索框输入课题、章节或探究问题，点卡片进入 3D 交互；卡片上的「下载」按钮可把单文件 HTML 存到本地。

### ② 直接取单个课件离线用

每个 `*-step.html` 本身就是完整课件。下载后断网双击即可打开，适合发给学生、拷到机房，或嵌进自己的课件里。

### ③ 本地整体打开

Clone 或 Download ZIP 后，直接双击根目录 `index.html`，即可浏览全部 39 门（封面图依赖 `courses/*/thumbs/`，随仓库一并下载即可）。

> **已知事项**：课件左上角的「← 目录」指向早期文件 `../目录.html`，该文件未随仓库发布。在线使用时用浏览器「返回」即可；离线打开时请以根目录 `index.html` 作为目录页。

---

## 边界声明

- **非官方**：本项目与山东教育出版社及鲁教版教材无合作关系，所做 3D 演示均非官方版本，不是出版社或教材编写方提供、审定、授权或背书的官方配套资源；「鲁教版」仅用于标注所参照的教材册次与章节顺序。
- **示意而非实测**：器材尺寸、模型参数与读数为教学示意，用于比较与理解规律，不冒充实验测量值或考古式复原数据。
- **不逐字对应**：课件依相关教材与课程标准编写，力求准确，但不保证与任一特定版本教材逐字对应；内容仅供教学参考，因使用本课件产生的任何后果不由本项目承担。
- **权利方联系**：使用第三方教材名称属描述性引用，不构成商标、版权或合作关系暗示；如权利方认为有不妥之处，请联系维护者，将及时调整或下架。

---

## 标签

`threejs` · `webgl` · `chemistry` · `chemistry-education` · `physics` · `physics-engine` · `education` · `educational-project` · `middle-school` · `interactive-courseware` · `single-file` · `offline-first`

---

## 许可与署名

- **本作品以 CC BY-NC 4.0 授权**：可教学、可分享、可署名后改编，**不可商用、不可售卖**；传播需注明作者「格物实验室（GEWU LAB）」、标注许可链接，改动需注明「已修改」。
- 版权：© 2026 格物实验室（GEWU LAB）。许可正文见 [LICENSE](LICENSE)，摘要见 <https://creativecommons.org/licenses/by-nc/4.0/deed.zh>。
- 第三方参考（仅参考做法与参数，未复制代码 / 文案 / 美术素材）：
  - **three.js（r147）** —— MIT License，© 2010–2023 three.js authors；内联于各课件，MIT 声明保留在文件内。
  - **tongjiang-lab（铜匠实验室）** —— CC BY-NC 4.0；单文件 3D 课件形态受其其中一个课件启发。
  - **Codrops: Transparent Glass and Plastic in Three.js** —— 引用其关于 `thickness` 折射原理的观点。
  - **molecular-lab** —— 分子模型 CPK 配色、原子半径、键长键角数据。
  - 详见 [NOTICE.md](NOTICE.md)。
