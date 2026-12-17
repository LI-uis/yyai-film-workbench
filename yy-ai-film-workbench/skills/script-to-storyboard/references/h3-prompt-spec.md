# MiniMax H3 提示词规范（内置版）

本文件是 YYai影视工作台写 H3 提示词的唯一依据。默认**每镜一条单镜 T2VA 提示词**；用户提供首帧/尾帧参考图时，按第 1 节切换为 I2VA / FL2VA / L2VA。Ref2VA（多参考图/视频/音频）不在默认输出范围内，用户明确要求时再按参考标签另行处理。

## 1. 模式与首行对齐指令

| 模式 | 何时使用 | 首行指令 |
|---|---|---|
| T2VA | 无参考图（默认） | 无指令，直接写 `integrated_multimodal_description: ...` |
| I2VA | 用户提供首帧图 | `For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.` |
| FL2VA | 用户提供首帧图 + 尾帧图 | `How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from [Shot N]) aligns with the S.SS-second mark of the target video.` |
| L2VA | 用户只提供尾帧图 | `How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the S.SS-second mark of the target video.` |

- 对齐指令必须是最终提示词的**第一行**，之后空一行，再写三个核心字段。
- `N` 是该条视频里最后一个镜头的编号（单镜为 `1`）；`S.SS` 是有效视频时长，保留两位小数，例如 `4.00`。
- FL2VA 的首行里 `Picture 1` / `Picture 2` 不加尖括号，L2VA 的 `<Picture 1>` 带尖括号；照上表原样写，不要改写。

## 2. 三字段结构

```text
integrated_multimodal_description: [Shot 1] ...

overall_soundscape: ...

non_diegetic_music: ...
```

- 字段名、字段顺序、字段之间的空行都照上面来，一字不改。
- T2VA 直接从 `integrated_multimodal_description:` 开始，前面不要加任何说明。
- 三个字段的正文用英文写；对白、歌词、画面可见文字保留原语言。
- 每个字段内部是一段连续文字，不换行、不分点、不加小标题。

## 3. integrated_multimodal_description 写法

### 3.1 开头与风格

在 `[Shot 1]` 后先用一两个词定风格，再写景别、主体、环境。常用风格词：`Live-action`、`Cinematic`、`2D-animated`、`3D CG`、`claymation`、`watercolor`、`vintage film`。

```text
[Shot 1] Live-action, cinematic, a medium-wide shot frames a baker opening the shutters of a small street bakery before sunrise.
```

- 每镜只写这一镜；单镜提示词里只有一个 `[Shot 1]`，**不加时间戳、不写切镜**。
- 画面要具体：主体外形、服装、位置、动作与反应、场景、关键道具、光线都要落到可见可听的细节，不用“cinematic”“beautiful”代替具体描述。

### 3.2 多镜片段（仅用户要求“合并 H3 段”时）

- 后续镜头用递增编号，开头写严格递增且小于总时长的切点时间，格式 `At 00:03.500,`：

```text
[Shot 2] At 00:03.500, the camera cuts to a close-up of steam rising from the sliced bread.
```

- 切镜动词：`the camera cuts to`、`the shot cuts to`、`the shot transitions to`、`the shot changes to`、`the shot switches to`；用户明确要求时才用 cross-dissolve / fade / wipe。
- 一个切镜要带来新信息（主体、空间、状态、视点或时间变化）；只是景别或角度微调，优先用运镜。
- 同一句对白跨切点时，在切点两侧都加 `<scenetrans>`，并写明声音跨切延续（如 `continues seamlessly across the cut`）。
- 对白被视频结尾截断时加 `<cutoff>`。

### 3.3 运镜：运动类型 + 幅度 + 速度

| 维度 | 可用表达 | 含义 |
|---|---|---|
| 运动类型 | `Zoom In / Zoom Out` | 机身不动，变焦推近/拉远 |
| 运动类型 | `Push In / Pull Out` | 机身向前/向后移动 |
| 运动类型 | `Pan Left / Pan Right` | 原地水平摇镜 |
| 运动类型 | `Truck Left / Truck Right` | 机身水平平移 |
| 运动类型 | `Tilt Up / Tilt Down` | 原地垂直摇镜 |
| 运动类型 | `Pedestal Up / Pedestal Down` | 整机上升/下降 |
| 运动类型 | `Arc Shot` | 绕主体弧形移动 |
| 运动类型 | `Tracking Shot` | 跟随移动主体 |
| 运动类型 | `Static Shot` | 机位与镜头完全静止 |
| 运动类型 | `Shake Slightly / Shake Strongly` | 轻微/强烈晃动 |
| 运动类型 | `POV` | 主体主观视角 |
| 运动类型 | `Roll Clockwise / Roll Counterclockwise` | 绕镜头轴滚转 |
| 幅度 | `with small amplitude` / `with large amplitude` | 小/大幅度；中等幅度可省略 |
| 速度 | `at slow speed` / `at fast speed` | 慢/快速；常速可省略 |

