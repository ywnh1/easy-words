---
name: add-textbook
description: >-
  给 Easy Words 新增一本教材（外研社高中英语词表扫描件）。当用户提供新的词汇表 PDF、
  说「加一本书」「录入这本的词表」「下一册」时使用。涵盖 OCR 转录、符号判定、
  单元分界、词典释义抽取、例句匹配、字体子集、去重、验证与发版的全流程。
  核心提醒：这条流水线是多步的，漏跑任何一步都不会报错，只会让内容静默变空。
---

# 新增一本教材

每加一本书，都要走完下面 12 步。**第 5-8 步的先后顺序不能乱；第 6、7、9 步最容易漏。**

## 先看一眼：最容易翻车的三件事

| 坑 | 后果 | 防线 |
| --- | --- | --- |
| 漏跑 `make_fonts.py` | PDF 上生僻字变空白（「钉子」显示成「子」，「（玻璃）罐子」显示成「（）罐子」）。**数据是对的，只是画不出来** | `cargo test font_covers_all_data` |
| 漏跑例句/释义抽取 | 新书 0% 有例句，句子默写和笔记模式全空 | `cargo test every_book_has_examples_and_senses` |
| 单元分界划错 | 某个单元只有 4 页、相邻单元撑到 28 页，词条归错单元 | `cargo test unit_page_spans_are_plausible` |

这三条都是真实事故，不是假设。

---

## 1. 把 PDF 转成页面图

```sh
mkdir -p /tmp/book/raw /tmp/book/s
pdftoppm -r 150 -png "新书.pdf" /tmp/book/raw/p
# 压缩一份用于读图（原始 png 约 1.7MB/页，读图较慢）
for f in /tmp/book/raw/*.png; do
  magick "$f" -resize 1150x -quality 82 "/tmp/book/s/$(basename "$f" .png).jpg"
done
```

先翻一遍确定**结构**：哪几页是 `Words and expressions`（词表），哪几页是 `Learning aid`（扩充短语）。
外研社的惯例是词表在前、Learning aid 在后，但不要假设，逐页确认。

## 2. 转录词表 → `data/books/<book_id>.tsv`

七列，制表符分隔，三行注释头：

```
# 外研社《高中英语》选择性必修第二册 —— Words and expressions
# 字段：unit \t page \t word \t phonetic \t pos \t meaning \t marker
# marker: star(*) / none ；本书只有星号和普通词，没有方框
2	18	security	/sɪˈkjʊərəti/	n.	安全	none
```

- `unit`：整数。**见下面「单元分界」**
- `page`：词条右侧那一列印刷页码，不是 PDF 页码
- `phonetic`：带斜杠的真 IPA（`ː ˈ ˌ ə ɜ ʃ ʒ ŋ ɒ ʌ ɪ ʊ ɔ ʤ ʧ`），不要用 ASCII 拼近似
- `pos`：`n.` `v.` `adj.` `adv.` `prep.` `fr.`；短语用 `fr.`，音标留空
- `marker`：见下面「符号判定」

转录规则：

- **折行合并成一行**。中文被拆到下一行的（`constantly /ˈkɒnstəntli/ adv. 持续不断地；` + 下一行 `经常地 19`）必须拼回一条，否则会把页码当释义。
- 书眉（`Words and expressions 131`）、页脚注释、页码都不录。
- 顺序：先左栏后右栏、自上而下。
- 不要臆造。看不清的照抄存疑并记下来，问用户。

### 单元分界：靠标题行的位置，不是页码

**这是最容易错的一步。** 一个单元的标题（`UNIT 5`）印在页中间时，它**上方**的词条属于**上一个**单元。

选必一就错过一次：`heritage`…`innovation` 共 19 条印在 `UNIT 5` 标题**上方**，应属 UNIT 4，
却全记到 UNIT 5，于是 UNIT 4 只剩 4 页 12 词、UNIT 5 撑到 28 页。

自查办法（必须做）：

