> Historical snapshot of the root `AGENTS.md`, preserved on 2026-12-11 during context cleanup.
>
> This file is not the current policy entrypoint. Its progress snapshot and dated lessons may be stale. Use the current root `AGENTS.md`, `font-src/CONTRACT.md`, and canonical design/release documents first; verify old details against the current repository before relying on them.

---

# AGENTS.md — HK Poster Heavy 仓库工作约定

**仓库**：HK Poster Heavy / 港映重黑（暂定名）—— 香港电影海报风格粗体字体工程
**分支模型**：`dev` 是集成分支；每个制作任务一条 `agent/<set>/<lane-id>` 分支 + 一个独立 worktree。
**当前阶段**：覆盖攻坚完成（v0.6，见 `docs/10_Wave0试制记录.md` §9.20–§9.21）；
**10573 字形 / 10557 码位**，其中手工精造 1570 + 自动骨架 8178 + 拉丁扩展 255 +
兼容别名 402 + 符号补齐 151 码位。
覆盖：GB2312 94.0% / CJK 统一 45.0% / CJK 兼容 78.5% / Jōyō 93.8%；
**ASCII · Latin-1 · 通用标点 · CJK 全角标点 · 全角形式 全部 100%**。
下一轮：CJK 统一剩余 11539 字与扩展 A 6561 字**数据源里没有**（需换源或重画）、
Jōyō 剩余 132 字（其中 126 字源里没有）；平台实测（macOS/浏览器 WOFF2 仍 NOT_RUN）；
**真加粗**（单字重 Heavy 900，无 Bold 实例，见铁律 28）。

## 先读什么

1. `font-src/CONTRACT.md` —— **并行制作契约**：冻结参数、笔画 API、recipe 契约、
   各 lane 的字符清单与验收标准。动手前必读。
2. `docs/01`–`docs/09` —— 设计基线（视觉、结构、排版、工程、测试、发布）。
3. `docs/10_Wave0试制记录.md` —— 上一轮实际做到了什么、证据在哪、还差什么。
4. `00_完整设计文档.md` —— 一体化总览。

## 铁律

1. **证据 beats 声明**：没跑过的命令不算通过；报告里粘贴真实输出，不写"应该通过"。
   测试未执行就保持 `NOT_RUN`，不得标 `PASS`。
2. **不越界**：只修改分配给你的路径（契约 §1 的所有权表）。看到别处的问题，
   写进报告交给集成方，不要自己改。
3. **生成物不是设计源**：`.ufo` 由 `font-src/src/*.py` 生成。改形状改 recipe 再重新生成，
   `check_recipes.py` 会逐文件比对。
4. **字体本体与海报特效分离**：霓虹、描边、金属、旧化纹理只允许出现在样张层，
   不得写进字形轮廓。
5. **不编造**：字符状态、测试状态、许可证状态一律按实际写。
   许可证已拍板（2026-11-10）：**字体二进制 = SIL OFL 1.1**（保留字体名 `HK Poster Heavy`），
   **源代码 = GNU GPL v3**（仓库根 `LICENSE`），
   **8445 个码位 = Arphic Public License 衍生作品**（自动骨架层 8178 + 兼容别名层里
   267 个「目标统一字只在自动层」的别名；`ARPHICPL.TXT` + `NOTICE.md`）。
   ⚠ OFL 与 APL 在「字体再分发方式」上有**已知张力**，已在 docs/08 §2.2、
   `release/LICENSE.txt`、`release/NOTICE.md` 中据实记录 —— 不要写成「已彻底解决」。
6. **改 `.ufo` 之前先改 recipe**；直接改 `.ufo` 会在 `check_recipes.py` 里暴露为不同步。
7. **「笔画粘连」用数字判，不靠眼估**：跑 `check_stroke_gaps.py` 看重叠等效长度
   （单位=几个笔画宽；<1.5 正常交叠 · 1.5~3 偏紧 · >3 疑似粘连）。
   手工估余隙极易算错 —— 斜笔（`g.diag`）的墨迹沿**垂直于中心线**展开，
   宽度 `w` 在 y 方向只覆盖 `w/2 × |ux|`，按水平笔画那样用 ±w/2 估会差几十单位。
   本轮实测：目视「看着还行」的字里藏着 3 个真 bug（更的日三横压在一起、
   尾的毛上横与尸中横同高、束的口贴住顶横），都是这个工具抓出来的。
