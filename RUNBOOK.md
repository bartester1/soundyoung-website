# 聲揚官網上線 RUNBOOK（新網域＋Cloudflare Pages Git 自動部署）

給 Claude 照做、也給人看的上線步驟。用法：跟 Claude 說「照 RUNBOOK 做步驟 N」，或「跑 RUNBOOK 的驗證 V2」。

- 👤 人工：買網域、建帳號、付款、授權 GitHub、點後台按鈕。Claude 不代做，只負責事後驗證。
- 🤖 Claude：改檔、commit、push、跑驗證指令，回報通過或失敗。
- 每一步都要等「通過條件」全部成立，才進下一步。失敗就停下來回報，不跳步。
- 標「憑記憶、未驗證」的後台操作：畫面跟描述不一樣時，貼截圖給 Claude 確認，不要用猜的。

本檔取代 `聲揚官網上線操作手冊.html` 第 5 節的上傳做法：手冊寫的是拖檔上傳，這裡改成 Git 連動。其餘流程與手冊第 1、4～9 節（只用新網域，2026-12-11 版）一致；手冊的費用表和背景說明仍然有效。

---

## 0. 變數（👤 先填，Claude 每一步都用這張表）

| 變數 | 值 | 說明 |
|---|---|---|
| `NEW_NAME` | `<待定>` | 新網站名稱，例如 `soundyoung-slp` |
| `MAIN_HOST` | `www.<NEW_NAME>.com` | 主網址；GA4 只在這個網址記錄 |
| `APEX` | `<NEW_NAME>.com` | 301 轉到 `MAIN_HOST` |
| `ALT_DOMAIN` | `<NEW_NAME>.tw` | 第二個網域，防止被搶註；整站 301 轉到 `MAIN_HOST` |
| `SITE_DIR` | `soundyoung-b`（**未拍板**：B 或 `soundyoung-b-fancy`） | 要上線的資料夾 |
| `PAGES_PROJECT` | `<待定>` | Cloudflare Pages 專案名稱，預覽網址是 `https://<PAGES_PROJECT>.pages.dev` |
| `GA4_ID` | `<待填>`（新屬性的評估 ID） | 舊站的 `G-Y2758WWD33` 不沿用，步驟 3-1 換掉 |
| `OLD_DOMAIN` | `www.soundyoung.com.tw` | 註冊人是搜博科技（TWNIC WHOIS，2026-12-10 查），HiNet 代管，2027-05-23 到期。**不買**（2026-12-11 決定，見步驟 10） |

repo：`D:\soundyoung-sites`（GitHub `bartester1/soundyoung-website`，Public）。push 到 main 就是 release。

---

## 步驟

### 1. 👤 買主網域 `APEX`（Cloudflare Registrar）
- 買之前先確認 `APEX` 和 `ALT_DOMAIN` 都還沒被註冊，兩個要一起買（步驟 2）。
- 做法：Cloudflare 後台 → Domain Registration → Register Domains → 搜尋 `APEX` → 付款。註冊人填治療所，email 用治療所自己的信箱；打開自動續約，付款方式用治療所的。
- 驗證（🤖）：
  ```powershell
  Resolve-DnsName <APEX> -Type NS | Select-Object -ExpandProperty NameHost
  ```
- 通過條件：NS 都是 `*.ns.cloudflare.com`。

### 2. 👤 買第二網域 `ALT_DOMAIN`（台灣註冊商）並把 NS 指到 Cloudflare
- Cloudflare Registrar 不賣 `.tw`，要在台灣的註冊商買（例如 HiNet、Gandi）。**註冊人寫治療所**，打開自動續約。
- Cloudflare 後台 → Add a domain → `ALT_DOMAIN` → Free 方案。記下畫面給的兩個 NS，回註冊商後台改成這兩個。（憑記憶、未驗證）
- 驗證（🤖）：`Resolve-DnsName <ALT_DOMAIN> -Type NS`。TWNIC 的 NS 生效可能要幾小時，沒過就隔幾小時再驗。
- 通過條件：NS 是 Cloudflare 給的那兩個；TWNIC WHOIS 的「單位」是治療所。

