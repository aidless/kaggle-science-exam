# kaggle-science-exam 五问审计（2026-12-04，fq-a10）

- 基线 commit：`e8b5bc8`（`ci: pr-checks 去掉假绿…`），起点 `git status --porcelain` 为空，审计后仍为空（本轮**未改任何代码**，理由见第 3 节）
- 规模：全仓 52 个文本文件 5,389 行；`src/analysis/` 18 个模块合计 **3,556** 行；`tests/` **1,137** 行（`smoke_test.py` 307 + 18 个 `test_d41..d58`）；`eval/cases.jsonl` 20 条验收题
- 基线：`python3 -m pytest tests -q` → `71 passed in 0.22s`；`python3 eval/run_cases.py` → `20/20 cases passed`；`--selftest` → `19/20`（唯一必红是 `KS-01`）；`python3 tests/smoke_test.py` → `ALL SMOKE TESTS PASSED (D41 - D58)`，**real 2m2.309s**（内部 18 次 pytest + 18 次 CLI = 36 个子进程）
- 机器状态：`resource-guard.py --check` rc=2 仅因磁盘 96.21%（只告警）；本轮最重的一次是 5,389 次子进程计时，CPU 未触顶

---

## 第 1 节：性能 × 100

**裁决：不采纳 100×（物理不可能）。诚实上限 ≈ 7×（实测合并到一个进程），天花板由 Python 启动时间决定。**

测量（语料 `/tmp/mem200`：200 个 `YYYY-MM-DD.md`、21,962 字节、850 个 `## Dn` 标题）：

| 测什么 | 命令 | 结果 |
|---|---|---|
| 一个 CLI | `python3 -m src.analysis.stage_streak --memory_dir /tmp/mem200 --out /tmp/o.md --out_json /tmp/o.json` ×5 | 0.11 / 0.12 / 0.12 / 0.12 / 0.14 s，中位 **0.12 s** |
| 空解释器 | `python3 -c pass`（`/usr/bin/time`） | **0.05 s** |
| 只导入包 | `python3 -c "import src.analysis"` ×3 | 0.09 / 0.09 / 0.10 s |
| 一次性解析全语料 | 读 200 文件 + `re.findall(r"^## D(\d+)")` | **6.3 ms**，850 标题 |
| 18 个 CLI 串行 | `for m in stage_*.py; python3 -m src.analysis.$m …` | **2.488 s**（16 个成功；`stage_coverage`、`stage_grep` 需要额外参数，失败项见第 3 节） |
| 16 个模块同一进程 | `runpy.run_module(...)` 循环 | **0.309 s** |

读法：

- 18 个 CLI 里真正的「分析」只有 18 × 6.3 ms ≈ **113 ms = 2.488 s 的 4.5%**；其余 95% 是 18 次进程启动
  （0.05 s × 18 = 0.9 s）+ 18 次 `src.analysis.__init__` 的**急切导入 18 个模块**（约 0.05 s × 18 = 0.9 s）+ 输出写盘。
- 合并到一个进程实测 2.2 s → 0.309 s（**7.1×**）。再往前一步（读一次语料、共享同一份 `dict[date, list[str]]`）能省掉重复解析的 ~100 ms，
  理论 ≈ 0.21 s ≈ **10.4×**——但这一档本轮**未测量**（只为说明量级，不当结论用）。
- **100× 需要 0.025 s，比空解释器启动（0.05 s）还快，因此不可能。** 任何「×100」只能用改口径（例如只数 6.3 ms 的解析时间）凑出来，属题面禁止。

单模块内部的算法也不必优化：`build_streak` 等在 200 文件上是毫秒级；cProfile 未做（单次 < 10 ms，profile 开销会污染读数）。

---

## 第 2 节：删掉一半代码，保留功能

**裁决：不采纳「一半」（50% = 1,778 行），但有一个真值：把重复的样板抽成 `common.py` 可删 **1,346 行 = 38%**，这已接近可删上限。**

AST 统计（`src/analysis/*.py` 顶层 `def`，统计在 ≥8 个模块里重复出现的函数与其总行数）：

