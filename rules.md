# Ian 前端生成規則

適用於依設計圖新增 iMES 頁面。先找行為最相近的範例，再比對外觀：同樣有表格，「編輯一筆主檔」、「點數量看明細」和「掃碼後更新任務」是三種不同的資料流。以下檔案連結是參考樣本的位置，不是產出程式時的 import 路徑。

## 1. 先選模組，再決定拆檔

入口先依需求範圍分流，不以檔案數判定。微調既有欄位、按鈕等局部行為時，只檢視直接相依處、修改並驗證受影響的互動，不分派子代理。新建頁面、整頁改版或跨元件串接新流程時，再依下列模組選型並執行完整流程。兩條路徑均不得放寬可寫範圍或模板規則。

| 設計圖的主要操作 | View 樣本 | 對應 API |
| --- | --- | --- |
| 查詢、分頁、新增／檢視／編輯／複製／刪除 | [nc-reason-type](references/views/nc-reason-type/index.vue) | [nc-reason-type.js](references/api/nc-reason-type.js) |
| 同類主檔、不同欄位 | [nc-real-error-code](references/views/nc-real-error-code/index.vue) | [nc-real-error-code.js](references/api/nc-real-error-code.js) |
| 刷入識別碼、選取資料列、綁定／解綁 | [link-and-unlink](references/views/link-and-unlink/index.vue) | [link-and-unlink.js](references/api/link-and-unlink.js) |
| 刷碼、啟動任務、持續更新結果 | [l11-auto-screw-driver-operation](references/views/l11-auto-screw-driver-operation/index.vue) | [auto-screw-driver-operation.js](references/api/auto-screw-driver-operation.js)，沒有 `l11-` |
| 條件查詢、點表格數量開不同明細 | [mo-material-management-report](references/views/mo-material-management-report/index.vue) | [mo-material-management-report.js](references/api/mo-material-management-report.js) |

- **檔名與職責**：模組目錄、業務元件及 API 檔案採英文 kebab-case。頁面入口固定為 `index.vue`，同層 `init.js` 以 named export 提供 `initSearchForm`、`initForm`、`tableOptions` 或業務專用的靜態 `*Options`、選擇視窗設定；字典清單依下述規則放在使用元件的 `data()`。只定義該頁用到的項目。頁面可變資料以 `copyJSON(initForm)` 等方式初始化，不直接修改共用初值。
- 每個表單都在模組的 `init.js` 匯出完整欄位初值。單一表單使用 `initForm`，不同用途可用 `initFirmwareForm` 等名稱；`search-ui` 例外，搜尋物件固定為 `searchForm`，初值固定為 `initSearchForm`。持有表單的元件在 `data()` 初始載入及每次清空時，都以 `copyJSON` 複製同一份初值。父層匯入 `initSearchForm`，以 `searchForm: copyJSON(initSearchForm)` 初始化，清空時執行 `this.searchForm = copyJSON(initSearchForm)`；搜尋子元件使用父層已初始化的資料。
- **主檔**：`index.vue` 持有查詢條件、列表、分頁、目前列及模式。`ui/search-ui.vue` 統一透過 `searchForm` prop 接收搜尋物件、以 `:model="searchForm"` 與 `v-model="searchForm.<欄位>"` 綁定並 emit `search`／`clear`，由父層查詢或重設。父層以 `:search-form="searchForm"` 傳給搜尋元件，共用同一物件、不另做副本。`dialog/main.vue` 共用一份表單處理 `new`、`view`、`edit`、`copy`；不拆成四份表單。需向後端取明細時採用下節的開窗流程，複製時清掉 `handle`。儲存成功 emit `afterSave`，父層重查；關閉 emit `update:visible`，由子元件的 `visible` watcher 重設表單及清除驗證。
- **報表**：搜尋區仍獨立，但 `searchReset` 清條件、資料與分頁，不等於主檔的清除後重查。不同明細有各自的資料來源與欄位時，才拆 `dialog/material-receipt.vue` 這類業務命名的視窗。父層依下節的開窗流程取得遠端明細，透過 `:model` 傳給對應的業務彈窗。不要為唯讀報表生成 CRUD 按鈕。
- **作業站**：兩個 WIP 樣本都是 `index.vue` 配 `init.js`。刷碼、焦點、選取列、燈號與作業結果共享同一流程時，留在頁面協調；重用現成顯示／輸入元件，不因畫面分成幾個框就拆幾個 `.vue`。有監聽、計時或輪詢時，沿用專案的清理機制，確保離頁後停止。

## 2. Template 骨架與元件選擇

