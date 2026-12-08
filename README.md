# 联动实验室 · smart-dorm-lab

面向智能宿舍的**自动化规则编排 App**：把「什么情况该开什么设备」写成规则，由规则引擎根据当前环境自动推导设备状态，并完整记录每一次执行的原因、顺序与结果。

> 鸿蒙高级应用开发工程师认证 · 期末大作业 · 主题三
> 作者：Tongteng6 ｜ 独立完成

---

## 一、功能特性

| 模块 | 能力 |
|---|---|
| **环境模拟** | 温度（10–40°C）、光照（0–1000lux）、湿度（0–100%）、人体存在，共 4 项可调输入，拖动实时生效 |
| **规则引擎** | 条件支持 `> >= < <= == !=`，支持 `AND / OR` 组合；单条规则最多 2 个条件 + 2 个动作 |
| **冲突仲裁** | 多条规则争抢同一设备属性时，按「优先级高者胜 → 同级先定义者胜」裁决，落败方记录被拒原因 |
| **动态联动** | **基线重算**：每轮计算从设备基线（全关）出发叠加命中动作，设备状态是环境的确定性函数，条件失效会自动复位 |
| **执行日志** | 记录命中规则数、每个动作的执行顺序、设备前后值，以及「自动复位」变化和被覆盖原因 |
| **场景演练** | 4 组内置场景（白天有人 / 夜间归寝 / 梅雨潮湿 / 无人在寝）+ 自定义场景保存 |
| **数据持久化** | Preferences 落盘规则、设备、环境、日志、场景；杀进程重启后完整恢复 |
| **异常兜底** | 存储 JSON 解析失败逐段回退出厂数据；越界输入钳制；空条件规则拒绝保存 |
| **自动化测试** | 15 条单元测试（自写 14 条），覆盖正常 / 边界 / 异常 |

### 4 类可控设备

| 设备 | 可写属性 |
|---|---|
| 顶灯 LIGHT | 开关、亮度 0–100% |
| 空调 AC | 开关、设定温度 16–30°C |
| 窗帘 CURTAIN | 开合度 0–100% |
| 风扇 FAN | 开关、档位 1–3 |

### 5 条内置规则

| 规则 | 优先级 | 条件 | 动作 |
|---|---|---|---|
| 高温开空调 | P8 | 温度 > 28 **且** 有人 | 空调开、24°C |
| 天黑开灯 | P6 | 光照 < 200 **且** 有人 | 顶灯开、70% |
| 潮湿开风扇 | P5 | 湿度 > 70 | 风扇开、2 档 |
| 白天拉开窗帘 | P5 | 光照 > 800 | 窗帘 80% |
| 白天省电关空调 | P4 | 光照 > 500 **且** 有人 | 空调关（与「高温开空调」构成冲突演示） |

---

## 二、系统架构

```
┌──────────────────────────────────────────────┐
│  UI 层（ArkUI / ArkTS）                       │
│  Index  RuleList  RuleEdit  Log  Scenario     │
└───────────────────┬──────────────────────────┘
                    │ 读取快照 / 发起变更
┌───────────────────▼──────────────────────────┐
│  ViewModel：DormStore（单例状态中枢）          │
│  compute() → 重算 → 落盘                       │
└──────┬────────────────────────────┬──────────┘
       │                            │
┌──────▼─────────────┐   ┌──────────▼──────────┐
│  纯函数引擎          │   │  仓储层              │
│  ConditionEvaluator │   │  RuleRepository      │
│  ConflictResolver   │   │  PreferencesStore    │
│  RuleEngine         │   │  （Preferences）     │
└──────┬─────────────┘   └─────────────────────┘
       │
┌──────▼───────────────────────────────────────┐
│  Model：Device / EnvState / Rule / LogEntry  │
└──────────────────────────────────────────────┘
```

**核心设计**：`engine` 层为**纯函数**，不依赖 Context、不读写存储、不触发 UI，因此可直接被单元测试调用；所有副作用集中在 `repository` 与 `DormStore`。

### 规则引擎执行流程