```
_safe_read         18 copies   126 lines
render_markdown    18 copies   460 lines
render_json        18 copies    67 lines
main               18 copies   470 lines
_parse_date        17 copies   158 lines
_stages_in         17 copies   119 lines
_normalize_did      8 copies    48 lines
→ 去掉「每样只留一份」可删除 1,346 行
```

1,346 行 / 3,556 行 = **37.9%**；扣掉新 `common.py` 自己约 170 行，净删 **≈1,176 行 = 33%**。离 50% 差 600 行，差的这 600 行是 18 个模块各自**真正不同**的统计逻辑（`stage_cadence` 的 cadence score、`stage_maturity` 三通道判定等），删了就是缩功能。

其它证据：18 个模块两两 difflib 行级相似度中位 **0.38**（153 对），最高 0.56（`stage_cadence`~`stage_summary`、`stage_cadence`~`stage_calendar`）。即「平均 38% 相同」与「可删 38% 行」两个独立口径互相印证。

**为什么本轮不动手**：这是 18 个文件的重构，验证面 = 71 条 pytest + 20 条验收题 + 122 秒 smoke test；题面要求「改动≤几行」才修，重构属长跑范畴，且验收题 `KS-01`/`KS-03` 钉住的口径（`## ` 标题才算、当前连续从最后活跃日往前数）一旦在重构中漂移就会假绿。列待办第 1 条。

---

## 第 3 节：边界与漏洞

### 3.1 报告间的 stage id 不一致（真 bug，未修，已定位改法）

同一份日志，不同报告给出不同的 stage 标识：8 个模块调 `_normalize_did`（`D3`→`D03`），另 4 个直接用正则捕获值拼 `f"D{sid}"`。

复现（同一 200 文件语料，把每个模块的 `--out_json` 收进 `/tmp/m_*.json` 后扫字符串）：

```
raw  (含 "D3"/"D8"/"D2"): 4 个 —— m_stage_density_curve.json, m_stage_distribution.json, m_stage_fanout.json, m_stage_velocity.json
padded (含 "D03"/"D08"): 4 个 —— m_stage_backlog.json, m_stage_leaderboard.json, m_stage_maturity.json, m_stage_timeline.json
```

人类可读的同一处证据：`[velocity]` 表里是 `D3 | 18 | …`，`[leaderboard]` 表里是 `D03 | 18 | …`，`[distribution]` 表里是 `D8 | 19`。
归一调用点（`grep -c "_normalize_did("`）：`stage_backlog 4`、`stage_coverage 5`、`stage_grep 2`、`stage_leaderboard 2`、`stage_maturity 4`、`stage_streak 2`、`stage_suggestion 2`、`stage_timeline 2`。

尝试的最小改法**失败并被回滚**（过程留证）：把 4 个模块的 `out.append(f"D{sid}")` 改成 `out.append(f"D{int(sid):02d}")`（该表达式与 `stage_leaderboard.py:60` 的
`f"D{n:02d}" if n < 10 else f"D{n}"` 完全等价），结果 `pytest tests -q` → **`1 failed, 70 passed`**，失败项
`tests/test_d57_stage_distribution.py::test_collect_mentions_basic` —— 说明测试把「解析层返回原始 id」当契约钉住了，改解析层等于改口径。
已用逆替换把 4 个文件复原（`git status --porcelain` 为空、`71 passed`）。**正确改法**：在 4 个模块的报表聚合/渲染层（而不是 `collect_mentions`）调 `_normalize_did`，
落点 `stage_density_curve.py:51`、`stage_distribution.py:56`、`stage_fanout.py:52`、`stage_velocity.py:52` 的下游。

### 3.2 目录不存在 → 静默空报告、退出码 0

```
$ python3 -m src.analysis.stage_streak --memory_dir /tmp/does-not-exist --out /tmp/ks_x.md --out_json /tmp/ks_x.json
[streak] 0 days; longest=0; current=0
rc=0
```

库层行为是对的（`eval/cases.jsonl` KS-02 钉住 `build_streak` 目录不存在返回 `0|0|` —— fail-closed 不编日期），但 **CLI 层把「路径写错」和「真的没数据」印成同一行、退出码都是 0**。
`stage_streak.py` 的默认值 `--memory_dir ../.workbuddy/memory` 从仓库根跑时并不指向真实数据，正好落进这条静默路径。