- 字典清單一律在使用元件的 `data()` 回傳物件中，直接以 `dynamicFunction.getDictList(dict_type_keyword)` 初始化，例如 FDS 指定班別字典為 `z_of_shift` 時，寫 `shiftOptions: dynamicFunction.getDictList('z_of_shift')`。`dict_type_keyword` 必須使用 FDS 提供的原值；未提供時詢問缺少的字典關鍵字，不依欄位名稱猜測或套用範例值。`dynamicFunction` 的 import 依目標專案實際路徑確認，排在三組必要 import 之後。字典呼叫不放在 `init.js`、生命週期、methods 或 computed，也不改寫成 endpoint 的 `payload`／`res`／`result` 呼叫格式。
- **字典 Loading 例外**：字典初始化不適用 API Loading 規範。保留 `data()` 中直接呼叫 `dynamicFunction.getDictList(...)`，不為字典額外包裝 `showLoading()`／`hideLoading()`、loading 旗標或 `try/catch/finally`；不得為配合 API Loading 改成 `async created()`、`await` 或 `getDictListReturnPromise()`。即使既有 helper 內部會載入資料，這個例外也成立，不改動 helper 實作。每個新建 `.vue` 的三組必要 import 仍保留，包含 `hideLoading`／`showLoading`。
- 元件自己的保存、確認等 API 操作，寫在該元件的具名方法，例如 `handleSave`、`handleConfirm`：由元件匯入專用 API 模組的函式、完成必要驗證、建立 `payload`、等待 `res` 並取得 `result`。API 模組仍只封裝 `request`。不要透過 emit 或 callback prop 交由父層代呼叫保存／確認 API。成功後才依需求通知 `afterSave` 並請求關閉元件，關閉後的清空由 `visible` watcher 負責；失敗維持開窗及輸入。開窗前依 ID 查明細與 `search-ui` 觸發的列表查詢仍由父層負責。
- 業務彈窗需取遠端明細時，由父層用選取列的 ID 或 `handle` 建立 `payload`，呼叫 API 取得 `res`、`result`。成功後先將 `result` 指派給綁定 `:model` 的父層狀態、設定對應 `type`，再設 `visible = true`。查詢失敗時維持關窗。缺 URL 時沿用待串接規則。`new` 模式先將對應初值的 `copyJSON` 副本指派給 `model`，再開窗。
- 需要依 `new`／`copy`／`edit`／`view` 分類的子元件，在 `watch.visible` 的 `value === true` 分支以 `switch (this.type)` 處理：`new` 保留初值，`copy` 只寫入確認可複製的欄位，`edit`／`view` 載入 model。不要把這些分支拆成 computed 或額外旗標。`value === false` 時先用 `copyJSON(initForm)` 或對應具名初值重設表單，再於 `$nextTick` 內確認表單 ref 存在後呼叫 `clearValidate()`，例如 `this.$refs.firmwareForm`。`input-select-dialog` 沿用既有的 `modal-fetch-fun` 契約。
- **關閉時清空的唯一位置**：以 `visible` 控制開關的元件，關閉所需的表單還原、明細資料清空及驗證清除，統一放在 `watch.visible.handler(value)` 的 `value === false` 分支。關閉／取消方法只請求更新顯示狀態，例如 `this.$emit('update:visible', false)`；不得在關閉／取消／保存方法、`@close`／`@closed` 或父層重複清空。此規則不改變保持開窗時的手動清除操作；共用 `input-select-dialog` 仍保留 `modal-show.sync` 回寫 `null` 的既有契約，不另加父層清空。
- 新增彈窗使用乾淨初值；用列表資料初始化可編輯表單時用 `copyJSON(row)`，不可直接綁定原列，取消後列表應維持原值。只讀 `row.handle` 載入明細不必複製，搜尋元件仍共用父頁的 `searchForm`。
- 報表有條件顯示欄位時，在 `computed` 篩選 `init.js` 的欄位設定，不改原陣列、不複製整份表格；固定欄位不需要此步驟。
- 作業站多處要回到掃碼欄時共用 `focus()` 或 `focus(key)`，先確認 ref 存在；只有要等欄位渲染才用 `$nextTick`，不要因聚焦而一律清空輸入。

