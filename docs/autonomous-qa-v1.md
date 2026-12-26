# Autonomous QA v1.0 ｜ Codex 與 Claude Code 共用驗證設計

**設計草案 · 文件與可複製的 Prompt · 尚未安裝或實測**

目標是讓開發 Agent 每完成一批修改，就針對使用者真正需要的行為取得證據。若驗證失敗，先在授權範圍內重現、修復與回歸，再集中回報剩餘風險。

這份文件包含全域指令、完整 Skill、Hook 規格及可選的專案設定。單獨保存這份 Markdown 不會啟動任何測試。Hook 轉接程式、資源鎖與驗證紀錄仍需另外實作。

## 1. 觸發與分工

| 元件 | 責任 | 成本控制 |
|---|---|---|
| AGENTS.md、CLAUDE.md | 宣告何時使用共用 Skill，保留既有規則 | 只追加短指令 |
| autonomous-qa | 定義驗收條件、選擇原生檢查、除錯與回報 | 每個階段先驗最可能出問題的地方 |
| UserPromptSubmit | 建立任務識別，保留使用者限制 | 不保存完整對話 |
| PostToolUse | 記錄可能受影響的檔案與狀態 | 不逐檔 Build |
| Stop | 檢查最後一批修改是否有適用證據 | 每個任務最多要求繼續一次 |
| 專案原生驗證工具 | 提供實際結果、結束碼與適用範圍 | 優先沿用現有工具 |

```mermaid
flowchart TD
    A[收到需求] --> B{允許修改與執行嗎}
    B -->|只讀| C[交付分析與驗證計畫]
    B -->|依授權範圍| D[列出驗收條件並完成一批修改]
    D --> E[選擇相關檢查]
    E --> F{能安全執行嗎}
    F -->|有衝突或受限| G[列出延後項目與風險]
    F -->|可以| H[執行並記錄結果]
    H --> I{符合驗收條件嗎}
    I -->|可修復| J[定位根因與補回歸測試]
    J --> D
    I -->|符合| K[核對最終版本與證據]
    I -->|遇到阻塞| G
    K --> L[回報結果]
    G --> L
```

### 建議安裝位置

| 位置 | 用途 |
|---|---|
| `~/.agents/skills/autonomous-qa/SKILL.md` | 唯一維護的 Skill 主體 |
| `~/.claude/skills/autonomous-qa/` | 指向共用目錄的符號連結 |
| `~/.codex/AGENTS.md`、`~/.claude/CLAUDE.md` | 以下共用短指令 |
| `~/.codex/hooks.json`、`~/.claude/settings.json` | 各自的 Hook 入口，保留既有設定 |
| `~/.cache/autonomous-qa/` | 依專案、工作樹與任務隔離的暫存紀錄 |

設定自訂 CODEX_HOME 時，Codex 的全域指令和 Hook 位置跟著調整。啟用前先檢查現有 Hook 是否已做同一件事，避免重複註冊或重複 Build。Codex 自訂 Hook 需要完成信任審查。

## 2. 精簡全域指令

將同一段追加到兩邊的全域指令，保留專案既有規範。

```markdown
## Autonomous Software Verification

For changes to code, tests, dependencies, build configuration or runtime
behavior, use the autonomous-qa skill. Define observable acceptance criteria,
discover project-native checks and verify the latest relevant state.
Repair in-scope failures autonomously and keep useful regression tests.
Respect explicit limits, active QA and existing user changes.
Report actual evidence, failures and anything left unverified.
For planning, explanation and read-only requests, do not edit, build or test.
```

## 3. 共用 SKILL.md 完整內容

複製以下整個區塊，包含開頭的 YAML。可選模式和任務修飾詞由此 Prompt 解讀。

