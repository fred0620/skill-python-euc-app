---
name: python-euc-app
description: "為業務端個人開發、給同事在自己電腦上用的 Python 小工具（End-User Computing）建立或改造專案架構：app / workspace / runtime 分離、run.bat 啟動與換版回滾、GitLab CI 發布、輕量治理文件，以及個人 GitHub 開發、公司 GitLab 發布的雙 repo 同步。使用者要做新的業務 app、讓既有的 Python 腳本能安全分享與更新給同事，或要在 GitHub 與公司 GitLab 之間同步時使用。"
---

# Python EUC App 架構

給「不是 IT 部門、個人開發、不會部署到 production」的業務工具用的專案架構。目標是三件事：

1. **可攜**：同事不用裝 Python，解壓後雙擊 `run.bat` 就能用，全部在一個資料夾內。
2. **安全**：只在本機執行，資料不離開電腦；發布包可驗證、不含資料；換版失敗能退回。
3. **好接手**：別人照文件就能維護與發版，不依賴原作者。

這套架構來自兩個實際專案（PDF 解析器、資料處理器）的整理，`references/` 記錄每個決定的原因與踩過的坑。

## 範圍：只管架構

這個 skill 管資料夾分工、啟動與換版、發布、CI、測試的骨架與治理文件。**介面樣式、互動設計、資料處理邏輯不在這裡**：介面照專案自己的 design system（有對應的 skill 就用那個 skill），功能細節照專案的設計文件。範本裡的畫面只是能跑的最小範例。

範本是起點，不是規格。名稱、發布清單、`.gitignore` 的例外、測試資料、文件的段落都依專案調整；下面「一定要守的規則」才是不能改的部分。

## 什麼時候用

- 使用者要做一個新的業務工具，要分享給同事在 Windows 電腦上使用。
- 使用者有一支 Python 腳本或小程式，想讓同事也能用，並且之後能更新。
- 使用者問「這種工具要怎麼發布、更新、維護」。
- 核心程式在個人 GitHub 開發，公司 GitLab 有自己的規範（CI component、proxy、內部資訊），要讓兩邊同步，或公司版已經改了核心程式要搬回 GitHub。看「GitHub 開發、公司 GitLab 發布」一節。

不適合：要部署到伺服器、多人同時連線、需要寫入公司核心系統的應用。這些應該走 IT 的正式開發流程，直接告訴使用者。

## 流程

### A. 建立新專案

1. 問清楚四件事（缺的才問）：顯示名稱、英文 slug（小寫與連字號）、負責人、這個工具處理什麼資料。
2. 執行建立腳本：

   ```bash
   python <skill 路徑>/scripts/new_project.py <目標資料夾> --name "顯示名稱" --slug my-tool --owner "負責人" --git
   ```

   會複製 `template/`（含 `.gitignore`、`.gitattributes`、`.gitlab-ci.yml`、`app/.python-version`，範本裡以 `dot_` 開頭存放，例如 `dot_gitignore`，腳本會改回 `.` 開頭）、替換名稱、產生 `uv.lock`、示意圖與使用手冊 HTML。
3. 跑 `uv run --project app pytest tests`，確認骨架正常。
4. **決定 CI 與弱點檢查**：照 `references/ci.md` 問公司有沒有自己的 CI component（弱點掃描、程式碼掃描等）、runner 與網路的限制，再依答案改 `.gitlab-ci.yml`、`docs/maintain.md`「弱點檢查」與發版檢查清單第 5 項。不要猜 component 的名稱與 inputs；使用者不知道時先用範本預設，並標明待確認。**程式碼同時放在個人 GitHub 時**，GitHub 上的 `.gitlab-ci.yml` 保持範本的通用版，公司的寫法只放在公司 GitLab，說明寫進 `docs/company-ci.md`，見「GitHub 開發、公司 GitLab 發布」。
5. 在 `app/<package>/server.py` 的「功能」區塊加上這個工具的 API，前端改 `app/<package>/web/`。需要的套件用 `uv add --project app 套件` 加入，並加進 `__main__.py` 的 doctor 檢查。
6. 改了畫面就補 `tests/ui` 的操作測試，跑 `uv run --project app --group ui python scripts/ui_check.py`（見 `references/testing.md`）。
7. 填寫標「待填」的地方：`OWNER.md`、`README.md`、`docs/design.md` 前半、`docs/user-guide.md` 第 2 節。

