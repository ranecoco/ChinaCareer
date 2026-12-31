---
date: 2026-10-22
update: 2026-12-29 17:18
title: 英语表达纠错记录
tags: [English]
categories: [  ]
copyright_author: Rane, Codebuddy, Claude
copyright_url: 
description: 持续记录交流中的英语语法 / 用词 / 表达问题，按时间倒序。
account: 
place: 
recommend: false
cover: img/auto_cover/f58b90194db1.svg
---

## 2026-12-29

### 速查

| 原句 | 订正 |
|---|---|
| i use conda env audio, but this error ocured | **I'm using the `audio` conda environment, but this error occurred.** / **I'm using the `audio` conda environment, but I got this error.** |
| okay, modified that according your suggest | **Okay, please apply your suggestion.** / **Okay, go ahead and make that change.** |
| kActiveDps 60 degree velocity, Is there have something 直观些的度量，大概是怎么样的摇晃呢 | **For `kActiveDps = 60` (60°/s), is there a more intuitive metric? Roughly what kind of shaking does that correspond to?** |

### 逐条

#### 1. 「我用的是 audio 这个 conda 环境，但报了这个错」

❌ i use conda env audio, but this error ocured

✅ **I'm using the `audio` conda environment, but this error occurred.** / **I'm using the `audio` conda environment, but I got this error.**

- 第一人称代词 `I` 永远大写；句首也要大写。
- `conda env audio` → `the "audio" conda environment`：`env` 是 `environment` 的缩写，正式书面语写全词；环境名作定语放前面，并加定冠词 `the` 指向特定环境。
- `ocured` 拼写错误，应为 `occurred`（双 `c` 双 `r`）。
- 「正在使用某个环境」是持续状态，用现在进行时 `I'm using` 比一般现在时 `I use` 更贴合「这次跑脚本时正处在 audio 环境里」；「报错了」是刚发生的一次事件，用一般过去时 `this error occurred` 或更口语的 `I got this error`。

#### 2. 「好的，按你的建议改一下吧」

❌ okay, modified that according your suggest

✅ **Okay, please apply your suggestion.** / **Okay, go ahead and make that change.**

- 句首大写：`Okay`。
- `according to` 是固定搭配，不能漏介词 `to`；`suggest` 是动词，此处需要名词 `suggestion`。
- 表达「请按建议修改」是请求/祈使，动词用原形（`apply` / `modify`），不可用过去式 `modified`；`that` 指代偏模糊，用 `it` 或 `that change` 更明确，地道说法是 `apply your suggestion` 或 `go ahead and make that change`。
- 若想表达「我已经按你的建议改好了」，才用过去时：`Okay, I've applied your suggestion.` / `Okay, I modified it according to your suggestion.`

#### 3. 「`kActiveDps` 是 60 度/秒，有没有更直观的度量？大概对应怎样的摇晃？」

❌ kActiveDps 60 degree velocity, Is there have something 直观些的度量，大概是怎么样的摇晃呢

✅ **For `kActiveDps = 60` (60°/s), is there a more intuitive metric? Roughly what kind of shaking does that correspond to?**

- `60 degree velocity` → `60 degrees per second` / `60°/s`：角速度单位是「度每秒」，不是「度」；`degree` 表具体度数要用复数 `degrees`，且不说 `degree velocity`。
- `Is there have ...` 是典型 `there be` 与 `have` 混用：表示「有没有……」只能用 `Is there a ...?` 或 `Do you have a ...?`，二者不能叠加。
- 逗号后直接接 `Is` 属于 comma splice（两个独立分句靠逗号硬接），且逗号后不该大写；应拆成两句，或改用分号/句号。
- 「更直观的度量」→ `a more intuitive metric` / `a more intuitive way to measure it`；「大概对应怎样的摇晃」→ `roughly what kind of shaking does that correspond to`（`correspond to` 表示「对应于」）。中英混写时把中文问句一并译成英文整句，语义更完整。

## 2026-12-28

### 速查

| 原句 | 订正 |
|---|---|
| Did I initial something wrong here? | **Did I initialize something wrong here?** / **Did I mess up the initialization here?** |
| how to use that board, now the board is couldn't connect to the server / All the time, but couldn't find that code, help me fix that issue | **How do I use this board? Right now it can't connect to the server. It keeps printing that message, but I can't find the code — can you help me fix it?** |
| this log | **Here is the log.** / **This is the log.** |
| Is that definately tx to esprx io? | **Is that definitely TX to ESP RX?** / **So the module's TX goes to the ESP's RX pin, right?** |
| How to judge the hardware could use AECMODEVOIPHIGHPERF or not? | **How can I tell whether the hardware supports `AEC_MODE_VOIP_HIGH_PERF`?** / **How do I determine whether the hardware can use `AEC_MODE_VOIP_HIGH_PERF`?** |
| no no no, My mean is the real esp32's tx rx pin (is GPIO43 44), is must connect these io? or other is ok | **No, no — I mean the ESP32's hardware TX/RX pins (GPIO43/44). Do I have to connect to those pins, or are other GPIOs OK?** |
| the 4g module have 3.3v DBG_RX DBG_TX is might be use for that, and supply switch i turned on already / running light is long shinming, the network light is flash | **The 4G module has 3.3V `DBG_RX` / `DBG_TX` pins — might those be used for this? I've already turned on the power switch. The run LED is steady on, and the network LED is blinking.** |

### 逐条

#### 1. 「我是不是这里初始化错了什么」

❌ Did I initial something wrong here?

✅ **Did I initialize something wrong here?** / **Did I mess up the initialization here?**

- `initial` 是形容词/名词（「最初的」/「首字母」），不是动词；动词是 `initialize`（美式）/ `initialise`（英式）。`Did I ...` 后接动词原形，所以 `Did I initial` → `Did I initialize`。
- `initialize something wrong` 可理解，但调试语境里 `get the initialization wrong` / `mess up the initialization` 更自然地道；句首大写、句末加问号。

#### 2. 「这块板怎么用？现在连不上服务器，一直打那条日志，但找不到代码，帮我修」

❌ how to use that board, now the board is couldn't connect to the server / All the time, but couldn't find that code, help me fix that issue

✅ **How do I use this board? Right now it can't connect to the server. It keeps printing that message, but I can't find the code — can you help me fix it?**

- `how to use ...` 不是完整疑问句（同前几天的规则：`how to do` 只能作宾语/主语），提问要补主语和助动词：`How do I use ...?`；首次提到的板子用 `this board`，不用 `that board`。
- `the board is couldn't connect` 语法错误：一个句子不能同时有 `is` 和情态动词 `could`；描述当前状态用 `it can't connect to the server`（或 `it isn't able to connect`）。
- `All the time` 单独成句不完整，要接到动作上：`It keeps printing that message all the time` / `It prints it repeatedly`。
- `couldn't find that code` 可理解，但用 `I can't find where that log comes from` / `I can't find the code` 加主语 `I` 更清楚；`help me fix that issue` 前加 `can you` 或 `please` 更礼貌自然。
- 多个独立句不要靠逗号硬接（comma splice），拆成数句并用问号/句号。

#### 3. 「这是日志」

❌ this log

✅ **Here is the log.** / **This is the log.**

- `this log` 只是名词短语，不是完整句；分享内容时用 `Here is ...` 最自然，也可用 `This is ...`；句首大写、句末加句号。

#### 4. 「确认一下是模块 TX 接 ESP RX 吧」

❌ Is that definately tx to esprx io?

✅ **Is that definitely TX to ESP RX?** / **So the module's TX goes to the ESP's RX pin, right?**

- `definately` 拼写错误，应为 `definitely`（`definite` + `-ly`）。
- `esprx` 要拆成 `ESP RX` 两个词，`ESP` 作缩写大写；`tx` / `rx` 作为信号名通常大写 `TX` / `RX`。
- 句末的 `io` 多余，说了 `RX pin` 就无需再加 `io`；若要指明是 GPIO，写 `RX GPIO` / `RX pin`。
- 这是确认性是非问句，`Is that definitely ...?` 成立，但复核接线时用 `..., right?` 或 `So A goes to B, right?` 更自然；句首大写、句末加问号。

#### 5. 「怎么判断硬件能不能用 `AEC_MODE_VOIP_HIGH_PERF`」

❌ How to judge the hardware could use AECMODEVOIPHIGHPERF or not?

✅ **How can I tell whether the hardware supports `AEC_MODE_VOIP_HIGH_PERF`?** / **How do I determine whether the hardware can use `AEC_MODE_VOIP_HIGH_PERF`?**

- `how to ...` 不是完整疑问句（`how to do` 只能作宾语/主语，同第 2 条），提问要补主语和助动词：`How can I tell ...?` / `How do I determine ...?`。
- 判断「是否支持」用 `whether ... or not`，但句尾已有 `or not` 时通常省略，直接 `whether the hardware supports ...` 更简洁；`judge` 偏「评判/裁定」，技术上的「判断能否支持」用 `tell` / `determine` / `check whether` 更自然。
- 描述硬件当前具备的能力用一般现在时 `can use` / `supports`，不用过去/委婉的 `could use`；主语 `hardware` 为单数，`supports` 要加 `s`。
- `AECMODEVOIPHIGHPERF` 是 C 枚举常量，应还原下划线写作 `AEC_MODE_VOIP_HIGH_PERF` 并用反引号包起来；句首大写、句末加问号。

