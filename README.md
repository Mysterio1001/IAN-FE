# ian-fe｜Ian 前端開發 Skill

**版本：1.7.0**

將設計圖或需求轉成符合 Ian 慣例的 iMES 前端程式碼，適用於使用 Vue 2 與 Element UI 的目標專案。安裝只需一個 `SKILL.md`，不需要參考專案的業務程式碼。

## 讓 agent 幫你安裝

先用 coding agent 開啟**要開發的目標專案**，將本 skill 的 `SKILL.md` 附給它（或提供它可讀取的來源路徑），然後貼上這段：

```text
請將我提供的 ian-fe skill 安裝到目前專案，
```

## 如何叫用

| 工具 | 在目標專案的對話中輸入 |
| --- | --- |
| Codex | `$ian-fe 依照附圖建立唯讀查詢頁，API URL 尚未提供。` |
| Claude Code | `/ian-fe 依照附圖建立唯讀查詢頁，API URL 尚未提供。` |
| Cline | `請使用 ian-fe skill，依照附圖建立唯讀查詢頁，API URL 尚未提供。` |

若目前對話未發現新 skill，先在同一專案開新對話。

直接描述需求，不必指定模式。調整既有按鈕或欄位等「微調」只驗證受影響的行為；新建頁面、整頁改版或跨元件串接新流程，則走「新建或編輯完整頁面」流程。兩者遵守相同的寫入範圍與模板規則。

## 版本更新歷史

### 1.7.0

- 主畫面 `index.vue` 的新增按鈕一律使用 `$t('MES00001F')`。
- `el-input` 在 `readonly` 或 `disabled` 生效時保留 `v-model`，省略內建 `clearable`。允許清除時，使用 `lookup-input` 和滑鼠移入才顯示的 `suffix` 清除圖示，點擊後呼叫 `inputClear()`。可編輯輸入框仍須加上 `clearable`。
- 列表分頁統一使用靠右、上方間距 `12px` 的 `el-pagination` 固定模板。每頁筆數選項為 `10、20、30、40、50、100`，調整筆數與換頁分別綁定 `handleSizeChange`、`handleCurrentChange`。

### 1.6.1

- `input-select-dialog` 的 `:modal-obj` 在 `init.js` 定義時，`tableColumn` 每個項目只允許 `prop`、`label`，不得加入 `width`、`minWidth` 或其他鍵；一般 `el-table` 的 `tableOptions` 維持原規則。
- 新增禁止過度防禦性程式碼規範：不新增 Vue 私有狀態判斷、存活旗標、非同步回應引用比對或每次 `await` 後的 `visible` 檢查；實際風險須先說明並取得同意，既有防護未經明確要求不得移除。同步修正開窗範例，沿用禁止新增防 API 重複執行 flag 的規則。
- 將 1.6.0 期間累積的規則調整整合為 1.6.1 安裝包，包含元件內保存／確認 API、依 `type` 分流及 `visible === false` 時統一清空。
- 收錄字典於 `data()` 使用 `dynamicFunction.getDictList(...)`、字典不適用 API Loading 規範，以及 `searchForm`／`initSearchForm`、表單與表格命名、必要 import 和元件模板規則。保留 1.6.0 與先前版本的更新紀錄及安裝包。

### 1.6.0