### B. 改造既有專案

先讀 `references/architecture.md`，再照下面順序搬，每一步都跑測試：

1. 程式移到 `app/`，`pyproject.toml`、`uv.lock`、`.python-version` 也移進去。
2. 新增 `paths.py`，把所有讀寫位置集中，使用者資料改寫到 `workspace/`。啟動程式用 `APP_HOME` 指定最外層。
3. 從 `template/` 複製：`run.bat`、`run.sh`、`app/launcher.ps1`、`app/launcher.sh`、`scripts/`、`tests/release/`、`tests/ui/conftest.py`、`dot_gitignore`、`dot_gitattributes`、`dot_gitlab-ci.yml`、`app/dot_python-version`（檔名改回 `.` 開頭），替換名稱。已經有的檔案用合併的，不要整個覆蓋。
4. 版本號只留在 `app/pyproject.toml`，`__init__.py` 從那裡讀。
5. 舊版的使用者資料（例如放在最外層的範本）在第一次啟動時**複製**到 `workspace`，不要刪除，由使用者確認後自己刪。
6. 補上治理文件（`OWNER.md`、`CHANGELOG.md`、`docs/` 四份）。
7. 照 A 的第 4 步決定 CI 與弱點檢查。

## GitHub 開發、公司 GitLab 發布

核心程式在個人 GitHub 開發（和 Claude 一起改），公司 GitLab 是發布用的 repo，多了公司規定的 CI、proxy 與內部資訊。目標：**兩邊的核心程式永遠一樣，公司版只是 GitHub 版再加上一層公司專屬檔案**，同步時才只是例行合併。

### 原則

- **GitHub 是上游，核心程式只在 GitHub 改。** 公司版要改核心時，先在 GitHub 改（需要時開設定或掛鉤點），再同步過去。
- **公司專屬的東西只放在固定幾個檔案**，GitHub 上沒有：

  | 檔案 | 內容 |
  |---|---|
  | `.gitlab-ci.yml` | 公司版 CI（component、proxy、Pages 等）。GitHub 上留範本的通用版 |
  | `scripts/ci_env.sh` | 公司的套件來源、憑證、proxy |
  | `OWNER.md` | 工具卡（含公司內部聯絡資訊時） |
  | `public/` 等 | 含公司網址的展示頁 |
  | `docs/company-ci.md` | 公司版專屬說明，見下方 |

- **共用文件保持 GitHub 的寫法。** 公司 CI、弱點掃描、套件來源的說明集中寫在 `docs/company-ci.md`，開頭寫明「共用文件講到 CI、弱點檢查或套件來源時，以這份為準」。不要在 `maintain.md`、`design.md` 裡寫公司版的段落，否則每次同步都衝突。
- **公司版不要刪共用檔案**（文件、測試）。刪掉之後 GitHub 每改一次就出現「一邊修改、一邊刪除」的衝突；`docs/` 也是使用手冊與手冊測試的來源。真的要在公司停用某個測試時，記在 `docs/company-ci.md` 並寫原因，之後找出原因修好。
- **不把公司資訊帶上 GitHub。** 搬程式回 GitHub 前，搜尋內部網址、主機名稱、公司名稱、component 路徑、proxy 變數。
- **套件來源不寫進 `pyproject.toml`**，用 CI 變數或環境變數（`PIP_MIRROR`、`UV_INDEX_URL`）。`uv.lock` 合併衝突時不要手動解，直接重跑 `uv lock`。

### `docs/company-ci.md` 的段落

1. 用途與優先順序（以這份為準的範圍）
2. 公司版與 GitHub 版不同的地方：只有公司版才有的檔案、公司版停用的項目與原因
3. CI 架構：各 job、公司 component 與固定版本、套件來源的順序
4. GitLab 專案設定：CI/CD 變數、受保護的標籤
5. 弱點與憑證掃描，以及發版檢查清單在公司版怎麼讀
6. 問題排除表
7. 例行維護的公司版補充
8. 從 GitHub 同步的步驟（下面這段）
9. 公司版的設計決策（加日期）