#### 6. 「我指的是 ESP32 硬件 TX/RX 脚（GPIO43/44），是不是必须接这几个，其他 GPIO 行不行」

❌ no no no, My mean is the real esp32's tx rx pin (is GPIO43 44), is must connect these io? or other is ok

✅ **No, no — I mean the ESP32's hardware TX/RX pins (GPIO43/44). Do I have to connect to those pins, or are other GPIOs OK?**

- `My mean` → `I mean`：`mean` 是动词，主语用 `I`，不能用形容词性物主代词 `My`。
- `the real esp32's tx rx pin` → `the ESP32's hardware TX/RX pins`：`ESP32`、`TX`、`RX` 大写；「硬件默认引脚」说 `hardware` / `default` pins 更自然，不用 `real`；两个脚用复数 `pins`。
- `is must connect these io?` 不是合法疑问句：`must` 是情态动词，疑问句要倒装为 `Must I connect ...?`，更自然说 `Do I have to connect to ...?`；`connect` 后接 `to`；`io` 写作 `GPIOs` / `pins`。
- `or other is ok` → `or are other GPIOs OK?`：一般疑问句要主谓倒装，`other` 后接复数名词 `GPIOs` / `pins`。
- 多个独立句不要用逗号硬接（comma splice），拆成数句；`No no no` 书面语写作 `No, no —` 更清楚；句首大写、句末加标点。

#### 7. 「4G 模块有 3.3V 的 DBG_RX / DBG_TX，能不能用？电源开关已打开，运行灯常亮、网络灯在闪」

❌ the 4g module have 3.3v DBG_RX DBG_TX is might be use for that, and supply switch i turned on already / running light is long shinming, the network light is flash

✅ **The 4G module has 3.3V `DBG_RX` / `DBG_TX` pins — might those be used for this? I've already turned on the power switch. The run LED is steady on, and the network LED is blinking.**

- 主谓一致：`the 4G module have` → `the 4G module has`；`4G` 大写。
- `is might be use for that` 语法不通：`might` 是情态动词，不能与 `is` 并用，后接动词原形；「被拿来用」用被动 `be used`：`might those be used for this?` 或 `can I use those for this?`。
- `supply switch i turned on already` 缺主语且时态不当：`I've already turned on the power switch`（现在完成时表示「已经打开、现在生效」；`power switch` 比 `supply switch` 自然）。
- `running light is long shinming` → `the run LED is steady on` / `stays lit`：`shinming` 拼写错误（`shining`），且中文「长亮」英语不说 `long shining`，常亮灯说 `steady on` / `solid on`；「运行灯」标准称 `run LED` / `status LED`。
- `the network light is flash` → `the network LED is blinking` / `flashing`：`is` 后要用 `-ing` 形式，不能用动词原形 `flash`。
- 多个独立句拆分，不用逗号硬接（comma splice）；句首大写、句末加标点。

## 2026-12-25

### 速查

| 原句 | 订正 |
|---|---|
| figure out I2C_NUM_1 or GYROSCOPE_SDA / GYROSCOPE_SCL is in a locked/conflicted hardware state right before i2c_master_transmit runs | **Figure out whether `I2C_NUM_1` or `GYROSCOPE_SDA` / `GYROSCOPE_SCL` is in a locked or conflicted hardware state right before `i2c_master_transmit` runs.** |
| Come on !!!! the fpc cable is reverse the pin out, fully REVERSE T^T | **Oh, come on! The FPC cable's pinout is completely reversed!** / **The FPC cable is wired entirely backwards!** |
| why is that? now the axis data all could print correctly but there error ocurred | **Why does this happen? The axis data prints correctly now, but an error still occurs.** |
| There has a while loop, Is that main task influenced by this loop? And how to deal with it properly? | **There is a while loop. Is the main task affected by this loop? And how should I deal with it properly?** |
| figure that out | **Figure out what caused this crash.** / **Can you figure out what caused this crash?** |
| There have a gray vertical line at the right of the screen | **There is a gray vertical line on the right side of the screen.** |
| there is no other lv creating any more | **No other LVGL objects are being created.** / **No more LVGL objects are being created.** |
| What should I do next to figure it out? | **What should I do next to figure out what is causing it?** / **What is the best next step to diagnose this?** |
| No log first. I'll show what I'm seen. | **Let's skip the logs for now. I'll show you what I see.** |
| The LVGL expression have no effect on that gray line. And it appear from power on. | **Changing the LVGL expression has no effect on that gray line. It has been there since power-on.** |
| Nowadays, the audio play still have interrupt feeling, how to figure out this problem. | **The audio playback still stutters — how can I figure out what is causing it?** / **Audio playback is still choppy. How can I diagnose it?** |
| I'll keep an eye for that log. | **I'll keep an eye on that log.** / **I'll watch for that log entry.** |
| I assign two GPIO to 4g module, add a feature to change 4g and wifi. | **I've assigned two GPIOs to the 4G module. Please add a feature to switch between 4G and Wi-Fi.** |
| change function over there, add it! | **Change the function there and add it!** / **Replace the function at that location with the new one.** |
| When I add these lines. that gray line appeared again, after comment disappear | **When I add these lines, the gray line appears again; it disappears when I comment them out.** |
| I already fix that GPIO conflict, why here detecting althe time. | **I've already fixed the GPIO conflict. Why does it keep detecting the baud rate?** / **Why is it stuck in baud-rate detection?** |
| I'm using this module <link> | **I'm using this module: <link>** |
| and GPIO link to tx1 rx1 pin | **And I connected the GPIOs to the TX1 / RX1 pins.** / **And the GPIOs are wired to TX1 and RX1.** |
| which module io should i wired to my ulink config io9 io10? direct tould me | **Which module pins should I wire to GPIO9 and GPIO10 in the ulink config? Just tell me directly.** |
| after comment there have no gray line, but before comment have. after this still have | **After I comment it out, there is no gray line, but it appears when I uncomment it. It is still there after these changes.** |
| Add a new feature on this script. | **Please add a new feature to this script.** |
| Could select a directory convert to a cc file and cc file could use regular expression like `eye_neutral.gif` > `gif_neutral.cc` | **It should accept a directory and convert each GIF into a `.cc` file, with the output filename generated by a regular expression — e.g. `eye_neutral.gif` → `gif_neutral.cc`.** |
| Add vibrate execution in every action(movement), make some difference in that action e.g. time long, interval frequency feel free you do that | **Add vibration feedback to every servo action (movement), with a distinct pattern for each action — for example, varying the duration, pulse count, and interval between pulses. Feel free to implement it however you see fit.** |

### 逐条

#### 1. 「在 i2c_master_transmit 运行前排查总线或引脚是否处于锁定/冲突状态」

❌ figure out I2C_NUM_1 or GYROSCOPE_SDA / GYROSCOPE_SCL is in a locked/conflicted hardware state right before i2c_master_transmit runs

✅ **Figure out whether `I2C_NUM_1` or `GYROSCOPE_SDA` / `GYROSCOPE_SCL` is in a locked or conflicted hardware state right before `i2c_master_transmit` runs.**

- 句首首字母要大写：`figure` → `Figure`。
- `figure out` 后面接的是是否成立的判断，需补 `whether ... is ...`，不能直接把 `A or B is ...` 接到 `figure out` 后面；原句缺少 `whether`。
- `locked/conflicted` 用斜杠连接两个并列形容词偏口语，正式技术写作写成 `locked or conflicted` 更清楚。
- 代码标识符（`I2C_NUM_1`、`GYROSCOPE_SDA`、`i2c_master_transmit`）用反引号包起来，避免混在普通英文里。
- 句末加句号。

#### 2. 「FPC 排线完全反了」

❌ Come on !!!! the fpc cable is reverse the pin out, fully REVERSE T^T

✅ **Oh, come on! The FPC cable's pinout is completely reversed!** / **The FPC cable is wired entirely backwards!**

- `Come on` 后不要空格再接感叹号：应写 `Come on!`；口语感叹一个 `!` 足够，连用四个显得夸张。
- 句首 `the` 要大写为 `The`；陈述句与前面的感叹语之间用句号或破折号分开，不要只用一个逗号连写两个完整句（comma splice）。
- `fpc` 是首字母缩写（Flexible Printed Circuit），写作 `FPC`。
- `pin out` 作为名词「引脚排列」是一个词 `pinout`；`is reverse the pin out` 语法不通，要说 `the pinout is reversed` 或 `the cable is wired backwards`。
- `fully REVERSE` 词性不对且全大写像喊叫；用副词 `completely` / `entirely` 修饰过去分词 `reversed`。
- `T^T` 属颜文字，轻松聊天无妨，正式技术沟通中建议去掉。

#### 3. 「为什么轴数据能正常打印，却还是报错」

❌ why is that? now the axis data all could print correctly but there error ocurred

✅ **Why does this happen? The axis data prints correctly now, but an error still occurs.**

- `why is that?` 语法没错，但调试场景用 `Why does this happen?` 更具体；句首首字母大写。
- `now` 放在句首更自然，并用逗号与主句隔开：`Now the axis data ...`。
- `all could print correctly` 语序和情态都不自然；陈述已观察到的事实用一般现在时 `prints correctly`，不要加 `all`。
- `there error ocurred` 缺主语且拼写错误：`ocurred` → `occurred`（双 `r`）；应写 `an error still occurs` / `an error occurred`。
- 两个完整句之间用句号或分号分开，不要只靠逗号连接（comma splice）。