- 元件關閉時的清空統一放在 `watch.visible.handler(value)` 的 `value === false` 分支，包含還原表單初值、清空明細及清除驗證；關閉／取消／保存方法、`@close`／`@closed` 與父層不重複清空。
- 字典清單統一在元件 `data()` 使用 `dynamicFunction.getDictList(dict_type_keyword)` 初始化，關鍵字以 FDS 提供的值為準，例如 `shiftOptions: dynamicFunction.getDictList('z_of_shift')`。字典不適用 API Loading 規範，不額外加 loading 包裝，也不為此改用 `async created()`、`await` 或 `getDictListReturnPromise()`。
- 元件的保存、確認等 API 由該元件自己呼叫，成功後才通知父層更新並關窗，再由 `visible` watcher 清空；失敗保留開窗與輸入。開窗前查明細及搜尋列表仍由父層負責。
- 需要依 `new`、`copy`、`edit`、`view` 分類的元件，template 直接使用 `type === ...` 控制顯示、隱藏或禁用，不另建 computed；父層資料由子元件 `watch.visible` 內以 `switch (this.type)` 載入，關窗時重設初值並清除驗證。
- `search-ui` 的搜尋物件與 prop 統一使用 `searchForm`，對應初值統一為 `initSearchForm`，即使只有一個 `el-form` 也適用。父層以 `copyJSON(initSearchForm)` 初始化／清空，透過 `:search-form="searchForm"` 傳入；搜尋元件範例已同步。
- 各 `.vue` 分別計算表單與表格數量：除 `search-ui` 外，單一 `el-form` 使用 `:model="form"`；單一 `el-table` 使用 `:data="tableData"`。同類兩個以上時，分別使用業務前綴加 `Form`／`TableData`，例如 `searchForm`、`detailForm` 與 `sourceTableData`、`targetTableData`；`search-ui` 的搜尋表單優先依上述固定命名。
- 每個新建 `.vue` 的 import 區塊固定先依序引用 `tooltip`（`@/components/tooltip/index.vue`）、`hideLoading`／`showLoading`（`@/const/loading`）、`copyJSON`（`@/util/util`），其餘引用再依既有分類排序；搜尋元件範例同步更新。
- 每個表單在 `init.js` 匯出 `initForm` 或 `initFirmwareForm` 等具名初值，初始載入與清空時都以 `copyJSON` 複製。需要依操作類型處理的 dialog，在 `visible` 為 `true` 時於 watcher 內以 `switch (this.type)` 分類載入，為 `false` 時還原初值，再於 `$nextTick` 確認表單 ref 存在後清除驗證。
- `el-dialog` 標準模板加入 `center` 必要屬性。
- 所有 `el-input` 的值一律使用 `v-model` 綁定。
- 每個 `.vue` 的 template 最外層統一為 `<div class="execution">`，包含頁面、搜尋元件、dialog 與其他子元件。
- 所有 `el-form` 固定設定 `label-width="150px"`。每個有標籤的 `el-form-item` 改用 `<template slot="label">` 和 `tooltip`，透過已確認的 `$t(...)` 語系鍵顯示文案，並依該欄位的 `rules` 判斷必填狀態。

### 1.5.2

- 生成或編輯程式碼時，不使用 `$te(key)`。確認目標專案的語系鍵及含義後使用 `$t(key)`。

### 1.5.1

- 所有 `el-dialog` 都必須加上 `append-to-body`。
- dialog 標題統一使用 `el-dialog` 的 `:title` 綁定，例如 `:title="title"`，不使用 `span` 或自訂 `title` 插槽。
- 所有 `el-input` 都必須加上 `clearable`，包含搜尋欄、彈窗表單、清單開窗及掃碼輸入。已同步更新輸入範例。
- 列表方法固定宣告為 `async getList()`，所有呼叫都不傳參數。搜尋或換頁時先更新元件狀態，再呼叫 `this.getList()`。方法內依搜尋與分頁狀態組成 `payload`，呼叫 `fetchList(payload)`。
- 使用 `try` 時一律保留 `catch`，即使有 `finally` 也一樣。一般 API 錯誤由共用 Axios 處理，`catch (error) {}` 可留空。只有頁面需要額外處理時才在其中加上邏輯。

### 1.5.0

- 需要依 ID 或 `handle` 查明細的開窗，由父層呼叫 API。查詢成功後，先將 `result` 指派給 `:model` 綁定的資料，再將 `visible` 設為 `true`。子元件在 `watch.visible` 收到 `true` 時，才從 `this.model` 填入表單或明細表。查詢失敗時維持關窗。

### 1.4.0

- 頁面與元件每次直接呼叫 API，都先建立物件 `const payload = {...}`，再寫 `const res = await apiFunction(payload)` 與 `const result = res?.data?.data`。查詢、儲存、刪除與作業站操作都適用。無參數時使用空物件，無回傳內容時仍保留 `result` 宣告。
- loading 僅用於顯示進度。按鈕與掃碼操作不再以請求中的旗標提前返回或停用輸入來阻擋重複呼叫 API。

### 1.3.0

- 生成頁面與子元件時，不建立 `deactivated` 或 `beforeDestroy` 生命週期鉤子。
- 分頁 `getList()` 以搜尋條件、當前頁碼和每頁筆數呼叫 `fetchList(payload)`，從 `res?.data?.data` 取得 `records`、`current`、`size`、`total`，更新列表與分頁。此方法在 `try` 開始時呼叫 `showLoading()`，保留空的 `catch (error)`，在 `finally` 呼叫 `hideLoading()`。
- template 觸發元件事件時，綁定 `methods` 中的具名方法，由該方法呼叫 `this.$emit`。搜尋與清除按鈕的範例已同步更新。