- 以安裝包 SKILL.md 的 `init.js`、`ui/search-ui.vue` 和五種操作按鈕模板為準。`el-form` 參數依下列表單規則，其他元件只使用對應模板內的參數。只有需求有列出的操作才生成。
- `input-select-dialog` 全部放在根節點內最前面。新增／刪除／修改／複製／查看若受權限或其他條件控制，`v-if` 直接寫在各自的 `el-button`。
- Vue SFC 除 import 外不在 `export default` 外宣告變數、函式等。單一主彈窗直接用 main（`<main/>`），不另取別名；標準 Vue 2 會將小寫 main 當原生元素，此時直接註冊並使用 `<Main />`，保留原有綁定。兩個以上的業務彈窗才依用途區分名稱。
- 所有 Vue 元件都不得新增 `deactivated` 或 `beforeDestroy` 生命週期鉤子。
- 每個新建 `.vue` 的 `<script>` import 區塊都先依序放入以下三組引用，包含頁面、搜尋元件、dialog 及其他子元件，即使目前尚未使用也保留。其餘 import 再依第三方套件的具名匯入、其他 Vue 單檔元件的預設匯入、專案別名路徑的具名匯入排序。新增引用時合併至既有區塊，不重複宣告。tooltip 的本地名稱一律用小寫 `tooltip`，template 使用時在 `components` 註冊。

```js
import tooltip from '@/components/tooltip/index.vue'
import {hideLoading, showLoading} from '@/const/loading'
import {copyJSON} from '@/util/util'
```