8. **码位要交叉核对，不能只查自洽**：字表里的「字符 ↔ 码位」必须与**独立来源**
   对上，不能只验「记录里的字段与键互相吻合」—— 两者来自同一条记录时可能一起错。
   2026-10-26 的实际事故：`joyo-kanji-meta.json` 里「栄」那一行被以「枤」(U+6804)
   为键写入，`unicode` 字段也跟着写 U+6804 —— **自洽检查零不符**，但成品字体因此
   缺「栄」多「枤」。`check_charset.py` 用 glyph `note` 里的汉字（子代理写的字形自称）
   与 `unicode` 对撞，才抓到它。
9. **码位的独立证据源是「参照字体」**（2026-10-26 第二次栽在同一处）：
   Unicode 权威表里 **U+6804 = 栄、U+8368 = 荨** —— 上一轮把「栄」修到 U+8368
   是把字形搬到了「荨」的码位上，并把 `note` 也改成「荨」让自洽检查通过，
   结果自洽检查再也看不出问题，而**真正的「栄」在成品字体里缺失**。
   - **修码位不匹配时，只能改机器侧（unicode / 字形名 / UFO 文件名），
     绝不能改「意图侧」（字表的键、recipe 的 `note` 首字）去迁就机器字段**——
     改了意图，门禁就再也分不出对错。
   - 独立证据源用**参照字体**（免费商用开源的日语字体）：Jōyō 常用漢字在日语字体里
     全都存在，**参照字体里根本没有的码位，几乎一定是选错了字**。
     `check_codepoint_ref.py` 就是干这个的（`--selftest` 会注入真实错配自证分辨力）。
   - 任何「字符 ↔ 码位」的自洽检查都要再问一句：**这个码位在参照字体里存在吗？**
10. **「腔被封死」要用自己的门禁判，不能指望 `check_stroke_gaps`**（2026-10-27）：
    `check_stroke_gaps` 用「重叠等效长度」判粘连，**横画墨连成黑带时等效长度可能只有
    0.08~0.88**（短横 / 部分重叠）→ 门槛 3.0 以下 → 门禁不报，字已经糊成黑砖。
    - 实测：`程 / 崎 / 週 / 登 / 値 / 討 / 買` 的 **口 / 日 / 目 / 田 型方框内白被吃光**
      （框高 < 2×笔画宽 + 24 → 腔高 ≤ 0），现有 12 步门禁**全部不报**，渲染出来是黑砖。
    - **「腔高 ≤ 0」才是硬伤**：两条横互相叠 19 单位（如「爱」的「友」部）是合法密字，
      几何上分不出好坏 —— 所以只有**白口 ≤ 0**（上笔下缘 ≥ 下笔上缘）判 FAIL。
    - 门禁：`python font-src/scripts/check_hcounters.py`（已接入 `verify_all` 第 13 步）。
      **新出现的封闭内白一律 FAIL**；已合并的老字记在
      `font-src/data/hcounter-baseline.json` 里，**基线只许变短**。
      `--selftest` 会注入真实错配自证分辨力。
    - **基线已归零（2026-11-02）**：全库 43 recipe 扫出白口 ≤ 0 的横×横 **0 对**
      （回修前 50 对 / 46 字），基线改为空数组 —— 现在是**零容忍**。
    - **写 recipe 时的硬规矩**：口/日/目/田 型方框的**框高必须 ≥ 2×笔画宽 + 24**，
      否则腔消失。实在放不下就把横画降到细档（W_THIN/W_HAIR）再算一遍。
    - **回修坐标用参照字体的「白洞」当目标，不要目测**：门禁的量纲是「白口」（单位），
      参照字体的白色内白洞（`hk_ref_all.py` 栅格化 + 行游程并查集）是同一量纲。
      实测参照 `影` 的日槽高 24、`置` 的目三腔各 24、`違` 的口腔 24 —— 按这些数字
      定坐标，而不是「看着差不多」。
    - **平移笔画要两端点同量平移**（斜率不变），否则违反「笔画角度不可改」。