```markdown
---
name: autonomous-qa
description: >
  Verify software changes and debug failures across projects. Use after
  implementing features, editing application code, tests, dependencies or
  build settings, fixing bugs or refactoring. Also use for explicit requests
  for QA, regression checks, coverage audits or release readiness.
---

# Autonomous QA

Own verification, diagnosis, repair and regression coverage within the task.
Minimize human intervention by resolving routine engineering choices.

## 1. Respect scope

Read the current request and applicable project instructions. Determine
which edits, checks, builds, installs, services and external actions are
permitted. A continuation prompt from a hook does not expand permission.
Preserve user changes and avoid conflicts with other work.
Never assume approval for destructive changes, deployment, production
writes, real transactions or external communication.

## 2. Choose the mode

- INSPECT means read-only analysis and a verification plan. Do not write
  files, run tests, build, install packages or launch services.
- QUICK uses focused lightweight checks on affected components.
- STANDARD adds relevant integration, build and runtime smoke checks.
- FULL adds applicable critical workflows, regression, end-to-end,
  visual and performance checks.
- AUTO is the default. Select depth by risk, evidence and resource limits.

Interpret "debug" as reproduction, root cause, focused repair and regression.
Interpret "audit" as read-only coverage analysis unless changes are requested.
Interpret "release" as FULL with a GO or NO-GO recommendation. Do not deploy.
Explicit execution limits always constrain the chosen mode.

## 3. Discover the actual project

Read relevant instructions, manifests, lockfiles, native task runners,
build settings, tests and CI workflows. Identify platform requirements
and affected packages in a workspace. Prefer existing, understood commands.
Inspect unfamiliar scripts before running them. Do not assume a particular
language, package manager, framework, operating system or test library.

## 4. Define acceptance criteria

Describe the observable outcome, invariants and possible regressions.
Map each important criterion to a meaningful check. Include applicable
normal, empty, invalid and boundary cases, persistence, repeated actions,
concurrency, interruption, recovery, permissions and compatibility.
Clarify only product choices that materially affect the expected outcome.

## 5. Establish a baseline

Identify relevant pre-existing edits and failures. Obtain a focused
baseline before changing behavior when feasible. Distinguish new,
pre-existing, environmental, intermittent and unknown failures.
Preserve unrelated work. Do not clean or reset another contributor's edits.

## 6. Assess risk

Classify the change as LOW, MEDIUM, HIGH or CRITICAL using dependency
reach, user impact, shared contracts, persistence, permissions, financial
effects, concurrency, external services and platform compatibility.
Small edits can have broad effects. Increase coverage when uncertainty
or consequences increase.

## 7. Select meaningful verification

Start with the cheapest check that can catch the actual defect.
Consider format, lint, static analysis, types, compilation, unit,
component, integration, contract, build, smoke, end-to-end, visual,
accessibility, data integrity, runtime errors and performance.
For changed behavior, seek a check that exercises it directly.
A clean build alone cannot establish functional correctness.
Skip irrelevant checks and identify any missing required evidence.

## 8. Protect resources

Consider active QA, memory, CPU, disk, shared caches, devices, ports
and build outputs. Prefer incremental work and serialized heavy jobs.
Never terminate unrelated processes or disrupt active QA.
Avoid duplicate builds. When a safe run is unavailable, do independent
lightweight work within scope. Mark remaining checks DEFERRED and retain
the original acceptance criteria.

## 9. Verify each coherent change

Track relevant changes as they occur. At each coherent milestone, execute
permitted checks, inspect results and retain evidence. Do not rebuild
after each individual file write. Before completion, recheck the final
state and invalidate results affected by later edits to code, dependencies,
tests, environment or configuration.

## 10. Diagnose and repair

Capture the failure, reproduce it where feasible and identify its layer.
State a specific hypothesis, apply the smallest appropriate correction,
repeat the failing check and run adjacent regression checks.
Use up to three distinct strategies per root cause by default.
Avoid identical retries without new information. At the limit, document
the blocker and continue independent work.

## 11. Preserve regression coverage

For reproducible defects, add a focused regression test when practical
and authorized. Prefer observing the failure before the fix, then
confirming success after it. If a pre-fix run is unavailable, disclose
that limitation. Keep tests focused on observable behavior.

## 12. Exercise runtime behavior

When permitted, use isolated test environments, disposable data and
sandbox integrations. Verify the user flow, persistent outcomes,
adjacent features and recovery. Inspect relevant runtime errors.
Clean up only temporary resources created by this task.

## 13. Maintain integrity

Never invent evidence, silently skip relevant checks, delete valid
failing tests, weaken assertions, suppress errors, extend timeouts
without diagnosis or replace real behavior with unconditional mocks.
Review snapshot differences before updating expected results.
Only change expectations when justified by intended behavior.
Do not count zero matching tests as behavioral coverage.

## 14. Handle missing infrastructure

Look for lightweight alternatives using existing tools. Add targeted
tests within scope. Avoid large new frameworks for small changes.
When automation is unavailable, report what alternative checks establish
and which behavior remains unverified.

## 15. Limit human intervention

Proceed independently on routine reversible actions. Escalate only
material ambiguity, missing access, actions needing authorization,
human judgment or a concrete technical blocker.
Consolidate questions and continue work that does not depend on answers.

## 16. Apply the completion gate

Check the final state against each acceptance criterion. Review regressions,
remaining failures, user changes and stale evidence. Choose one outcome.

- INSPECTED for analysis-only work.
- FAILED if a required check failed or expected behavior is unsatisfied.
- BLOCKED when an unresolved dependency prevents progress.
- PARTIALLY VERIFIED for incomplete required evidence.
- VERIFIED only when all required applicable checks passed on the final state.

For release review, recommend NO-GO when required evidence is missing.

## 17. Report

Respond in Traditional Chinese unless requested otherwise.
For small changes give the result, evidence and any remaining gap.
For complex tasks include changes, root cause, acceptance criteria,
checks actually executed, results, regression coverage, remaining risks
and any necessary human decision. Redact secrets and sensitive data.
Label each check PASS, FAIL, BLOCKED, DEFERRED, NOT RUN or N/A.
Do not claim a check passed without current supporting evidence.
```