- **布局用 `el-row`／`el-col`**：頁面分區、欄位並排及按鈕列都用 `el-row` 包 `el-col`，透過 `gutter`、`span`、`justify` 控制間距、寬度與對齊，不用多層 `div` 模擬行列。例外是有明確用途的容器，例如下述單一根節點，或需要獨立捲動的區域。
- `el-col` 禁止新增 `xs`、`sm`、`lg` 屬性，包含靜態屬性與 `v-bind` 綁定。
- **選元件不限於這五個樣本**：生成前可到目標專案的 `src/components` 尋找合適元件。找到候選時，核對其 props、events、slots 與實際呼叫方式；介面符合需求就重用，不另寫一份。若無法存取該目錄，不臆造元件或 import 路徑。
- 使用 Vue 2 單檔元件及 Options API：`<template>` → `<script>` → 必要時 `<style scoped>`。`export default` 內依用途放 `components`、`props`、`data()`、`computed`、`watch`、生命週期、`methods`；不用為湊齊順序加空區塊。採兩空白縮排，JS 字串用單引號，通常不加分號。多屬性標籤逐行排列。沿用 `.sync`、`slot="label"`、`v-slot:header` 等專案語法，不改成 Vue 3 或 Element Plus。
- 每個 `.vue` 檔的頂層 `<template>` 都以單一 `<div class="execution">` 包住全部內容，適用頁面、搜尋元件、dialog 及其他子元件。
- 各 `.vue` 的 `el-form` 與 `el-table` 數量分開計算，不計入子元件檔案內的元素。**`search-ui` 例外：搜尋表單統一使用 `searchForm`，初值使用 `initSearchForm`，只有一個表單時也一樣。** 其他元件只有一個 `el-form` 時固定 `:model="form"`；兩個以上則每個都用業務前綴加 `Form` 的小駝峰名稱，例如 `searchForm`、`detailForm`。只有一個 `el-table` 時固定 `:data="tableData"`；兩個以上則每個都用業務前綴加 `TableData`，例如 `sourceTableData`、`targetTableData`。非搜尋元件的一個表單加一個表格仍用 `form` 與 `tableData`。同步對應 state／props、欄位 `v-model`、初始化／清空、watcher 與 API 讀寫；子元件 prop 改名時也同步父層綁定。此規則針對 `el-form`／`el-table`，業務 dialog 的 `model` prop 與其他 `init.js` 匯出名稱沿用各自規則。
- 列表頁在根節點內放 `<basic-container>`，依閱讀順序放搜尋區 → 操作按鈕（如有）→ `el-table` → 靠右 `el-pagination`；業務 dialog 放在容器外、同一根節點內。作業站改放操作輸入、訊息／燈號、資料與結果區，不硬套搜尋與分頁。
- 所有 `el-form` 都設定 `label-width="150px"`，其他表單屬性再按需求使用。每個有標籤的 `el-form-item` 都用 `<template slot="label">` 包住既有 `tooltip`；`:content` 綁定已確認的 `$t(...)` 語系鍵，`:require` 使用 `rules.<prop> && rules.<prop>.some(rule => rule.required)`，其中 `<prop>` 對應該欄位的 `prop`。確保元件可取得與 `el-form` 一致的 `rules` 物件，不臆造 MES 語系鍵。搜尋欄常見 `:gutter="15"`、`:span="8"`，依設計調整。
- 所有 `el-input` 的值一律透過 `v-model` 綁定。可編輯的輸入框都加上 `clearable`，包含搜尋欄、彈窗表單、清單開窗及掃碼輸入。唯讀與禁用狀態依下方專用模板處理。
- 有清單選擇視窗的輸入，在 `el-input` 內直接放 `<i slot="suffix" class="el-input__icon el-icon-copy-document" @click.stop="showDialog('ncCode')" />`，依欄位帶入開窗 key。禁止用 `el-button` 觸發清單開窗。一般文字輸入不加開窗圖示。
- 每個清單開窗各自宣告一個 `input-select-dialog`，依開窗名稱準備三件組。在 `init.js` 匯出 `xxxObj`，匯入 API 查詢函式時以 `as xxxFetchFun` 取別名，在 `data()` 回傳三者，例如 `{ ncCodeObj, ncCodeVisible: false, ncCodeFetchFun }`。該實例依序綁定 `:modal-obj="ncCodeObj"`、`:modal-show.sync="ncCodeVisible"`、`:modal-fetch-fun="ncCodeFetchFun"`。
- `init.js` 中供 `input-select-dialog` 的 `:modal-obj` 使用的 `xxxObj.tableColumn`，每個欄位物件只允許 `prop`、`label` 兩個鍵，例如 `tableColumn: [{ prop: 'ncCode', label: 'NC Code' }]`。不得加入 `width`、`minWidth` 或其他鍵。限制僅適用於 `tableColumn` 的項目，`xxxObj` 本身的其他設定依元件契約保留。
- 開窗時父層只將對應的 `xxxVisible` 設為 `true`。元件自行關閉後，`.sync` 會將父層的值更新為 `null`，下次設為 `true` 即可再次觸發 watch。父層不要在選取或關閉時手動設為 `false`。
- 多個開窗共用 `showDialog(key)` 與 `inputDialogSelected(key, row)`。兩個方法都用 `switch (key)` 分流，前者開啟指定視窗，後者回填該欄位。各實例以自己的 key 綁定事件，例如 `@inputDialogSelected="row => inputDialogSelected('ncCode', row)"`。
- `modalObj.condition` 使用後端實際的查詢參數名。父層把 API 函式傳給開窗元件，由元件呼叫。回應內層資料在分頁時包含 `records`，設定 `page: false` 時則為清單本身。
- 需要整理查詢回應時，新模板一律用 kebab-case 的 `:before-loading-fun`。即使舊模板有 `:beforeLoadingFun`，新程式碼仍使用前者。`input-select-dialog` 在 `.then(...)` 內呼叫這個 hook，既不 `await` 也不採用回傳值，因此函式須同步直接修改傳入的 `resp`。會 `await` hook 的 `pda-select-dialog` 適用它自己的呼叫方式。
- 一般 `el-table` 的 `tableOptions` 欄位在 `init.js` 描述 `{prop, label, width, minWidth}`；`input-select-dialog` 的 `tableColumn` 則依前述規則只使用 `prop`、`label`。template 用 `v-for="col in tableOptions"`、`:key="col.prop"` 產生一般欄，序號、操作鈕或可點擊的數量另用欄位／slot。常見 `border`、表頭與內容置中、長值 `show-overflow-tooltip`。
- 主畫面 `index.vue` 的新增按鈕一律使用 `{{ $t('MES00001F') }}`，按鈕上方加 `<!-- 新增 -->`，權限鍵依目標模組確認。CRUD 新增按鈕常用 `primary`、`small`，列操作用 `mini` 圓形圖示鈕。表單視窗用 `el-dialog`、`v-el-drag-dialog`、footer 按鈕，避免點遮罩或 Esc 誤關。作業站才視需求使用 `text-msg`、`traffic-signal`、`qr-code` 或 `Scanner`。生成前確認目標專案已註冊全域元件／指令，或依樣本 import 並在 `components` 註冊。
- dialog 標題一律透過 `el-dialog` 的 `:title` 綁定，例如 `:title="title"`，作為 dialog 模板的必要屬性。不要用 `span` 或自訂 `title` 插槽撰寫標題。
- 所有 `el-dialog` 都必須加上 `append-to-body` 和 `center`，作為 dialog 模板的必要屬性，設定在開窗元件內實際的 `el-dialog` 上。

### 唯讀與禁用輸入框

`el-input` 在 `readonly` 或 `disabled` 生效時保留 `v-model`，省略內建 `clearable`。若仍允許清除，使用以下 `lookup-input` 模板，透過 `suffix` 插槽提供清除圖示。禁用時將範例的 `readonly` 換成 `disabled`。狀態動態切換時，僅在可編輯狀態啟用內建清除功能，避免同時顯示兩個清除圖示。

