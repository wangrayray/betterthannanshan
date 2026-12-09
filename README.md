# 班務系統（退餐紀錄／外食訂購）— Firebase 版部署說明

已把原本用 Claude artifact `window.storage` 的單檔版本，改寫成用 **Firebase
Firestore + Authentication** 的版本，可以直接放上 GitHub Pages。

檔案說明：

- `index.html` — 完整前端，已內建你的 firebaseConfig（專案 `betterthannanshan`）。
- `firestore.rules` — 安全規則，真正在後端強制角色權限（不是只有前端擋）。
- `firebase.json` / `.firebaserc` / `firestore.indexes.json` — 給 Firebase CLI
  部署規則用的設定檔。

## 資料結構

```
settings/config              全班共用設定（座號數、是否含「師」）
settings/weekVendors        伙委訂餐頁「本週訂了哪家」：vendors.{週一日期}.{lunch|dinner} = 天仁／士福／寬大／久翔／統鮮
settings/weekTemplate       每週模板：days.{星期幾 1-5}.{lunch|dinner}.{座號} = {status: meat|veg, name}
students/{seatNo}            全班座號名冊（伙委在設定頁存檔時自動同步）
staff/{email}                伙委名單，文件 id = 該伙委的登入 email
eventCoordinators/{seatNo}   外食訂購人名單，效期 14 天，過期自動失效
entries/{date}                每日訂餐紀錄
  lunch.choices.{seatNo}       該日午餐每人的選擇（合併存在 entries 文件裡的 map 欄位，
                               見下方「讀取量優化：資料結構合併」）
                               {status: meat|veg|cancel, note, updatedBy, updatedAt}
  dinner.choices.{seatNo}      該日晚餐每人的選擇，格式同上
  lunch_choice/{seatNo}        （舊版子集合，已不再寫入，只保留給搬移工具讀取用）
  dinner_choice/{seatNo}       （舊版子集合，已不再寫入，只保留給搬移工具讀取用）
events/{eventId}              外食訂購活動（deadline：訂購截止時間，毫秒時間戳，可不設）
  └ menu/{itemId}              菜單品項（名稱、金額、照片 photo，由伙委/外食訂購人設定）
  └ orders/{seatNo}            每人的訂購內容（品項＋數量，由同學自己選取）；paid＝已繳款、
                               pickedUp＝已取餐，兩個欄位各自獨立，只有伙委／外食訂購人能改
```

外食訂單（`orders`）仍然拆成每人一份子文件，因為 Firestore 規則只能檢查
「整份文件」的讀寫權限，沒辦法檢查「陣列裡的某一筆」。退餐/點餐紀錄則改成
合併存在 `entries/{date}` 這一份文件的 map 欄位裡（見下方說明），用
`Map.diff().affectedKeys()` 檢查「只改動了自己座號那個 key」來達到一樣的
權限隔離效果，同時大幅降低讀取量。

### 退餐紀錄的選擇邏輯

同學介面一開始沒有預設值（一片空白），要自己按下「🍖 葷食」「🥦 素食」「🚫
退餐」其中一個按鈕才會產生紀錄，也可以再按一次同一個按鈕取消選擇（回到空白）；
選好之後可以額外填一段文字備註（例如「不吃蛋」）。伙委介面的座號格會即時反映
每個人目前的狀態，並自動加總「共訂幾人（葷／素）」「退餐幾人」「尚未選擇幾人」，
不需要再手動輸入訂餐人數。伙委也可以直接點座號格幫忘記選的同學代為切換狀態
（未選 → 葷 → 素 → 退餐 → 以後不定 → 加訂 → 未選，循環切換；「加訂」只有伙委能代為標記，用來統計臨時多訂的人數，開新的一週時不會延續）。

同學登入用的是「座號」（跟退餐點選格的號碼一樣，例如 05、師），不是正式學號；
輸入數字時系統會自動補成兩位數（例如輸入 5 會存成 05）以對齊點選格。

同學按「🍖／🥦／🚫」只是先在本機暫存選擇（畫面會顯示「尚未送出」），實際寫入
Firestore、讓伙委端看到，要再按一次「確定送出」才會生效；這樣同學可以先點來
點去比較，不會每點一下都送出一次請求。伙委端每個日期卡片除了顏色格子，也會
額外列出「尚未選擇（N）：座號清單」「退餐：座號清單」，不用逐格辨識顏色。

### 重要修正紀錄：collectionGroup 查詢與安全規則