內容從公司版的 `.gitlab-ci.yml` 與各文件裡跟公司有關的段落整理。這份只交給使用者放進公司 repo，不要推上 GitHub。

### 從 GitHub 同步到公司 GitLab

第一次設定（在公司那份 repo，只做一次）：

```bash
git remote add upstream https://github.com/<owner>/<repo>.git
git config merge.ours.driver true
git config merge.theirs.driver 'cp %B %A'
printf 'docs/** merge=theirs\n.gitlab-ci.yml merge=ours\nscripts/ci_env.sh merge=ours\npublic/** merge=ours\ndocs/company-ci.md merge=ours\n' >> .git/info/attributes
```

`.git/info/attributes` 只存在本機，不會被 commit；越後面的規則越優先，所以 `docs/company-ci.md` 要寫在 `docs/**` 後面。這些 driver 只在兩邊都改過同一個檔案時才會用到。

每次同步：

```bash
git fetch upstream
git checkout -b sync/<版本號> origin/main
git merge upstream/main     # 公司專屬檔案保留公司版，其他一律以 GitHub 版為準
uv run --project app pytest tests
git push origin sync/<版本號>   # 開 MR 到 main，CI 通過再合併、打標籤
```

合併後跑 `git diff --stat upstream/main HEAD`，差異應該只剩公司專屬檔案。出現其他檔案，代表有人在公司版直接改了核心，要搬回 GitHub 再同步一次。

- `git merge-base origin/main upstream/main` 沒有結果時（GitLab 當初是複製檔案建立的），第一次合併加 `--allow-unrelated-histories`，核心檔案取 GitHub 版，只留公司專屬檔案。
- 公司網路連不到 GitHub 時，在外面用 `git bundle create repo.bundle main` 打包、帶進公司再 `git fetch repo.bundle`，前提是公司允許帶檔案進去。
- 用 merge，不要 rebase：公司的 main 已經用來發 Release。

### 公司版已經改了核心：搬回 GitHub

使用者通常沒辦法把公司 repo 的 commit 紀錄帶出來，也不需要：合併看的是內容，不是 commit。

1. 請使用者把公司版的資料夾（移除含 proxy、內部網址的檔案後）接上來，或附上 ZIP。
2. 和 GitHub 最新版逐檔比對雜湊，找出不同的檔案，再看 diff。通常會發現公司版就是 GitHub 某一版再加上一批修改。
3. 逐項分類：
   - **通用的**（新功能、修 bug、測試改進）：搬回 GitHub。
   - **公司專屬的**（CI、proxy、內部網址、公司掃描的說明）：留在公司，說明移到 `docs/company-ci.md`。
   - **公司版刪掉或停用的**：問使用者原因，記進 `docs/company-ci.md`。
4. 在 GitHub 開分支，把通用的檔案**原封不動複製過去**（逐位元相同）。兩邊改成一樣的內容，同步時 Git 會自動合併，不會衝突。同一個檔案混有公司段落時（例如 `design.md`），只搬通用的那幾行。
5. 跑測試。環境缺套件、裝不了時，在 main 和分支上逐檔跑同一組測試並比較結果：新測試要過，其他結果要和 main 相同，並在 PR 與回報裡寫明哪些沒有真正驗證到。
6. 推分支、開 PR，合併後照上面的步驟同步到公司。

## 一定要守的規則