```sh
# 每个单元的页跨度。正常是 12-16 页；出现 4 页或 28 页这种就是划错了
.venv/bin/python - <<'EOF'
import sqlite3
c = sqlite3.connect('src-tauri/resources/seed.sqlite')
for bid, vol in c.execute("select id,volume from books order by sort_order"):
    rows = c.execute("""select unit_no,min(page),max(page),count(*) from entries
      where book_id=? and source_kind='textbook' and page is not null
      group by unit_no order by unit_no""", (bid,)).fetchall()
    print(vol, [(u, hi-lo+1, n) for u,lo,hi,n in rows])
EOF
```

注意：**「页码单调递增」不足以发现这个错**（那条线上页码本来是连续的），必须看页跨度。

### 符号判定

| 印刷符号 | 含义 | 存 |
| --- | --- | --- |
| 空心方框 `□` | 选择性必修单词 | `box` |
| 六角星 `*` | 未作要求 | `star` |
| 小圆点 `•` | 与星号同级（扫描件里星号可能印成圆点） | `star` |
| 无符号 | 必修要求掌握 | `none` |

已知事实（写测试盯着的，别凭印象改）：

- 只有**必修 1/2/3** 有 `box` 词
- 选择性必修 1、2 **没有** `box`，只有 `star` 和 `none`

页脚通常只解释其中一两种符号。**页脚没说清的符号要去问用户**，不要自己猜 ——
早先把 `•` 归一成 `box`，让选必一凭空多出 12 条方框词。

## 3. 转录扩充短语 → `data/phrases/<book_id>.tsv`

只抄 Learning aid 页左侧那一条 `Key expressions` 竖列，右侧的课文、中文讲解、Q&A、
Background information 一律不抄。

```
# 外研社《高中英语》选择性必修第二册 —— Learning aid · Key expressions（扩充短语）
# 字段：unit \t phrase \t note
1	have a say on	
```

印刷的 `…` 写成 `...`（三个半角点），撇号用直撇号 `'`。行尾要有制表符。

## 4. 注册这本书 → `scripts/build_db.py`

在 `BOOKS` 里加一条，`sort_order` 顺延（必修 10/20/30，选必 40/50/60）：

```python
{
    "id": "waiyanshe-selective-2",
    "title": "高中英语选择性必修第二册",
    "publisher": "外研社",
    "series": "高中英语",
    "volume": "选择性必修第二册",
    "level": "high-school",
    "kind": "textbook",
    "unit_label": "UNIT",
    "sort_order": 50,
},
```

schema 不用改，查询代码不用改。

## 5. 先编一次库（为了下一步能匹配）

```sh
.venv/bin/python scripts/build_db.py
```

## 6. 抽例句（约 2 分钟 / 本，扫全部词典）

```sh
.venv/bin/python scripts/extract_examples.py
```

它扫 `data/books/*.tsv` 与 `data/phrases/*.tsv` 得到目标词，再扫两本大词典的例句池匹配。
单词按词形变化匹配，短语按字面子串匹配（`one's` 通配 his/her/my…）。

输出 `data/examples/examples.tsv`，`source=oxford`/`collins` 的会标注「选自牛津」。

## 7. 抽词典释义（约 5 分钟）

```sh
.venv/bin/python scripts/extract_senses.py
```

三个来源，写进 `data/senses/senses.tsv`：

- `oxford_high` 牛津高阶 —— 取 `<defT><chn>`，**不要**取 `<xT><chn>`（那是例句译文）
- `collins` 柯林斯 —— 按 `def_cn` 整块取，一个释义被拆在多个 `chinese-text` 里，要拼起来
- `oxford_bilingual` 牛津双解 —— 实为同义词/反查词典，噪声大，默认不启用

## 8. 再编一次库

```sh
.venv/bin/python scripts/build_db.py
```

这一步会把第 6、7 步的产物并进去，并做两件事：

- **同义去重**：扩充短语若与教材词表同名同义，跳过不录
- 生成内容指纹 `src-tauri/resources/seed.fingerprint`