### 1.2.3

- Axios 請求失敗時由系統顯示錯誤。頁面只在需要個別復原處理或補充必要訊息時才加 `catch`；若只需解除 loading，使用 `try/finally`。

### 1.2.2

- `el-form` 依需要使用 `ref`、`:model`、`:rules`、`:disabled`、`label-position="top"`、`hide-required-asterisk`、`@submit.native.prevent`。只有表單有明確需求時才加入其他參數。
- 每個 `input-select-dialog` 各自使用 `xxxObj`（定義在 `init.js`）、`xxxVisible: false`、`xxxFetchFun`（匯入 API 時取別名），三者都放入 `data()`。多個開窗共用 `showDialog(key)` 和 `inputDialogSelected(key, row)`，兩個方法都用 `switch` 分流。父層開窗只設 `true`，元件關窗時透過 `.sync` 回寫 `null`。
- `modalObj.condition` 對應後端查詢參數名。分頁取 `res.data.data.records`，`page: false` 取 `res.data.data`。若需調整回應，使用 `:before-loading-fun` 綁定同步函式，直接修改傳入的 `resp`。
- 清單開窗統一在 `el-input` 的 `suffix` 插槽使用 `<i>` 圖示，class 固定為 `el-input__icon el-icon-copy-document`，以 `@click.stop` 呼叫開窗方法。
- import 由上到下依序為第三方套件的具名匯入、Vue 單檔元件的預設匯入、專案別名路徑的具名匯入。匯入 tooltip 元件時統一命名為 `tooltip`。
- `el-col` 不加入 `xs`、`sm`、`lg` 屬性，包含 `v-bind` 綁定寫法。
- 新建頁面可直接用 FDS 檔名決定路徑。例如 `WY-MES-FDS-WIP12-02-Link & Unlink-V1.13.docx` 對應到 `src/views/mes/wip/custom/link-and-unlink/` 下的 `index.vue`、`init.js`，以及 `src/api/mes/wip/link-and-unlink.js`。

### 1.2.1

- 微調與完整頁面皆預設不新增布林變數：優先使用既有模式與狀態，不另存可推導的旗標；僅保留獨立狀態或模板要求的旗標。

- 彈窗可編輯表單與列表列資料隔離；取消不影響列表。補充完整 CRUD 的方法排列偏好、報表動態欄位及作業站掃碼焦點慣例，微調流程不變。

- 新增權限模板：在 `created()` 從 `permissions` 讀取對應權限，按鈕的 `v-if` 直接使用同名欄位。
- 每處 i18n 用法都要就近加繁體中文註解，包含模板、腳本與 `init.js` 的語系鍵。

### 1.2.0

- 入口依需求分流：微調不啟動子代理或整頁檢查；新建與整頁編輯保留完整規劃及整合驗證。
- 新增 `init.js`、`ui/search-ui.vue` 與五種主檔操作按鈕模板。按鈕權限直接寫在 `el-button`；元件不增加模板外的參數。
- 選擇窗一律排在根節點最前；單一主彈窗直接引用 main，不另取業務別名。Vue 單檔元件除 import 外不在 `export default` 外宣告函式或變數。
- 保留既有 API 檔名與匯出介面，新增或修改的 API 一律依固定模板。缺 URL 的操作在頁面方法以註解與 `return` 暫停，不加提示元件。

### 1.1.0

- 新增可寫入檔案白名單：主代理、子代理與驗證修正皆限於本次頁面模組及專用 API；修改 Axios 等共用程式須先取得明確授權。
- 統一 API 函式版型：僅引用 `request` 與必要的服務前綴，直接 `return request({...})`。缺 URL 時保留 `// IAN TO DO`，由頁面暫不呼叫。
- 加入去識別化的主檔、報表與作業站布局範例。預設不新增自訂 class；必要時使用小駝峰，如 `resultViewport`。

### 1.0.0

- 首版提供 Ian 風格的 Vue 2／Element UI 前端生成規則、六步開發流程與單檔 skill 安裝包。

本 skill 僅供昊聲訊息技術有限公司內部使用。如需回報問題，請寄信至 <wuguanru@semi-tech.com>。

**作者：Ian Wu**
