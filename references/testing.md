# 測試：三層，各自在能跑的地方跑

| 測試 | 位置 | 在哪裡跑 | 抓什麼 |
|---|---|---|---|
| 一般測試 | `tests/` | 每次 push 的 CI、開發時 | 邏輯、本機服務的安全檢查、發布包內容 |
| 畫面測試 | `tests/ui/` | 自己的電腦（CI 映像檔沒有瀏覽器） | 實際操作時才會出現的問題：按了沒反應、提示消失、頁面 JavaScript 錯誤 |
| 換版與退回 | `tests/release/test_update.ps1` | Windows 的 PowerShell 5.1 | 更新、退回、壞掉的 ZIP、檔案被鎖住、中文與空白路徑 |

範本各給一個起點，依工具的需要增加。下面是要保留的原則。

## 畫面測試（Playwright）

- **用電腦上已有的 Edge 或 Chrome**（`channel="msedge"`、`"chrome"`），不執行 `playwright install` 下載瀏覽器，公司網路通常會擋。也可以用環境變數 `UI_TEST_BROWSER` 指定瀏覽器路徑。
- **playwright 放在 `ui` 這個 dependency group，不放 `dev`**：CI 不會安裝，測試會整組跳過。在自己的電腦用 `uv run --project app --group ui pytest tests/ui`。
- **整組跳過不算通過**。找不到瀏覽器時要明講「沒有實際檢查」。
- **頁面有任何 JavaScript 錯誤就失敗**（`context.on("weberror")`）。
- **等待條件用 `expect`**，不用 `wait_for_function`：頁面的 CSP 不允許 eval。
- **用暫存資料夾**啟動服務，不碰開發者自己的 workspace。
- **什麼時候跑**：一輪修改告一段落時跑一次，不是每改一個檔案就跑。`scripts/ui_check.py` 記下上次通過時相關檔案的雜湊，沒變動就略過。
- **新功能或修 bug 時，同時補上操作測試**。使用者實測回報的問題，先寫一個會失敗的測試重現，再修到通過；同類問題加一個全面掃描的測試一次找完。
- 操作要像真人：下拉選單用鍵盤與滑鼠兩種方式選；文字欄位逐字輸入（`press_sequentially`），才測得出「打一個字就觸發」這類問題。

### 交給 AI agent 寫程式時

把「改了畫面或 API，回報完成前要跑 `scripts/ui_check.py`；沒過不能回報完成」寫進 agent 會讀的規則檔（例如 `CLAUDE.md`、`AGENTS.md`），或寫在交給它的 spec 裡。

agent 支援結束前執行指令時，可以讓它自動檢查。例如 Claude Code 的 `.claude/settings.json`：

```json
{
  "hooks": {
    "Stop": [{ "hooks": [{
      "type": "command",
      "command": "cd \"$CLAUDE_PROJECT_DIR\" && uv run --project app --group ui --quiet python scripts/ui_check.py --hook",
      "timeout": 600
    }]}]
  }
}
```

`--hook` 模式失敗時把錯誤交回給 agent 繼續修；修過一次還是失敗就不再擋，交給人判斷，避免無限循環。

### 有新手導覽、說明卡、實地練習時

照 `onboarding-playbook.md` 第 9 節補測試，特別是「全關卡掃描：每一步都有看得到的提示」。

## 換版與退回（Windows）

- `tests/release/test_update.ps1` 只用 Windows 內建的 PowerShell 5.1，不需要網路、Python 或 uv，公司電腦也能跑。
- 它自己做出「下一版」和壞掉的 ZIP，在有空白和中文的路徑實際執行 `run.bat update`、`rollback`，檢查 workspace 完全沒變、失敗時能用原本的版本、不會弄丟可以退回的上一版。
- `tests/test_release.py` 在 Windows 上會呼叫它；Mac、Linux 與 GitLab 的 Linux runner 會顯示略過。所以**改了 `launcher.ps1` 或發版前，自己在 Windows 上跑一次**：

  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File tests\release\test_update.ps1 -Zip dist\<slug>-<版本>.zip
  ```

- 檔案被鎖住的情境要鎖一個 app 裡、啟動程式不會讀到的檔案（範本用 `app/examples/workspace/README.txt`）。工具有自己的檔案時可以換掉。