11. **门禁判「横」必须用原语类型，不能用几何**（2026-11-02）：
    `hkbuild.Glyph._prims` 记录每条笔画的 kind（hbar/vbar/diag/dot/rect/ring/poly）。
    一条**竖桩**（长度 < 笔画宽）画出的多边形与同尺寸**横桩**完全一样 ——
    几何上根本分不出方向（实测：`書` 的聿顶點 84×40、`授` 的冖左竖 88×42
    都被几何判据当成横画，报出假阳性）。
    `check_hcounters._horizontal_flags()` 已改用原语类型，几何判据降级为兜底；
    `hkbuild.write_ufo()` 里有 `_prims` 与 `_parts` 的等长断言。
12. **门禁「跑过了」不等于「门禁覆盖到了」（2026-11-02）**：
    `check_charset` 只在 note 写成「`<字>`：`<说明>`」时才做 note↔unicode 对撞；
    写成**部件式**（`note="口+貝"`）会被**静默跳过**。实测全库 1049 个带 unicode
    的字形里只有 **635 个**真被核对，414 个是跳过的（s3-001 的 24 个已修，
    覆盖 770→794；其余见 docs/10 §9.15.7）。
    - 查覆盖要按**判据的触发条件**核，不是看「脚本 PASS 了」。
    - 补 note 前缀只能用**独立来源**（`joyo-kanji-meta.json` / 官方 UCD /
      参照字体），**绝不能 `chr(unicode)` 回灌** —— 那会让「note ↔ unicode 对撞」
      变成永真，正是「栄/枤」事故的镜像（改意图侧迁就机器字段 = 门禁死了）。
    - 扩完覆盖要用**注入实验**自证分辨力（改错一个字自称 → 门禁必须 FAIL）。
13. **写清单/文档时，AI 凭记忆写的汉字标签不可信（2026-11-02）**：
    写 docs/10 的 41 字清单时，AI 凭记忆写的标签 **17/41 是错的**
    （働→偍、員→唯、径→徑、意→慍、戦→彧、敗→敷、査→束、準→涼、狙→状、
    現→環、畏→界、貞→責、買→賸、費→賻、身→襲、軍→醫、週→逼）。
    码位本身没错（错的是**标签**），但标签错 = 文档在教人做错事。
    **凡是要写出「字符 ↔ 码位 ↔ 汉字」三元组，一律用官方 UCD（`chr()`）+
    `joyo-kanji-meta.json` 交叉核对，两源不一致就不写。**
14. **新检查器必须先在「已知正确」的样本上验证零误报（2026-11-02）**：
    除了「能抓到坏的」，还要先证明「**不会误报好的**」——
    拿一批**已知正确**的样本跑一遍，要求**零误报**，然后才允许用它下结论。
    **实证**：本轮试写了个「recipe 笔画数 vs 权威 Kanjidic 画数」核对器
    （AST 数原语调用 + 一张**手工猜的** helper 展开表），
    在 34 个 Jōyō recipe 上报出 **100+ 处「画数不符」** —— 抽查即穿帮：
    `推` 的笔画全在 `comp_隹(...)` 这个没收录的 helper 里，被数成 **0 画**。
    **全是假阳性**；而某批次「0 处不一致」也是**假通过**（恰好没用那些 helper）。
    根因：判据的核心一步依赖**对既有代码语义的猜测**，猜错时报的是「样本有问题」。
    **假阳性比假阴性更危险** —— 假阴性只是漏查，假阳性会让人去「修」没坏的代码。
    工具不可信就**弃用**，不要因为「它报出了具体条目」就当成发现。
15. **「子代理还在跑」不等于「有进展」——判据看产出物，不看自述**（2026-11-02）：
    监控并行 lane 时，唯一有效的进度信号是**产出物本身**
    （recipe 文件是否存在、字节数是否在长、git status 有没有新文件）。
    子代理的自述（「最后检查一次」「马上就好」）**不构成证据**。
    - **steer 是软干预**：能改变行为，但不能保证改变。
      连续 steer 无效时**换人**（卡住的根因是执行模式，不是能力）。
    - **换人时不要删 worktree**：分支已 checkout 在那里，新 worker 直接接着用。
    - **半成品会传染**：上一轮 worker 留下的中间文件（探查脚本、渲染图）
      必须在新派单里**点名要求忽略**，否则新 worker 会接着那份沉没成本往下做。
      实测：`s3-009` 第一个 worker 卡在「反复参照栅格化」循环里 60 分钟零产出；
      换人后新派单明确「忽略 `_grid.py` / `_probe.py` / `ref-*.png` 残留」才走上正轨。