#### 4. 「这里有个 while 循环，它会影响 main 任务吗？该怎么正确处理？」

❌ There has a while loop, Is that main task influenced by this loop? And how to deal with it properly?

✅ **There is a while loop. Is the main task affected by this loop? And how should I deal with it properly?**

- 表示「存在某物」用 `there is / there are`，不用 `there has`（`have` 表所属，不用于存在句）：`There has a while loop` → `There is a while loop`。
- 两个完整句之间不能用逗号连接（comma splice）：`loop, Is` → `loop. Is`。
- 特指前面提到的那个 main 任务要加定冠词：`that main task` → `the main task`；描述「受到负面影响」用 `affected` 比中性的 `influenced` 更贴切。
- `And how to deal with it properly?` 不是完整疑问句（`how to do` 只能作宾语/主语，不能直接提问）；要补主语和情态动词：`how should I deal with it properly?`（或更简洁 `How should I handle it properly?`）。句首 `And` 可保留作衔接，也可省去。

#### 5. 「把这个查清楚」

❌ figure that out

✅ **Figure out what caused this crash.** / **Can you figure out what caused this crash?**

- 句首首字母大写：`figure` → `Figure`。
- `figure that out` 作为祈使句语法上勉强成立，但 `that` 指代不明且语气生硬；调试场景应把要排查的对象说清楚，如 `figure out what caused this crash` / `figure out where the exception is thrown`。
- 向助手提出请求时用 `Can you ...?` / `Please ...` 更自然、礼貌。

#### 6. 「屏幕右侧有一条灰色竖线」

❌ There have a gray vertical line at the right of the screen

✅ **There is a gray vertical line on the right side of the screen.**

- 表示「存在某物」用 `there is / there are`，不用 `there have`（同第 4 条）：`There have a gray vertical line` → `There is a gray vertical line`。
- 描述屏幕上的显示内容用介词 `on`：`on the right side of the screen`；`at the right of` 多指「在……右边的外部位置」，不用于屏幕内侧的边缘。
- 用 `on the right side of the screen`（或 `along the right edge of the screen`）比 `at the right of the screen` 更地道、具体。
- 句首首字母大写，句末加句号。

#### 7. 「不再有其它 LVGL 对象被创建」

❌ there is no other lv creating any more

✅ **No other LVGL objects are being created.** / **No more LVGL objects are being created.**

- `lv` 指 LVGL 库，写作全大写 `LVGL`；「LVGL 对象」要说 `LVGL objects`，不能只用形容词 `lv` 代替。
- 对象是被创建的，要用被动语态 `are being created`（强调「此刻不再继续创建」），不能用主动的 `creating`。
- `no other` 和 `any more` 语义重复：二选一，`No other LVGL objects are being created.` 或 `No more LVGL objects are being created.`。
- 原句以小写 `there` 开头且无句号，补上句首大写与句末标点。

#### 8. 「接下来该做什么来查清原因？」

❌ What should I do next to figure it out?

✅ **What should I do next to figure out what is causing it?** / **What is the best next step to diagnose this?**

- 原句语法正确、可理解；但 `figure it out` 中 `it` 指代模糊，调试时明确写出 `figure out what is causing it`（查清是什么导致的）更清楚。
- 技术排查场景也常用 `diagnose this` / `isolate the cause`，比泛泛的 `figure it out` 更清晰专业。

#### 9. 「先不看日志，我给你看我看到的现象」

❌ No log first. I'll show what I'm seen.

✅ **Let's skip the logs for now. I'll show you what I see.** / **No logs yet — I'll send you a photo of what's on the screen.**

- `No log first` 是中文语序直译；英语表达「先不急着看日志」用 `Let's skip the logs for now` / `Let's hold off on the logs for now`，`log` 可数，泛指时用复数 `logs`。
- `show` 后接宾语从句要用陈述语序 `what I see`；`I'm seen` 是被动语态「我被看见」，语义完全错了，要改成主动 `I see`（或进行时 `I'm seeing`）。
- `I'll show you ...` 比 `I'll show ...` 多了间接宾语 `you`，更自然。

#### 10. 「LVGL 表情对那条灰线没影响，它上电就有」

❌ The LVGL expression have no effect on that gray line. And it appear from power on.

✅ **Changing the LVGL expression has no effect on that gray line. It has been there since power-on.**

- 主谓一致：主语 `expression` 是单数，谓语用 `has`，不用 `have`；`it appear` → `it appears`。
- 「切换表情」这个动作作主语要说 `Changing the LVGL expression`，单说 `the LVGL expression` 指表情本身而非切换动作；`have no effect on` 搭配正确。
- `from power on` 应写作复合词 `from power-on`，或更自然地用 `since power-on` / `as soon as the device powers on`（强调「从上电那一刻起就一直在」用现在完成时 `It has been there since ...`）。
- 不要用一个 `And` 把两个独立完整句硬接起来（与第 4 条同样的 comma splice 问题），直接分成两句；句首大写、句末加句号。

#### 11. 「音频播放还是有卡顿感，怎么排查这个问题」

❌ Nowadays, the audio play still have interrupt feeling, how to figure out this problem.

✅ **The audio playback still stutters — how can I figure out what is causing it?** / **Audio playback is still choppy. How can I diagnose it?**

- `Nowadays` 意为「如今、当今（与过去相比的时代）」，不表示「目前这次测试仍然……」；这里要用 `Currently` / `Still` 或直接省去。
- 「音频播放」作名词短语是 `audio playback`，`play` 是动词不能当名词用；`the audio playback` 为单数，谓语用 `still has` / `still stutters`，不用 `still have`（主谓一致）。
- `interrupt feeling` 是中文「卡顿感」直译，英语不这么说；描述音频断断续续用 `stutters` / `is choppy` / `keeps cutting out` / `has intermittent dropouts`。
- `how to figure out this problem` 不是完整疑问句（同第 4、8 条：`how to do` 只能作宾语/主语），要补主语和情态动词：`how can I figure out ...?`；且 `figure out` 后接「是什么导致的」更具体：`figure out what is causing it`，调试场景也常用 `diagnose it` / `find the cause`。
- 两个独立完整句之间不能用逗号硬接（comma splice，同第 4 条）：改为句号或破折号分开；句首大写、句末加句号或问号。

#### 12. 「我会留意那条日志」

❌ I'll keep an eye for that log.

✅ **I'll keep an eye on that log.** / **I'll watch for that log entry.**

- 固定搭配是 `keep an eye on ...`（留意某物），介词用 `on`，不用 `for`；若要表达「等某条日志出现时留意」，可用 `watch for that log entry`。
- 句末加句号。

#### 13. 「我给 4G 模块分了两个 GPIO，加个切换 4G 和 Wi-Fi 的功能」

❌ I assign two GPIO to 4g module, add a feature to change 4g and wifi.

✅ **I've assigned two GPIOs to the 4G module. Please add a feature to switch between 4G and Wi-Fi.**

- 描述「已经分配好」的当前状态用现在完成时 `I've assigned`，而不是一般现在时 `I assign`。
- `GPIO` 可数，两个用复数 `GPIOs`；`4g` / `wifi` 是缩写，规范写作 `4G` / `Wi-Fi`，特指的模块前加定冠词 `the 4G module`。
- 「在两者之间切换」是 `switch between A and B`，不说 `change A and B`（`change` 后接要改成的目标，不接两个并列选项）；向助手提要求补 `Please add ...` 更自然。
- 两个独立完整句之间不能用逗号连接（comma splice，同第 4 条），分成两句。

#### 14. 「把那里那个函数改掉、加上」

❌ change function over there, add it!

✅ **Change the function there and add it!** / **Replace the function at that location with the new one.**

- 特指某个函数要加定冠词 `the function`；`over there` 偏口语，技术沟通用 `there` / `at that location`（或直接用行号引用）更清楚。
- `change ... , add it` 用逗号硬接两个祈使句（comma splice），用 `and` 连接；句首大写、句末加标点。

#### 15. 「加上这几行灰线又出现，注释掉就消失」

❌ When I add these lines. that gray line appeared again, after comment disappear

✅ **When I add these lines, the gray line appears again; it disappears when I comment them out.**

- `When I add these lines.` 是时间状语从句，不能独立成句，后面要用逗号接主句，不能用句号断开。
- 主从句时态要一致：描述「一加就出现」的规律用一般现在时 `When I add ..., the gray line appears ...`（若特指刚才那一次实验，则都用过去时 `When I added ..., the gray line appeared ...`），不要混用 `add` 和 `appeared`。
- `that gray line` 特指前文已提到的那条灰线，用定冠词 `the gray line` 更自然。
- `after comment disappear` 缺主语且 `comment` 用法不对：「注释掉代码」是 `comment out`（及物），需要主语和宾语 `when I comment them out`；主句补主语 `it` 并注意主谓一致 `it disappears`。
- 两个分句之间用分号（或分成两句），不要用逗号硬接（comma splice）；`When` 引导从句放句首时，后面用逗号与主句隔开。

#### 16. 「我已经修好那个 GPIO 冲突了，为什么一直在这里检测」

❌ I already fix that GPIO conflict, why here detecting althe time.

✅ **I've already fixed the GPIO conflict. Why does it keep detecting the baud rate?** / **Why is it stuck in baud-rate detection?**

