# 领域 · Parameter（参数）

> **定位**：技能、Buff 等消费者的局部参数求值与可撤销修正。管参数值描述、单次求值管线、实体级持久化修正、调用期临时修正、撤销锚点与实体销毁清理、值明细和校验。
> **回答什么问题**：某个技能或效果的某个局部参数本次算出来是多少、有哪些持久化/临时修正作用在它上面、修正怎样施加/更新/撤销、求值失败时怎么表现。
> **依赖**：[数值聚合器](../02-核心基线/数值聚合器.md)（单值算术与明细）、[战斗实体](../02-核心基线/战斗实体.md)（实体句柄与级联清理）、[运行时实例](../02-核心基线/运行时实例.md)（`FTcsSourceHandle` 撤销锚点）、[GameplayTag](../02-核心基线/GameplayTag.md)（参数身份与属性引用）。

**审核状态图例**：✅ 已裁决并批准 ｜ ⚠️ 未定 ｜ ❓ 待调研

> **本文件的写法**：只写最终设计与已裁决的契约。裁决过程、比较方案、重开条件与出处记录在族外[交接文档](../../tcs-remake-v2-drafts/未决-Parameter与Attribute-本轮重审交接.md)（早期保全条目 C7–C16 / C44 见 §3，P1–P6 裁决与重开条件见 §5.6）；正文剩余的 ⚠️ 就地指向族外条目。各节对应的裁决条目编号见文末「已裁定（速查）」。
>
> 入口与类型名是已裁的符号。所有涉及实体状态与求值的入口显式带实体句柄（持有者为 World 级，§1.3）。参数拼写、返回类型的 C++ 形态、内部容器与代码模块拆分交实现阶段；外部可观察的成败读数、操作合法性与清理语义由本文件锁定。

---

## 0. 定位与边界 ✅

### 0.1 与 Attribute 的分工 ✅

- **Attribute** 负责实体共享数值状态，以及同实体属性之间的派生随动；**Parameter** 负责技能、Buff 等消费者的局部参数求值与独立修正。两域复用同一套[数值聚合器](../02-核心基线/数值聚合器.md)算术，不因此合并为一个领域，也不因此推出两套账本或两个代码模块。
- **单次求值与跨调用维护分离**：单次参数求值只完成本次计算——不建立持续依赖、不保存业务快照、不发布业务值变化通知。
- **本次调用提供属性读取能力**：Parameter 求值不自行定位 Attribute 服务，所需属性读取能力由组织本次求值的维护者在调用时提供；不为此预建公共求值核心、全局注册中心或新模块。
- **与 Attribute 的接合**：
  - 消费者向 Attribute 施加动态贡献（`ApplyAttrMods`）时，传入的每条 `Operand` 可由 Parameter 求值决定；Attribute 只接收 `double`，不预设 Parameter 形态。
  - Attribute 定义内派生（`DerivedAttrMods`）保持单输入封闭三形式，不与 Parameter 的 `FTcsParamValueDesc` 共用类型（[Attribute](Attribute.md) §6.4）。

### 0.2 不做什么 ✅

- **不托管指定时点求值的业务结果**：C44 要求的“实时求值”与“指定时点求值后保留结果”均受支持，但保留的结果由消费者运行态自持（如投射物、`SkillInstance`、`BuffInstance` 自身字段），随消费者销毁；Parameter 不为求值结果建池、发句柄或做级联清理。
- **不维护持久当前值，不做自动随动**：Parameter 只按次求值；不缓存对外承诺的持久当前值，不自动随属性变化重算并推送。
- **不接管机制/行为分支**：例如羁绊把单体强化改为周围友方扩散、专武把最后一击改为剑刺，属于 Skill / State / Tag 域的机制改造，不塞入 Parameter 域；Parameter 只负责可叠加/可撤销的数值参数。
- **不内置业务语义与宿主词汇**：不内置英雄/职业/技能槽位等宿主词，不内置伤害/治疗/冷却等固定业务公式。
- **持久化修正不自带计时、不以施加者为生命期所有者**：到期撤销由施加它的管理者凭撤销锚点执行；施加者销毁不自动撤销贡献。
- **本轮不提供 Parameter 变更通知**：不接入事件总线、不设订阅入口（§5.2）。
- **本轮不提供次级作用域**：持久化修正只按实体级托管（§1.2）；同实体多实时实例独立修正留作 Skill / State 域重开条件（⚠️ 见[交接文档](../../tcs-remake-v2-drafts/未决-Parameter与Attribute-本轮重审交接.md) §5.6）。
- **本轮暂禁 Parameter 嵌套引用其他 Parameter**：值描述输入仅限常量、属性读取与自定义上下文（§2.1）；同 Def 内嵌套留作重开条件（⚠️ 见[交接文档](../../tcs-remake-v2-drafts/未决-Parameter与Attribute-本轮重审交接.md) §5.6）。