运镜写成镜头内的自然英文动作，不要堆在句尾当标签：

```text
The camera pushes in with small amplitude at slow speed toward the folded letter in her hands.
The camera pans right with large amplitude at fast speed, revealing the open doorway.
The camera holds a static shot as the runner exits the frame.
```

### 3.4 说话人、对白与画外音

- 说话、唱歌或发出画外人声的主体使用稳定 ID：`(S1)`、`(S2)`；多人同时说话用 `(S1,S2)`。同一说话人在各镜保持同一 ID；全程不出声的角色不给 ID。
- 说话人第一次出现时，在 `<d>` 外写清身份与声音特征（年龄、性别、在画内还是画外、音高、音色、语速、口音等），再写说话动作。
- `<d>` 内只放语言标签和用户提供的原话，**逐字保留、不翻译、不改标点**：

```text
The young woman with a quiet, breathy voice (S1) says: <d>[Chinese] 我下一站下车。</d>
The two children (S1,S2) shout together, <d>[Chinese] 等等我们！</d>
```

- 语言标签按实际语言写：`[Chinese]`、`[English]`、`[Japanese]`、`[Cantonese]` 等。
- 旁白（画内角色闭着嘴的画外叙述）必须用固定短语 `says in an off-screen voiceover`，并在 `<d>` 后紧接着说明该画内角色嘴唇保持闭合：

```text
The man (S1) says in an off-screen voiceover: <d>[Chinese] 我一直记得那条路。</d> while his lips remain completely closed.
```

- 画外传来的说话声（门后、电话里、画外路人）属于画外人声，直接用 `(S1)` + 正常 `says`，例如 `A hoarse female voice (S1) says from behind the closed door: <d>[Chinese] 放门口吧。</d>`；不要套用旁白句式，也不要写“嘴唇闭合”。
- 没有对白就不要出现 `<d>`。

### 3.5 画面可见文字

招牌、门牌、屏幕、霓虹灯等画面里真实可见的文字，放在英文双引号里，逐字保留、不翻译：

```text
A red neon sign reading "营业中" glows above the doorway.
```

分镜的通用图像提示词仍写“画面无文字、无水印”；只有剧本明确要求出现的文字，才在 H3 提示词里这样写出。

### 3.6 关键帧模式（I2VA / FL2VA / L2VA）

- **I2VA**：`<Picture 1>` 是 0.00 秒的真实首帧，属于 `[Shot 1]`。先建立画面中的风格、主体、构图与场景锚点，再写下一动作；保持人物身份、服装、颜色、关键道具与空间关系一致。结构：**首帧锚定 → 动作启动 → 连续发展 → 结果/反应**。
- **FL2VA**：Picture 1 是开头，Picture 2 是结尾。写清主体怎么移动、姿态怎么变、道具怎么被操作、构图与光线怎么过渡。通常保持单镜；最后一镜必须在视频结束时落到尾帧。结构：**首帧状态 → 可观察的中间变化 → 与尾帧差距逐步收窄 → 尾帧状态**。
- **L2VA**：`<Picture 1>` 是最后一帧，属于最后一个 `[Shot N]`，并不天然属于第一镜。先从尾帧反推一个合理的前置状态，再写人物、物件、镜头、场景如何逐步逼近参考图。结构：**合理前置状态 → 明确动作与过渡路径 → 最后一镜逐步收敛 → 落在尾帧**。

## 4. overall_soundscape

- 1–4 句英文，写成一段，概括全片环境声、物理动作声、非语言人声：风雨、车流、脚步、衣料摩擦、碰撞、呼吸、笑声、喘息等。
- 不重复对白、唱歌和角色能听见的音乐（这些已经写在 `integrated_multimodal_description` 里）。
- 只有用户明确要求全片静音时才写 `N/A`。

```text
overall_soundscape: Steady rain taps against the café windows while low room ambience continues underneath. The entrance bell rings once, followed by wet footsteps and the soft scrape of a chair.
```

## 5. non_diegetic_music

- 1–3 句英文，只写角色听不见、只有观众听见的背景配乐。
- 写乐器、速度、节奏、强弱与进出变化；不写抽象情绪词，不解释“渲染了什么情绪”。
- 角色能听见的音乐（收音机、电视、手机、现场演奏）属于画内声音，写进 `integrated_multimodal_description`，不写在这里。
- 没有非画内配乐时写 `N/A`。