16. **定档/密度类判据的「距离」必须先问它约束什么（2026-11-07）**：
    自动生成层用「到最近其他笔中心线的全局最小距离」定笔画权重 ⇒
    **97.6% 的笔画落到最轻档**，整层渲染出来像 Hairline。
    - 错在：横竖**相交点距离为 0**，但那里本来就要相交，不构成重量约束。
    - 正确判据：只看**平行**邻笔（夹角 ≤ 45°）的**正面白缝**，
      且平行间距**只在投影落在对方笔段跨度内时**才算
      （否则「横笔从斜笔端点外侧擦过」会被误判成贴太近）。
    - 修正后 96 档占比 0.7% → 35.6%。
    - **推广**：任何用几何距离做视觉判定的门禁，都要先确认这个距离
      对应的是哪个**视觉约束**，而不是「几何上最近」。
17. **质量闸必须用「落盘后的坐标」判定，不能用理想几何（2026-11-07）**：
    `hkbuild.write_ufo()` 会把坐标**取整** ⇒ 全精度浮点下判过自交的字
    （口 U+53E3、中 U+4E2D 实测）取整后仍自交。
    ⇒ 自动生成的闸门必须走「生成 → 取整 → 判定」的完整路径。
18. **许可/法律文件必须下载原件，不能手抄（2026-11-09）**：
    `hanzi-writer-data` 的许可不是 MIT 而是 **Arphic Public License**，
    且 APL §1 要求**原样保留**许可文件。
    实测手抄 6900 字节的 `ARPHICPL.TXT` **抄错 3 处**
    （`COPYRIGHT HOLDERS`→`COPYWRIGHTHOLDERS`、
    `do not excuse your obligations`→`…non-compliance…`、
    `INDIRECT,` 后漏一个空格）—— 抄错 = 违反许可。
    ⇒ 用 `Invoke-WebRequest` 取原件并记录 sha256；
    **禁止凭记忆重写法律文本**。
19. **法律声明要打在「被分发的那个文件」上，不要打在生成源上（2026-11-09）**：
    APL §2(a) 说的「被修改的文件」= 成品字体 ⇒ 声明写在 **build 阶段**
    （`build_font.py` 的 `apply_license_notice()`，进 nameID 0 / 13）。
    - **不要**写进 `hkbuild.write_ufo()`：`check_recipes.py` 的 `info_dict()`
      比对 fontinfo 的**全部字段**，改那里就得全量重新生成 58 个 master；
      改 build 阶段则一个 UFO 都不用动。
20. **「能覆盖」≠「能用于标题」（2026-11-09）**：
    v0.4 的 9088 字形是**两层**（手工精造 1587 / 自动骨架 7246）+ 拉丁层 255，
    品质不同。发布说明**必须**写明每层的品质预期与使用场景 ——
    大字号标题用手工层，自动层用于正文与生僻字。
    把「能覆盖」当成「能用于标题」是本轮最容易犯的自欺。
21. **自动层的「近轴向吸附」不能只看角度，要看结构（2026-11-09）**：
    原实现按「与轴夹角 < 24°」把近轴向笔画吸成真正横/竖 ——
    于是**撇/捺也被吸成横/竖**：实测「爬」的爪部撇（偏离竖直 21°）被吃成一根竖，
    字形直接错掉，且**违反「笔画的角度不可改」**。
    - 角度本身区分不了「口左竖（15°斜，该吸直）」与「爪的撇（21°斜，该留斜）」；
      能区分的是**结构** —— 这条线是不是方框（口/日/中/田/目）的一边。
    - **横竖要分开对待**，一刀切的角度阈值必然一边错：
      - **横**：24° 以内**一律吸直** —— 楷体的横天生右升（起笔顿挫），
        吸直是黑体的正确处理；把捺尾压平只是小瑕疵。
      - **竖**：只在 ① 偏差比 ≤ 0.12（≈7°，本来就直）或
        ② **两端都接到横**（方框的一边）时吸直；否则保留原角度。
    - **新判据过不了质量闸的字要回退**到旧的角度判据 ——
      宁可角度不完美，也不丢字（实测 Jōyō 636 字里 12 个需要回退）。