- 「已经修好、影响现在」用现在完成时 `I've already fixed`，不是一般现在时 `I already fix`。
- `why here detecting` 缺主语和助动词，不能直接用 `why + 副词 + doing` 提问；完整疑问句要写 `Why does it keep ...?` / `Why is it stuck ...?`，并点明检测的对象 `the baud rate`。
- `althe time` 漏空格，应为 `all the time`（「一直、总是」）；描述「反复不停」用 `keep doing` 更贴切。
- 两个独立完整句之间不能用逗号硬接（comma splice，同第 4 条），拆成两句；句首大写、句末加标点。

#### 17. 「我用的是这个模块（附链接）」

❌ I'm using this module <link>

✅ **I'm using this module: <link>**

- 语法本身可理解，但链接跟在 `this module` 后应加冒号引出；作为独立句句末补句号。

#### 18. 「GPIO 接到 TX1 / RX1 引脚」

❌ and GPIO link to tx1 rx1 pin

✅ **And I connected the GPIOs to the TX1 / RX1 pins.** / **And the GPIOs are wired to TX1 and RX1.**

- 表示「接线连接」用 `connect ... to ...` 或 `wire ... to ...`（`link` 多用于网络/链接，不用于飞线接引脚），且要有主语 `I` 或 `the GPIOs`。
- `GPIO` 可数，多个用复数 `GPIOs`；`TX1` / `RX1` 是引脚标号，大写并加空格。
- 若承接上一句可用 `And` 开头，否则另起一句并句首大写、句末加标点。

#### 19. 「模块的哪个引脚接 ulink 配置的 GPIO9 / GPIO10？直接告诉我」

❌ which module io should i wired to my ulink config io9 io10? direct tould me

✅ **Which module pins should I wire to GPIO9 and GPIO10 in the ulink config? Just tell me directly.**

- 情态动词 `should` 后接动词原形：`should I wired` → `should I wire`。
- 说模块的物理引脚用 `pins`（`IO` / `GPIO` 多指 MCU 侧的通用 IO 口）；`io9 io10` 规范写作 `GPIO9 and GPIO10`，`ulink config` 前加 `the ... in the` 更清楚。
- 第一人称 `i` 要大写 `I`。
- `direct tould me` 是拼写与词性错误：`tould` → `tell`；修饰动词 `tell` 用副词 `directly`（不是形容词 `direct`），「直接告诉我」口语更自然说 `Just tell me directly.`。
- 句首大写、疑问句末用问号、祈使句末用句号。

#### 20. 「注释掉这行就没有灰线，不注释就有；改了那两行之后还是有的」

❌ after comment there have no gray line, but before comment have. after this still have

✅ **After I comment it out, there is no gray line, but it appears when I uncomment it. It is still there after these changes.**

- 表示「注释掉（某行代码）」用及物短语 `comment out`，要有主语和宾语：`after comment` → `after I comment it out`（或 `when I comment out line 902`）。
- 存在句用 `there is / there are`，不用 `there have`：`there have no gray line` → `there is no gray line`（同第 6 条）。
- `but before comment have` 结构不完整，补全为主谓：`but it appears when I uncomment it`（「取消注释」是 `uncomment`）。
- `after this still have` 缺主语且 `have` 用法不对：描述「灰线仍然存在」用 `It is still there ...` 或 `The gray line still appears ...`。
- 一句一意、句首大写、句末加句号；不要用句号把两个紧密相关的小分句切得支离破碎，可用分号或分两句。

#### 21. 「给这个脚本加个新功能」

❌ Add a new feature on this script.

✅ **Please add a new feature to this script.**

- 搭配是 `add a feature **to** ...`：把功能加到某个程序/脚本上用介词 `to`，不用 `on`（`on` 多用于「在……之上」或「关于某主题」）。
- 裸祈使句在协作沟通中略显生硬，加 `Please` 更自然礼貌；句末补句号。

#### 22. 「能选一个目录转成 cc 文件，文件名用正则映射」

❌ Could select a directory convert to a cc file and cc file could use regular expression like `eye_neutral.gif` > `gif_neutral.cc`

✅ **It should accept a directory and convert each GIF into a `.cc` file, with the output filename generated by a regular expression — e.g. `eye_neutral.gif` → `gif_neutral.cc`.**

- `Could select ...` 缺主语和完整谓语：描述功能需求用 `It should ...` / `Please make it ...`；若要用 `could` 提请求，须写成 `Could you ...?`。
- `select a directory convert` 把两个动词直接相连，缺连接词；且脚本「接受目录作为输入」用 `accept a directory`（或 `take a directory as input`）比 `select`（人去挑选）更贴切，改为 `accept a directory and convert ...`。
- `cc file` 要带点写扩展名 `.cc` 并加冠词；另外是「输出文件名」由正则生成，而不是「文件本身」用正则，应说 `the output filename generated by a regular expression`。
- `regular expression` 可数，泛指加 `a`；举例用 `e.g.` / `for example` 比 `like` 更规范；映射箭头用 `→` 或 `mapped to`，单独写 `>` 在英文里会被读作 "greater than"。
- 文件名与扩展名用反引号包起来，句末加句号。

#### 23. 「在每个动作里加振动，并让各动作的时长/节奏有区别」

❌ Add vibrate execution in every action(movement), make some difference in that action e.g. time long, interval frequency feel free you do that

✅ **Add vibration feedback to every servo action (movement), with a distinct pattern for each action — for example, varying the duration, pulse count, and interval between pulses. Feel free to implement it however you see fit.**

- `vibrate` 是动词，作名词修饰语要用 `vibration`：`vibrate execution` → `vibration feedback`（或 `trigger the vibration motor`）。
- `action(movement)` 括号前要留空格，且两个近义词并列显得冗余；技术语境下选一个即可，如 `every servo action (movement)`。
- `make some difference in that action` 意思偏「对那个动作产生影响/有改善」，要表达「各动作彼此不同」应说 `give each action a distinct pattern` / `vary the pattern per action`；`make a difference` 不用于「区分开」。
- `time long` 不地道，「时长」用 `duration`；`interval frequency` 把「间隔」和「频率」两个概念混在一起，应拆成 `pulse count` 与 `interval between pulses`（或 `frequency` 二选一）。
- `feel free you do that` 语法不成立：`feel free` 后接 `to` + 动词原形，不能跟完整从句；改为 `Feel free to implement it however you see fit.` / `Feel free to go ahead.`。
- 多个完整句之间要用句号或破折号分开（原句一路逗号连接属 comma splice），句首大写、句末加句号。

## 2026-12-18

### 速查

| 原句 | 订正 |
|---|---|
| new log here | **Here is the new log.** |
| I leave this one `...:294:7` cuz imu component didn't have this api. I think so | **I left this line `...:294:7` because I thought the IMU component didn't have this API.** |
| NO  I'm using this configuration ... update your references | **No, I'm using these configuration files. Please update your references.** |
| Try to fix that problem | **Please try to fix that problem.** / **Can you try to fix the touch issue?** |

### 逐条

#### 1. 「这是新的日志」

❌ new log here

✅ **Here is the new log.**

- 英语更自然的语序是 `Here is ...`，不要把地点/指示词 `here` 放在句末。
- 句首首字母要大写，句末加句号。

#### 2. 「我留下这一行是因为我以为 IMU 组件没有这个 API」

❌ I leave this one `...:294:7` cuz imu component didn't have this api. I think so

✅ **I left this line `...:294:7` because I thought the IMU component didn't have this API.**

- 描述过去做出的决定要用过去式：`leave` → `left`，`don't have` → `didn't have`。
- `cuz` 是网络/口语缩写，技术沟通中写完整形式 `because`。
- `imu` 和 `api` 都是首字母缩写，应写成 `IMU` 和 `API`。
- `this one` 指代不明，代码位置用 `this line` 更准确。
- `I think so` 放在句尾很笼统；把判断直接写成 `I thought ...`，语义更清楚，也不需要额外补一句。

#### 3. 「请使用当前配置文件作为参考」

❌ NO  I'm using this configuration ... update your references

✅ **No, I'm using these configuration files. Please update your references.**

- `NO` 全大写像是在喊叫；普通纠错或否定用 `No,`。
- `No` 后面要加逗号，再接完整句子；原句 `NO` 后还有一个多余空格。
- 指两个配置文件时用复数 `these configuration files` 更准确；如果保留单数，也要写成 `this configuration`。
- `update your references` 是命令式，但直接要求显得生硬；加 `Please` 更礼貌，句末加句号。

#### 4. 「请尝试修复这个问题」

❌ Try to fix that problem

✅ **Please try to fix that problem.** / **Can you try to fix the touch issue?**

- 原句语法没有硬错误，但裸祈使句在协作沟通中略显生硬；加 `Please` 或用 `Can you ...?` 更自然礼貌。
- 句末要加句号或问号。
- 如果上下文里指的是前面一直在讨论的触摸问题，`the touch issue` 比泛泛的 `that problem` 更清楚。

## 2026-12-17

### 速查

| 原句 | 订正 |
|---|---|
| why is that? | **Why does this happen?** / **What is causing this?** |

### 逐条

#### 1. 「为什么会这样？」

❌ why is that?

✅ **Why does this happen?** / **What is causing this?**

- 句首首字母要大写：`why` → `Why`。
- `Why is that?` 语法上成立，但太笼统；调试场景里 `Why does this happen?` 或 `What is causing this?` 更明确。
- 原句已有问号，注意保持问号结尾，不要写成陈述句语调。

## 2026-12-14