app 用 `collectionGroup()` 一次讀取「所有日期」底下的 `lunch_choice` /
`dinner_choice`（以及所有活動底下的 `menu` / `orders`），這種查詢**只吃寫在
最外層、用 `{path=**}` 萬用字元的規則**；規則如果巢狀寫在 `entries/{date}`
或 `events/{eventId}` 裡面，只對「已知完整路徑」的單一文件讀寫有效，對
collectionGroup 查詢會直接被拒絕。而且因為前端用的是即時監聽
（`onSnapshot`），這種被拒絕預設不會跳出明顯錯誤，看起來就像「資料明明寫
進去了，畫面卻永遠不會更新」。這是系統從一開始就存在的根本問題，已在目前
的 `firestore.rules` 修正（見檔案內 `{path=**}` 開頭那幾條規則），修正後
已實際測試過即時更新。日後如果要新增其他用 collectionGroup 讀取的子集合，
記得比照辦理、規則要寫在最外層。

### 安全性強化：伺服器時間戳記 + 同一份文件的寫入節流

`lunch_choice`／`dinner_choice`／`orders` 這三個 collection 因為同學可以直接
寫自己那一份，如果有人打開瀏覽器 F12、複製 `firebaseConfig`，自己寫一支腳本
用 Firebase SDK 狂洗自己座號那份紀錄（例如 1 秒內送出上萬次「退餐/不退餐」），
安全規則原本只檢查「是不是自己的座號」，擋不住這種本人對自己資料的濫用，
可能在短時間內產生大量計費讀寫、刷爆 Firebase 免費額度，害全班當天都不能
點餐。目前已補上兩層防護：

1. **一律用 `serverTimestamp()`**：前端送出 `updatedAt` 時不再用瀏覽器本機的
   `new Date().toISOString()`（可以被偽造），改用 Firestore 提供的
   `serverTimestamp()`，寫入時由伺服器決定真正的時間，並在 `firestore.rules`
   強制 `request.resource.data.updatedAt == request.time`，偽造時間或乾脆不
   帶這個欄位都會直接被拒絕。
2. **同一份文件節流**：`firestore.rules` 裡新增 `isThrottled()`，同一份文件
   距離上次更新不到 1 秒就拒絕這次寫入（`create` 沒有「上一次」可比較，不受
   此限，只限制 `update`／`delete`）。這樣即使有人狂打同一位同學的紀錄，一秒
   內最多只有 1 次真的寫進去、算進計費用量，其餘全部在規則層被拒絕、不花錢
   也不影響額度。這個規則只設計給 `lunch_choice`／`dinner_choice`／`orders`
   （同學能直接自己寫的高風險 collection），其他 collection（`entries`／
   `events`／`settings`／`students`／`staff`／`eventCoordinators`）本來就只有
   伙委或外食訂購人能寫，不在這次調整範圍內。
   舊資料（這次規則上線前寫入的文件）`updatedAt` 還是字串，規則裡有做相容判斷
   （`is timestamp` 為 false 時視為沒有節流資訊、直接放行），不用手動搬移。

**這次改動除了換一版 `index.html`，`firestore.rules` 也有改，兩個都要重新
部署**（`index.html` 推上 GitHub Pages 會自動生效，但 `firestore.rules` 要照
下面「部署安全規則」那步再跑一次 `firebase deploy --only firestore:rules`，
或去 Firebase Console 手動貼上新版規則，光是更新網頁檔案不會自動套用新規則）。

### 讀取量優化：本機快取、低頻率 collection 改一次性讀取、退餐紀錄窗口化監聽

免費方案（Spark）每天讀取次數有上限，之前 session 每個人登入都會對
`students`／`staff`／`eventCoordinators`／`menu`／`recommendations`／
`entries`／`lunch_choice`／`dinner_choice`／`events`／`orders` 全部 10 個
collection 建立 `onSnapshot` 常駐監聽，只要任何一個人寫入一筆，所有還開著
頁面的人都會被重新推播、各自再讀一次，讀取量會被「同時在線人數」放大，很容
易衝高額度。這次做了三項優化（都不需要升級付費方案）：

1. **開啟本機持久化快取**：`initializeFirestore` 改用
   `persistentLocalCache({ tabManager: persistentMultipleTabManager() })`，
   同一台裝置重新整理頁面、或開多個分頁時，能直接用本機快取的資料先畫面，
   不用每次都整包重新從 Firestore 讀。