`switch on` 曾经因为去重不够严，被拼成「（用开关）开，打开；关／开（电灯、机器等）」。
现在规则是：教材词表已收录该词，扩充短语整条跳过。

## 9. 重建字体子集

```sh
.venv/bin/python scripts/make_fonts.py
```

它会扫 `data/books`、`data/phrases`、`data/phrases/zh`、`data/senses`、`data/examples`
里出现的所有字符，从系统字体切子集。**新书必然带来新汉字，不跑这一步就会缺字。**

不跑会怎样：PDF 上缺的字直接不画。「钉」没有就是「子」，「（玻璃）罐子」变成「（）罐子」。
用户看到的是「中文有错」，实际数据完全正确。

## 10. 扩充短语的中文释义

Learning aid 只有英文。把中文补进 `data/phrases/zh/`：

```
data/phrases/zh/
  zh-own.tsv              所有书的通用自撰
  zh-oxford.tsv           从牛津抽到的
  zh-selective-2.tsv      本册从牛津抽到的
  zh-selective-2-own.tsv  本册自撰
```

格式 `phrase \t zh \t source`，同名后读的覆盖先读的（按文件名排序）。

> **必须放在 `zh/` 子目录里。** 短语表是 `unit\tphrase\tnote`，释义文件是 `phrase\tzh\tsource`，
> 混在同一层会让 `extract_examples.py` 的 `glob("*.tsv")` 误读成短语表而崩溃。

先试着从词典抽，抽不到再按教材语境写。释义要贴合本单元课文，不要抄词典的第一个义项。

## 11. 验证

```sh
cd src-tauri && cargo test          # 必须全绿
cd .. && pnpm typecheck             # tsc --noEmit
node scripts/verify_preview.mjs     # jsdom 走一遍界面
```

新加的这几项测试就是为这条流水线设的，全绿才算完：

- `font_covers_all_data` —— 词库里每个字字体都画得出
- `every_book_has_examples_and_senses` —— 每本书例句覆盖率 ≥70%
- `no_duplicate_textbook_and_extra` —— 教材与扩充短语不重名
- `unit_page_spans_are_plausible` —— 每个单元页跨度 8-20 页且页码不回退
- `marker_facts_match_textbooks` —— 符号事实（选必无方框）

**再肉眼确认一次**：

```sh
cd src-tauri && cargo test --lib -- --ignored sample_sel2   # 若为新书加过 sample
```

或直接看覆盖率与页跨度：

- 例句/释义覆盖率：每本应 ≥70%
- 页跨度：每单元 12-16 页

## 12. 版本与发版

- 升版本：`package.json`、`src-tauri/tauri.conf.json`、`src-tauri/Cargo.toml` 三处一起改
- 词库变了指纹就变，用户端会**自动整库替换**，不用手改任何版本号来触发迁移
  （早先用 `PRAGMA user_version` 判断，加书不改 schema，用户装了新版仍只有旧数据）
- 发版流程见 `AGENTS.md` 的「发布流程」

---

## 分工建议

一本书 6 页词表 + 6 页短语，串行读图很慢。**按页拆给多个子代理并行转录**，
每个代理写 `<book_id>.part-a.tsv` 这样的分片，最后由主代理合并。

合并时要处理的：

- 两个代理对同一个符号的判定可能不一致（一个写 `bullet` 一个写 `star`）—— 统一
- 分片之间可能有重名 —— 检查并去重
- 分片自己的注释头不要带进最终文件

合并后一定要**独立复核**：让一个不看已有数据的代理重读几页，比对差异。
UNIT 2 那次就是靠独立重读排除了「转录错误」这个可能，最后定位到字体缺字。

## 一条元规则

这份流水线有 12 步，**没有任何一步会因为漏跑而报错**。所以：

> 每次加书，最后都跑一遍 `cargo test`。那些测试就是为了替你记住这些步骤写的。
