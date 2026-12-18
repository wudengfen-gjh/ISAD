# CHANGELOG

> 本文件记录 Week 15（阶段四、五）的改动，供判卷人复核「改动文件 / 改动原因 / 验证命令与结果」四要素（4.5 C）。
> 版本格式采用语义化 commit；所有验证命令在 `05-实施成果/` 目录下执行。

## [Week 15] — 2026-12-18

### 新增 / 改动文件

| 文件 | 类型 | 改动原因 | 对应需求 / 改进项 |
| --- | --- | --- | --- |
| `04-详细设计.md` | 新增 | 把 D3 总体设计落到可编码粒度：ER 图、新增表 DDL、2 张时序图、线框稿与状态图、威胁模型与公平机制 | 阶段四；4.4 |
| `05-实施成果/ledger.js` | 新增 | 实现事件账本核心（哈希链、8 类事件、脱敏、CSR 复算、归档批次），使课堂过程可追溯、点名可验证 | FR-01/02/03/04/05/06/07；A5；N1–N5 |
| `05-实施成果/reliability.js` | 新增 | 治理轮询失败被空 catch 吞掉、定时器叠加问题；替换明文口令比对；拦截重复作答 | FR-08/09/10；A2/A3；N6 |
| `05-实施成果/cf-ledger-panel.js` | 新增 | 在数字教材章节页提供「读到哪、验到哪」的公平性验证入口 | FR-11；方向 4；NFR-07 |
| `05-实施成果/tools/build-demo-ledger.mjs` | 新增 | 可重复生成模拟课堂样例账本，避免手工编造数据 | US-03；C 数据留存 |
| `05-实施成果/tools/verify-ledger.mjs` | 新增 | 自动化核验密码学实现、链完整性、篡改定位、复算一致性与隐私 | NFR-05/06/09；4.6 自动化测试脚本 |
| `05-实施成果/tools/verify-improvements.mjs` | 新增 | 自动化核验 A2/A3/FR-09 四项治理与身份逻辑 | NFR-03/04/08；4.6 自动化测试脚本 |
| `05-实施成果/classdata/2026-秋/DEMO01/events.jsonl` | 新增（生成） | 过程化课堂数据以可阅读、可版本化、可追溯的文本形式入仓 | 方向 1；FR-01/02；4.6 完整入仓 |
| `05-实施成果/patches/改动片段.md` | 新增 | 给出接入自建仓库副本的 7 处精确替换片段，避免「文档与实现不一致」 | A2/A3/A5 落点 |
| `05-实施成果/验证记录.md` | 新增 | 留存真实命令与运行输出、缺陷修正记录、验证边界 | 4.5 A/B/C；D8 核验记录 |
| `05-实施成果/README.md` | 新增 | 成果清单、改进项落地情况、运行方式、合规边界 | D5 |

> 原 `classflow.js` / `classflow-cloud.js` 的**修改以片段形式**给在 `patches/改动片段.md`，按 1.2 §2 未在课程仓库直接修改；请在自建仓库副本应用后提交为一次语义化 commit。

### 语义化 commit（建议，按 M4 / M5 分两次）

```
docs(week15): 完成详细设计说明书，含 ER/DDL/时序图/状态图/威胁模型（D4）
feat(ledger): 新增事件账本与提交锚定点名，附离线验证脚本与样例数据
fix(ledger): 篡改断链回溯定位到被篡改行号（NFR-06）
feat(classflow): 增加轮询去重与失败降级、教师凭据哈希校验
```

### 验证命令与结果

| 命令 | 结果 |
| --- | --- |
| `node --check ledger.js` `node --check reliability.js` `node --check cf-ledger-panel.js` | 3/3 通过 |
| `node tools/build-demo-ledger.mjs` | 生成 11 行账本，覆盖 8 类事件；公示锚点 `a3f9c2e`；复算序列 `1,4,3,0,2` |
| `node tools/verify-ledger.mjs` | **15 通过 / 0 失败**（含 SHA-256 与 `node:crypto` 10/10 交叉验证、链完整、篡改定位 `brokenAt=3`、10 次复算一致、明文学号 0 命中） |
| `node tools/verify-improvements.mjs` | **19 通过 / 0 失败**（A2 四项、A3 六项、FR-09 三项等） |
| 源码模式扫描（脚本内） | 明文口令 `isad-teacher-2026` 命中 0；PAT / 云端密钥命中 0 |
| `grep -Eo "[0-9]{8,12}" classdata/` | 明文学号命中 0（脚本内隐私扫描同口径） |

**核验中发现并修正的缺陷**：首次运行 `verify-ledger.mjs` 时「篡改第 3 行定位断链」报 `brokenAt=4`。原因是 `prev` 指向上一行文本，篡改第 k 行会在第 k+1 行失配。已修改 `ledger.js:verifyLedger()` 回溯定位到 `brokenAt = max(1, i)` 并标明 reason，复验 `brokenAt=3`、15 项全过。详见 `05-实施成果/验证记录.md` §5。

**待本人在自建仓库副本完成后补记**（如实声明，不虚报）：`node --check classflow.js` / `node --check classflow-cloud.js`、B1–B5 五类功能回归、教材验票器 375 px 实测截图、Week 16 课堂现场演示与验证。

### 过程化课堂数据入仓说明（4.5 C 第 3 项）

- **路径**：`classdata/<学期>/<课堂码>/events.jsonl`，如 `classdata/2026-秋/DEMO01/events.jsonl`；按学期 / 课堂码隔离，不同课堂并发写互不冲突。
- **格式**：JSONL，UTF-8，LF，每行一个完整 JSON 对象，**追加写**；commit message 采用 `ClassFlow: 归档 <room> 事件 #<起>-<止>`。
- **字段**：`seq`（单调递增）、`ts`（ISO 8601）、`actor`（HMAC 前 12 位 hex / `TEACHER` / `SYSTEM`）、`type`（8 类）、`payload`（依 type 的固定字段集）、`prev`（上行文本 SHA-256，首行 64 个 `0`）。
- **提交频率**：距上次 ≥30 秒或队列 ≥20 条，先到者为准；PUT 前 `getOnlineSha()` 取 `sha`；409 重读重试 ≤3 次，连续失败降级为下载增量片段 + 提示手动 commit（FR-03 / R1 / NFR-02）。
- **隐私处理**：学号打码（前 4 后 4，中间 `*`）、内容存哈希、课堂盐随堂更换且不入库；`ANSWER` 事件不写答案原文，`cf_answers` 列级 REVOKE 保持（W3）。