```text
non_diegetic_music: Sparse piano notes at a slow tempo, joined by sustained low strings that gradually increase in volume before fading out.
```

## 6. 完整示例

### 6.1 T2VA（默认，单镜，按 6 秒写）

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium-wide shot frames a small late-night noodle stall on a wet street corner, steam rising from a steel pot under a single warm bulb. The camera pushes in with small amplitude at slow speed as the middle-aged owner, a stocky man with short gray hair and a stained white apron, wipes the counter and looks up. The owner, with a warm, gravelly voice (S1), says: <d>[Chinese] 还是老样子？</d> A young woman in a dark green raincoat steps in from the right edge of the frame and nods, water dripping from her hood.

overall_soundscape: Rain patters on the stall's canvas awning while broth bubbles gently in the steel pot. Wet footsteps approach across the pavement, and a stool scrapes against the ground.

non_diegetic_music: A lone acoustic guitar plays slow, sparse arpeggios at a low volume, joined by a soft sustained accordion note that fades out near the end.
```

### 6.2 I2VA（首帧参考，单镜）

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

integrated_multimodal_description: [Shot 1] Live-action, cinematic, the young woman shown in <Picture 1> remains beside the rain-covered train window, preserving her appearance, clothing, seat position, and carriage layout. The camera trucks right with small amplitude at slow speed as she lifts her gaze from the folded letter toward the passing city lights. Her reflection moves across the glass while the quiet, breathy young woman (S1) says: <d>[Chinese] 我下一站下车。</d> She folds the letter along its existing crease.

overall_soundscape: The train wheels produce a steady metallic rhythm beneath a low ventilation hum. Rain ticks against the window while paper rustles softly in her hands.

non_diegetic_music: Sustained cello notes at a slow tempo with widely spaced piano tones, gradually decreasing in volume.
```

### 6.3 FL2VA / L2VA 首行（按 8 秒、单镜为例）

```text
How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from [Shot 1]) aligns with the 8.00-second mark of the target video.
```

```text
How the reference pictures align with the target video — <Picture 1> (from [Shot 1]) aligns with the 8.00-second mark of the target video.
```

### 6.4 多镜 H3 片段（仅“合并 H3 段”时）

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a close-up frames a rain-streaked rusted door as a gloved hand knocks twice. [Shot 2] At 00:04.000, the camera cuts to a medium close shot of the young delivery rider in a bright yellow raincoat lowering his hand and waiting. The rider, with a low, cautious voice (S1), says: <d>[Chinese] 您好，您的外卖。</d> [Shot 3] At 00:07.500, the camera cuts to a close shot of a thin line of warm light widening under the door.
```

## 7. 时长规则（本工作台约定）

- H3 单条视频时长为 **4–15 秒**；`H3 时长 = max(分镜时长, 4)`，超过 15 秒的镜头在分镜阶段拆开。
- 分镜时长为 2–3 秒的镜头：H3 提示词按 4.00 秒写，动作自然放慢/延展，不改变分镜总表时长；在该条 H3 代码块后加一行 `H3 4s（分镜 Xs，可剪）`。
- 多镜合并时，切点时间必须严格递增且小于 H3 总时长；最后一个 `[Shot N]` 的动作要能在剩余时间内完成。
- 对齐指令里的 `S.SS` 与 H3 实际时长一致（4 秒写 `4.00`，8 秒写 `8.00`）。

## 8. H3 交付前核对

- [ ] T2VA 没有对齐指令，直接从 `integrated_multimodal_description:` 开始；I2VA / FL2VA / L2VA 第一行对齐指令与第 1 节完全一致，之后空一行。
- [ ] 三个字段名、顺序、空行正确；没有缺字段、没有多字段、没有在字段里换行分点。
- [ ] 单镜只有一个 `[Shot 1]`，没有时间戳、没有切镜；多镜片段切点格式为 `At 00:0X.XXX,` 且严格递增。
- [ ] 正文是英文；对白、歌词、可见文字保留原语言并逐字一致；说话人 ID 稳定；旁白用了固定短语并说明嘴唇闭合，画外人声没有误套旁白句式。
- [ ] 运镜是自然英文动作，含运动类型，必要时带幅度/速度；没有堆标签。
- [ ] `overall_soundscape` 1–4 句且不含对白/画内音乐；`non_diegetic_music` 1–3 句且只写配乐的具体特征；该 `N/A` 的地方写了 `N/A`。
- [ ] 时长在 4–15 秒内，与镜头对应；需要延展到 4 秒的镜头已加“可剪”标注。