### 3. 🤖 把網站裡的網域換成 `MAIN_HOST`
- 全站寫的都是 `www.soundyoung.com.tw`，一共 132 處（2026-12-10 盤點）：
  - canonical、og、JSON-LD、`sitemap.xml`、`robots.txt`：116 處。
  - GA4 網域判斷 `location.hostname==='www.soundyoung.com.tw'`：16 處。
- **一定要換不含 `https://` 的字串**，不然 GA4 判斷不會換到，上線後 GA4 會完全沒有資料。
  ```powershell
  $dir = 'D:\soundyoung-sites\<SITE_DIR>'
  $old = 'www.soundyoung.com.tw'
  $new = '<MAIN_HOST>'
  Get-ChildItem $dir -Recurse -Include *.html,*.xml,*.txt | ForEach-Object {
    $t = [IO.File]::ReadAllText($_.FullName)
    if ($t.Contains($old)) {
      [IO.File]::WriteAllText($_.FullName, $t.Replace($old, $new), (New-Object Text.UTF8Encoding $false))
    }
  }
  ```
  不要用 `Set-Content`：PowerShell 5.1 預設存 ANSI，中文會壞。
- 驗證 V1：
  ```powershell
  $dir = 'D:\soundyoung-sites\<SITE_DIR>'
  $h = '<MAIN_HOST>'
  function Count-Str($files, $s) { ($files | ForEach-Object { [regex]::Matches([IO.File]::ReadAllText($_.FullName), [regex]::Escape($s)).Count } | Measure-Object -Sum).Sum }
  $files = Get-ChildItem $dir -Recurse -Include *.html,*.xml,*.txt
  "old: " + (Count-Str $files 'www.soundyoung.com.tw')
  "new: " + (Count-Str $files $h)
  "ga4 guard: " + (Count-Str $files "location.hostname==='$h'")
  ```
  不要改成 `Select-String -SimpleMatch -AllMatches` 算：PowerShell 5.1 在 SimpleMatch 模式下不會填 `Matches`，結果永遠是 0，舊網域殘留時也會顯示通過（2026-12-10 實測）。
- 通過條件：old 0、new 132、ga4 guard 16；`git diff` 中文沒有亂碼。

### 3-1. 🤖＋👤 開新 GA4、換評估 ID（必做）
- 為什麼必做：`SITE_DIR` 16 頁用的是舊站的 GA4 `G-Y2758WWD33`，屬性不在治療所名下；舊網域決定不買（步驟 10），這個屬性也不會拿到。
- 要跟步驟 3 放在同一次 release（步驟 5）。沒換就上線，新站的瀏覽資料會進到別人的屬性。舊屬性的歷史資料不會搬到新屬性。
- 👤 用治療所的 Google 帳號開 GA4：建立帳戶與資源 → 資料串流選「網站」，網址填 `https://<MAIN_HOST>` → 複製「評估 ID」（`G-` 開頭），填進變數 `GA4_ID`。（憑記憶、未驗證）
- 🤖 換 ID：每頁 2 處（載入 `gtag/js?id=` 的網址、`gtag('config',…)`），16 頁共 32 處。
  ```powershell
  $dir = 'D:\soundyoung-sites\<SITE_DIR>'
  $oldId = 'G-Y2758WWD33'
  $newId = '<GA4_ID>'
  if ($newId -notmatch '^G-[A-Z0-9]{6,12}$') { throw "GA4_ID 格式不對：$newId" }
  Get-ChildItem $dir -Recurse -Include *.html | ForEach-Object {
    $t = [IO.File]::ReadAllText($_.FullName)
    if ($t.Contains($oldId)) {
      [IO.File]::WriteAllText($_.FullName, $t.Replace($oldId, $newId), (New-Object Text.UTF8Encoding $false))
    }
  }
  ```