```
① 收集启用规则（优先级降序、创建时间升序）
② 条件求值（AND 全真 / OR 一真）
③ 动作展开（targetKey = deviceId.property）
④ 冲突仲裁（优先级 → 创建时间 → 序号）
⑤ 应用：设备回到基线 → 叠加胜出动作
⑥ 记录：对「上一状态 → 当前状态」做差异比对
   · 规则造成的 → 标注来源规则
   · 其余变更   → 标注「自动复位」
```

---

## 三、开发环境

| 项 | 版本 / 说明 |
|---|---|
| IDE | DevEco Studio 5.0.13.230 |
| SDK | HarmonyOS 5.0.5(17) |
| 语言 / 框架 | ArkTS + ArkUI（声明式） |
| 应用模型 | Stage 模型 |
| 数据持久化 | `@kit.ArkData` Preferences |
| 测试框架 | `@ohos/hypium` 1.0.21 |
| 构建工具 | hvigor 5.17.6 |
| 设备 | HarmonyOS 模拟器 `Huawei_Phone`（phone_x86） |
| 系统 | Windows 11 |

---

## 四、运行方法

### 方式一：DevEco Studio（推荐）

1. **File → Open**，选择本仓库根目录，等待 **Sync** 完成
2. 配置签名：**File → Project Structure → Project → Signing Configs**，勾选 **Automatically generate signature**，按提示登录华为账号
3. 启动模拟器：**Tools → Device Manager → Local Emulator → Huawei_Phone ▶**
4. 顶部运行配置选择 **`entry`**，点击 ▶ 运行（快捷键 `Shift + F10`）
5. 首次进入应用后，前往 **场景页 → 恢复出厂设置**，写入内置示例数据

### 方式二：命令行构建（无需打开 IDE）

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1
```

产物：`entry/build/default/outputs/default/entry-default-unsigned.hap`

---

## 五、目录结构

```
smart-dorm-lab/
├── AppScope/                     # 应用级配置与资源
├── entry/src/main/ets/
│   ├── common/                   # 常量、展示格式化
│   ├── model/                    # Device / EnvState / Rule / Scenario / LogEntry / Samples
│   ├── engine/                   # ConditionEvaluator / ConflictResolver / RuleEngine
│   ├── repository/               # PreferencesStore / RuleRepository
│   ├── viewmodel/                # DormStore（状态中枢）
│   └── pages/                    # Index / RuleList / RuleEdit / Log / Scenario
├── entry/src/test/               # 单元测试（Hypium）
├── docs/                         # 需求说明书、验收手册、截图
├── scripts/build.ps1             # 命令行构建脚本
└── README.md
```

---

## 六、自动化测试

### 运行方式

- **IDE**：右键 `entry/src/test/RuleEngine.test.ets` → **Run**
- **命令行**：

```powershell
$env:DEVECO_SDK_HOME = "D:\dev\DevEco Studio\sdk"
& "D:\dev\DevEco Studio\tools\node\node.exe" `
  "D:\dev\DevEco Studio\tools\hvigor\bin\hvigorw.js" test --no-daemon
```

### 用例清单（15 条，自写 14 条）

| 编号 | 类型 | 用例 | 预期 |
|---|---|---|---|
| T01 | 正常 | 单条件命中 | 温度 30 → 空调开 |
| T02 | 正常 | 双条件 AND 命中 | 30°C + 有人 → 空调开 |
| T03 | 正常 | AND 缺一不命中 | 30°C + 无人 → 空调不开 |
| T04 | **边界** | 临界值不触发 | 温度 28.0，`> 28` 不触发 |
| T05 | **边界** | 刚过临界值触发 | 温度 28.1 → 触发 |
| T06 | 正常 | 冲突优先级仲裁 | P10 胜 P3，落败记 rejected |
| T07 | 正常 | 停用规则不参与 | disabled 规则被忽略 |
| T08 | **异常** | 越界输入钳制 | 湿度 150 → 修正为 100 |
| T09 | **异常** | 空条件规则拒绝 | 校验失败，不参与计算 |
| T10 | 正常 | 序列化往返 | JSON 往返后规则仍可执行 |
| T11 | 正常 | 排序契约 | 优先级降序、同级先定义者优先 |
| T12 | 正常 | 无人关空调回归 | 有人 30°C 开空调 → 变无人后关闭 |
| T13 | 正常 | 条件失效回归 | 光照 150 开灯 → 拉到 900 自动关灯，窗帘开 80% |
| T14 | 正常 | 湿度回落回归 | 湿度 80 开风扇 → 回落到 50 自动停 |