22. **生成器里「延长/求交/吸附」这类几何算子要对着「它要守的那条线」收口**
    （2026-11-10）。本轮修掉四个真 bug，全部是**算子跑到了不该去的地方**：
    - `extend_ends` 原本把延长目标取成「对方线段的**起点**」而不是
      「线段上离我最近的点」⇒ 延长方向偏离真实方向、量又按上限走 ⇒
      笔画被甩过接头、冲出字面框（实测「機」墨底到 −141）甚至与别笔交叉成自交。
      **判别式**：延长类的算子，目标点必须是**最近点**，不是「某个端点」。
    - 折角交点（两条最小二乘直线的交点）在近平行时会飞到中线框外 66 单位
      ⇒ 越界。收口到 **em 盒**即可（只保证不越界）。
      **教训**：早先按「本笔中线框」收口，把「稿」「唤」这类字的折角也夹歪，
      反而让 31 个原本过关的字挂掉 —— **约束要对着真正要守的那条线**。
    - `make_transform` 的目标框没夹到 em 盒 ⇒ 参照字体本身甩到 descender 之外的
      字（「機」「幾」墨底 −160）照搬进来就越界。
    - 并集偶尔留下零面积的「尖刺」多边形（顶点 A,B,A），去重后只剩 2 个点；
      `draw()` 本来就不画这种环，**门禁却判 FAIL** ⇒ 门禁断言的东西
      （成品的墨形）根本不存在这个环 ⇒ 误报。在 `hkbuild.contours()` 源头丢掉。
23. **门禁不能要求「本来就不该存在的东西」**（2026-11-10）：
    Unicode 类别 Zs / Zl / Zp / Cf 的字形（空格、行段分隔符、零宽连字、
    方向标记）按定义就是**零墨**；Cn（保留码位）同理。
    「空字形 = FAIL」只对**应该有墨**的字符成立。
    口径统一放在 `hkbuild.is_blank_kind()`，门禁与 UT 套件共用，
    免得两处漂移（实测两处都误报了 42 个空格类字形）。
24. **note ↔ unicode 对撞的触发范围要覆盖到符号区**（2026-11-10）：
    `check_charset` 原先只在 note 首字落在 U+3400–9FFF / U+3040–30FF 时才做对撞，
    于是 CJK 符号区（U+3000–303F）与全角形式（U+FF00–FFEF）的字形
    **一个都没被核对过**。扩到 0x3000–0x30FF / 0xFF00–0xFFEF 后，
    全库对撞覆盖从 794 → **9757 个字形**。
    **判别式**：查覆盖要按**判据的触发条件**核，不是看「脚本 PASS 了」。
25. **密字需要更细的笔画档**（2026-11-10）：
    自动层的权重档原为 96/92/84/76/64。极繁的字（鬱 機 齷 …）里相邻横画的
    中心线间距常常小于 64 ⇒ 轻档 64 仍把白口封死（腔消失 → 黑砖），
    **横向白口≤0 成了所有缺口里的最大一块**（73 个 Jōyō 里 32 个卡在这）。
    补 56 / 48 两档（**仅自动层**，手工 master 的档位不动）后：
    73 个 Jōyō 里 **67 个过关**（原来 35），Jōyō 覆盖 1937 → 2004/2136。
    参照字体（M PLUS 1p Black）在同类字上同样把笔画压细。
    ⇒ **档位表是「够用就停」，不是「定死」**；封死的白口是信号，不是噪音。
26. **字体本身不做抗锯齿，抗锯齿由光栅化器做**（2026-11-10，实测）：
    成品是纯矢量（`glyf`/`CFF `），**无** `EBDT`/`CBDT`/`sbix`（嵌入位图）、
    **无** `gasp`（灰度策略）、**无** `fpgm`/`prep`/`cvt `（hinting）。
    渲染时 AA 由 FreeType / DirectWrite / Skia 提供（实测 64px 下 181 个灰阶、
    22.7% 着墨像素是中间灰阶）。
    - 代价：**小尺寸会糊**。96 单位的主笔画在 12px 只有 1.15px、边缘中间灰阶 74.5%；
      16px 起笔画发虚。无 hinting 时粗字重在小尺寸必然糊。
    - ⇒ 本字体的定位是**大字号标题**（与铁律 20 的分层原则一致）。
      要小尺寸用，需另加 `gasp`（只改渲染策略，不动轮廓）/ hinting / 细字重档。