```vue
<el-input
  class="lookup-input"
  v-model="val"
  readonly>
  <i
    slot="suffix"
    class="el-input__icon el-icon-copy-document"
    @click.stop="showDialog('val')" />
  <i
    slot="suffix"
    class="el-input__icon el-icon-circle-close"
    @click.stop="inputClear()" />
</el-input>
```

```vue
<style lang="scss">
.el-icon-copy-document,
.el-icon-circle-close {
  cursor: pointer;
}

.lookup-input:not(:hover) .el-icon-circle-close {
  display: none;
}
</style>
```

- `val` 依實際綁定欄位與開窗 key 替換。只有清單開窗才加 `el-icon-copy-document`。在 `methods` 定義 `inputClear()`，依既有清除邏輯重設對應欄位與連動的選取值。
- 自訂圖示有獨立的點擊事件。若檢視模式或權限禁止修改，須省略或隱藏會改值的操作。
- 此模板固定使用 `lookup-input` 和上方未加 `scoped` 的 SCSS，同一個元件只需寫一次。滑鼠移入欄位時才顯示清除圖示，游標樣式會套用至所有同名圖示。

### 分頁固定模板

列表需要分頁時，在表格後方完整使用以下模板，保留註解、外層 `el-row`、所有屬性及事件綁定。

```vue
<!-- 分頁 -->
<el-row
  type="flex"
  justify="end"
  style="margin-top: 12px">
  <el-pagination
    layout="total, sizes, prev, pager, next, jumper"
    :total="page.total"
    :page-sizes="[10, 20, 30, 40, 50, 100]"
    :page-size.sync="page.size"
    :current-page.sync="page.current"
    @size-change="handleSizeChange"
    @current-change="handleCurrentChange">
  </el-pagination>
</el-row>
```

在 `data()` 設定初值 `page: { current: 1, size: 20, total: 0 }`。搜尋與 `handleSizeChange` 都將 `page.current` 重設為 1，`handleCurrentChange` 換頁時保留搜尋條件。兩個分頁方法都在更新分頁狀態後呼叫 `this.getList()`。

## 3. 函式與狀態命名

**主規則（微調與完整頁面皆適用）：預設不新增布林變數。** 能由既有狀態判定就直接使用，例如已有 `type` 就直接在 template 寫 `type === 'view'`、`type === 'edit'` 等條件控制顯示、隱藏或禁用，不另存 `isView` 或用 `watch` 同步，也不為這些 type 比較建立 computed。父層傳入資料時，子元件在 `watch.visible` 內用 `switch (this.type)` 分類 `new`／`copy`／`edit`／`view` 行為。只有可獨立變化的狀態（如同一模式內可開關的彈窗）或權限／元件模板要求，才保留對應旗標；不替它再取布林別名，也不硬把不同狀態合併。loading 可用於顯示進度。禁止新增或改用任何旗標防止 API 重複呼叫，包括新增以既有 loading 旗標提前返回或停用送出按鈕的行為。修改既有程式時，不得僅為套用此規則而移除原有防護；依下節「禁止過度防禦性程式碼」保留既有機制，除非使用者明確要求移除。

完整 CRUD 頁面的方法優先按「操作事件 → 查詢／明細 → 分頁與輔助方法」排列。單一按鈕的短流程可留在同一個 handler，不為分層多包一層，也不為微調重排原檔。

| 責任 | 命名與呼叫方式 |
| --- | --- |
| UI 事件入口 | camelCase，優先 `handle` + 動作，如 `handleSearch`、`handleSave`、`handleDel`、`handleSelectionChange`。多個按鈕只是切換同一視窗時才共用 `handleClick(type, row)`。 |
| 讀取與更新 | 列表方法固定宣告為 `async getList()`，呼叫時不傳參數。搜尋或換頁時先更新元件狀態，再呼叫 `this.getList()`。方法內展開實際的搜尋物件並帶入 `this.page.current`、`this.page.size` 組成 `payload`：查詢來自 `search-ui` 時用 `this.searchForm`，即使父層另有其他用途的表單也一樣；查詢使用頁面本身的單一 `el-form` 時才用 `this.form`；多表單用對應具名狀態。呼叫 `fetchList(payload)` 後，從 `res?.data?.data` 取 `records` 更新單表格的 `tableData` 或多表格的對應 `xxxTableData`，並以回傳的 `current`、`size`、`total` 整體更新 `this.page`。站點可用 `loadRackInfo`、`loadTask` 說明載入對象，不把資料取得藏在樣式函式內。 |
| UI 輔助與布林 | `showDialog`、`closeDialog`、`clearSelection`、`dataFormatter`；判斷用 `isRowSelectable`、`isAllCpnCompleted`。`search-ui` 使用固定的 `searchForm`／`initSearchForm`；其他表單與所有表格資料依各 `.vue` 內同類元件數量命名。顯示狀態用 `customerVisible`、`tableLoading` 等。衍生狀態用 `computed`，有副作用的開窗載入才用 `watch`。 |
| 跨元件介面 | 對外發送事件時，template 綁定具名方法，例如 `@click="handleSearch"`，在 `methods` 的 `handleSearch()` 內呼叫 `this.$emit('search')`。保留事件名稱與參數，父層監聽對應的事件，例如 CRUD 的 `clear` 或報表的 `searchReset`。樣本同時出現 `SearchUI`、`searchUi`；新頁在同一模組內統一即可，不複製 `dailogVisible` 一類拼字錯誤。 |