---

## 1. 身份、作用域与持有者 ✅

### 1.1 身份（C8） ✅

- **可独立修正的 Parameter MUST 有对应的 `GameplayTag`**（仅必要条件：可独立修正 ⇒ 有 Tag，不能反推所有有 Tag 的数都必须可修正）。
- 不需要被外部独立修正的局部参数可以不配 `ParameterTag`：仍可正常按 `FTcsParamValueDesc` 求值并接受调用期透传的临时修正，仅跳过实体级持久化修正查询。
- 命名 Tag 不隐含层级匹配（[GameplayTag](../02-核心基线/GameplayTag.md)）：持久化修正按 `ParameterTag` 精确匹配，不因父子关系自动穿透。

### 1.2 作用域（实证自 LAC 敖烈 / 西行取经） ✅（次级作用域 ⚠️）

- **持久化修正作用域**：本轮仅托管**实体级**，键为 `(EntityHandle, ParameterTag)`。来自羁绊、天赋、装备/专武、满级赐福、Buff 等外部来源的参数修正统一施加在目标实体的 `ParameterTag` 上，来源之间互不耦合，消费方无需硬编码来源列表。
- **调用期临时修正**：求值入口接受可选的调用期临时修正列表（由执行上下文动态透传），仅参与本次聚合、不入账、不留存。
- **重开条件 ⚠️**：若后续 Skill / State 域落文时出现“同一实体同时存在多个同名实时实例，且外部必须精准只修正其中某一个实例的同 `ParameterTag`”的真实消费者，再重开次级作用域（见[交接文档](../../tcs-remake-v2-drafts/未决-Parameter与Attribute-本轮重审交接.md) §5.6）。

### 1.3 运行态与持有者 ✅

| 类型 | 含义 |
|---|---|
| `UTcsParamModDef` | 参数修正定义资产：一个必填目标 `ParameterTag`、一个运算带、一个默认 `Operand` |
| `FTcsParamModInstance` | 一条已施加持久化参数修正的运行时对应物。不入 `TTcsInstancePool`，不发单独实例句柄，按撤销锚点成组定位 |
| `FTcsParamValueDesc` | 嵌在消费方 Def 内的参数值描述结构体：可选 `ParameterTag` + 基础值计算描述（§2.1） |

**持有者**：`UTcsParameterSubsystem`（`UWorldSubsystem`）按实体句柄索引本 World 内各实体的持久化参数修正集合。它是本域私有的持有者，不是跨域公共注册中心，不要求与 Attribute 拆成独立代码模块，不触发 [INDEX](../INDEX.md) §2.5 的架构重裁。

- 条目同步增删，不延迟：对某实体首次成功 `ApplyParamMods` 时隐式建立该实体条目，清除入口（§4.3）删除整条目；不设显式实体登记入口，也不需要预先建立参数槽位。
- 宿主 MUST NOT 对已注销的实体句柄调用 `ApplyParamMods`；否则会建出无人清除的条目，留存到 World 销毁。

---

## 2. 值描述与求值契约 ✅

### 2.1 值描述 `FTcsParamValueDesc` ✅（同 Def 嵌套 ⚠️）

`FTcsParamValueDesc` 负责在单次求值中产出聚合器的 `BaseValue`，支持四种形态：

| 形态 | 语义 | 说明 |
|---|---|---|
| 常量 | 固定配置的数值 | 覆盖纯配置型局部参数（如强化次数、固定攻速加成） |
| 多术语线性组合 | `Offset + Σ(Coeff_i × Read(Role_i, AttrTag_i))` | 原生支持单属性缩放、多属性线性组合与跨实体按次读取（如 `Instigator` / `Target`） |
| 曲线 | `FRuntimeFloatCurve(Read(Role, AttrTag))` | 支持内联或外部 `UCurveFloat`，越界按曲线自身外推 |
| 受控自定义扩展口 | 宿主提供的自定义求值器 | 覆盖双属性相乘、已损生命百分比、场上计数等非线性长尾公式；不引入文本表达式解析器 |