### 速查

| 原句 | 订正 |
|---|---|
| again， triggerred watch dog | **The watchdog triggered again.** / **The watchdog was triggered again.** |

### 逐条

#### 1. 「看门狗又触发了」

> again， triggerred watch dog

→ **The watchdog triggered again.** / **The watchdog was triggered again.**

- 句首 `again` 要大写；但更自然的语序是把 `again` 放在句末。
- `triggerred` 是拼写错误，正确是 `triggered`（只有一个 `r`）。
- `watchdog` 在技术语境中是合成词，写成一个词；`watch dog` 不是这里要用的写法。
- 原句缺少主语和限定词；`watchdog` 是可数名词，要说 `the watchdog`。`trigger` 可作不及物动词（`The watchdog triggered again.`），也可用被动（`The watchdog was triggered again.`）。

## 2026-12-07

### 速查

| 原句 | 订正 |
|---|---|
| okay | **OK, please go ahead.** |
| Okay, go ahead | **OK, go ahead.** / **Sure, go ahead.** |

### 逐条

#### 1. 「好的，请继续」

> okay

→ **OK, please go ahead.** / **Okay, go ahead.**

- 句首单词要大写：单独成句时写 `Okay` 或 `OK`，不要写 `okay`。
- 书面英语中 `OK` 是更通用的标准拼写，`okay` 偏口语和非正式；技术协作场景建议用 `OK`。
- `OK` 本身语法没错，但只回一个词信息量不足；后面接动作时加逗号并补全，如 `OK, please go ahead.`，对方才能明确知道你已批准。

#### 2. 「好的，去做吧」

> Okay, go ahead

→ **OK, go ahead.** / **Sure, go ahead.**

- 句末缺句号：`go ahead` 后面要加 `.`。
- `Okay` 的拼写和首字母大写都正确，但书面及技术协作场景 `OK` 更简洁通用，`Okay` 偏口语。
- `go ahead` 本身很自然；想更明确可写 `Go ahead and make the change.` 或 `Please proceed.`

## 2026-11-17

### 速查

| 原句 | 订正 |
|---|---|
| There have **unmormal** page opened **when use** `:MCLogin` command. | **An unusual page opens when I run `:MCLogin`.** |
| The new page **show** `...` | **The page says `...`** / **The page reads `...`** |
| How do I **solve that**? | **How do I fix this?** / **How can I resolve this?** |

### 逐条

#### 1. 「运行 :MCLogin 时出现一个不正常的页面」

> There have unmormal page opened when use `:MCLogin` command.

→ **An unusual page opens when I run `:MCLogin`.** / **I see an unexpected page when I run `:MCLogin`.**

- `unmormal` 是拼写错误，正确是 `abnormal` / `unusual` / `unexpected`；描述「不符合预期的页面」用 `unexpected` 或 `unusual` 最自然。
- `There have ... opened` 不能这样用：`there be` 后面接名词（`There is a page`），而「弹出一个页面」是事件，直接用 `A page opens` / `I see a page`。
- `when use` 缺少主语：写 `when I run` 或 `when running`；Neovim 命令写作 `:MCLogin`（带冒号）。

#### 2. 「页面显示某段文字」

> The new page show `...`

→ **The page says `...`** / **The page reads `...`**

- `page` 是单数，谓语动词要加 `s`：`shows`；不过展示「文字内容」时英语更常用 `says` 或 `reads`，而不是 `shows`。
- `new` 是多余的：前文已经说过这个页面，用 `the page` 即可。

#### 3. 「我该怎么解决？」

> How do I solve that?

→ **How do I fix this?** / **How can I resolve this?**

- `solve` 多用于 `solve a problem / solve an equation`；指「修好这个故障」用 `fix` 或 `resolve`。
- 正在眼前的问题用 `this` 比 `that` 更贴近；`fix this issue` 也可以，但 `How do I fix this?` 更口语自然。

## 2026-11-13

### 速查

| 原句 | 订正 |
|---|---|
| 继续proccess | **Please continue.** / **Continue processing this.** |
| MCLogin error | **The :MCLogin command fails.** / **I get an error when running :MCLogin.** |
| when run mclogin command something wrong **occured** | **Something went wrong when I ran `:MCLogin`.** |
| **Slect** suitable skills to fix it | **Please select the appropriate skills to fix this.** |

### 逐条

#### 1. 「继续处理」

> 继续proccess

→ **Please continue.** / **Continue processing this.**

- `proccess` 是拼写错误：正确拼写是 `process`（一个 `c`、双 `s`）。
- 想说「继续」时直接用 `Continue.` / `Please continue.`；`process` 是及物动词，作「处理」讲要带宾语，所以「继续处理这件事」应为 `Continue processing this.`（不要写成 `Continue process.`）。
- 中英混排的指令在英文环境里最好整句用英文，避免把中文动词和英文拼写错误的词拼在一起。

#### 2. 「MCLogin 报错」

> MCLogin error

→ **The :MCLogin command fails.** / **I get an error when running :MCLogin.**

- `MCLogin error` 是名词短语（标题式），不是完整句；描述「某个命令报错」要有主语和谓语：`The :MCLogin command fails.` 或 `I get an error when running :MCLogin.`。
- Neovim 命令在英文里写作 `:MCLogin`（带冒号），比裸写 `MCLogin` 更清楚它是 Ex 命令。
- 后面贴的 `AADSTS700016 ...` 是服务端返回的错误文本，属于引用内容，不需要按「自己的英文」改写；只需在描述里说明是 `the error message says ...`。

#### 3. 「运行 :MCLogin 时出问题 / 选合适的技能」

> when run mclogin command something wrong occured
> Slect suitable skills to fix it

→ **Something went wrong when I ran `:MCLogin`.**
→ **Please select the appropriate skills to fix this.**

- `occured` 是拼写错误：`occur` 重音在第二音节，过去式双写 `r` → `occurred`。
- 「出问题了」直译成 `something wrong occured` 很别扭；英语里更自然的是 `something went wrong`（`go wrong`）或 `I got an error`，而不是让 `wrong` 反过来修饰 `something` 再配 `occur`。
- `when run` 从句缺主语也无时态：描述已发生的事用 `when I ran`，描述反复出现的问题用 `when I run`；主句要补出 `Something ...`。
- Neovim 的 Ex 命令写作 `:MCLogin`（带冒号、区分大小写），不要裸写成小写 `mclogin`。
- `Slect` 是 `Select` 的漏字；`select suitable skills` 泛指技能时用 `the appropriate skills` / `the right skills` 更自然（2026-11-12 条目已说明 `select suitable skills to process it` 的问题，此处不再展开）。
- 祈使句请求加 `Please` 更礼貌；`fix it` 指代不明确时，用 `fix this` 指「刚才这个问题」。

## 2026-11-12

### 速查

| 原句 | 订正 |
|---|---|
| Please select **suitable skills** to **process it**. | Please **use the appropriate skills to handle this**. |
| these windows' size **not aligned** | the sizes of these windows **don't match** / **aren't aligned** |
| the window width **couldn't adjust** | **I can't adjust** the window width / the window width **won't change** |

### 逐条

#### 1. 「选合适的技能处理它」

> Please select suitable skills to process it.

→ Please **use the appropriate skills to handle this**.

- `select suitable skills`：`skill` 可数，泛指时要加冠词或限定词 → `the appropriate skills`；`suitable` 可以，但和 `skills` 搭配时 `appropriate` 更自然。
- `process it`：`process` 多指处理数据 / 材料 / 流程；处理一个任务或问题用 `handle this` / `deal with this`。
- 请求用 `Please use ...` 比 `Please select ...` 更直接（select 偏「从列表里挑」，use 才是「用它来做」）。

#### 2. 「这些窗口尺寸不对齐」

> These windows' size not aligned.

→ **The sizes of these windows don't match.** / **These windows aren't aligned.**

- 缺谓语动词：`size not aligned` 是名词 + 分词，不能成句 → `are not aligned` / `don't match`。
- 比较多个窗口的尺寸，用复数 `sizes` 更自然：`the sizes of these windows`。
- 所有权 `windows'` 本身没错，但 `the sizes of` 在技术描述里更清楚。

#### 3. 「窗口宽度调不了」

> the window width couldn't adjust

→ **I can't adjust the window width.** / **The window width won't change.**

- `width` 是物体，不会自己「调整」；`couldn't adjust` 的主语必须是人 → `I can't adjust ...`。
- 描述「改了没反应」用 `won't change` / `doesn't change` 更贴切。

## 2026-10-23

### 速查

| 原句 | 订正 |
|---|---|
| create **a** echart editing tool, edit with **broswer**, when editing sync data to code **at same time** | Build **an** ECharts editing tool I can use in the **browser**, and sync the data back to the code **as I edit**. |
| npm run echart **can't reading** the echart.js file, fix that | `npm run echart` **can't read** `echart.js` — please fix it. |
| the echarts server is **different with** hexo **rendered** fix that | The editor's preview **doesn't match** what Hexo **renders** — please fix that. |
| **in echart feature**, I **got** a new bug. **when uncheck** Auto-sync **there still update** the md file | I **found** a new bug **in the ECharts editor**: **when I uncheck** Auto-sync, **it still updates** the markdown file. |
| I want to drag the node ... change that position **which over left side** | ... change its position — **the one on the left side**. |
| the render logic is **up-down wrong** | the **depth ordering is inverted**. |
| the front tag **should solid and visible clearly** | the front tags **should be solid and clearly visible**. |
| the back **should opacity lower** | the back ones **should be more transparent**（或 should have lower opacity）. |
| now **is upset** | right now **it's the other way round**. |
| add **a switch**, front **opacity 100** back lower | add **a toggle**: front **at 100% opacity** with the back faded, or the reverse. |
| **\<correct me\>** | **correct me if I'm wrong** / feel free to correct me. |
| correct my english **include ahead dialogue** today | correct my English — **including the earlier messages** from today. |