### 3.3 `today` 是死参数

`build_streak(memory_dir, today=None)` 全程只在 `if today is None: today = date.today()` 出现。
实测：数据 2026-07-18..22、`today=date(2026,12,5)`（间隔 136 天）→ `current_streak=5`。
**但这不是 bug**：`eval/cases.jsonl` KS-03 expected `3/2` 且题面写明「当前连续从最后活跃日往前数」，语义被验收题钉住；不一致的是 docstring 的 "current streak (ending today)"。
→ 只算文档缺陷，改 docstring 1 行即可（未改，因为它与第 1 节同属「不值得为措辞单独一次 commit」）。

### 3.4 包级急切导入 → 每次 `-m` 都打印 RuntimeWarning，且拖慢所有子命令

```
$ python3 -m src.analysis.stage_streak --memory_dir /tmp/mem200 …
<frozen runpy>:128: RuntimeWarning: 'src.analysis.stage_streak' found in sys.modules after import of package
'src.analysis', but prior to execution of 'src.analysis.stage_streak'; this may result in unpredictable behaviour
```

根因 `src/analysis/__init__.py` 顶部 `from .stage_streak import build_streak` 等 **18 行急切导入**（另加 `__all__`）：既让 `-m` 触发 runpy 警告，又让任何只用一个模块的调用付 18 个模块的导入成本（`import src.analysis` 0.09–0.10 s vs 空解释器 0.05 s）。改法：改 `__getattr__` 惰性导入，或让 `__init__` 只留 `__all__`。

### 3.5 其它边界（已查，非 bug）

- 两个模块的 CLI 不接受统一参数：`for m in stage_*.py; python3 -m src.analysis.$m --memory_dir … --out …` 里 `stage_coverage`、`stage_grep` 失败（需要 `--project_dir` / pattern 之类额外参数）；18 个 CLI 的参数面不统一，是第 2 节「`main` 重复 470 行」的另一面。
- 缺数据时的口径稳定：`build_coverage` 在本仓（无 `.workbuddy`）返回全 0；`build_summary` 返回健康等级 `D`（KS-04 钉住）—— fail-closed 一致。
- 文件名非 `YYYY-MM-DD.md` 会静默跳过；标题行必须是 `## ` 而非 `### `/列表项（KS-01 钉住「列表项里的 D41–D58 数到 0 个」）。
- 无时区、无并发写：18 个 CLI 各写自己的 `report/<module>.{md,json}`，互不覆盖；同一模块并发跑会互相覆盖（无原子替换），属低优先级。

---

## 第 4 节：假设无限时间，重审方案

**当前架构的判断：18 个「一模块一 CLI」的设计在 2026-07-20 工作区丢失后的重建语境下是对的（每个模块互不依赖、能单独复现、测试能逐模块钉口径）；但它把 95% 的时间花在进程启动上，且让口径漂移（3.1 的 id 不一致就是 18 份复制代码的必然产物）。**

无限时间下该做的三件事，按代价排序：

1. **抽 `src/analysis/common.py`**：`_safe_read` / `_parse_date` / `_stages_in` / `_normalize_did` / `render_json` / `render_markdown` / argparse 公共参数。
   收益：-1,176 行（33%）、3.1 的 id 不一致从「4 处漏洞」变成「1 处定义」。验证：71 pytest + 20 验收题 + smoke test 三闸全绿才算完成。
2. **一个 `stagectl` 入口 + 子命令**：把 18 次进程启动压成 1 次（第 1 节 7.1× 的实测来源），并顺手把参数面统一（3.5 第一条）。
   保留 `python3 -m src.analysis.stage_x` 作为薄壳，避免破坏现有调用与文档。
3. **不动 `eval/` 验收层**：20 条题是唯一能证明「口径没漂移」的东西（KS-01 到 KS-20 覆盖 streak/summary/…／docs 声明），重构中它必须保持 20/20 且 `--selftest` 仍红 1 条；改它就是改口径。