2. **低頻率 collection 改一次性讀取**：`students`（座號名冊）、`staff`（伙委
   名單）、`eventCoordinators`（外食訂購人授權）、`menu`／`recommendations`
   （外食菜單與推薦）這幾個變動不頻繁的 collection，改成用 `getDocs()` 讀一
   次就好，不再整個 session 保持 `onSnapshot`。改在使用者實際會用到的時機
   （伙委點開座號設定齒輪、切到外食訂購頁籤）才主動重新整理一次即可。
3. **退餐/點餐紀錄改成只監聽近期日期**：`lunch_choice`／`dinner_choice` 這兩
   個 collectionGroup 監聽加上 `where('date','>=',cutoff)`，只即時同步「最近
   14 天」（`RECENT_MEAL_DAYS`）的資料，因為早就截止的舊紀錄不會再變動，沒必
   要一直占用即時監聽的讀取量。使用者展開監聽窗口以外的舊週次卡片時，前端會
   用 `ensureMealChoicesLoaded()` 按需讀一次那天的資料（讀過會快取在
   `loadedOldMealDates`，同一個 session 內不會重複讀），畫面上舊卡片收合時
   也不會顯示誤導的「0 人」，而是提示「展開查看」。
   這個 `where('date', ...)` 查詢需要 `date` 欄位支援 **collection-group**
   範圍的索引，Firestore 自動索引預設只索引單一 collection 範圍、不含
   collection-group，所以要在 Firebase Console 的「Firestore → 索引 → 自動 →
   新增豁免項目」，針對 `lunch_choice.date` 與 `dinner_choice.date` 各自開啟
   「集合群組範圍・遞增」（`firestore.indexes.json` 裡的 `fieldOverrides` 也
   同步補上這兩筆設定，方便之後改用 CLI 部署時對齊）。
   `entries`（日期清單本身）跟 `events`／`orders`（外食訂購）資料量小，維持
   原本的即時監聽不變。
   沒有選擇的方案：升級 Blaze（用量付費）方案——這個能徹底解除額度上限，但
   會開始按用量收費，這次先用不花錢的三個優化來降低讀取量。

### 讀取量優化：資料結構合併（lunch_choice/dinner_choice → entries 的 map 欄位）

原本 `entries/{date}/lunch_choice/{座號}`、`dinner_choice/{座號}` 是「一人一
份子文件」，伙委頁要用 `collectionGroup()` 一次讀「所有日期 × 全班」，等於
幾百份小文件的讀取量；同學/伙委每次代填一筆，也都是各自獨立的一次 Firestore
寫入。這次把全班的點餐狀態改成合併存進 `entries/{date}` 這一份文件裡的
`lunch.choices.{座號}` / `dinner.choices.{座號}` 兩個 map 欄位：

- **讀取量**：伙委頁只需要監聽 `entries` 這個 collection（幾份文件，一個學期
  頂多幾十天），不用再另外監聽 `lunch_choice`／`dinner_choice`，讀取量從
  「幾百份」降到「幾份」。
- **權限隔離**：因為多人共用同一份文件，`firestore.rules` 改用
  `Map.diff().affectedKeys()` 逐層比對，只允許同學一次改動 `lunch` 或
  `dinner` 其中一個頂層欄位，而且該欄位底下 `choices` map 只能新增/修改/
  刪除「自己座號」那一個 key，其他人的資料、`note`／`lastEditBy` 等欄位完全
  不能碰（詳見 `firestore.rules` 裡的 `isValidStudentChoiceUpdate()`）。
- **寫入批次化**：同學端本來就是「先在本機暫存選擇，按『確定送出』才真的寫入
  Firestore」；這次伙委代填也改成同樣的模式——點座號格只更新本機暫存
  （`staffDraft`），畫面用暫存疊加即時顯示效果，累積好這一天要改的所有座號
  後，按「送出這天的異動」才一次用一個 `updateDoc()`（多個 dot-path 欄位）
  送出，取代原本「點一下就打一次 Firestore」的做法。送出前會逐筆比對「開始
  編輯當下看到的狀態」跟 Firestore 目前最新值，如果不一致（代表被別人改
  過）就跳過那一筆、不會覆蓋掉別人剛送出的資料，不需要用到 `runTransaction`。
- **一次性資料搬移**：伙委登入後，到「⚙️ 設定」面板最下方按一次「搬移舊點餐
  資料」，就會把舊版 `lunch_choice`／`dinner_choice` 子集合裡的資料複製進新
  的 `lunch.choices`／`dinner.choices` 欄位（`migrateLegacyChoices()`）。這個
  按鈕是冪等設計：已經搬移過的座號會直接跳過，不會覆蓋，所以可以放心重複按
  到看到「搬移完成」為止；舊子集合資料搬移後不會被刪除，純粹留著當備份。