- **跨实体按次读取**：多术语线性、曲线与自定义扩展口均可通过本次调用提供的 `AttrReader` 读取上下文中任意角色实体的属性当前值（如周期伤害每跳读取 `Instigator` 当前攻击力）；跨实体只按次读取，不建立跨实体持续维护。
- **角色键边界**：框架不硬编码宿主业务角色词汇（如英雄、Boss）；上下文角色到实体句柄的映射由调用方/上层约定并随本次求值传入。
- **自定义扩展口契约**：必须经本次调用提供的 `AttrReader` 读取属性、遵守必需读取失败即明确失败（C12）；不支持自动随动，不强制实现静态潜在读取清单声明（C14 仅约束自动随动描述）。
- **无环与暂禁嵌套 ⚠️**：Parameter 读 Attribute、Attribute 不读 Parameter，天然无跨域环；本轮暂禁 `FTcsParamValueDesc` 嵌套引用其他 `ParameterTag`，从结构上消除 Parameter 内部环与动态检环成本。若后续同 Def 内确有真实嵌套需求，再作为重开条件引入单 Def 拓扑检环（见[交接文档](../../tcs-remake-v2-drafts/未决-Parameter与Attribute-本轮重审交接.md) §5.6）。

### 2.2 求值管线：`EvaluateParam` ✅

单次求值严格按以下顺序执行：

1. **计算 `BaseValue`**：按 `FTcsParamValueDesc` 与本次传入的上下文、`AttrReader` 求出基础值；任一必需属性读取失败或结果非有限（NaN / Inf）→ 本次求值立即失败。
2. **汇集修正条目**：
   - 若 `FTcsParamValueDesc` 配有 `ParameterTag`，收集 `UTcsParameterSubsystem` 中该实体此 Tag 下的全部未撤销持久化 `FTcsParamModInstance`；未配 Tag 则跳过。
   - 合并本次调用透传的临时修正条目（若提供）。
   - 若调用期临时修正中存在非有限 `Operand` → 本次求值失败。
3. **聚合单值**：将 `BaseValue` 与全部修正条目送入[数值聚合器](../02-核心基线/数值聚合器.md) `EvaluateAggregatedValue`（`Add` / `PercentAdd` / `Mul` / `FlatAdd` 四带 + `OverrideBase` / `OverrideFinal`）。
4. **结果守卫与返回**：最终结果非有限（NaN / Inf）→ 本次求值失败；否则返回成功值。

- **覆盖不能遮蔽失败**：即使持久化或临时修正中存在 `OverrideFinal`，只要 `BaseValue` 计算阶段必需读取失败，本次求值仍明确失败，不以覆盖值掩盖失败。
- **单一失败读数**：返回「成功 + 值」或「失败」，失败与任何合法数值可区分；不隐式回退为 0 或历史值，不把失败原因编入契约（开发构建可写诊断日志）。外层需要兜底时由消费方自行组织。

---

## 3. 结果持有（C44） ✅

- **实时求值**：消费者在需要数值的时刻直接调用 `EvaluateParam`（如周期伤害每跳读取施法者当前攻击力）。
- **指定时点定值**：消费者在指定时点（如投射物发射、Buff 施加瞬间）调用 `EvaluateParam`，若成功则将返回的数值直接存为自身运行态字段（投射物 / `SkillInstance` / `BuffInstance` 自持），后续结算直接读该字段，不受后续属性或参数修正变化影响。
- Parameter 域不为定值结果提供独立存储池、快照对象或句柄；未来若多个消费者域出现高重复的“多参数批量快照袋”共性需求，可向后兼容补纯值类型工具，不改变现有契约。

---

## 4. 持久化修正操作与生命周期 ✅

### 4.1 动态贡献：`ApplyParamMods` / `RemoveParamMods` / `UpdateParamMods` ✅

与 [Attribute](Attribute.md) §4.3 保持对称，三个入口均以单实体撤销锚点（`FTcsSourceHandle`）定位，不为单条贡献建句柄：