## 4. Hook 契約與防重複機制

**與 verify-loop 的整合方式**  
目前的 [verify-loop 說明](https://github.com/hank840214-alt/verify-loop/blob/main/README.zh-TW.md) 已列出 `hooks/post-edit-check.sh`、`hooks/stop-verify.sh` 和 `skills/debug`。若已使用它們，優先讓既有 Hook 執行檢查，新增的部分只處理證據與缺口。部署前要核對既有 Hook 是否遵守本次任務的禁跑限制。以下為提案，沒有更動這些元件。

1. **任務開始**。以工作樹、Agent 和本次任務識別碼隔離狀態，記錄允許的操作、起始變更及重試次數。只讀模式不落地寫入紀錄。不能確定執行授權時，Hook 不自行啟動指令。
2. **工具完成後**。由各自的轉接器解析實際工具結果，記錄新增、刪除、更名和內容變更。Shell 和外部工具可能繞過編輯事件，因此需在結束前補比對。別把使用者原有修改當成本次成果。
3. **一批修改完成**。對每條重要驗收條件指定檢查。驗證開始與結束時比對相關狀態。若執行期間又有修改，將受影響的證據標為過期。
4. **準備停止**。依下表決定是否要求繼續。使用 `stop_hook_active` 加上任務續行次數避免循環。續行不可重設原先授權、資源限制或計數。
5. **中斷與異常**。不得自行恢復使用者已取消的工作。若紀錄損壞、歸屬不清或 Hook 無法運作，揭露缺口，避免把未知結果當成成功。正式發版需要獨立的必要檢查。

| 最後狀態 | Stop 的處置 |
|---|---|
| 無相關變更、僅討論、禁止執行 | 允許結束，保留限制 |
| 必要證據有效且通過 | 允許結束 |
| 缺證據、證據過期或失敗尚可自主修復 | 在授權內最多要求繼續一次 |
| 有資源衝突、缺少環境、需決策或已達上限 | 回報未驗項目、阻塞原因與殘餘風險 |

### Stop 續行 Prompt

```text
Autonomous QA completion check

The latest relevant state lacks sufficient verification evidence.
Use autonomous-qa. Preserve the original scope, execution restrictions,
resource limits and active QA sessions. Review the latest changes and
select the smallest meaningful checks. Reuse valid current evidence.
When permitted and feasible, run missing checks, diagnose failures,
repair in-scope defects, repeat affected checks and verify regressions.
If blocked, report the precise gap and remaining risk. Do not claim
full verification without evidence. Do not expand task permissions.
```

Hook 需要模型繼續時，回傳以下形式的 JSON。正式接線時將上方續行 Prompt 作為 reason，並依各端事件格式輸出。

```json
{
  "decision": "block",
  "reason": "Use autonomous-qa to verify the latest changes within the original execution limits. Report unresolved gaps."
}
```

## 5. 驗證選擇與資源預算

| 變更 | 優先取得的證據 |
|---|---|
| UI 與互動 | 操作目標元件，檢查成功、錯誤和空狀態，必要時比對畫面 |
| 計算邏輯 | 正常值、邊界、非法輸入及既有案例 |
| API 與資料 | 契約、讀寫一致性、重複提交與失敗復原 |
| 登入與權限 | 允許與拒絕流程、狀態過期、既有登入方式 |
| 多人同步 | 兩端狀態一致、斷線重連、重複事件 |
| 核心模組、相依套件或建置設定 | 擴大受影響套件檢查，必要時執行目標平台 Build 和啟動驗證 |
| 發版 | 依專案規定完成所有必要項目，缺少必要證據就列 NO-GO |

保守起始值為同一主機同時最多一項重型 QA，同一專案最多一個 Build。QUICK、STANDARD、FULL 分別在 60 秒、5 分鐘、20 分鐘時重新評估成本。時間到只重新評估，不自動停止其他工作。互斥鎖只能協調參與此機制的程序，外部 QA 仍須另外辨識。

### 選用專案設定

以下為建議的 `.autonomous-qa.json` 格式。需要額外解析器。專案沒有設定時沿用既有工具，不自動新增檔案。

```json
{
  "version": 1,
  "mode": "auto",
  "discovery": true,
  "resources": {
    "profile": "conservative",
    "maxHeavyJobs": 1,
    "avoidConcurrentQA": true,
    "preferIncremental": true
  },
  "verification": {
    "preferExistingCommands": true,
    "requireBehavioralEvidence": true,
    "enableRegressionProtection": true,
    "reuseValidEvidence": true
  },
  "debugging": {
    "maxRepairStrategies": 3,
    "requireRootCauseAnalysis": true,
    "preserveExistingChanges": true
  },
  "safety": {
    "allowProductionWrites": false,
    "allowRealTransactions": false,
    "allowUnrelatedProcessTermination": false
  },
  "report": {
    "language": "zh-TW",
    "verbosity": "adaptive"
  }
}
```

## 6. 證據及失效規則

每項紀錄需能對應驗收條件、工具結果和當時的工作樹。下面只示意欄位，沒有實測結果。

```json
{
  "schemaVersion": 1,
  "projectId": "<project>",
  "workspaceId": "<worktree>",
  "sourceFingerprint": "<relevant-content-including-uncommitted-changes>",
  "dependencyFingerprint": "<dependencies-and-lockfiles>",
  "environmentFingerprint": "<platform-toolchain-and-test-configuration>",
  "checks": [
    {
      "id": "<check>",
      "criterion": "<observable-outcome>",
      "status": "NOT RUN",
      "command": null,
      "exitCode": null,
      "durationMs": null,
      "completedAt": null,
      "scope": []
    }
  ]
}
```

- 僅在範圍、輸入、設定、環境及時效都相符時重用。只比對 Commit ID 會漏掉未提交的修改。
- 原始碼、依賴、測試、設定或平台改變時重新評估相關檢查。無法確定影響範圍時，不沿用舊的 PASS。
- 不保存完整對話、私密資料或含憑證的命令。跨工作階段共用紀錄留待後續版本。
- 回報格式為「整體狀態 → 已驗證的行為與證據 → 沒驗到的地方與影響 → 需要人決定的事項」。小修改可用一句話。

## 7. 使用範例與導入順序

安裝後，Codex CLI 可明確指定 `$autonomous-qa debug`，Claude Code 可用 `/autonomous-qa debug`。也能在開發需求直接寫出驗收條件。

> 修復玩家斷線重連後食材消失的問題。重連後兩端的庫存要一致，重送同一事件不能重複扣料。加入回歸案例，若已有 QA 佔用環境，列出尚未驗證的部分。

| 版本 | 建議範圍 |
|---|---|
| v1.0 | 共用指令、Skill、變更追蹤、完成前檢查、資源限制與防循環 |
| v1.1 | 跨工作階段證據重用、專案設定解析與快取 |
| v1.2 | 依風險排序並補足測試缺口 |
| v2.0 | 獨立 CI、排程回歸與異常通知 |

導入時先評估唯讀任務、有變更但禁止測試、測試後再改檔、兩個 Agent 同時工作、既有失敗、Hook 續行後仍然失敗等情境。這些是預定驗收項目。

## 參考文件

- OpenAI · [Skills](https://developers.openai.com/codex/skills/) · [AGENTS.md](https://developers.openai.com/codex/guides/agents-md/) · [Hooks](https://developers.openai.com/codex/hooks/)
- Anthropic · [Skills](https://code.claude.com/docs/en/skills) · [Memory](https://code.claude.com/docs/en/memory) · [Hooks](https://code.claude.com/docs/en/hooks)