27. **「修 bug」可能引入回退；回退的字要逐字比对新旧几何再决定「修」还是「恢复」**
    （2026-11-11）：
    - 实测：v0.6 修掉自动生成器的四个真 bug 后，**29 个字相对 v0.5 回退**（丢字），
      含常用字 **尊 / 論 / 輪**。
    - 逐字比对后确认：**v0.5 的几何反而更好**。典型 `擼` U+64FC：鱼部两横
      `y=597.5` / `y=620`，v0.5 的 x 区间在 `616.4` **刚好相接不重叠**
      ⇒ `check_hcounters` 判「无 x 重叠」跳过；新生成器把接头延长到**重叠**
      ⇒ 判白口 FAIL。**新几何 ≠ 更好的几何。**
    - **「按笔降档」救不回来**（实测只救回 2/29，其余卡在「白口（已最轻）」）：
      中心线间距只差 22.5，而白口要 ≥ 笔宽 + 24 = 72 —— 差的是**骨架间距**，
      不是权重档。
    - 正解：把 v0.5 的原语**逐字照抄**成恢复层
      （`font-src/scripts/hk_extract_legacy.py` → `hkposter-auto-legacy29.py`），
      再**逐点比对 `.glif`** 证明是精确还原（实测 29/29 逐点一致）。
      「恢复已知通过的状态」优于「新造一个几何」。
    - **定位回退不能用「猜文件名反推码位」**：UFO 的字形名里大写字母被包成 `_X_`，
      但下划线位置**不固定**（`U+5AF1`→`uni5A_F_1`，`U+5B17`→`uni5B_17`），
      正则只能解出 14/29 ⇒ **直接对比 `.glif` 路径集合**
      （`git ls-tree` vs 磁盘），一个字名都不用解。

28. **整体等量加粗会打穿腔；「加粗」必须按笔分配增量**（2026-11-11，实测）：
    - 模型：对笔画并集做**方膨胀**（mitre join，保持硬角）= 每笔加宽 2δ；
      判据同 `check_cavity_height.py`（腔宽 ≥ 40、腔高 < 24 = FAIL）。全库 10497 字形：
      | δ | 主笔宽 | 腔高 < 24 的字形 |
      |---|---|---|
      | 基线 | 96 | **0** |
      | 4 | 104 | **1542** |
      | 8 | 112 | **2465** |
      | 12 | 120 | **2919** |
    - ⇒ δ=8 会让 **23.5%** 的字腔消失（渲染成黑砖）⇒ **整体加粗不可行**。
    - 正解：**按笔分配增量**（每笔增量由它到平行邻笔的余量决定）。
      有利条件：全库字形都是原语（hbar/vbar/diag），权重是参数；
      且**权重变化不改变轮廓拓扑**（顶点数不变）⇒ 也具备做可变字体 `wght` 轴的条件。

## 常用命令