- 驗證 V5：
  ```powershell
  $dir = 'D:\soundyoung-sites\<SITE_DIR>'
  $newId = '<GA4_ID>'
  $files = Get-ChildItem $dir -Recurse -Include *.html
  $cnt = $files | ForEach-Object { [regex]::Matches([IO.File]::ReadAllText($_.FullName), [regex]::Escape($newId)).Count }
  $old = ($files | ForEach-Object { [regex]::Matches([IO.File]::ReadAllText($_.FullName), 'G-Y2758WWD33').Count } | Measure-Object -Sum).Sum
  "old id: $old"
  "new id: " + ($cnt | Measure-Object -Sum).Sum
  "pages with 2: " + @($cnt | Where-Object { $_ -eq 2 }).Count
  ```
- 通過條件：old id 0、new id 32、pages with 2 是 16。上線後照步驟 11 用手機點一次，新屬性的「即時」要看得到事件。

### 4. 🤖 放舊網址轉址檔 `_redirects`
- 在 `<SITE_DIR>\_redirects` 建檔。檔名沒有副檔名，存 UTF-8 無 BOM，內容如下：
  ```
  /yuyanz.html       /speech.html       301
  /zhinengz.html     /ot.html           301
  /pics-list-1.html  /environment.html  301
  /pics-show-1.html  /environment.html  301
  /pics-show-2.html  /environment.html  301
  /contents-1.html   /articles.html     301
  /contents-2.html   /news.html         301
  /content-2.html    /news.html         301
  /content-10.html   /article-1.html    301
  /content-9.html    /article-2.html    301
  /content-8.html    /article-3.html    301
  /content-4.html    /article-4.html    301
  /content-3.html    /article-5.html    301
  ```
- 這個檔只在舊網域也導到新站時才有用。舊網域決定不買（步驟 10），目前用不到；放著沒有副作用，GitHub Pages 預覽也會忽略它。
- 通過條件：13 行；檔名不是 `_redirects.txt`；開頭沒有 BOM（`EF BB BF`）。

### 5. 🤖 commit＋push（release）
- 先查 `git status`，確認只有 `<SITE_DIR>` 底下的檔案有改，再 commit 並 push 到 main。
- 通過條件：`git log origin/main -1` 等於本機 HEAD。

### 6. 👤 建 Cloudflare Pages 專案並連 GitHub（只做一次）
- Workers & Pages → Create → Pages → Connect to Git → 授權 GitHub → 選 `bartester1/soundyoung-website`。（憑記憶、未驗證）
- 建置設定：
  - Production branch：`main`
  - Framework preset：None
  - Build command：空白
  - Build output directory：`<SITE_DIR>`
- 部署完成後，記下 `https://<PAGES_PROJECT>.pages.dev`。
- 注意：repo 掛在 `bartester1` 名下。長期要不要轉給治療所的 GitHub 帳號，還**沒拍板**。

### 7. 🤖 驗證預覽網址（V2＋V3，`$base = 'https://<PAGES_PROJECT>.pages.dev'`）
- 通過條件：
  - V2 全部 OK：15 頁最後都回 200；不存在的網址回 404。
  - V3 13 條轉址都 OK。
- 已知可能的差異（憑記憶、未驗證）：Cloudflare Pages 可能把 `/team.html` 自動 308 轉到 `/team`。V2 會列出「有轉址的頁面」。出現的話先停下來回報，不要自己改 canonical。