### 外食訂購截止時間、繳款／取餐

- 建立活動時可以填「訂購截止」，之後也能在活動卡片上方修改或取消。
- **截止前**：同學照舊自己選品項、按「確定送出」；伙委／外食訂購人看得到每個人的訂單，
  並可勾選各自獨立的「繳」（已繳款）與「取」（已取餐）。
- **截止後**：一般同學的頁面只剩「自己訂了什麼」與一個「我已取餐」勾選框（同學自己領到餐後勾選，
  伙委／外食訂購人那邊也能看到並更正），品項不能再改，也看不到其他人和餐廳推薦；伙委／外食訂購人仍可用 +/- 修改任何人的品項、補登沒下單的座號，並勾選繳款與取餐。
- 後端同步擋：`firestore.rules` 的 `eventOpen()` 會查活動的 `deadline`，截止後同學無法再寫入自己的
  訂單；同學不能自己勾繳款欄位，但可以自己勾取餐（截止後也可以）。伙委／外食訂購人的寫入不受 1 秒節流限制。
- 訂單寫入規則從 `{path=**}/orders` 拆成 `/events/{eventId}/orders/{sid}`（才拿得到 eventId），
  collectionGroup 讀取仍然保留在最外層。**這次 `firestore.rules` 有改，需要重新部署**
  （`firebase deploy --only firestore:rules`）。

### 外食菜單照片

伙委／外食訂購人可以替每個菜單品項加照片（新增品項時一起選，或之後點縮圖更換），同學點餐時會看到縮圖，點一下放大。
免費方案的 Firebase 不能開 Storage，所以照片在瀏覽器裡先縮到長邊 640px、轉成 JPEG（約 100KB 以內），
以 data URL 字串存在 `events/{eventId}/menu/{itemId}` 的 `photo` 欄位。不需要改安全規則；
照片只會增加讀取的資料量，不會增加讀取次數。

### 每週訂餐店家（桶餐訂餐頁）

伙委在一般訂餐畫面（不是外食）週次列下方，午餐與晚餐各有一排按鈕，可分別為該週選擇
「天仁／士福／寬大／久翔／統鮮」其中一家，再點一次同一家可取消。存在 `settings/weekVendors`，不需要額外規則。

### 每週模板

伙委訂餐頁的店家按鈕下方有「把這週存成模板」。存下來的是那一週每天午餐、晚餐每個人的葷／素
（退餐的人存退餐前的葷素；加訂、以後不定不存）。之後「新增整週」就照模板貼上，不再一路複製上週，
某週的臨時變動不會一直延續下去：

- 上週同星期標「以後不定」的人，新的一週保留「以後不定」。
- 設了固定不定餐的座號，那天留白，讀取時照舊自動顯示退餐。
- 每餐卡片上的「照模板補空白」只補還沒有紀錄的人，已經自己選過或退餐的不會被蓋掉。
- 還沒存模板之前，「新增整週」維持原本的延續上週。

模板存在 `settings/weekTemplate`，沿用 settings 的規則（伙委可寫），不需要重新部署規則。

## 角色權限（Firestore Rules 強制）

- **伙委（staff）**：帳號 email 存在於 `/staff/{email}`，可讀寫所有 collection。
- **外食訂購人（event coordinator）**：伙委在設定頁指定某個座號，效期 14 天。
  期間內可以完整管理 `events` 及其底下的 `menu`／`orders`（建立活動、編輯菜單、
  新增或修改任何人的訂單），但不能碰退餐紀錄、名冊、伙委名單。到期後規則會
  自動視為失效，不需要手動清除資料。這個角色完全在網頁內設定/移除，
  不需要進 Firebase Console。
- **同學（student）**：帳號 email 是 `座號@yourclass.local` 格式，只能寫入
  `lunch_choice/dinner_choice/orders` 底下「文件 id＝自己座號」的那一份，且該
  座號必須已經在 `/students` 名冊中（伙委存座號設定時會自動建立）。外食訂購
  的品項（menu）只有伙委／外食訂購人能新增或修改，同學只能寫自己那份訂單
  （orders），沒有辦法幫別人下單，伙委端也只能檢視座號同學的訂購狀況、無法
  代填，這是刻意設計，避免資料被覆蓋掉。