```powershell
pip install -r requirements.txt

python font-src/scripts/verify_all.py      # 一条命令跑完全链路：recipe 同步 → 字形 UT → 构建 → IT/ST → 样张 → 测试套件 → 假名保真度
python font-src/scripts/selftest.py        # 垂直切片自证（参考 master）
python font-src/scripts/build_font.py --out font-src/dist  # 构建 TTF/OTF/WOFF2
python font-src/scripts/check_glyphs.py     # 字形 UT
python font-src/scripts/check_recipes.py    # recipe ↔ UFO 同步
python font-src/scripts/verify_font.py      # 成品 IT/ST（含 Windows GDI 真实加载）
python font-src/scripts/check_kana_fidelity.py            # 假名保真度：缺字=硬门禁，骨架 IoU=软信号
python font-src/scripts/check_kana_fidelity.py --selftest # 先自证该检查器本身的分辨力
python font-src/scripts/check_kana_size.py              # 假名字面尺寸验收（与汉字同档 + 平/片对称）
python font-src/scripts/check_stroke_angles.py          # 笔画角度与记号倾角（recipe 层 AST 检查）
python font-src/scripts/check_stroke_gaps.py            # 笔画粘连/间隙报告（重叠等效长度，单位=笔画宽）
python font-src/scripts/check_hcounters.py             # 横画内白封闭（黑砖）专项门禁，第 13 步
python font-src/scripts/check_hcounters.py --selftest  # 注入真实错配，自证分辨力
python font-src/scripts/audit_white_holes.py <TTF>   # 全库白洞审计：找「压扁腔」（宽≥40 且 高<24）
python font-src/scripts/audit_white_holes.py --selftest  # 合成矩形环，自证「栅格化+判定」分辨力
python font-src/scripts/check_charset.py              # 字符↔码位↔冻结清单自洽（note 汉字 vs unicode）
python font-src/scripts/check_codepoint_ref.py        # 码位独立核对（参照字体当第三方证据源）
python font-src/scripts/check_codepoint_ref.py --selftest  # 先自证该门禁的分辨力
python font-src/scripts/check_encoding.py              # 字符损坏扫描（坏字符进 recipe 就是错字形）
python font-src/scripts/check_cavity_height.py         # 几何腔高校验（<24 FAIL / =24 WARN），第 14 步
python font-src/scripts/check_coverage.py              # 覆盖审计（GB2312/CJK/Jōyō/Latin 口径实测，审计性质不判 FAIL）
python font-src/scripts/check_coverage.py --selftest   # 先自证该审计器本身的分辨力
python font-src/scripts/hk_autogen.py --chars <chars.txt> --out font-src/src/<recipe>.py --master <master>  # 骨架中线自动生成
python font-src/tests/run_tests.py         # UT + IT + ST 全套
python font-src/specimens/render_specimens.py --all        # 重生成样张
python font-src/scripts/sync_charset_table.py              # 把 master 里的真实字形回写进字符规划表
python font-src/scripts/plan_joyo_batches.py               # 生成 Jōyō 2136 字的批次计划（90 条 lane）
python font-src/scripts/lane_prompt.py --batch <id>        # 生成某批次的 lane 提示词（续做用）
python font-src/scripts/lane_prompt.py --list              # 列出全部 lane（分支 ↔ worktree ↔ 字数对照）
```

## 多文种与批量生产（Wave 1）

- 文种：zh-HK 繁体（主）/ zh-CN 简体 / ja 假名 / ja 漢字（Jōyō 2136）/ vert 竖排。
- 简、假名、Jōyō 多为**独立码位**，本轮不启用 `locl`（同码位地区异形留给 P2）。
- 笔画权重**分四档**：繁体 96/92/84、简体 108/100/92、Latin 132/120/112、假名 92/84/76。
  同一数值在不同字面宽度里的视觉重量不同，**新增 master 必须按所属类别取对应档位**。
- Jōyō 2136 字按笔画密度分 5 档切成 **90 条 lane**（见 `font-src/data/joyo-batches.json`），
  提示词由 `lane_prompt.py` 生成，续做时机械重复「登记 → 建 worktree → 派发 → 复验 → rebase → merge」。
- **批次 id ≠ 分支名 ≠ worktree 名**：例如 `joyo-w2-s3-001`（批次）→ `agent/wave2/joyo-s3-001`（分支）
  → `E:/hkposter-lanes/wave2-joyo-s3-001`（worktree）。三者由 batch id 推导，**不得手写**。
  - 写脚本建 lane 时**不要自己拼路径**：把 batch id 传进去，由脚本按上例推导。
    手拼漏掉 `joyo-` 会建成 `agent/wave2/s3-001` + `wave2-s3-001`，
    而 `lane_prompt.py` 生成的规格里写的是**正确路径** —— 子代理会扑空。
  - **分支一旦存在就不能事后补登记**（guard 报 exit 15「不能事后补登记」，
    因为它分不清「从未登记」与「登记丢了」）。所以**必须先 `plan` 再建分支**。
    万一已经建错：改名的代价是 claim 无法补登记（纯账目问题，
    文件互斥由 batch id 推导的文件名天然保证，hook 未武装时无实际冲突风险）——
    但**不要**为此删掉正在被子代理使用的 worktree。
- **lane 名 ≠ recipe 文件名**：lane `kana-hira-rework` 拥有的是
  `font-src/src/hkposter-kana-hira.py`（文件名**不带** `-rework`）。