### 8. 👤 綁網域與轉址規則
- Pages 專案 → Custom domains → 加 `MAIN_HOST`。同一個帳號的網域，DNS 和 SSL 會自動設好。（憑記憶、未驗證）
- `APEX`、`ALT_DOMAIN` 用 Redirect Rules 做整站 301 轉到 `MAIN_HOST`，保留路徑與查詢字串（憑記憶、未驗證）：
  - 位置：各自 zone → Rules → Redirect Rules → Create。
  - 條件：hostname 等於該網域。
  - 目標：動態 `concat("https://<MAIN_HOST>", http.request.uri.path)`，狀態碼 301，勾選 preserve query string。
  - 網域本身要有一筆「橘雲（Proxied）」的 DNS 紀錄，規則才會生效。常見做法是 `AAAA @ 100::`。

### 9. 🤖 驗證正式網址（V2＋V3＋V4，`$base = 'https://<MAIN_HOST>'`）
- 通過條件：
  - V2、V3 跟步驟 7 一樣。
  - V4：`APEX`、`ALT_DOMAIN`（含 `www.`）都 301 到 `https://<MAIN_HOST>` 加原路徑。
  - curl 沒加 `-k` 也能連，代表 SSL 有效。

### 10. 舊網域 `OLD_DOMAIN`：不買（2026-12-11 決定）
- 業者要收轉讓費，治療所決定不買，只用新網域。舊網域不改 NS、不設轉址。
- 影響：舊網址的 Google 排名不承接；Search Console 的「網址變更」工具要能管理舊網域才能用，這次用不到。
- 👤 上線當天照「上線當天改網址清單」把各平台的網址改成 `https://<MAIN_HOST>`。
- 👤 2027-05-23（舊網域到期日）前後查一次 TWNIC WHOIS；空出來時由治療所註冊，再補做轉址。搶不到也不影響新站。

### 11. 👤＋🤖 GA4 與 Search Console
- 🤖 先跑 V1 的 ga4 guard，確認 16 頁判斷的都是 `MAIN_HOST`；再跑 V5 確認 ID 是 `GA4_ID`。
- 👤 用手機開正式網址，點一次電話、一次 LINE。GA4 → 即時，要看得到 `contact_phone`、`contact_line`。24 小時內到「事件」把這兩個標成關鍵事件。（憑記憶、未驗證）
- 👤 Search Console：新增 `MAIN_HOST` 資源並提交 `sitemap.xml`。（憑記憶、未驗證）

### 12. 👤 舊站最後才停
- 新站穩定、「上線當天改網址清單」1～5 都改完，才讓舊業者的合約到期或解約。順序不能反：舊站先停，各平台上的舊連結會在改好前就打不開。

---

## 上線當天改網址清單
步驟 9 通過、正式網址可以開之後，當天把下面每一項的網址改成 `https://<MAIN_HOST>`。舊網域不買（步驟 10），這些地方不改，客人就會一直點到舊站，舊站關掉後就是死連結。後台按鈕名稱憑記憶、未驗證，畫面不一樣就貼截圖。

| # | 項目 | 在哪改 | 注意 | 完成 |
|---|---|---|---|---|
| 1 | Google 商家：維新路院區 | Google 商家後台 → 編輯商家資料 → 聯絡資訊 → 網站 | 要有這個商家的擁有者或管理員權限；如果是業者代管，要先請業者轉給治療所（還沒確認）。改完可能要等 Google 審核 | ☐ |
| 2 | Google 商家：富強一街院區 | 同上，兩個院區是兩筆商家，要各改一次 | 同上 | ☐ |
| 3 | Facebook 粉專（`profile.php?id=61554427080580`） | 粉專 → 編輯簡介／聯絡資訊 → 網站 | 置頂貼文、舊貼文裡的舊網址不用逐篇改 | ☐ |
| 4 | LINE 官方帳號（`@322vxncz`） | LINE 官方帳號管理後台 → 帳號設定 → 基本檔案的網站欄 | 圖文選單、自動回覆、歡迎訊息裡有舊網址的話也要一起改 | ☐ |
| 5 | Instagram（`sound.young_stot`） | 編輯個人檔案 → 連結 | — | ☐ |
| 6 | 名片、傳單、海報 | 下次印刷前改稿 | 上面印的 QR code 如果指向舊網址，要重新產生 | ☐ |
| 7 | 苗栗縣早療資源名單 | 聯絡縣府承辦人，請對方更新網址 | 只能請對方改，記下聯絡日期，過一週回頭確認 | ☐ |