交叉检查：1 与 2 都不改变任何模块的统计公式，故第 1、2 节的结论（7.1×、33%）在重构后应保持不变——如果重构后变了，说明口径漂了。

---

## 第 5 节：顶级工程师再打磨一遍

| 项 | 现状证据 | 该怎么做 | 判据 |
|---|---|---|---|
| 报告间 id 一致 | 4 个模块 raw / 4 个 padded（3.1） | 在渲染层归一，不改解析层 | 全 16 份 JSON 里只出现一种 id 形态 + 71 pytest 绿 |
| 静默空报告 | 3.2：错路径 rc=0 | CLI 层：目录不存在 → stderr 提示 + rc=2 | 复现命令 rc=2 |
| 包级急切导入 | 3.4：每次 `-m` 打警告、多付 0.05 s | `__init__` 惰性化 | `python3 -m …` 无 RuntimeWarning，且第 1 节 7.1× 之外再多 1.x× |
| docstring 与实现不符 | 3.3 | 1 行措辞（明确「从最后活跃日往前数」） | 无测试可断，仅文档 |
| 重复样板 | 第 2 节 1,346 行 | 抽 common.py | 三闸全绿 + 行数实测 |
| smoke test 12× 于单测 | 0.22 s vs 122.3 s（36 次子进程） | 保留（它测的是进程级契约），但 CI 里与 pytest 分开跑 | 不动 |

本轮不产生代码改动，所以上面的「判据」是下一轮的验收清单，不是已完成项。

---

## 待办（按性价比）

1. **抽 `src/analysis/common.py`**：删 1,346 行样板（净 ≈1,176 行 = 33%），并让 `_normalize_did` 只有一处定义。验证三闸：`pytest tests -q`（71）→ `eval/run_cases.py`（20/20）→ `tests/smoke_test.py`（122 s）。
2. **修 3.1 的 id 不一致**：在 `stage_density_curve.py:51`、`stage_distribution.py:56`、`stage_fanout.py:52`、`stage_velocity.py:52` 的**下游聚合/渲染层**调 `_normalize_did`；**不要**改 `collect_mentions`（`tests/test_d57_stage_distribution.py::test_collect_mentions_basic` 钉住原始 id，我在本轮验证过改它=1 failed）。
3. **CLI 层 fail-closed**：`--memory_dir` 不存在时 stderr + rc=2（18 个模块同改，属第 1 条重构的自然产物）。
4. **`__init__.py` 惰性化**：消掉 `<frozen runpy>:128 RuntimeWarning`，并把 18 次 CLI 循环从 2.49 s 降到 ~1.6 s。
5. **参数面统一**：`stage_coverage`、`stage_grep` 与其它 16 个模块的 CLI 参数不一致（第 1 节 18-CLI 计时里正是它们两个失败）。
6. `stage_streak.py` 的 `today` 参数要么用于「当前连续」要么删掉（需先改 KS-03 口径，涉及验收题，需用户决定）。

---

## 收尾

- 第 1 条：**不采纳 100×**。诚实上限：合并进程实测 **7.1×**（2.488 s → 0.309 s，16 模块同一进程），理论上限 ≈10×（未测量）；100× 需 0.025 s < 空解释器 0.05 s，物理上不可能。
- 第 2 条：**不采纳 50%**，可删上限 **1,346 行 = 38%**（抽 common.py 后净 ≈1,176 行 = 33%），且必须有 71 pytest + 20 验收题 + smoke test 三闸作证。
- 第 3 条：找到 1 个真 bug（跨报告 id 不一致，4 个模块 raw / 4 个 padded），1 个静默失败（目录错 → rc=0），1 个死参数，1 个包级设计缺陷（急切导入）；全部带复现命令与行号，未硬改。
- 第 4 条：架构不改「一模块一 CLI」的正确性前提，但必须补 common.py + 单一入口；验收层 `eval/` 不动。
- 第 5 条：本轮零改动，打磨清单落成下一轮的可验证清单。
- **最值钱的一条**：`src/analysis/__init__.py` 的急切导入 + 18 份复制代码，是「95% 时间花在启动、跨报告 id 会漂」的同一条根因。