- 其他讀取（例如看當日退餐人數、活動總金額）對所有已登入使用者開放，這是
  為了讓班務資訊能互相參考；如果你想更嚴格（例如同學看不到別人退了誰），
  可以再跟我說，這需要把讀取也拆得更細。

## 部署前置作業

### 1. 確認 Firestore / Authentication 已啟用

Firebase Console → 你的專案 `betterthannanshan`：
- **Firestore Database**：建立資料庫（正式模式即可，規則等等會覆蓋）。
- **Authentication → Sign-in method**：啟用「電子郵件/密碼」。

### 2. 部署安全規則

方法 A（用 Firebase CLI，推薦）：

```bash
npm install -g firebase-tools
firebase login
# 在放這幾個檔案的資料夾下執行：
firebase deploy --only firestore:rules
```

方法 B（手動）：打開 Firebase Console → Firestore Database → 規則，把
`firestore.rules` 的內容整份貼上、發布。

### 3. 建立第一位伙委帳號

Firestore 規則設計上，沒有人能透過網頁自己把自己設成伙委（避免有人冒充），
所以第一位伙委需要手動開通：

1. 打開 `index.html`（本機打開即可測試，不用等部署），在「伙委登入」輸入你的
   Email 和自訂密碼，按「還沒有帳號？註冊新帳號」→ 會建立 Firebase Auth 帳號。
2. 到 Firebase Console → Firestore Database → 開始收集資料 → 新增集合
   `staff` → 文件 ID 填你剛剛註冊的 **Email**（例如
   `wang0919451952@gmail.com`）→ 隨便加一個欄位，例如 `name`（字串，填你的
   稱呼）→ 儲存。
3. 回到網頁重新整理，就會以伙委身份登入。

之後這位伙委可以在網頁右上角齒輪⚙️「座號設定」裡的「新增其他伙委」欄位，
直接用 email 新增其他伙委（前提是對方要先用該 email 登入過一次建立帳號）。

這是唯一一個需要手動進 Firebase Console 的步驟（第一位伙委的開通），因為
Firestore 規則設計上不允許任何人自己把自己設成伙委，避免有人冒充。這一步
你已經做過了，之後不管是新增伙委、設定座號名冊、還是指定外食訂購人，
全部都可以在網頁裡完成，不用再碰 Firebase Console。

### 4. 設定班級座號、建立名冊

伙委登入後，點右上角⚙️，填入班級總座號數、是否含「師」，按儲存。這一步會
自動把 `students/{座號}` 名冊寫進 Firestore——同學要能登入寫入自己的資料，
座號必須先出現在這份名冊裡。

同一個設定面板裡也可以指定「外食訂購人」：輸入座號、按設定，該座號的帳號
接下來 14 天內就能在網頁裡完整管理外食訂購功能（建立活動、編輯菜單、修改
任何人的訂單），時間到了規則會自動失效；也可以隨時點清單裡的 × 提前移除。

## 部署到 GitHub Pages

1. 建一個新的 GitHub repo（public 或 private 皆可，Pages 免費方案 public
   repo 較單純）。
2. 把 `index.html` 放進 repo 根目錄（或 `/docs` 資料夾，看你 Pages 設定）。
   `firestore.rules` 等檔案也可以一起放進 repo，方便之後用 CLI 更新規則，
   但它們不影響網頁本身。
3. GitHub repo → Settings → Pages → Source 選擇你放 `index.html` 的分支/
   資料夾 → 儲存，會拿到一個網址，例如：
   `https://你的帳號.github.io/repo名稱/`

### ⚠️ 重要：把 Pages 網域加進 Firebase 已授權網域

Firebase Authentication 只允許「已授權網域」呼叫登入 API，否則會出現
`auth/unauthorized-domain` 錯誤：

Firebase Console → Authentication → Settings → Authorized domains →
新增網域 → 貼上你的 GitHub Pages 網域（只要網域，不用完整路徑），例如：

```
你的帳號.github.io
```

## 已知限制 / 後續可以強化的地方

- **密碼無法在前端重設**：同學或伙委忘記密碼時，需要管理員到 Firebase
  Console → Authentication 手動重設密碼或刪除帳號讓對方重新註冊。
- 目前「讀取」對所有已登入使用者是開放的（伙委和同學都能看到彼此的退餐/
  訂購狀況），只有「寫入」被規則限制在本人資料。如果需要同學之間互相看不到，
  請再告訴我，我可以幫你把讀取規則也收緊。