### 逐条

#### 1. 冠词与拼写

> create **a** echart editing tool, edit with **broswer**, when editing sync data to code **at same time**

→ Build **an** ECharts editing tool I can use in the **browser**, and sync the data back to the code **as I edit**.

- `ECharts` 读作 /ˈiːtʃɑːts/，以元音**音**开头，冠词用 `an`（看读音，不看字母）。
- `broswer` 是 `browser` 的笔误。
- `at same time` 必须加冠词：`at the same time`；要表达"边编辑边同步"，`as I edit` 更自然。
- 两个动作用 `and` 连成一句，别用逗号硬接。

#### 2. 情态动词后面的动词形态

> npm run echart **can't reading** the echart.js file, fix that

→ `npm run echart` **can't read** `echart.js` — please fix it.

- `can / can't / should / must / will` 后面一律接**动词原形**：`can't read`，不是 `can't reading`。
- 代码里的命令、文件名、字段名要加反引号或斜体，不要混在句子主干里。
- `fix that` 语法没错但偏命令式；`please fix it` 更顺。

#### 3. different 的介词

> the echarts server is **different with** hexo **rendered** fix that

→ The editor's preview **doesn't match** what Hexo **renders** — please fix that.

- `different **from**`，不是 `different with`。
- `hexo rendered` 是"动词 + 过去式"硬塞进名词位置。要么 `what Hexo renders`（从句作名词），要么 `Hexo's rendering`。
- 想更简洁就用 `doesn't match`，比 `is different from` 少一层结构。

#### 4. 从句必须有主语

> **in echart feature**, I **got** a new bug. **when uncheck** Auto-sync **there still update** the md file

→ I **found** a new bug **in the ECharts editor**: **when I uncheck** Auto-sync, **it still updates** the markdown file.

- `when uncheck` 缺主语 —— 英文从句不能像中文那样省略：`when **I** uncheck`。
- `there still update` 是中文"它还照样更新"的直译。英文要说清是谁更新：`**it** still updates`。
- `got a bug` 读起来像"领到一只虫子"，发现 bug 用 `found`。
- `in echart feature` → `in the ECharts editor`（说"某个功能里"要加定冠词 + 具体名词）。
- `md file` 正式一点写 `markdown file`。

#### 5. 定语从句不能省谓语

> I want to drag the echart viewer node to change that position **which over left side**

→ I want to drag a node in the ECharts preview to change its position — the one **on** the left side.

- `which over left side` 缺谓语：`which **is** on the left side`。
- 方位介词是 `on the left side` / `on the left`，不是 `over`。`over` 表示"正上方/越过"。
- 想指"左边那个"直接用 `the one on the left`，比从句轻。

#### 6. 形容词不能当谓语用

> the front tag **should solid and visible clearly**

→ the front tags **should be solid and clearly visible**.

- `should` 后面要 `be` + 形容词：`should be solid`。
- 副词修饰形容词时放前面：`clearly visible`，不是 `visible clearly`。
- 泛指一类标签用复数 `tags`。

#### 7. opacity 是名词

> the back **should opacity lower**

→ the back ones **should be more transparent**（或 should **have** lower **opacity**）.

- `opacity` 是名词，不能直接跟 `should`。要么 `have lower opacity`，要么换个形容词 `be more transparent`。
- `the back` 指"背面"这块区域；指"背面的标签"用 `the back ones`。

#### 8. "反了" 不是 upset

> now **is upset**

→ right now **it's the other way round**.

- `upset` = 心情不好、肠胃不适、打翻（如 upset the cup），**不表示"反了"**。
- 表达"正好相反"：
  - `it's the other way round`（英式）/ `the other way around`（美式）
  - `it's reversed` / `it's inverted`（用于方向、顺序、透明度这种被调反的情况）

#### 9. 界面上的"开关"是 toggle

> add **a switch**, front **opacity 100** back lower or front lower back 100

→ add **a toggle**: front **at 100% opacity** with the back faded, or the reverse.

- 界面里的开关控件叫 `toggle`（`switch` 更多指物理开关、切换动作、网络交换机）。
- 数值要带介词：`at 100% opacity`。
- "反过来"结尾用 `or the reverse` / `or vice versa`。

#### 10. 固定说法

> **\<correct me\>**

→ **correct me if I'm wrong** / feel free to correct me.

- 括号里那种简写英文里不这么用；要么完整句，要么 `please correct me`。

> correct my english **include ahead dialogue** today

→ correct my English — **including the earlier messages** from today.

- `include` 是动词，这里需要介词 `including`。
- `ahead` 只表示"在前方（空间/时间上还没到）"，指"上面聊过的"要用 `earlier` / `previous` / `the above`。
- `English` 作语言名要大写。

### 中文句子的英文说法

| 中文 | 英文 |
|---|---|
| 我想用 LaTeX 居中 | I want to center that with LaTeX. |
| 文章标题的图标不能正常渲染，帮忙修复 | The post title icon isn't rendering properly — please fix it. |
| 让这一行靠右排 | Right-align line 27. |
| 还是有些不方便，再加框选、取消框选、水平/垂直分布 | It's still a bit awkward to use — please add marquee select, clear selection, and horizontal/vertical distribution. |

### 高频替换

| 别写 | 写 |
|---|---|
| a ECharts / a URL / a HTML | **an** ECharts / **a** URL / **an** HTML |
| can't reading | can't **read** |
| should solid | should **be** solid |
| different with | different **from** |
| when uncheck | when **I** uncheck |
| there still update | **it** still updates |
| up-down wrong | **inverted** / reversed |
| now is upset（表"反了"） | it's **the other way round** |
| switch（界面开关） | **toggle** |
| ahead dialogue | **earlier conversation** |
| include（要介词时） | **including** |

### 待养成

1. **冠词看读音**：an ECharts、an HTML、an hour / a URL、a user。
2. **情态动词后一律动词原形**：can't read、should be、must have。
3. **先判断词性再写**：opacity 是名词，宾语位置才放它。
4. **从句补主语**：中文能省的"我"，英文不能省。
5. **别直译**：`up-down wrong`、`now is upset` 这类都是中文语序硬搬，英文里没有对应搭配。

## 2026-10-20

### 1. "are you complete it ?"

❌ are you complete it?
✅ **Have you finished it?** / **Is it done?** / **Are you done?**

- `complete` 是及物动词，不能说 "are you complete it"（同时混用了 be 动词与实义动词）。
- 作形容词时单独使用：`Is the task complete?`（不加宾语）。
- 询问进度更自然的说法：`Have you finished?` / `How's it going?`

### 2. "okay I create a aaron/ all resources is over here"

❌ I create a aaron/ all resources is over here
✅ **Okay, I've created an `aaron/` folder — all the resources are in there.**

- 已完成的动作用现在完成时：`I've created`。
- `a` 用在辅音音素前，`an` 用在元音音素前：虽然 `aaron` 以字母 a 开头，但读作 /ˈærən/（元音），所以用 **an**；不过作为文件夹名通常直接写 `an aaron/ folder` 或 `the aaron/ folder`。
- `all resources` → `all the resources`（特指"所有的资源"要加定冠词）。
- `is` → `are`（复数主语）。
- `over here` 指物理位置，指"在里面/在这里面"用 `in there` / `in here`。

### 3. "2 lottie is not from the ropet eye project, move all stuff to aaron/ folder"

❌ lottie is not from the ropet eye project
✅ **The Lottie work isn't part of the Ropet eye project — move all of it into the aaron/ folder.**

- 单数可数名词前需要冠词：`lottie` → `the Lottie work` / `the Lottie stuff`。
- "不属于"更自然：`isn't part of`（`is not from` 听起来像"来源/产地"）。
- `all stuff` → `all of it` / `all the stuff`（`stuff` 不可数，不能直接跟 `all` 作限定）。
- 专有项目名首字母大写：`Ropet`。

### 4. "the lottie result could be more accurate, i know it's a rough version, make it more beauty refer origin 1.gif"

❌ make it more beauty refer origin 1.gif
✅ **The Lottie result could be more accurate — I know it's a rough version; make it prettier, referring to the original 1.gif.**

- `beauty` 是**名词**，形容词是 `beautiful`，比较级用 `prettier` / `more beautiful`。
- `refer` 作状语需用分词形式：`referring to`（"参照"）。
- `origin 1.gif` → `the original 1.gif`（original 是形容词）。
- 两个独立句子之间用句号或分号，不要用逗号连接（comma splice）。

### 5. "not bad, the preview seems good, let's go ahead"

✅ 基本正确，更自然：**Not bad — the preview looks good. Let's go ahead.**

- `seems good` 可以，但描述观感用 `looks good` 更常见。
- 逗号连接三个句子属于 comma splice，建议用破折号或句号分开。

### 6. "all docs is md file"

❌ all docs is md file
✅ **All the docs are Markdown files.**