- **程式和資料分開**：`app/` 每次換版整包換掉；使用者資料只能寫到 `workspace/`；`runtime/` 隨時可刪掉重建。所有路徑只在 `paths.py` 定義。
- **`.gitignore` 規則前面加 `/`**（`/workspace/`），否則 `app/examples/workspace/` 的起始資料會一起被忽略。
- **`run.bat` 只有一行**，以 `& call exit /b %%errorlevel%%` 結尾。換版時會覆蓋它，多行的批次檔會讀到一半的新內容；`call` 才傳得出結束代碼。
- **`.ps1` 存成 UTF-8 with BOM**，`.bat`、`.ps1` 用 CRLF（`.gitattributes` 已設定）。Windows PowerShell 5.1 沒有 BOM 就讀不懂中文。
- **不包成 exe**：防毒常誤判，也不能只換一部分。
- **不連網檢查更新**：同事從 GitLab Release 下載 ZIP 與 `SHA256SUMS.txt`，放進工具資料夾，雙擊 `run.bat` 安裝。ZIP 核對不符就不安裝。換版說明附圖解，並保留手動更新與 `rollback`。
- **啟動用 `python -P`**，資料夾裡的同名 `.py` 不會被誤載入。
- **本機服務只綁 127.0.0.1**，保留 `server.py` 裡的 Host／Origin 檢查、安全標頭與一般化的錯誤訊息。新增 API 不要繞過它們。
- **頁面關閉後工具要自己結束**：保留 `/api/live` 連線與 `/api/bye`，不要只靠 heartbeat。
- **日誌不記資料內容與檔名**，只記代號與數量。
- **發布包用白名單**：`scripts/build_release.py` 只打包列出的檔案，離線套件要和 `uv.lock` 的 SHA256 相符。新增要發布的資料夾時加進清單。
- **CHANGELOG 沒寫不能發布**，打標籤時 CI 會檢查標籤和版本一致。
- **弱點檢查依公司的 CI 決定**，公司有的用公司的；不要在 CI 留一個一直失敗的 job。
- **治理只留大架構**：工具卡、發版檢查清單、維護手冊。不要替使用者寫各公司不同的政策、登記流程或風險分級；寫「公司另有規定時以公司為準」。
- **雙 repo 時核心只在 GitHub 改**：公司版只多出公司專屬檔案與 `docs/company-ci.md`，不刪共用檔案、不在共用文件寫公司段落、不把公司資訊帶上 GitHub。

## 文件與檔案對照

| 要做的事 | 看哪裡 |
|---|---|
| 了解每個設計決定的原因 | `references/architecture.md` |
| CI、弱點檢查、要問公司的事 | `references/ci.md` |
| 一般測試、畫面測試（Playwright）、Windows 換版測試 | `references/testing.md` |
| Windows 上會遇到的坑（封鎖、編碼、換行、Proxy） | `references/windows-pitfalls.md` |
| 本機服務、上傳、Excel 輸出、處理上限的資安做法 | `references/security.md` |
| 工具卡、檢查清單、版本號、發版節奏 | `references/governance.md` |
| 工具需要新手導覽、說明卡、實地練習、新功能提示 | `references/onboarding-playbook.md` |
| 個人 GitHub 開發、公司 GitLab 發布的同步，公司版改過核心要搬回 | 本檔「GitHub 開發、公司 GitLab 發布」 |
| 專案骨架本身 | `template/` |

## 交付前檢查

- [ ] `uv run --project app pytest tests` 全部通過
- [ ] 畫面測試通過（`uv run --project app --group ui python scripts/ui_check.py`）；找不到瀏覽器而跳過時，告訴使用者沒有實際檢查
- [ ] `uv run --project app python scripts/build_release.py` 能打包，ZIP 裡只有 `run.bat`、`run.sh` 和 `app/`（含 `.python-version`）
- [ ] 解壓發布包後 `bash run.sh doctor` 正常（Windows 上用 `run.bat doctor`）
- [ ] 改過 `launcher.ps1` 時，請使用者在 Windows 上跑 `tests/release/test_update.ps1`
- [ ] CI 與弱點檢查的做法已依公司情況決定，`.gitlab-ci.yml`、維護手冊、檢查清單三處一致
- [ ] 文件裡沒有殘留的「待填」，或已告訴使用者哪些要他自己填
- [ ] 改了示意圖文字或步驟時，重跑 `scripts/make_manual_figures.py` 與 `scripts/build_manual.py`
- [ ] 雙 repo 時：推上 GitHub 的內容沒有公司資訊（內部網址、主機、proxy、component 路徑）；公司專屬的說明在 `docs/company-ci.md`；搬回的通用檔案與公司版逐位元相同