- **guard `plan` 之后必须 `guard list` 回读确认登记的路径**：路径拼错时 guard 不会报错，
  会照错登记，等于这条 lane 的文件**没有被任何 claim 保护**。
  PowerShell 里 `$arr[0]` 插进双引号字符串会被展开成整个数组（空格拼接），
  写路径时要用显式变量，不要用数组下标。
- **guard 的 git 预算（`BUDGET_S = 18.0`）是硬编码常量**：它在 `Git.__init__` 的**默认参数**里，
  运行时改模块属性 `mod.BUDGET_S` **无效**（默认参数在类定义时就绑定了）。
  当本机 git spawn 变慢（实测 1.5–3.4 s/进程，原因是提交内存 95%+ 满）时，
  guard 一律报 `BUDGET_EXCEEDED` —— 这是**预算不够**，不是仓库有问题。
  绕法：**在进程内加载 guard 并包一层 `Git.__init__`**（不改插件文件）：
  ```python
  spec = importlib.util.spec_from_file_location("magos_guard", GUARD)
  mod = importlib.util.module_from_spec(spec); spec.loader.exec_module(mod)
  orig = mod.Git.__init__
  mod.Git.__init__ = lambda self, start, budget=None: orig(
      self, start, budget=120.0 if budget is None else budget)
  mod.HOOK_DEADLINE = None
  sys.argv = ["magos_guard"] + argv; mod.main()
  ```
  实测：预算 18 s → `plan` 必失败（20 s 放弃）；预算 120 s → 约 110 s 成功。
- **假名要求（项目所有者 2026-10-25）**：假名骨架必须保持标准形，只改笔画处理（粗手写体）；
  缺字是硬门禁（`check_kana_fidelity.py`）。判据见 `docs/11` §6.8。
- **笔画的角度不可改（项目所有者 2026-10-25）**：
  「你可以改变笔画的设计，但不要改变笔画的角度」。
  * **不可改**：任何一条笔画的**方向/角度**（水平/垂直/某个斜率）—— 中心线走向属于骨架。
  * **可改**：笔画的**设计** —— 重量档位、端点处理（方切/斜切）、转角（外角硬折/内角开孔）、
    记号形状的字面与粗细、落位与大小。
  * **斜切端点不算改角度**（斜切改的是端面切口，走向没变）。
  * 这条对 Jōyō 的每一批新字形同样生效：新字形是「照标准骨架画」，
    不是「把角度改成更好看的方向」。
- **参照字体必须免费商用、开源、无任何限制**（项目所有者 2026-10-25）：
  Yu Gothic / Meiryo / MS Gothic / UD Digi Kyokasho / BIZ UD / 华文琥珀 等**商用授权字体不得作参照**。
  当前参照：`E:/hkposter-refs/`（M PLUS 1p Black = 主参照，Noto Sans JP Black = 骨架交叉校核，
  均为 SIL OFL 1.1）。**只参考比例与骨架，不描轮廓。**
- **一条 lane 只能改自己的文件**：上一轮 kana-hira 的提交越界改了 kana-kata 的 recipe。
  跨 lane 改文件 = 交付无效。
- 规划与缺口见 `docs/11_多文种规划.md`。

## 环境注意

- CPython 3.13 **没有** `skia-pathops` 轮子 → ufo2ft 的 `removeOverlaps` 不可用，
  轮廓并集在源阶段由 `hkbuild`/shapely 完成（构建脚本已固定 `removeOverlaps=False`）。
- Windows GDI 的 `CreateFontW` 必须传满 14 个参数，否则 `lfFaceName` 错位，
  表现为 GDI 静默替换成系统字体。`verify_font.py` 用 **GDI 实测宽度 vs 字体 hmtx**
  来判定是否被替换。
- **CJK 与 Latin 的笔画权重分两档**（CJK 96/92/84，Latin 132/120/112/104）：
  同样 96 单位在 Latin 里只读作 Regular。新增 master 必须按所属类别取对应档位。
- 构建按 `SOURCE_DATE_EPOCH = HEAD 提交时间` 定版，**同一源码两次构建哈希一致**；
  改了源码哈希就会变，跨提交比较哈希没有意义。
- `font-src/reports/` 与 `font-src/dist/` **不入库**（本地生成）；证据数值以 `docs/10` 摘录为准。