- 复数主语用 `are`。
- 可数名词单数需要冠词/复数：`md file` → `Markdown files`。

### 7. "1 okay abstract the directory and feature to docs/ ."

❌ abstract the directory and feature to docs/
✅ **Okay — document the directory structure and features in `docs/`.**

- `abstract` 作动词意为"提取/抽象化"，这里想表达"整理成文档"应使用 `document`（动词）或 `summarize ... in docs/`。
- `feature` → `features`（复数）。
- 介词用 `in docs/` 而非 `to docs/`。

### 8. "summarise all the english correction into a md, also in docs"

❌ summarise all the english correction into a md
✅ **Summarize all the English corrections into a Markdown file, also in `docs/`.**

- 专有名词要大写：`english` → `English`，`md` → `Markdown`。
- `correction` → `corrections`（复数，指所有纠错条目）。
- `a md` → `a Markdown file`（缩写词要读作可数名词短语）。

### 9. "all the requirements ready, let's start convert the spine img"

❌ all the requirements ready, let's start convert the spine img
✅ **All the requirements are ready. Let's start converting the Spine images.**

- 缺少系动词：`all the requirements` + `are` + `ready`。
- `start convert` → `start converting`（start 后接动名词或不定式：`start to convert` 也可）。
- `img` → `images`（书面表达避免缩写，且此处为复数）。
- 两个独立句子用句号连接，不要用逗号（comma splice）。

---

### 10. "make a rule document in root memory, if my question use english then recording in docs english part"
❌ make a rule document in root memory, if my question use english then recording in docs english part
✅ **Add a rule to the root memory: if my question is in English, record it in the English section of the docs.**

- `make a rule document in root memory` → `add a rule **to** the root memory`（介词用 `to`；"写文档"常用 `write a document`）
- `my question use english` → `my question **is in** English`（缺系动词；"用英语"是 `in English`）
- `then recording` → `then **record**`（条件句后接动词原形，不是动名词）
- `english` → `English`（语言名必须大写）
- `docs english part` → `**the** English **section** of the docs`（缺冠词；`part` → `section` 更自然）
- 两个分句之间用冒号连接，比逗号更清晰（comma splice 问题）

### 11. "read the memory, do the rule"

❌ read the memory, do the rule
✅ **Read the memory and follow the rule.**

- 句首字母要大写：祈使句同样以大写开头。
- `do the rule` → `follow the rule`（"遵守/执行规则"用 `follow`，也可用 `apply` / `comply with`；`do` 不与 `rule` 搭配）。
- 两个祈使句并列时用 `and` 连接，不要只用逗号（comma splice）。
- 如果想表达"按规则去做"，更自然的说法是 `Read the memory and do what the rule says.`

---

### 12. "move English rule to global momery / obey code and project memory retrivelly"

❌ move English rule to global momery / obey code and project memory retrivelly
✅ **Move the English rule to global memory. Obey the code rules and the project memory, respectively.**

- `momery` → `memory`（拼写错误）。
- 缺冠词：`move English rule` → `move **the** English rule`；`global memory` 前也需限定。
- `obey code and project memory` → `obey **the** code rules and **the** project memory`（抽象名词作宾语时通常要加限定词）。
- `retrivelly` → `respectively`（拼写错误；"分别地"）。若想表达"可检索地"，应用 `retrievably`。
- 两句是独立句子，各自首字母大写、各自用句号结尾。

---

### 13. "modified the global memory rule and emphsise, IN EVERYTIME conversation, if my language is English then correct me, and add the correction to docs"

❌ modified the global memory rule and emphsise, IN EVERYTIME conversation, if my language is English then correct me, and add the correction to docs
✅ **Modify the global memory rule and emphasize: in every conversation, if I write in English, correct me and add the correction to the docs.**

- 祈使句要用动词原形：`modified` → `Modify`（过去式/过去分词不能作祈使句）。
- `emphsise` → `emphasise`（英式）/ `emphasize`（美式）（拼写错误）。
- `EVERYTIME` 不是一个单词。修饰名词用 `every conversation`；作时间状语时用两个词 `every time`。
- `my language is English` 意思是"我的母语/语言是英语"；这里想表达"我用英文写"，应说 `I write in English` 或 `my message is in English`。
- `docs` 是特指的文档目录，前面要加 `the` → `the docs`。
- 引出强调内容用冒号，比逗号更清晰。

---

> “the first pasted code couldn’t render properly in my hexo framework, but the latter could” → 

“The first code I pasted couldn’t render properly in my Hexo framework, but the second one could.” (Capitalize “Hexo”; “latter” is fine, but “second one” sounds more natural when you are comparing two items.)

> “help me fix that issue” → 

“Please help me fix that issue.” ✅ (adding “please” makes it softer.)

> “add a VERY IMPORTANT rule for u, remember forever!” → 

“Add a very important rule for you: remember it forever!” (Avoid “u” in writing; capital letters are not needed because the exclamation already shows emphasis.)

> “correct my English all the time, and document a file” → 

“Always correct my English, and save it in a file.” (I understood “document a file” as “save this rule in a file”, so I saved it in my memory. Tell me if you meant something else.)

> “but the chart detail lost is there some way to fix that okay” → 

“But some details of the chart are lost. Is there any way to fix that?”
“the chart detail lost” is missing a verb. Use “some details of the chart are lost” or “the chart lost some details.”
Two ideas are joined without punctuation. Separate them with a period and a question mark.
“okay” at the end is not needed. “Please” at the start or end is more natural: “Is there any way to fix that, please?”

> “oh there bad news I have to inform you.” → 

“Oh, I have some bad news to tell you.”
“there” is not needed, and “oh” needs a comma after it.
“inform” needs an object and a preposition (“inform you of something”). “Tell you” is simpler and more natural.

> “That code do not render again...” → 

“That code does not render again...” (or “That code still doesn’t render.”)
“code” is singular and uncountable here, so the verb is “does”, not “do”.
“again” suggests that it stopped working after working once. If you mean that it also failed before, “still” or “either” is better.

> “okay, it renders again.” → 

“Okay, it renders now.” (“again” suggests it rendered before and stopped. “Now” shows that it just started to work.)

> “not only the colour detail text, the nodes’ text need show either” → 

“Not only the colour key text is missing; the node text is missing as well.”
“colour detail text” is understandable, but “colour key” (or “legend”) is the usual term.
“need show” is missing “to be”: “need to be shown.” Or use the simpler pattern “is missing.”
“either” is used in negative sentences (“I don’t like it either”). In a positive sentence, use “too” or “as well.”
“the nodes’ text” is grammatically correct, but “the node text” is more natural.

> “Okay thank you, It’s better now” → 

“Okay, thank you. It’s better now.”
Add a comma after “Okay,” and start a new sentence after “thank you” (so “It’s” has a capital letter after a period).

> “the background is setting colour to blue, why it’s still white?” → 

“I set the background colour to blue, so why is it still white?”
“is setting” is the wrong tense and voice. You did the action, so say “I set.”
In a question, the verb comes before the subject: “why is it still white?”, not “why it’s still white?”
Joining the two ideas with “so” makes the sentence smoother than a comma alone.

> “and the “Key:” text, its too long, how can I wrap that text” → 

“And the “Key:” text is too long. How can I wrap it?”
“its” (possessive) should be “it’s” (it is), but here you don’t need it at all: “the text is too long.”
Use a period between the two sentences, instead of a comma.
“that text” is fine, but “it” is shorter, because we already know which text you mean.

> “Is out of boundary.” → 

“It is out of bounds.” (or “It goes beyond the boundary.”)
The sentence needs a subject (“It”).
“Out of bounds” is the usual fixed phrase. “Boundary” is a noun for a line, so “out of boundary” sounds unnatural.

> “How could I smaller the graph” → 

“How can I make the graph smaller?”
“smaller” is an adjective, so it needs a verb like “make”: “make the graph smaller.”
“can” is more natural than “could” when you ask for a method that you want to use now.
Add a question mark at the end.

> “It is have little bit awkward” → 

“It looks a little bit awkward.”
“is have” mixes two verbs. Use only one: “It looks awkward” (or “It is awkward”).
“little bit” needs the article “a”: “a little bit.”

> “set image origin to left top” → 

“Please set the image origin to the top left.”
Add “the” before “image origin” if you mean a specific one, and use “to the top left.”
In English the order is “top left,” not “left top” (the same for “top right,” “bottom left”).

> “so I can adjust height to resize the image” → 

“so that I can adjust the height to resize the image.”
“so that” is more natural than “so” for a purpose.
Add “the” before “height.”

> “if didn’t have node then do not according node edit mode, let it could change the value data”

I wrote the most likely meaning:
“If there is no node, do not follow the node edit mode. Let me change the value data directly.”
What was wrong:

> “if didn’t have node” → 

“if there is no node” (or “if I don’t have a node”). “Didn’t” is past tense and has no subject. The sentence needs “I” or “there.”

> “then do not according node edit mode” → 

“do not follow the node edit mode.” “According” is not a verb here. “According to” is a phrase, and it means “as said by”, not “to follow”. Use “follow” or “use.”

> “let it could change the value data” → 

“let me change the value data.” After “let,” use the base verb without “could” (“let me change”). Also, “it” cannot be the person who changes the data, so use “me,” or write “so that the value data can be changed.”
Capital letter at the start (“If”), and use a period to separate the two ideas instead of a comma.
Other possible versions:
If “node” means a chart node: “If a data point has no node, don’t use the node edit mode, so that I can change the value data directly.”
If “node” means Node.js: “If I don’t have Node.js, don’t use the Node-based edit mode. Let me change the value data directly.”

