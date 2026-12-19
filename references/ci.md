# CI 與弱點檢查：先問公司，再決定怎麼做

範本的 `.gitlab-ci.yml` 是「公司什麼都沒提供」時的做法。很多公司在 GitLab 有自己的 CI component 或共用範本，尤其是弱點檢查與程式碼掃描。公司有的就用公司的，不要自己另做一套，也不要猜 component 的名稱、版本或 inputs。

所以**寫或改 `.gitlab-ci.yml` 之前，先問完下面的問題**。使用者已經講過的不用再問；不知道的，請他問 IT 或平台團隊，或貼一份公司其他專案的 `.gitlab-ci.yml` 給你參考。

## 1. 要問的事

### A. 公司的 component 與共用範本

1. 公司 GitLab 有沒有 CI/CD component（CI/CD Catalog，用 `include: component:` 掛上），或用 `include: project:`、`include: template:` 的共用範本？
2. 哪些是**規定一定要掛**的，哪些是選用？常見的有：相依套件弱點掃描、程式碼掃描（SAST）、機密資訊檢查（secret detection）、授權檢查。
3. 每一個要用的 component：
   - 完整的 include 路徑與版本（固定版本 `@1.2.3`，還是 `@~latest`）
   - 必填與常用的 inputs，以及預設值
   - 它自己用的 stage 名稱、需要的 runner tag
   - 請使用者貼 component 的 README 或範例，照著寫

### B. 套件弱點掃描（最容易卡住的地方）

4. 它讀什麼當輸入：`requirements.txt`、`uv.lock`、`poetry.lock`、`pyproject.toml`，還是掃整個 repo 或映像檔？**支不支援 `uv.lock`？**
5. 它預設在哪裡找檔案？這個架構的 `pyproject.toml` 與 `uv.lock` 在 `app/`，不在 repo 最外層，要確認能不能用 input 指定路徑。
6. 結果怎麼呈現：產生 GitLab 的 security report（合併請求畫面看得到），還是只寫在 job log？
7. 發現弱點時會不會讓 pipeline 失敗？打標籤（發布）的 pipeline 有弱點時要不要擋下？有沒有例外或豁免的流程？
8. 它的弱點資料庫在哪裡，runner 連得到嗎？（公司鏡像常常沒有弱點資料庫，這也是範本預設不在 CI 做弱點檢查的原因）

### C. Runner 與網路

9. 這個專案要用哪個 runner（tag）？runner 能不能連到 pypi.org、ghcr.io、github.com？
10. 內部 PyPI 鏡像的網址（設成 `PIP_MIRROR`）、要不要用內部映像檔（改 `UV_IMAGE`）、要不要公司憑證（File 類型的 `CA_BUNDLE`）。
11. 專案能不能用 Generic Package Registry 與 Releases API？`scripts/publish_release.py` 用 `CI_JOB_TOKEN` 上傳 ZIP 並建立 Release。

### D. 公司規定

12. 發布前一定要通過哪些檢查？要不要核准（合併請求核准、受保護環境）？掃描報告要保留多久？
13. 照使用者說的寫進發版檢查清單，**不要自己加公司沒有要求的流程**（見 `governance.md`）。

## 2. 依答案決定做法

| 情況 | 做法 |
|---|---|
| 有弱點掃描 component，支援 `uv.lock` 或能指定路徑 | 在 `.gitlab-ci.yml` 開頭的 component 區塊 include 它，inputs 指到 `app/uv.lock`。`scripts/audit.py` 可以刪掉，或留著當本機選用 |
| 有 component，但只讀 `requirements.txt` | 打開範本裡註解掉的 `requirements` job（`uv export --no-dev`，只列同事電腦會安裝的套件），把產物傳給 component。確認 stage 與 `needs` 的順序 |
| 有 component，但不支援 Python 套件 | component 做它能做的（程式碼掃描、機密資訊檢查），套件弱點仍用本機 `scripts/audit.py` |
| 沒有 component，runner 連得到 pypi.org | 可以在 CI 加一個 job 執行 `python3 scripts/audit.py`，並設每月排程。標籤時要不要擋發布，依公司規定 |
| 沒有 component，也連不到 pypi.org | 範本預設：發版前與每月在自己的電腦執行 `python3 scripts/audit.py` |
| 使用者還不知道 | 先用範本預設，在 `docs/maintain.md` 的「弱點檢查」寫明「待確認公司 CI component」，並告訴使用者要問誰、問什麼 |

不論哪一種：**不要在 CI 留一個一直失敗的 job**。一直亮紅燈，大家很快就會習慣忽略它，真的出事時也沒人看。

## 3. 決定後要一起改的地方

- `.gitlab-ci.yml`：開頭的 component 區塊（沒有就刪掉那段註解）、需要時的 `requirements` job
- `docs/maintain.md`：「弱點檢查」一節（刪掉開頭的 HTML 註解）、第一次設定、例行維護表
- `docs/security-checklist.md` 第 5 項：寫成實際做法，例如「（自動：公司 dependency-scanning component）」
- `docs/design.md`：一行記下為什麼這樣做，例如「弱點檢查用公司的 component，因為公司規定」

## 4. 和公司無關、範本固定的做法

這些是兩個實際專案在公司網路踩過坑後的結果，換公司也通常適用：

- **全部 job 用同一個映像檔**（`UV_IMAGE`）。上傳與建立 Release 用 Python 標準函式庫（`publish_release.py`），不用另外拉 curl、release-cli 的映像檔，要請 IT 放行或鏡像的東西只剩一個。
- **每個 job 先 `. scripts/ci_env.sh`**：設定套件來源與憑證，先連一次，連不到就用中文說明要找 IT 要什麼。
- **不用 `uv sync --frozen` 裝套件**：它照 `uv.lock` 記的 pypi.org 網址下載，設了鏡像也沒用。改成 `uv export`（含 SHA256）再 `uv pip install --require-hashes`，來源由 `PIP_MIRROR` 決定，檔案仍和 lock 完全相同。
- **`uv lock --check` 要拿掉鏡像設定並加 `--offline`**：否則 uv 會因為鏡像網址和 lock 裡的 pypi.org 不同，誤判 lock 需要更新。
- **打包時離線套件要和 `uv.lock` 的 SHA256 相符**（`build_release.py` 的 `verify_wheels`），鏡像上的檔案被換掉就不發布。
- **保護 `v*` 標籤**，只有 Maintainer 能建立，等於只有負責人能發布。
- 沒有鏡像時的退路：在自己的電腦打包，手動建立 Release（`docs/maintain.md`「在自己的電腦發布」）。

程式碼也放在 GitHub 時，可以另外用 GitHub Actions 在 Windows、macOS、Linux 跑完整測試（包含只在 Windows 執行的換版測試），並在 `UV_IMAGE` 映像檔裡試跑一次 GitLab 的步驟，確認映像檔標籤存在、指令能用。這是選用的，不放進範本。