### 真实运行结果

```
Tests run: 15, Failure: 0, Error: 0, Pass: 15, Ignore: 0
```

覆盖情况：**正常 11 条 / 边界 2 条 / 异常 2 条**，满足「至少 6 条，覆盖正常、边界、异常」的要求。

---

## 七、界面截图

以下截图均来自 HarmonyOS 模拟器（Huawei_Phone，1260×2720）的实际运行画面。

| 首页 · 设备联动 | 规则列表 |
|---|---|
| <img src="docs/images/01-home.jpeg" width="330" /> | <img src="docs/images/02-rules.jpeg" width="330" /> |
| 环境滑块实时驱动设备：30.5°C + 有人 → 空调自动开启 | 5 条规则，支持启停、点击编辑、长按删除 |

| 规则编辑 | 执行日志 |
|---|---|
| <img src="docs/images/03-edit.jpeg" width="330" /> | <img src="docs/images/04-log.jpeg" width="330" /> |
| 条件 / 动作 / 优先级 / AND-OR 组合逻辑配置 | 执行顺序与**冲突被拒**记录（红字标注被谁覆盖） |

| 场景演练 | |
|---|---|
| <img src="docs/images/05-scenario.jpeg" width="330" /> | |
| 4 组内置场景、自定义场景保存、恢复出厂设置 | |

---

## 八、演示录屏

### 12 秒动图（README 内直接播放）

![演示动图](docs/demo/demo-preview.gif)

### 完整录屏（23 秒 · H.264 · 720×1554）

- **在线播放**：<https://github.com/Tongteng6/smart-dorm-lab/blob/main/docs/demo/demo.mp4>
- **直接下载**（若浏览器不内嵌播放，用这个链接另存后本地播放）：<https://github.com/Tongteng6/smart-dorm-lab/raw/main/docs/demo/demo.mp4>
- **仓库内文件**：[docs/demo/demo.mp4](docs/demo/demo.mp4)

> 录制方式：通过 `hdc` 对模拟器逐帧抓屏（约 4 帧/秒）后合成 H.264（Main Profile / yuv420p / faststart）。
> 画面为应用**真实运行结果**，无剪辑、无二次合成界面。

演示内容（时间点已按实际画面核对）：

| 时间 | 画面 |
|---|---|
| 0–2s | 初始状态：26°C / 300lux / 45% / 有人，4 台设备全关 |
| 2–4s | 温度拖到 31°C → 命中「高温开空调」，空调自动开启、设定 24°C |
| 4–6s | 光照拖到 880lux → 命中「白天拉开窗帘」，窗帘自动开到 80% |
| 6–8s | 光照降到 160lux → 命中「天黑开灯」，顶灯自动开启 70%；**窗帘同时自动复位关闭** |
| 8–10s | 应用「白天有人」场景（29°C/900lux）→ **顶灯自动熄灭**（条件失效复位），空调因高优先级保持开启 |
| 10–14s | 执行日志：命中 3 条 / 执行 3 个动作 / **拒绝 1 个**，红字写明被哪条规则覆盖 |
| 14–18s | 返回首页并**退出应用** |
| 18–23s | 重新打开应用：环境数值、设备状态、规则全部恢复（持久化验证） |

---

## 九、技术文档

| 文档 | 说明 |
|---|---|
| [软件需求说明书](docs/需求说明书.md) | 功能、业务规则、数据模型、接口、分工、测试、验收 |
| [功能验收与演示手册](docs/验收与演示手册.md) | 逐功能验证步骤、边界与异常验证、录屏脚本 |

---

## 十、已知限制

- 设备**不提供手动开关**：状态完全由规则引擎根据环境计算，符合「自动化编排」的产品定位
- 单条规则最多 2 个条件 + 2 个动作（UI 限制，数据结构本身不限制）
- 未接入真实硬件与云平台，环境数据由模拟器提供

---

## License

[MIT](LICENSE)