## 4. 卡控：哪些在呼叫 API 之前做？

**判準：只靠當前畫面即可確定、而且需求已明示的輸入或互動條件，才在前端擋。需要查資料、可能被其他人改變、或決定操作是否獲准的條件，以後端結果為準。**

| 情境 | 前端行為 | 留給後端 |
| --- | --- | --- |
| 必填、長度、格式 | 在 `el-form` 宣告 `rules`，欄位對應 `prop`，`handleSave` 先 `$refs.form.validate`，有效才送出。僅對有規格的欄位做大寫轉換、`maxlength`。 | 驗證收到的 payload、唯一性、參照資料有效性。 |
| 搜尋條件連動 | 報表樣本只啟用選中的 Line／Operation 欄；搜尋前檢查至少一個條件、需要的起迄日期是否齊全。這是該報表的條件，不套到所有查詢。 | 資料範圍、查詢權限、實際結果。 |
| 唯讀、按鈕與刪除 | `view` 停用表單、不顯示儲存且不開選擇窗；依既有 `permissions` 決定按鈕是否顯示；刪除先 `$confirm`，取消不送出。 | 每次異動重新授權；是否可刪、是否已被引用，不以隱藏按鈕代替。 |
| 刷碼或流程按鈕 | 依需求檢查空值及選取列，例如 `handleStart` 缺 CSN／Tool ID 即 `return this.msg(...)`。可用已載入的工具選項、CPN 清單提早提示選錯。 | 現場設備是否仍可用、能否建立／提交任務、綁定衝突及最終狀態。不要從畫面快照自行宣告成功。 |

每個 `try` 都必須有 `catch`，即使已有 `finally` 也一樣。一般 API 錯誤由共用 Axios 處理，`catch (error) {}` 留空即可。只有頁面或元件需要復原狀態或補充必要操作指引時，才在 `catch` 內加入處理。`getList()` 在 `try` 開頭呼叫 `showLoading()`，並在 `finally` 呼叫 `hideLoading()`。明細表若使用 `v-loading="tableLoading"`，也在 `finally` 解除 loading。成功通知、更新畫面與自動關窗只能放在 `await` 成功之後的成功分支，不放在 `finally` 或吞掉錯誤後仍會執行的位置；關窗清空統一由 `visible` watcher 的 false 分支處理。失敗時維持開窗並保留表單輸入。

上述 API Loading 規範適用直接呼叫 endpoint 的流程；字典初始化優先遵守「字典 Loading 例外」，不因本節要求而補上 loading 或非同步載入包裝。

### 禁止過度防禦性程式碼

- 禁止使用 Vue 私有屬性 `this._isDestroyed`、`this._isBeingDestroyed` 進行任何狀態判斷。
- 禁止自行建立 `isCurrentForm()`、`isAlive`、`isUnmounted` 等具有相同防護用途的方法或變數。
- 禁止為了防止非同步請求回應而額外建立 `beforeDestroy`、`destroyed` 或表單物件引用比對。
- 禁止在每次 `await` 後重複加入 `this.visible` 判斷。
- 方法入口僅保留必要的業務條件、防重複提交及 `$refs` 檢查。此規範不授權新增或改用 flag 防止 API 重複執行，仍遵守前節旗標規則。
- 不得以其他寫法變相實作上述禁止的防護機制，包含以請求物件引用比對忽略非同步回應。
- 若確實發現非同步操作存在風險，先告知使用者原因及情境，經使用者明確同意後才可加入額外防護。
- 修改既有程式時，不得擅自移除原有防護機制，除非使用者明確要求。既有監聽、計時或輪詢的資源清理也應保留。