- **`ApplyParamMods`**：以一个撤销锚点向存活实体施加一组（1..N 条）参数修正，每条带施加方给出的 `Operand`（未给出时取 `UTcsParamModDef` 默认值）。
  - 仅要求目标实体存活，**不要求 `ParameterTag` 预先建立槽位**。
  - 任一条请求非法（实体无效/已注销、目标 `ParameterTag` 为空、`Operand` 非有限等）→ **整组拒绝，无部分修改**。
- **`RemoveParamMods`**：撤销该锚点下的全部参数修正。锚点未命中（已撤销、已随实体级联清理或从未施加）时无操作，返回未命中，不报错。
- **`UpdateParamMods`**：对该锚点下的整组修正做同形原子替换。
  - 新旧两组按组内序号一一对应，目标 `ParameterTag` 与运算带不变，只换 `Operand`；**保留施加身份与全部 `OrderSeq`**（确保不破坏 `OverrideBase` / `OverrideFinal` 同优先级时的胜出顺序）。
  - 形状不符、锚点未命中、任一新 `Operand` 非有限 → 失败，旧组不变；未命中不隐式变成新施加。
  - 需要增减条目或改变目标/运算带时，先 `RemoveParamMods` 再以新锚点 `ApplyParamMods`。
- **锚点范围**：一个撤销锚点只属于一个目标实体；整组原子性只在单实体内成立，不提供跨实体事务。

### 4.2 无槽位停用 / 唤醒生命周期 ✅

Parameter 域没有 `AddAttributes` / `DisableAttributes` / 唤醒概念：参数修正按实体存活期直接增删，消费方按需随时求值。

### 4.3 实体销毁 ✅

持久化参数修正随实体清除（[战斗实体](../02-核心基线/战斗实体.md) §2.2 级联清理）。宿主注销实体时 MUST 同步调用 `UTcsParameterSubsystem` 的清除入口（名称与签名交实现阶段）：

- 删除该实体的整个条目及其名下全部持久化 `FTcsParamModInstance`。
- 不发通知（本域本轮无通知通道）。
- 不接受 Tag 子集；部分移除只走 `RemoveParamMods`。
- 不清外部持有的撤销锚点；实体句柄永不复用，后续对旧锚点调用 `RemoveParamMods` 按未命中处理（§4.1）。
- 未命中或重复调用时无操作。World 销毁时静默清除剩余条目。
- 清除后，对该旧句柄的 `ApplyParamMods` / `UpdateParamMods` 一律失败。

---

## 5. 可观察行为与校验 ✅

### 5.1 值明细：`EvaluateParamDetail` ✅

- 与 `EvaluateParam` 共用同一求值内核，返回的 `Value` 逐位一致，同时附带本次值描述产出的 `BaseValue` 与[数值聚合器](../02-核心基线/数值聚合器.md) §3.3 聚合明细。
- `EvaluateParam` 失败时 `EvaluateParamDetail` 同样失败。
- 只在调用时按需构造，不缓存，不进入复制或快照；普通 `EvaluateParam` 不构造明细，不触发[01-定位与判据](../01-定位与判据.md) §1.2 非目标② 的常驻留痕。
- 不列逐条贡献来源；需要按来源展示的消费者用自己持有的锚点去对应。典型消费者：技能面板 Tooltip 与开发期排错。

### 5.2 变更通知 ✅

- **本轮不提供 Parameter 变更通知**：不接入事件总线、不设订阅入口。
- 原因：Parameter 不维护持久当前值（无法在修正变化时算出 `OldValue` / `NewValue`）；战斗中按次求值无需订阅，准备阶段面板刷新由宿主既有阵容/羁绊/装备/属性变化事件驱动后按需重算。未来若出现真实消费者，可纯增量补入轻量失效信号。

### 5.3 Def 与编辑器校验 ✅