> “When I close that url file terminate the command line as well”

Here is the correction. I assume the sentence describes a wish for how a program should behave.
“When I close that URL file, the command line should terminate as well.”
“url” → “URL”. It is an acronym (Uniform Resource Locator), so use capital letters.
Missing comma after “file”. English needs a comma after an introductory “When...” clause, so the reader can see where the second part begins.
“terminate the command line as well” has no subject. If you describe what should happen, use “the command line should terminate.” The imperative (“terminate the command line”) is correct only when you give an order to a person, for example: “Please terminate the command line when I close that URL file.”
Missing period at the end.
Other natural versions:
“When I close that URL file, the command line should close as well.” (Simpler: “close” is common for windows.)
“Closing that URL file should also terminate the command line.” (More formal, and good for technical documents.)
“URL file” is a little unclear. If you mean a .url shortcut file, “URL shortcut” is the usual name. If you mean a browser tab, write “tab.” This helps if you ask me for a script or command later.

> "Is the page didn't have callback when browser tab closingIs that more efficiancy? or less memory usage? or less cpu cost"

"If the page doesn't have a callback when the browser tab is closing, is that more efficient? Does it use less memory? Does it cost less CPU?"

> "Is the page didn't have" → 

"If the page doesn't have". The first word should be "If", not "Is". Also, "didn't" is past tense, but you describe a general situation, so use "doesn't."

> "callback" → 

"a callback". It is a countable noun, so it needs an article.

> "when browser tab closing" → 

"when the browser tab is closing". Add "the" and the verb "is." You can also say "is closed" (the tab has been closed) or "when closing the browser tab."

> "closingIs" → 

"closing, is". Two words are joined without a space or punctuation. Put a comma there, because the sentence continues after "if...".

> "efficiancy" → 

"efficient". The spelling is "efficiency" for the noun, but after "more" you need the adjective "efficient."

> "or less memory usage? or less cpu cost" → 

"Does it use less memory? Does it cost less CPU?" A question needs a verb. Also, do not start a new sentence with a lowercase "or", and write "CPU" in capital letters.

**Short answer to your technical question:** yes, but only a little. A callback for closing (such as `beforeunload` or `unload`) costs almost nothing in CPU, because it runs only once when the tab closes. Memory use is also tiny. The more important cost is that these two handlers can stop the browser from using the **back/forward cache**, which makes returning to the page slower. If you need a callback, `pagehide` or `visibilitychange` is usually the better choice.

> "change all language to native UK english of this commit about echart feature"

"Change all the language in this commit message about the ECharts feature to natural UK English."

> "change all language" → 

"change all the language". Add "the" when you mean the specific text you are working on. You can also say "all the wording."

> "native UK english" → 

"natural UK English". "Native" describes a person (a native speaker), not a language. For text, use "natural", or say "as a native UK speaker would write it."

> "english" → 

"English". Names of languages always start with a capital letter.

> "of this commit" → 

"in this commit message". The preposition "in" is correct for text inside something, and "commit" alone is the change itself, while the text you write is the "commit message."

> "echart" → 

"ECharts". This is the official name of the library (with the "s", and capital E and C).
Missing capital letter at the start and a full stop at the end.

**Other natural versions:**
- "Please rewrite this commit message about the ECharts feature in British English."
- "Convert the wording of this commit message to UK English."

**Note:** I cannot see the commit message, because your message does not include the text. Please paste it, and I will rewrite it in UK English. For example, I will use the UK spellings "colour", "initialise", "behaviour" and "customise".

> "hey, I'm coco, how can I call you?"

 *"Hey, I'm Coco. What should I call you?"*
- "How can I call you?" sounds like asking about a phone call. For a name, use "What should I call you?"
- Names start with a capital letter: Coco.

> "If Cerebellum leak blood, after curable Is there maybe have other diesease"

Corrected: *"If the cerebellum bleeds, can other diseases develop after it's cured?"*
- "Cerebellum" doesn't need a capital letter, but it needs "the" before it.
- "Leak blood" works, but "bleeds" is more natural. The medical term is "a cerebellar hemorrhage."
- "After curable" should be "after it's cured" (curable means "able to be cured").
- "Is there maybe have" mixes two structures. Use "can ... develop" or "is there a chance of ...".
- "diesease" is spelled "diseases."

> "ahu, Claude you forgot correct my English"

Corrected: *"Ah, Claude, you forgot to correct my English."*
- After "forgot," use "to" plus a verb: "forgot to correct."
- "Ah" is the usual spelling for that sound.

Your English is already easy to understand, and the mistakes are mostly small things like articles and verb forms. I'll correct your messages from now on.

> “Okay, Thank you. And not this session--all new session too”

“Okay, thank you. And not just this session, all new sessions too.”
“Thank you” has a lowercase “t” after a comma.
“Not this session” means “not in this session.” You want “not just this session” (this one and others).
“Session” is plural here: “all new sessions.”

> Help me turn this graph to MarkDown echart . json type

Please help me turn this graph into a Markdown ECharts JSON.

> This arrow link is not good to look, I want Sankey graph

The arrow links don’t look good. I want a Sankey graph instead.

> What type of this table suit for in EChart library

Which ECharts chart type suits this table?

---

### 14. "are you deepseek v4.1 flash 1017? I heard your modeling ability is awesome, Can u help me modeling a complex europ palace with Minecraft BSL shader style"

❌ are you deepseek v4.1 flash 1017? I heard your modeling ability is awesome, Can u help me modeling a complex europ palace with Minecraft BSL shader style
✅ **Are you DeepSeek V4.1 Flash 1017? Your modelling is awesome — can you help me model a complex European palace in a Minecraft BSL-shader style?**

- 专有名词首字母大写：`DeepSeek`、`Flash`、`European`、`Minecraft`、`BSL`。
- `Can u` → `Can you`：书面语不要用 `u` 这种短信缩写。
- 逗号不能连接两个独立句子（comma splice）：`...awesome, Can u...` 应改成句号或破折号再接新句。
- `help me modeling` → `help me model`：`help` 后接省略 `to` 的不定式，不能接 `-ing`。
- `europ palace` → `European palace`：名词是 `Europe`，形容词是 `European`。
- `with ... style` → `in ... style`：固定搭配是 `in a ... style`（"以某种风格"）。

### 15. "continu"

❌ continu
✅ **continue**

- 拼写错误：正确词是 `continue`，词尾的 `e` 不能漏。
- 作为一个指令单独使用时，通常写成完整句：`Continue.` 或 `Please continue.`，比单独丢一个词更清晰。

❌ when open 1.20.1 instance error occured / select right skill to fix that error 

✅ An error occurred when I opened the 1.20.1 instance. Please select the right skill to fix it.

when open 1.20.1 instance：时间从句缺主语，open 要有动作发出者 → when I opened；instance 是可数单数，需限定词 → the 1.20.1 instance。
occured 拼写错误：occur 重音在第二音节，过去式双写 r → occurred。
error occured 是中文「报错了」的直译；英语里 error 作主语要带冠词 → an error occurred。
select right skill：可数单数不能裸用 → the right skill / a suitable skill。
that error 前文已提过，用 it 指代更自然。

❌ Could the selection status align columns? / remove the start game part, its didn't work and still bugs / the title and highlight didn't match properly / and not only here, all the interface have 

✅ Could you align the selection indicators in columns? Please remove the "start game" part — it didn't work and still has bugs. The title and highlight didn't line up properly, and the same problem appears on every interface, not just here.

Could the selection status align columns?：「selection status」自己不会去对齐，应写成「请（你）把…对齐」→ Could you align ...；「按列对齐」是 align ... in columns / line up in columns。
its didn't work：its 是物主代词（它的），这里需要主语 + 助动词 → it didn't；想表达「它是」才用 it's。
still bugs：bug 作名词不能直接跟在 still 后当谓语 → still has bugs 或 is still buggy。
didn't match properly：说「位置对不上」更自然的是 didn't line up / were misaligned。
all the interface have：interface 可数，all 后用复数 → all the interfaces；have 缺宾语，要补 it / this problem。
一句里塞多个独立请求时宜拆句；破折号或分号比连续逗号更清楚。

❌ These windows' size not aligned. and the window width couldn't adjust / Select some skills to fix it. 

✅ The sizes of these windows don't match, and I can't adjust the window width. Please use the appropriate skills to fix it.

These windows' size not aligned：缺谓语动词 → are not aligned / don't match；比较多个窗口的尺寸用复数 sizes 更自然。
. and：句号后不能直接用 and 起句，改成逗号连接或另起一句。
the window width couldn't adjust：width 不会自己「调整」，是「我无法调整」→ I can't adjust the window width / the window width won't change。
Select some skills：some skills 偏随意，「选用合适的技能」更常说 use the appropriate skills / pick the right skills；请求加 Please 更礼貌。

## 常用修正速查

| 常见错误                | 正确表达                            |
| ----------------------- | ----------------------------------- |
| are you complete it?    | have you finished it? / is it done? |
| make it more beauty     | make it prettier / more beautiful   |
| refer xxx               | referring to xxx                    |
| all stuff               | all of it / all the stuff           |
| all resources is        | all the resources are               |
| a aaron/                | an aaron/                           |
| is not from the project | isn't part of the project           |