## 5. Style 與註解

- 按鈕權限採 skill 的 `created()` 模板：在 `data()` 宣告同名欄位並預設為 `false`，透過 `mapGetters(['permissions'])` 取得權限，在既有 `created()` 逐項指定，如 `this.z_nc_reason_type_add = this.permissions['z_nc_reason_type_add']`。`el-button` 直接以同名欄位作為 `v-if`；鍵名依目標模組確認。
- 所有 i18n 使用處均加繁體中文註解，不限於不直觀的鍵。template 在元素前加 HTML 註解；JS、`init.js` 在使用處或設定列旁加 `//` 說明實際文案。動態鍵在呼叫處註明用途，在鍵值定義處逐項註明中文意義。
- 生成或編輯程式碼時，不使用 `$te(key)`。主畫面 `index.vue` 新增按鈕固定使用 `MES00001F`，若語系缺漏或含義不符，回報問題並保留指定鍵，不自行替換或修改語系檔。其他文案先確認目標專案的語系鍵及其含義，再使用 `$t(key)`。

- template 根節點固定使用必要的 `execution` class。其他樣式預設不新增自訂 class，優先用元件屬性或適用的既有樣式，不用 inline style 規避限制。除上述 `lookup-input` 模板外，若設計需求確實無法滿足，新增的自訂 class（含 `:class` 與表格 callback 回傳值）一律用小駝峰，如 `resultViewport`，並限制於 scoped style。保留既有及框架 class 原名。交付前逐一核對新增 class 的必要性與命名。

- 先用 Element 元件的 `size`、`type`、`gutter`、`span`、`align` 類排版能力。單點寬度、邊距、對齊可用 inline style（如 `style="text-align: right"`）。除 `lookup-input` 專用 SCSS 外，重複或多層樣式留在該元件的 `<style lang="scss" scoped>`；簡單連結外觀用 `<style scoped>` 即可，不需樣式就省略。不要為還原單頁改全域樣式。
- 搜尋區 `.custInput` 用於收緊表單間距；作業站 `.wrapper`、`.scroll` 處理容器與捲動；報表的可點數量以粗體、藍色、底線辨識。動態表格狀態用 `statusCellStyle` 等 callback；不要把個別頁的固定高度、負 margin 或 `!important` 當成全站預設。
- Template 在區塊或意義不明的欄位前加短註解，如 `<!-- 搜尋欄位 -->`、`<!-- 主表格 -->`、`<!-- Reason Type -->`。JS 用 `//`：可用 `// API`、`// TOOL` 分組，例外流程註明原因（如 `// 複製時清空handle`）。`init.js` 中語系鍵不直觀時，欄位行末補 `// 扭力` 等業務名稱。API 函式前用一行中文說明動作，必要時附英文術語；不逐行翻譯程式。

## 6. API 檔案的邊界與命名

- 命名規則僅適用於新檔。舊 API 檔保留路徑、檔名、匯出名稱及呼叫簽名，以免破壞既有引用。新增或修改的 endpoint 只能用下列版型，不因舊檔命名而改用其他寫法。
- 缺 URL 時取消自動載入，手動操作在實際負責的頁面或元件方法先寫 `return // IAN TO DO：待 API URL 確認後串接`，不進入 loading 或成功流程；不為此新增 `el-alert`、訊息或停用按鈕。

**強制版型**：除了 `@/router/axios` 的 `request` 與必要時從 `@/api/prefix` 匯入的服務前綴，不得引用任何其他程式。檔案只放這些 import、註解與各 endpoint 的具名函式；每個函式只有一行為：直接 `return request({...})`。不得新增 helper、驗證、快取或錯誤處理。僅為相容既有單值呼叫，可在原匯出的 request 參數欄位將單值轉回 HTTP 契約需要的格式，其餘情況不加入條件或資料轉換。缺 URL 的函式仍遵照同一版型，頁面暫不匯入或呼叫，包含自動載入流程。

- **未提供 API URL 時仍建立 API 檔與函式骨架**。依已知操作建立對應的 named export，保留 request 設定；每個缺 URL 的函式在設定中寫 `url: '', // IAN TO DO`。不要猜路由、套用樣本 URL 或用服務前綴包空字串。URL 補齊前不對空路徑發送請求；HTTP method 與參數位置也只採用已確認的契約。