- 改完後：👤 用手機逐一點 1～5 的網站連結，確認打開的是新網址。
- 還有其他地方連到舊網址（合作機構網站、別的名單）時，加在這張表後面。

---

## 日常 release（上線後改內容）
1. 🤖 改 `<SITE_DIR>` 的檔案。
2. 🤖 commit＋push main。Cloudflare 大約 1 分鐘內自動部署。
3. 🤖 跑 V2＋V3，`$base = 'https://<MAIN_HOST>'`。
4. 出問題時：
   - 👤 Cloudflare → Deployments → 上一版 → Rollback；
   - 或 🤖 `git revert` 後再 push。

---

## 驗證指令

PowerShell 5.1，用 Windows 內建的 `curl.exe`。

**V2：頁面狀態**
```powershell
$base = 'https://<PAGES_PROJECT>.pages.dev'
$names = 'index','team','environment','cooperate','course','speech','ot','articles','article-1','article-2','article-3','article-4','article-5','news','contact'
$bad = 0
foreach ($n in $names) {
  $r = curl.exe -s -L -o NUL -w '%{http_code} %{num_redirects} %{url_effective}' "$base/$n.html"
  $code, $hops, $final = $r -split ' ', 3
  if ($code -ne '200') { "FAIL $n.html -> $r"; $bad++ }
  elseif ($hops -ne '0') { "REDIRECTED $n.html -> $final" }
}
$c = curl.exe -s -o NUL -w '%{http_code}' "$base/no-such-page-$(Get-Random).html"
if ($c -ne '404') { "FAIL 404 page -> $c"; $bad++ }
"V2 bad = $bad"
```
通過：`V2 bad = 0`。有 REDIRECTED 也要回報。

**V3：舊網址轉址**
```powershell
$base = 'https://<PAGES_PROJECT>.pages.dev'
$map = [ordered]@{
  '/yuyanz.html'='/speech'; '/zhinengz.html'='/ot'; '/pics-list-1.html'='/environment'
  '/pics-show-1.html'='/environment'; '/pics-show-2.html'='/environment'; '/contents-1.html'='/articles'
  '/contents-2.html'='/news'; '/content-2.html'='/news'; '/content-10.html'='/article-1'
  '/content-9.html'='/article-2'; '/content-8.html'='/article-3'; '/content-4.html'='/article-4'; '/content-3.html'='/article-5'
}
$bad = 0
foreach ($k in $map.Keys) {
  $r = curl.exe -s -o NUL -w '%{http_code} %{redirect_url}' "$base$k"
  $code, $loc = $r -split ' ', 2
  if ($code -ne '301' -or $loc -notlike "*$($map[$k])*") { "FAIL $k -> $r"; $bad++ }
}
"V3 bad = $bad"
```
通過：`V3 bad = 0`。

**V4：網域轉址**
```powershell
$main = 'https://<MAIN_HOST>'
$bad = 0
foreach ($h in '<APEX>','<ALT_DOMAIN>','www.<ALT_DOMAIN>') {
  $r = curl.exe -s -o NUL -w '%{http_code} %{redirect_url}' "https://$h/contact.html?x=1"
  $code, $loc = $r -split ' ', 2
  if ($code -ne '301' -or $loc -ne "$main/contact.html?x=1") { "FAIL $h -> $r"; $bad++ }
}
"V4 bad = $bad"
```
通過：`V4 bad = 0`。

---

## 未拍板
- `NEW_NAME`：新網站名稱。
- `SITE_DIR`：B 還是 B 華麗版。
- repo 是否轉到治療所的 GitHub 帳號。