- **`UTcsParamModDef`**：声明一个必填目标 `ParameterTag`、一个运算带、一个默认 `Operand`。`Priority` 可见性与同源多条 Override 的 Def 校验遵循[数值聚合器](../02-核心基线/数值聚合器.md) §5.2、§6。
- **并入 TCS 统一校验体系**：复用 [Attribute](Attribute.md) §8.3 的专门 EditorSubsystem（经 `IAssetRegistry` 发现全部 TCS Def 含子类）与 UE `FDataValidationContext`（Error / Warning，保存后/手动/命令行触发，不阻止保存，不自定义诊断结构）。
- **分工**：
  - **单 Def `IsDataValid`**：
    - `FTcsParamValueDesc`：常量/系数/偏移有限性、线性项 `AttributeTag` 非空、曲线有效、自定义扩展口非空；
    - `UTcsParamModDef`：目标 `ParameterTag` 必填（Error，对齐 C8）、`Mul` 带默认 `Operand == 0` 报 Warning、同源多条 Override 报 Error。
  - **集中校验（跨资产）**：检查 `FTcsParamValueDesc` 内置形态静态引用的 `AttributeTag` 是否已在项目中声明对应的 `UTcsAttributeDef`；不要求项目内一个 `ParameterTag` 唯一对应一个 Def。
  - **运行期守卫保留**：编辑期只能覆盖可静态分析的部分；自定义扩展口、运行时上下文角色缺失、属性 Disabled/故障、非有限结果仍由 §2.2 运行期守卫兜底。

---

## 6. 句柄门槛与实现选项边界 ✅

- **不新增 `TTcsInstancePool` 句柄**：参数定值结果由消费者自持（§3），持久化参数修正由单实体撤销锚点成组管理（§4.1），均不满足“跨容器引用 + 槽位复用”双门槛（见[未决-核心基线](../../tcs-remake-v2-drafts/未决-核心基线.md) §1）。
- **交实现阶段的选项**（不改变外部可观察契约）：内部存储容器与索引布局、代码模块拆分（是否与 Attribute 同模块）、未正式命名字段的拼写、`FTcsParamValueDesc` 及自定义扩展口的具体 C++ 封装形态、求值返回值的 C++ 包装、清除入口的具体签名。

---

## 待决与重开条件

本域无阻塞落文的未决项；以下两项为按真实消费者驱动保留的重开条件，记录于[交接文档](../../tcs-remake-v2-drafts/未决-Parameter与Attribute-本轮重审交接.md) §5.6：

| 条目 | 当前裁决 | 重开条件 | 族外位置 |
|---|---|---|---|
| 次级作用域 ⚠️ | 本轮仅实体级 `(Entity, ParameterTag)` + 调用期临时修正 | Skill / State 域落文时出现“同实体多实时实例需被外部精准独立修正同一 ParameterTag”的真实消费者 | 交接文档 §5.6 |
| 同 Def 嵌套引用 ⚠️ | 本轮暂禁 `FTcsParamValueDesc` 嵌套引用其他 `ParameterTag` | 后续测试或真实技能/Buff Def 证明同 Def 内确需参数间嵌套引用（届时补单 Def 拓扑检环） | 交接文档 §5.6 |

---

## 已裁定（速查）

编号指[交接文档](../../tcs-remake-v2-drafts/未决-Parameter与Attribute-本轮重审交接.md) §3 的早期保全条目（C）与 §5.6 的本轮 Parameter 裁决条目（P1–P6）。

| 节 | 内容 | 交接条目 |
|---|---|---|
| §0.1 | 两域分工、单次求值分离与属性读取注入 | C9、C10、C11、C14、P4 |
| §0.2 | 不做什么与边界 | C10、C16、P1、P2、P4、P5 |
| §1.1 | 可独立修正必有 Tag 与精确匹配 | C8、Q20 |
| §1.2 | 实体级托管 + 执行期临时修正透传 | C7、P2 |
| §1.3 | 核心符号与 `UTcsParameterSubsystem` 持有者 | P6 |
| §2.1 | `FTcsParamValueDesc` 四形态、跨实体按次读取与暂禁嵌套 | C11、C12、C14、C15、C16、P4 |
| §2.2 | `EvaluateParam` 求值管线与单一失败读数 | C12、Q8、Q9、P4 |
| §3 | C44 实时求值与消费者自持定值结果 | C44、P1 |
| §4.1 | `ApplyParamMods` / `RemoveParamMods` / `UpdateParamMods` 成组锚点 | C7、P3 |
| §4.2–§4.3 | 无槽位停用/唤醒与实体销毁同步清理 | P3、P6 |
| §5.1 | `EvaluateParamDetail` 按需明细 | Q10、P5 |
| §5.2 | 本轮不提供变更通知 | C10、P5 |
| §5.3 | `UTcsParamModDef` 与并入统一编辑期校验 | C8、P5 |
| §6 | 不新增池句柄与 §5.3 实现选项边界 | P1、P3、P6 |