API 檔只負責傳輸：從 `@/router/axios` 匯入 `request`，從 `@/api/prefix` 匯入服務前綴。新 endpoint 的 `export function` 接收物件並直接回傳 request；loading、成功提示、表單重設和結果呈現都留給呼叫端。以下是主檔樣本的真實查詢，不是可套用到任何模組的路由公式：

```js
import request from '@/router/axios'
import {iep} from '@/api/prefix'

// 查詢
export function fetchList(params) {
  return request({
    url: iep('/z/nc/reason/type/page'),
    method: 'get',
    params
  })
}
```

- 主檔 CRUD 使用 `fetchList(params)`、`getById(params)`、`saveObj(data)`、`delObj(params)`。此樣本的明細與刪除以 `{ handle: row.handle }` 為 payload，GET／DELETE 使用 `params`，儲存 POST 使用 `data`。若既有 `delObj` 接受單值 `handle`，保留同一匯出，讓 `delObj(input)` 在 request 內使用 `params: input !== null && typeof input === 'object' ? input : { handle: input }`。新呼叫傳入物件，舊呼叫仍可傳單值，兩者送出的 HTTP 格式一致。
- 報表用 `rpt`，主查詢 `fetchList(query)`，明細如 `getMaterialReceipt(query)`，選擇窗如 `moFetch(query)`；以 `params: query` 送出。主檔與兩個 WIP 樣本用 `iep`。前綴不等於 view 所在的 `prd`／`wip` 分類。
- 作業站用業務動詞，如 `link(data)`、`unlink(data)`、`startScrewTask(data)`、`getScrewTaskResult(params)`。**方法與參數位置依契約**：讀取 Rack 的 `getRackInfo` 是 POST + `data`，`clearScrewTask` 是 PUT + `params`。不能從 `get` 字首或按鈕文案猜 HTTP method。
- View 透過目標專案 `@/api/mes/...` 路徑匯入。API 檔通常與模組同名，以實際 import 為準。每處直接呼叫 API endpoint 的程式都依序明列以下三個宣告，將範例函式名換為實際匯出。即使只有一個欄位也要組成物件，無參數時使用 `const payload = {}`。儲存、刪除與無回應內容的操作同樣保留 `res`、`result` 兩行。只有需要顯示或使用回應時，才依契約讀取 `result` 的欄位；字典 helper 的 `data()` 初始化依字典規則。

```js
const payload = { handle: row.handle }
const res = await apiFunction(payload)
const result = res?.data?.data
```

## 7. 收到設計圖時的交付檢查

1. 列出畫面區塊、欄位、按鈕、開窗與操作順序，為每個區塊選一個上表中的參考來源。沒有畫出的功能不要因樣本有就新增。
2. 分清「圖上已知」與「待確認」：顯示名稱不等於 payload key；必填、權限鍵、endpoint、回傳結構、語系鍵與狀態轉移以現有契約或需求為準。查不到便列出要確認的具體問題，不自創後端行為或用假成功代替串接。
3. 核對父子 props／events、`init.js` 欄位與各 API 呼叫的 `payload`、`res`、`result`。確認保存／確認 API 由操作所屬元件呼叫，成功後才發送完成事件或自動關窗，失敗不得觸發這些行為；關窗清空僅在 `watch.visible.handler(value)` 的 `value === false` 分支，其他方法／事件及父層無重複清空。父層仍負責開窗前查明細及列表查詢。逐項試走適用流程：搜尋回第一頁、檢視不能寫、複製不帶原識別碼、取消不送出、失敗解除 loading、關窗再開沒有舊資料。作業站另確認掃碼業務檢核與離頁清理。
4. 對照待確認的 API 清單，確認每個缺 URL 的操作已有函式骨架、空白 URL 與 `IAN TO DO` 註解；交付時列為待串接，不列為已通過連線測試。
5. 比對修改前後，確認未新增禁止的非同步防護或防 API 重複執行旗標；不得為通過檢查而擅自移除既有防護。確有非同步風險時，先說明原因及情境，取得使用者明確同意後才加入額外防護。
6. 核對 `init.js` 中每個供 `input-select-dialog :modal-obj` 使用的 `xxxObj.tableColumn`，項目均只有 `prop`、`label`，不含 `width`、`minWidth` 或其他鍵。
7. 有分頁的列表須核對整段分頁固定模板，並確認調整每頁筆數時回到第一頁，換頁時保留搜尋條件。
8. 核對主畫面 `index.vue` 新增按鈕使用 `$t('MES00001F')`。確認可編輯輸入框有 `clearable`，唯讀或禁用時僅保留允許的圖示操作，依需求驗證滑鼠移入、開窗與清除行為，檢視模式不得改值。
