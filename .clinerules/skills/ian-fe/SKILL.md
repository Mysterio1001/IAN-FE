---
name: ian-fe
description: Generate or modify Ian-style iMES Vue 2 and Element UI pages from design images, wireframes, or requirements. Use for CRUD screens, drill-down reports, scanner workstations, and their frontend API modules.
---

# Ian frontend development

**Version: 1.7.0**

**Author: Ian Wu**

For internal use only by FOREVERWIN INFORMATION TECHNOLOGY CO., LTD. To report an issue, email <wuguanru@semi-tech.com>.

Use the rules below as the implementation brief. Work in the user's target project. Do not introduce a new UI framework or copy example modules into the output. Communicate plans, issues, and delivery in Traditional Chinese unless the user requests another language.

## Entry: route by the requested outcome

Choose one path from the user's request. Editing an existing page does not automatically mean a minor adjustment; file count alone does not determine the path.

- **微調 (minor adjustment):** A bounded change to existing behavior or presentation, e.g. move a permission condition onto its button or adjust one search label. Note the target paths in one sentence, inspect the affected code and its direct dependencies, then make the smallest change. Work locally without delegation or the six-step workflow. Review the diff against the baseline, check the affected interaction and report the result. Skip unrelated templates and page-wide checks.
- **新建或編輯完整頁面 (full page):** A new page, a page-wide redesign, or a change that requires coordinating a new flow across search, table, dialog and/or API contracts. Follow the full workflow below, even on an existing page. If inspection shows a minor request needs this coordination, switch paths and explain why; switching never expands write permission.

Both paths must follow the write scope and all template, component and API rules applicable to the change. If the intended outcome is unclear and the choice would materially change the work, ask one focused question; otherwise proceed without asking the user to select a mode.

**Core rule for both paths: default to no new boolean flag.** Use the existing source of truth: if `type` already selects `new`, `edit`, `copy` or `view`, write display, visibility and disabled conditions directly, such as `type === 'edit'` or `type === 'view'`, rather than maintaining `isView`, `isEdit`, etc. Do not create a `computed` property for a condition controlled by `type`, even when it appears in more than one template location. Never use watchers to synchronize a redundant flag.

Keep a mutable flag only for independent UI state (e.g. dialog visibility) or when required by a permission/component template. Keep independent states separate and avoid aliases. Loading state may display progress. Never introduce or repurpose a flag to prevent repeated API calls, whether by returning early from a handler or disabling a button or scanner input while a request is pending. When editing existing code, do not remove existing safeguards merely to conform to this rule; preserve them unless the user explicitly requests removal, as described in "No excessive defensive code" below.

## Write scope: applies to every step and every agent

- Before writing, record the workspace baseline (staged, unstaged and untracked changes). In the plan, list the exact paths to create or edit. By default, only the requested page module's needed files and its dedicated API file are eligible. Honor any narrower user limit. A plan or delegation cannot grant permission beyond the user's scope.
- Everything else is read-only unless the user explicitly authorizes a specific expansion. This includes the shared Axios wrapper and interceptors, shared components, other business modules, global routes, permissions, i18n, styles, dependencies and build configuration. Importing or inspecting a file is not permission to change it. For a missing URL, leave the operation unwired in the view; do not change Axios.
- Give each worker only its assigned subset of the allowlist, including on repair. Apply the boundary to creates, edits, deletions and renames, including indirect writes from generators, formatters and `lint --fix`. Use non-writing checks when a command's changes cannot be confined.
- If a fix needs an out-of-scope change, leave that file untouched, finish independent in-scope work and report the blocked behavior, file and reason. Only explicit user authorization can expand the list. Do not duplicate shared infrastructure inside the module to bypass this rule.

## Full-page execution workflow

1. **Receive requirements.** Identify the target page, new vs. existing behavior, and the requested controls, actions, dialogs and API contracts. For each action trace input → local guard → request, if any → success and failure UI. Do not infer editability, permissions, persistence or payload keys from a screenshot alone.
2. **Read rules.** Apply the implementation rules below. For an edit, inspect the actual page and its imports first. If an interface or convention needs evidence, inspect a behaviorally similar module in the target project. Check `src/components` for suitable controls; verify props, events, slots, registration and actual usage before reuse. Do not invent import paths if source is unavailable.
3. **Plan.** Produce a short file-level plan: page type, file owners, shared field names, props/events, API exports, pending contracts and acceptance checks. Separate confirmed behavior from assumptions. Continue directly to implementation without asking for plan approval. If part of a contract is unknown, isolate that part and implement the known scope.
4. **Generate with subagents.** Give each worker these rules, its files, the relevant design constraints, agreed interfaces and acceptance checks. Use one worker for a small page; parallelize only disjoint file ownership (e.g. API vs. search UI vs. dialog). Assign one owner to page integration. If the host cannot launch subagents, execute the same assignments locally; never claim delegation that did not occur. No approval gate between planning, generation and verification.
5. **Verify and repair.** The lead reviews the integrated changes against the design, the rules and the checks below. Run applicable existing target-project checks. On an implementation failure, send the responsible worker the file, violated rule, evidence and expected result; return to step 4, then recheck the fix and affected integrations. If an external dependency or unavailable environment blocks verification, record that limitation rather than cycling or claiming success.
6. **Deliver.** Report changed files, implemented interactions, checks actually run and their results. List pending endpoints, unresolved requirements and untested flows separately. A correctly guarded missing URL is pending integration, not a failed implementation or a successful live test.

## Choose the file structure by behavior

For a new page with an FDS filename such as `WY-MES-FDS-WIP12-02-Link & Unlink-V1.13.docx`, derive the target paths from the filename alone:

- After `-MES-FDS-`, take the leading letters of the module code and lowercase them (`WIP12-02` → `wip`). Take the full feature name between the code and the trailing version, expand `&` to the word `and`, and convert to English kebab-case (`Link & Unlink` → `link-and-unlink`).
- Place `index.vue` and `init.js` in `src/views/mes/<module>/custom/<feature>/`. Place the dedicated API file at `src/api/mes/<module>/<feature>.js`. If the filename leaves the module or feature unclear, ask for the missing name.
- When the user specifies filename-only input, keep the document closed. The filename supplies paths only. Derive controls, actions and API contracts from separately supplied requirements.

Use English kebab-case for module directories, business component files and API filenames. Use `index.vue` for the page and `init.js` for named exports of defaults, column definitions and picker settings: `initSearchForm`, `initForm`, `tableOptions`, static domain-specific `*Options`. Dictionary lists are initialized in the consuming component's `data()` as described below. Initialize mutable state with the project's `copyJSON` helper or confirmed equivalent; do not mutate shared defaults.

For every form, export its complete default field values from the module's `init.js`. Use `initForm` for a single form or a purpose-specific name such as `initFirmwareForm` for distinct forms. Initialize the owning component's form in `data()` with `copyJSON` of those defaults and use a fresh copy of the same object whenever clearing the form. For `search-ui`, always name the search object `searchForm` and its defaults `initSearchForm`. A child that receives a shared search form uses the parent's initialized state.

- **CRUD master data:** `index.vue` owns search conditions, table rows, pagination, selected record and mode. `ui/search-ui.vue` receives the shared search object through its `searchForm` prop, binds the search fields and emits `search` and `clear`; the parent resets or queries. Use one `dialog/main.vue` for requested `new`, `view`, `edit`, `copy` modes. Get persisted details by `handle` when that is the contract; clear the original handle when copying. The dialog calls its own save or confirm API from its methods. Only after success does it emit `afterSave` for the parent to refresh and perform the required closing behavior. On close emit `update:visible`; the child's `visible` watcher restores defaults and clears validation on `$nextTick` after checking the form ref.
- **Read-only report:** Keep search separate. A report `searchReset` can clear conditions, results and page without querying again. Use a business-named dialog per distinct detail source/column set, not per clickable cell. For API-backed detail, the parent uses the clicked row to fetch the data and passes the result to the dialog as `model`. Clear local detail in the child's `watch.visible.handler(value)` when `value === false`. Do not add CRUD controls to a read-only report.
- **Workstation:** Keep scanning, focus, row selection, messages, signals and task progression coordinated by the page. Reuse existing display/input controls; do not split every visual box into a component or add list pagination by default. Use the project's existing cleanup mechanism to stop polling/timers and remove listeners when leaving the page.

## Vue template, layout and style

Every newly created `.vue` file must begin its `<script>` import block with these three imports, in this exact order. Apply this to pages, search components, dialogs and other child components, even when a base import is not yet used:

```js
import tooltip from '@/components/tooltip/index.vue'
import {hideLoading, showLoading} from '@/const/loading'
import {copyJSON} from '@/util/util'
```

Place any additional imports after this required block, grouped as named imports from third-party packages, default imports of other Vue SFCs, then named imports from project aliases such as `@/`. Keep the lowercase local name `tooltip` and register it in `components` when the template uses it. Merge added imports into the existing block without duplicating these declarations.

- **Dialog form isolation:** Start `new` with fresh defaults. Never bind an editable dialog form to `scope.row` or a row prop by reference: use `copyJSON(row)` when the row supplies mutable form data. Reading only `row.handle` to fetch a separate detail record needs no copy. Canceling edits must leave the list unchanged. Do not apply this rule to the search child's intentionally shared `searchForm` prop.

- Write Vue 2 SFCs: template → script → optional scoped style. Use Options API sections as needed: `components`, `props`, `data()`, `computed`, `watch`, lifecycle hooks, `methods`. Use two spaces, single-quoted JS strings, usually no semicolons, one attribute per line for multi-attribute tags. Preserve project `.sync`, `slot="label"`, `v-slot:header` syntax; do not migrate to Vue 3.
- Every `.vue` file's top-level `<template>` must have a single outer `<div class="execution">` wrapping all its content. Apply this to pages, search components, dialogs and other child components.
- Count `el-form` and `el-table` separately within each `.vue` template, excluding elements inside child component files. **Search UI exception:** `search-ui` always uses `searchForm`, binds `:model="searchForm"` and `v-model="searchForm.<field>"`, and uses `initSearchForm` for its defaults, including when it has only one form. For other components, with exactly one `el-form`, bind `:model="form"`; with two or more, give every form a purpose-specific camelCase name ending in `Form`, such as `searchForm` and `detailForm`. With exactly one `el-table`, bind `:data="tableData"`; with two or more, give every table a purpose-specific camelCase name ending in `TableData`, such as `sourceTableData` and `targetTableData`. One form plus one table in a non-search component still uses `form` and `tableData`. Keep the corresponding state or props, field `v-model` bindings, initialization/reset, watchers and API reads/assignments consistent with these names. The rule targets `el-form` and `el-table` bindings; dialog component `:model` props and other `init.js` export names keep their respective contracts.
- Do not create `deactivated` or `beforeDestroy` hooks in pages or child components.
- To emit an event from a template interaction, bind a named handler defined in `methods`. Call `this.$emit` inside that handler with the event name and any required arguments. This applies even when emitting is the handler's only action.
- Build layout rows and columns with `el-row` and `el-col`; use `gutter`, `span`, `justify` and alignment props instead of nested layout divs. Do not add the `xs`, `sm` or `lg` props to `el-col`, including through `v-bind`. Reserve `div` for a real purpose, e.g. the single `execution` root or a scroll viewport. On a list page put search → optional actions → table → right-aligned pagination in `basic-container`, with business dialogs outside it under the same root.
- Every `el-form` must use `label-width="150px"`. Add other attributes as needed from this list: `ref`, `:model`, `:rules`, `:disabled`, `label-position="top"`, `hide-required-asterisk`, `@submit.native.prevent`. An additional attribute requires a specific form requirement. Match each `el-form-item` prop to its bound field. Search rows often use gutter 15 and span 8, not fixed requirements.
- For every labeled `el-form-item`, render its label with `<template slot="label">` containing the existing `tooltip` component. Bind its `:content` to `$t('xxx')`, replacing `xxx` with the confirmed translation key for that label. Bind `:require` to `rules.path && rules.path.some(rule => rule.required)`, replacing `path` with that item's `prop`. Ensure the component has the corresponding `rules` object. Never manufacture translation keys.
- For a list picker, use the lookup input template below and the project's `input-select-dialog` if available. Supply `modal-obj`, `modal-fetch-fun`, `modal-show.sync`; handle `inputDialogSelected` to fill the intended field. Verify any custom directive or globally registered component exists. Workstation-specific examples include `text-msg`, `traffic-signal`, `qr-code`, `Scanner`; only use them for matching interactions.
- For a regular `el-table`, put column definitions (`prop`, `label`, `width`, `minWidth`) in `init.js` as `tableOptions`; render using `v-for="col in tableOptions"` and `:key="col.prop"`. The `tableColumn` entries for `input-select-dialog` use only `prop` and `label`, as specified below. Use slots for headers, clickable quantities or row actions. Typical tables use borders, centered cells and overflow tooltips.
- Use small primary add buttons and mini circular row-action buttons when applicable. For edit dialogs use the existing draggable dialog directive, footer buttons and protection against accidental backdrop/Escape dismissal.
- Bind every `el-dialog` title through `:title`, e.g. `:title="title"`. This is a required dialog template attribute. Do not write the dialog heading with a `span` or a custom `title` slot.
- Every `el-dialog` must include `append-to-body` and `center` as required dialog template attributes. Set both on the actual `el-dialog` inside the dialog component.
- Prefer component props over custom CSS. A single local alignment or spacing rule may be inline. Use `<style scoped>` or `<style lang="scss" scoped>` for repeated or nested styles, except for the `lookup-input` SCSS below. Use table style callbacks for dynamic status. Preserve visible link affordance for report drill-downs. Do not globalize a page-specific height, negative margin or `!important`.

### Fixed pagination template

When a list uses pagination, place this exact block after the table. Keep the comment, wrapper, attributes and event bindings as shown.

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

Initialize `page: { current: 1, size: 20, total: 0 }` in `data()`. Reset `page.current` to 1 on search and in `handleSizeChange`. Keep the search conditions in `handleCurrentChange`. Both handlers call `this.getList()` after updating pagination state.

## Custom classes and sanitized template patterns

Use the required `execution` class on the template root. For other styling, start with no new CSS class and prefer Element UI layout props and verified existing styles. Do not invent wrappers or switch to inline CSS merely to avoid this rule. Preserve existing project and framework class names (e.g. `el-icon-search`); do not rename them to fit a local convention.

Only introduce an additional local class for a specific visual or interaction requirement that those options cannot meet. Except for the `lookup-input` pattern below, name every new custom class **lowerCamelCase** (e.g. `resultViewport`, not `result-viewport`, `ResultViewport` or `result_viewport`), including tokens supplied through `:class` or table class callbacks. Keep its rule scoped to the component.

The following fragments illustrate individual interactions. Preserve explicitly required markup and bindings when the interaction applies. Bind only fields, actions, labels and component interfaces confirmed for the target. Do not add sample features just because they appear here.

**Component templates are allowlists.** For `el-form`, follow the attribute rule above. For other components use only the parameters shown in their applicable templates. Omit unused ones; do not add props, pass-through attributes, listeners or slots merely because a library supports them. If a requirement needs an interface outside the applicable rules, report the mismatch rather than extending it silently. In every Vue SFC script, only imports may precede `export default`; no functions, variables, constants or other declarations outside it. This does not change the named-export formats for `init.js` and API files.

Every `el-input` must use `v-model`. Editable inputs require `clearable`, including search, dialog, lookup and scanner inputs.

**Read-only and disabled inputs.** Omit built-in `clearable` when `readonly` or `disabled` applies. If clearing is allowed, use the following `lookup-input` template with a custom suffix clear icon. For a disabled input, replace `readonly` with `disabled`. For dynamic states, bind the built-in clear control only in the editable state. Never show both clear controls together.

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

- Replace `val` with the actual model and lookup key. Include the copy-document icon only for a lookup. In `methods`, make `inputClear()` reset the corresponding field and its linked selection values according to the field's existing clear behavior.
- Custom suffix icons have their own click handlers. When a mode or permission forbids changes, omit or hide actions that would change the value, including in view mode.
- Use the exact `lookup-input` class and the unscoped SCSS above once in the owning SFC. This exception to the class naming and scoped style rules applies only to this pattern. The clear icon appears on hover. The cursor rules affect all matching icons.

**Lookup input (清單開窗).** For all lookups, use an `i` directly inside `el-input` with the exact slot and classes shown. Bind `@click.stop` to the field's actual dialog-opening method. Never use an `el-button` for this trigger. When replacing the trigger, preserve the input's existing `v-model`, ref and listeners, including any clear-on-input or Enter-to-scan handler. The example below is for an editable lookup.

```vue
<el-input v-model="form.ncCode" clearable>
  <i
    slot="suffix"
    class="el-input__icon el-icon-copy-document"
    @click.stop="showDialog('ncCode')" />
</el-input>
```

**Lookup dialog wiring.** Declare one `input-select-dialog` instance per lookup. Each has three entries in the owning component's `data()`: `xxxObj` (a named export from the page's `init.js`), `xxxVisible: false`, and `xxxFetchFun` (alias the actual API export at import time, e.g. `fetchList as ncCodeFetchFun`). For NC Code the three entries are `ncCodeObj, ncCodeVisible: false, ncCodeFetchFun`.

In `init.js`, every entry in `xxxObj.tableColumn` passed through `input-select-dialog`'s `:modal-obj` must contain exactly the two keys `prop` and `label`, for example `tableColumn: [{ prop: 'ncCode', label: 'NC Code' }]`. Do not add `width`, `minWidth` or any other keys to these column entries. This restriction applies to the entries, not to other settings on `xxxObj`; preserve those settings according to the component contract. Regular `el-table` column definitions in `tableOptions` follow their separate rule above.

For multiple lookups, share `showDialog(key)` and `inputDialogSelected(key, row)`. Use `switch (key)` in both methods. Each opening case sets only its lookup's visibility to `true`. Each selection case fills that lookup's fields. Leave closing to the component: it emits `null` through `.sync`, so the next assignment of `true` triggers its watcher again. Never assign `false` to close or reset the picker in the parent.

```vue
<input-select-dialog
  :modal-obj="ncCodeObj"
  :modal-show.sync="ncCodeVisible"
  :modal-fetch-fun="ncCodeFetchFun"
  :before-loading-fun="beforeNcCodeLoading"
  @inputDialogSelected="row => inputDialogSelected('ncCode', row)" />
```

Set `modalObj.condition` in `init.js` to the backend's exact query parameter name. The picker calls the supplied function itself. It expects the inner response data to contain `records` when paginated, or to be the list itself when `page: false`.

Include `:before-loading-fun` only when the response needs adjustment. Define the hook as a synchronous method and mutate its `resp` argument in place. `input-select-dialog` invokes it inside `.then(...)`, ignores its return value and does not await a promise. The awaited hook on `pda-select-dialog` has a different contract. In new templates always bind this prop in kebab-case, even when older code uses `:beforeLoadingFun`.

**`init.js` — matched search, form and column keys.** Keep only definitions used by the page. The parent imports `initSearchForm` from the module's `init.js`, initializes `searchForm: copyJSON(initSearchForm)` in `data()`, and clears it with `this.searchForm = copyJSON(initSearchForm)`. Pass it to `search-ui` with `:search-form="searchForm"`. The child's prop and model binding are both `searchForm`; it uses the parent's object without copying it. A dialog owning its local `form` initializes and clears it with `copyJSON(initForm)`.

```js
export const initSearchForm = { code: '' }
export const initForm = { code: '', description: '' }
export const tableOptions = [
  { prop: 'code', label: '代碼', minWidth: '120' },
  { prop: 'description', label: '說明', minWidth: '150' }
]
```

**Dictionary lists.** Always initialize dictionary options directly in the consuming component's `data()` return object with `dynamicFunction.getDictList(dict_type_keyword)`. Use the exact `dict_type_keyword` supplied by the FDS; do not infer it from a field name or reuse an example keyword for another dictionary. If it is missing, request that FDS value rather than inventing one. Use the target project's confirmed import for `dynamicFunction`, after the three required base imports; do not guess its path. Keep these calls in `data()`, not `init.js`, lifecycle hooks, methods or computed properties. This helper call uses the keyword directly, not the endpoint `payload`/`res`/`result` pattern.

**Dictionary loading exception:** Dictionary initialization does not follow the API Loading rules. Keep the direct `data()` call without adding `showLoading()`, `hideLoading()`, a loading flag or a `try/catch/finally` wrapper around it. Do not move it to `async created()`, await it or replace it with `getDictListReturnPromise()` to satisfy API Loading requirements. This exception applies even if the existing helper internally loads data; keep the helper's implementation unchanged. The three required base imports still apply, including `hideLoading` and `showLoading`.

For a shift dictionary whose FDS specifies `z_of_shift`, merge this entry into the component's existing `data()`:

```js
data() {
  return {
    shiftOptions: dynamicFunction.getDictList('z_of_shift')
  }
}
```

**`ui/search-ui.vue` — search emits intent; the parent owns query and reset.** When lookups are needed, put all `input-select-dialog` instances first, as the first children of the template root, before forms, containers or other content. Omit pickers for ordinary text inputs.

```vue
<template>
  <div class="execution">
    <el-form :model="searchForm" :rules="rules" label-width="150px" @submit.native.prevent>
      <el-row :gutter="15">
        <el-col :span="8">
          <el-form-item prop="code">
            <!-- 代碼 -->
            <template slot="label">
              <tooltip
                :content="$t('xxx')"
                :require="rules.code && rules.code.some(rule => rule.required)">
              </tooltip>
            </template>
            <el-input v-model="searchForm.code" clearable />
          </el-form-item>
        </el-col>
        <el-col :span="8" style="text-align: right">
          <el-button type="primary" size="small" icon="el-icon-search" @click="handleSearch">查詢</el-button>
          <el-button size="small" icon="el-icon-delete" @click="handleClear">清除</el-button>
        </el-col>
      </el-row>
    </el-form>
  </div>
</template>

<script>
import tooltip from '@/components/tooltip/index.vue'
import {hideLoading, showLoading} from '@/const/loading'
import {copyJSON} from '@/util/util'

export default {
  components: {tooltip},
  props: {
    searchForm: { type: Object, default: () => ({}) },
    rules: { type: Object, default: () => ({}) }
  },
  methods: {
    handleSearch() {
      this.$emit('search')
    },
    handleClear() {
      this.$emit('clear')
    }
  }
}
</script>
```

**CRUD permissions and actions.** Place the additional `mapGetters` import below the required base imports. Merge the following options into the page's existing `export default` and `created()`; do not create a second hook or replace its existing work. Declare each flag in `data()`, then read its matching key from the project's `permissions` getter in `created()`. These three keys belong to the example module: substitute only confirmed keys for the target and omit unused actions. Preserve the exact permission name even when it is not camelCase.

```js
import {mapGetters} from 'vuex'

export default {
  data() {
    return {
      z_nc_reason_type_add: false,
      z_nc_reason_type_edit: false,
      z_nc_reason_type_del: false
    }
  },
  computed: {
    ...mapGetters(['permissions'])
  },
  created() {
    this.z_nc_reason_type_add = this.permissions['z_nc_reason_type_add']
    this.z_nc_reason_type_edit = this.permissions['z_nc_reason_type_edit']
    this.z_nc_reason_type_del = this.permissions['z_nc_reason_type_del']
  }
}
```

Put add above the table and row actions in its action column. The main page (`index.vue`) Add button always uses `{{ $t('MES00001F') }}` with `<!-- 新增 -->` immediately above it. Use the target module's permission key. Bind `v-if` directly on each gated `el-button`. Copy shares add permission only where confirmed; do not infer a permission for view.

```vue
<!-- 新增 -->
<el-button v-if="z_nc_reason_type_add" type="primary" size="small" icon="el-icon-plus" @click="handleClick('new')">{{ $t('MES00001F') }}</el-button>
```

```vue
<el-table-column label="操作">
  <template v-slot="scope">
    <!-- 查看 -->
    <el-button type="warning" size="mini" icon="el-icon-view" circle @click="handleClick('view', scope.row)" />
    <!-- 修改 -->
    <el-button v-if="z_nc_reason_type_edit" type="primary" size="mini" icon="el-icon-edit" circle @click="handleClick('edit', scope.row)" />
    <!-- 複製 -->
    <el-button v-if="z_nc_reason_type_add" type="success" size="mini" icon="el-icon-document-copy" circle @click="handleClick('copy', scope.row)" />
    <!-- 刪除 -->
    <el-button v-if="z_nc_reason_type_del" type="danger" size="mini" icon="el-icon-delete" circle @click="handleDel(scope.row)" />
  </template>
</el-table-column>
```

**Single business dialog in `index.vue`:** use the direct `main` component name (`<main/>` shorthand), not a business-specific alias. Preserve the bindings needed by `dialog/main.vue` (`:visible.sync`, `:model`, `:type`, `@afterSave`). Check component resolution: lowercase `main` is a native HTML element in standard Vue 2; if so, import and register `Main` and write `<Main ... />` in the SFC so the dialog actually mounts. Only distinguish dialogs with descriptive aliases when there are two or more.

**Opening a business dialog with API data.** For a detail, edit, view or copy dialog that needs a by-ID lookup, the parent owns the request. Use the confirmed identifier from the selected row. On success, assign the inner response data to the state bound to `:model`, then set the state bound to `:visible.sync` to `true`. The child watches `visible` and initializes its local display from `this.model` when it opens. This is also the flow for an API-backed report drill-down. Keep the existing function-prop contract for shared lookup pickers.

For example, an edit dialog can bind the parent's `detailModel` and `detailVisible`. Initialize them to `copyJSON(initForm)` and `false`.

```vue
<Main
  :model="detailModel"
  :visible.sync="detailVisible"
  :type="type"
  @afterSave="getList()" />
```

```js
// 父層依選取列取得明細
async showDialog(row) {
  const payload = { handle: row.handle }
  try {
    showLoading()
    const res = await getById(payload)
    const result = res?.data?.data
    this.detailModel = result
    this.type = 'edit'
    this.detailVisible = true
  } catch (error) {
  } finally {
    hideLoading()
  }
}
```

Set `type` before opening and let the child classify the load in its `visible` watcher. For `new`, assign `copyJSON(initForm)` to `detailModel`, set the requested `type`, then set `detailVisible = true`. For `edit`, `view` or `copy`, fetch the detail in the parent when required, assign `result` to `detailModel`, set the requested `type`, then open. An unsuccessful lookup leaves the dialog closed. Each click can send its request.

Import the matching defaults from `init.js` into the child. In the fragment below, `form` is the `el-form` ref. For a firmware form, use `initFirmwareForm` and its actual ref such as `firmwareForm`.

**Close-time cleanup:** For components controlled by `visible`, keep all cleanup caused by closing in `watch.visible.handler(value)` under `value === false`. Restore form defaults with `copyJSON`, clear local detail rows or other transient data as needed, and clear validation in `$nextTick` after checking the ref. Close/cancel methods only request the visibility update (e.g. `this.$emit('update:visible', false)`). Do not duplicate close-time cleanup in those methods, save/confirm handlers, `@close`/`@closed` handlers or the parent. Successful save/confirm requests closing; the watcher performs the cleanup. Manual clear actions while a component stays open keep their existing behavior. The shared `input-select-dialog` retains its existing `modal-show.sync` contract; do not add parent cleanup or change its `null` close value.

```js
data() {
  return {
    form: copyJSON(initForm)
  }
},
// 子元件依 type 載入 model，關窗時重設表單與驗證
watch: {
  visible: {
    handler(value) {
      if (value === true) {
        switch (this.type) {
          case 'new':
            break
          case 'copy':
            this.form.realErrorCode = this.model.realErrorCode
            this.form.ncCode = this.model.ncCode
            break
          case 'edit':
            this.form = Object.assign(this.form, this.model)
            break
          case 'view':
            this.form = Object.assign(this.form, this.model)
            break
        }
      } else if (value === false) {
        this.form = copyJSON(initForm)
        this.$nextTick(() => {
          if (this.$refs.form) {
            this.$refs.form.clearValidate()
          }
        })
      }
    },
    immediate: true
  }
}
```

Replace `realErrorCode`, `ncCode`, `initForm` and the form ref with the target fields, defaults and ref. In `copy`, assign only fields confirmed as copyable and leave identifiers at their initial values. If the model contains editable nested objects or arrays, copy those values before editing so canceling cannot mutate the parent model. In the template, use direct type checks for mode-specific behavior, for example `:disabled="type === 'view'"` or `v-if="type === 'edit'"`; do not introduce computed aliases for these checks.

For a table dialog, initialize its local rows from the confirmed shape of `model` in the same watcher and clear them in its `value === false` branch. Keep `@` listeners for child completion notifications such as `afterSave` and visibility updates. The detail payload travels through `:model`.

**Report detail cell.** In the table column's slot, bind the clicked row to the parent's opening method.

For conditional columns, derive the visible array in `computed` by filtering the `init.js` definitions. Do not mutate the imported array or duplicate the table markup. Static columns need no computed wrapper.

```vue
<template v-slot="scope">
  <el-button type="text" @click="showDialog(scope.row)">
    {{ scope.row[col.prop] }}
  </el-button>
</template>
```

```vue
<DetailDialog
  :visible.sync="detailVisible"
  :model="detailModel" />
```

**Workstation — keep scan input and feedback together.** Enter triggers the page's scan handler, not form submission. Substitute a verified target-project feedback component if one fits. Do not introduce polling or device integration unless required.

When several paths restore scanner focus, share a `focus()` or `focus(key)` method that checks the target ref exists. Use `$nextTick` only if the input must render first. Clearing the scan value is a workflow decision, not a side effect of focusing.

```vue
<el-row :gutter="15">
  <el-col :span="8">
    <el-input
      ref="scanInput"
      v-model="input"
      clearable
      @keyup.enter.native="handleScan" />
  </el-col>
  <el-col :span="16">{{ message }}</el-col>
</el-row>
```

## Naming and comments

- For full CRUD pages, prefer this `methods` order: UI events → query/detail methods → pagination and helpers. Keep a short single-action flow (e.g. confirm, delete, refresh) in its handler. Avoid extra forwarding methods beyond the required event handlers. Preserve existing method order during a minor adjustment.

- Do not use `$te(key)` in generated or edited code. The main `index.vue` Add button has the fixed key `MES00001F`. Report any missing or conflicting translation without substituting another key or editing locale files. For other labels, verify the key and its meaning in the target project's translations before using `$t(key)`.
- Every i18n use in generated or edited code needs an adjacent **Traditional Chinese** comment giving its displayed meaning. In templates (including bound props) put `<!-- 新增 -->` immediately before the translated element as above, never inside its opening tag. In scripts use e.g. `const label = this.$t('MES00001F') // 新增`; in `init.js` annotate stored keys too, e.g. `{ prop: 'description', label: 'MES00048F' }, // 說明`. For a dynamic key, describe its role at the call site (e.g. `<!-- 依欄位設定顯示表頭 -->`) and annotate the individual keys where defined. Verify meanings against target-project translations; do not guess or edit locale files.

- Use camelCase. UI events: `handleSearch`, `handleSave`, `handleDel`, `handleSelectionChange`; use `handleClick(type, row)` when actions open the same dialog in different modes. Use `getCurrent(row)` for details or meaningful workstation verbs such as `loadTask`.
- Name helpers by effect (`showDialog`, `closeDialog`, `clearSelection`, `dataFormatter`), predicates by question (`isRowSelectable`), and state by role (`customerVisible`, `tableLoading`). Use computed properties for derived state other than direct `type` comparisons; use watchers for side effects such as loading on open. Match emitted and listened-to names exactly; do not reproduce incidental typos.
- Write short Traditional Chinese template block comments such as `<!-- 搜尋欄位 -->`. Use `// API` or `// TOOL` when grouping methods helps navigation. Comment non-obvious reasons, e.g. `// 複製時清空 handle`, and annotate opaque column keys with the business label where useful. Put a short Chinese action comment above API functions. Do not narrate obvious lines.

## Calling APIs from pages and components

**Component actions:** A component's save, confirm or other API-backed action calls the API in that component's named method, such as `handleSave` or `handleConfirm`. Import the endpoint function from the dedicated API module; keep the request wrapper in that module. Validate as required, build the payload, await the request and handle its result in the component. Do not delegate the action request to the parent through an emitted event or callback prop. Only after success perform the requested follow-up behavior, such as emitting `afterSave` and requesting close. Cleanup caused by that close belongs exclusively in `watch.visible.handler(value)` when `value === false`. A failed request leaves the component open with the user's input. The parent still owns pre-open by-ID detail queries and list queries triggered by `search-ui`.

Every direct endpoint call uses three explicit declarations in this order. Build `payload` as an object using the endpoint's confirmed fields. Substitute the actual API function name for `apiFunction`.

```js
const payload = { handle: row.handle }
const res = await apiFunction(payload)
const result = res?.data?.data
```

Apply this to list and detail queries, saves, deletes, reports and workstation actions. Use `const payload = {}` for an endpoint with no input. Keep the `result` declaration even when the action returns no business data. Read any fields needed by the UI from `result` according to that endpoint's schema. The rule applies at the call site. A picker binding passes the API function reference, and an API module returns the raw request promise.

### Paginated list query

Always declare the list method as `async getList()` and call it with no arguments. Search and pagination handlers update the search state or `this.page` first, then call `this.getList()`. A refresh event in a template calls `getList()` explicitly so its event arguments are ignored. Build the API payload inside the method.

For a wired paginated list, use this page-level `methods` template. It assumes the parent delegates its search form to `ui/search-ui.vue` and has one local table. Queries using `search-ui` read `this.searchForm`, even if the parent also has an unrelated local form. Only when the query uses the page's own single `el-form` should it spread `this.form`; for multiple local forms or tables, use their purpose-specific names in payloads and result assignments. Keep the empty `catch (error)` because the shared Axios layer displays request errors. If the URL is pending, apply the missing-URL rule in API modules before starting loading or calling the API.

```js
async getList() {
  const payload = {
    ...this.searchForm,
    current: this.page.current,
    size: this.page.size
  }
  try {
    showLoading()
    const res = await fetchList(payload)
    const result = res?.data?.data
    this.tableData = result.records
    this.page = {
      current: result.current,
      size: result.size,
      total: result.total
    }
  } catch (error) {
  } finally {
    hideLoading()
  }
},
```

## Frontend guards vs. backend authority

- Enforce only specified rules determinable from current UI state. Match required fields to `el-form` rules and run `$refs.form.validate` before saving. Apply `maxlength`, uppercase conversion, mutually exclusive fields or date dependencies only when specified. Do not impose one report's search prerequisites on all lists.
- In view mode disable editing, hide save and guard picker triggers. Use confirmed permission keys for button visibility; server authorization is still authoritative. Confirm destructive actions with `$confirm`; cancellation sends nothing.
- Use early returns for required input or selection that is missing. A loaded option list may give immediate scan feedback, but cannot prove that a device, relationship or task is still valid. Leave uniqueness, referential integrity, concurrent conflicts, authorization and final state transitions to the backend.
- Every `try` must include a `catch`, even when it also has a `finally`. For API errors already handled by the shared Axios layer, leave `catch (error) {}` empty. Add code there only for necessary page-specific recovery or guidance beyond the Axios message.
- For direct endpoint requests, when showing loading, release it in `finally` with `hideLoading()` or by clearing `tableLoading`. Dictionary initialization follows the dictionary loading exception above and requires no caller-side loading wrapper. Put success notifications, refresh and automatic close only in the success path after `await`, never in `finally` or after a swallowed error. Closing then triggers cleanup exclusively in the `visible` watcher's false branch. Preserve editable input and keep the component open on failure.

### No excessive defensive code

- Do not use the Vue private properties `this._isDestroyed` or `this._isBeingDestroyed` for any state check.
- Do not create methods or variables such as `isCurrentForm()`, `isAlive` or `isUnmounted` for equivalent protective purposes.
- Do not add `beforeDestroy`, `destroyed` or form-object reference comparisons to guard against asynchronous request responses.
- Do not repeatedly check `this.visible` after every `await`.
- At method entry, keep only necessary business preconditions, duplicate-submission checks and `$refs` checks. This does not authorize introducing or repurposing flags to prevent repeated API calls; the flag rule still applies.
- Do not implement the prohibited safeguards through alternative syntax or mechanisms, including request-object reference comparisons that discard asynchronous responses.
- If an asynchronous operation presents an actual risk, explain its cause and scenario to the user first. Add extra safeguards only after the user explicitly agrees.
- When modifying existing code, do not remove existing safeguards unless the user explicitly requests it. Preserve existing listener, timer and polling cleanup too.

## API modules

- **Mandatory API file template:** allow only `import request from '@/router/axios'`, an optional named import of the required service prefix from `@/api/prefix`, comments, and one named `export function` per endpoint. No other imports, re-exports, constants, helpers or executable module-level code. Each function body must consist of exactly one `return request({ ... })` with an inline object literal: `url`, confirmed `method`, and `params` or `data` as required by the contract. No guards, validation, transforms, retries, caching, mocks, `async/await`, promise handlers or UI logic. Build payloads and handle responses in the caller. Use the actual API filename and prefix, not ones inferred from the view name.
- New CRUD functions accept an object: `fetchList(params)`, `getById(params)`, `saveObj(data)`, `delObj(params)`. For a DELETE by handle, the caller builds `{ handle: row.handle }` and the API function passes that object as `params`. GET commonly uses `params` and POST commonly uses `data`. Reports often use `rpt`, `fetchList(query)`, `getMaterialReceipt(query)` or `moFetch(query)`; master data/workstations often use `iep`. Domain actions may use `link`, `unlink`, `startScrewTask`. Determine HTTP method and parameter placement from the contract, not the verb in the function name.
- Preserve existing API filenames, paths, export names and call signatures, including legacy casing; naming conventions apply to new modules only. Do not rename or rewrite unrelated endpoints. All new or changed endpoint implementations must use the mandatory template above; legacy names are not permission for alternate implementation styles.
- If an in-scope endpoint already accepts a scalar, extend that same export to accept the new object while preserving the old argument and wire format. Only this compatibility case allows argument normalization inside its single `return request({ ... })`. For example, a legacy delete-by-handle function can use `params: input !== null && typeof input === 'object' ? input : { handle: input }` in the request options.
- **URL missing:** create the named function in the same template with `url: '', // IAN TO DO`. Do not wrap the empty URL in a prefix. Do not import or call the pending function until configured. Skip automatic loads; for a manual action stop in the responsible page or component method with `return // IAN TO DO：待 API URL 確認後串接` before loading, confirmation or success effects. Do not add `el-alert`, toast, disabled state or other UI solely for a missing URL. Example for a confirmed GET query whose route alone is pending:

```js
import request from '@/router/axios'

// 查詢清單
export function fetchList(params) {
  return request({
    url: '', // IAN TO DO
    method: 'get',
    params
  })
}
```

If method or parameter placement is unknown, omit the unknown fields and leave the operation unwired; do not copy GET from the example as a default.

## Full-page verification checklist for step 5

- Verify that every Vue SFC template has a single outer `<div class="execution">`. Inspect additional `class`, `:class`, class callbacks and CSS selectors. For each new custom class, identify the requirement and why existing layout props/styles do not suffice; remove it if unnecessary. Check lowerCamelCase for new custom tokens except the required `lookup-input` class.
- Compare actual changes (including staged, unstaged, untracked, deleted and renamed paths) against the baseline and write allowlist. Review diffs for files that were already dirty. Never reset, clean or revert someone else's changes. Report unexpected changes; do not mark a scope violation as passed or widen the list to make a repair pass.
- Compare visible controls, labels, ordering and actions to the design; check grid layout, component reuse, naming, comments, styles and file boundaries. No unrequested business actions.
- Check the `search-ui` exception first: `searchForm` for the prop/model/field bindings, `initSearchForm` for defaults and reset, and `:search-form="searchForm"` in the parent. For other components, count forms and tables independently in each `.vue` and check the required `form`/`tableData` or purpose-prefixed bindings, including their state, props, field bindings, resets and API usage. Apply the table naming rule to `search-ui` too. Check parent bindings when a child prop is renamed.
- Check each `xxxObj.tableColumn` in `init.js` used by `input-select-dialog :modal-obj`: every entry must have only `prop` and `label`, without `width`, `minWidth` or other keys.
- Resolve imports and verify that each newly created `.vue` starts with the three required base imports in the specified order and paths; trace `init.js` keys → model/column props → payload. Match child props and emitted events to parent listeners. For an API-backed dialog, verify that success sets `model` before opening, a failed request leaves it closed, and the child's `visible` watcher renders the returned detail without a second request.
- At each direct endpoint call, verify the object `payload`, the awaited call with that argument, and `const result = res?.data?.data`. Compare handlers and template bindings against the baseline for newly introduced or repurposed flags that block repeated calls; do not remove existing safeguards without an explicit user request.
- Verify that changes do not introduce the prohibited asynchronous safeguards or equivalent mechanisms described in "No excessive defensive code". For an actual asynchronous risk, explain its cause and scenario and obtain explicit user agreement before adding protection; do not silently remove existing safeguards to pass verification.
- Verify dictionary options use `dynamicFunction.getDictList(...)` directly in `data()`, with each keyword matching the FDS and the helper import matching the target project. Check that API Loading rules have not introduced a dictionary loading wrapper, `async created()` or `getDictListReturnPromise()`.
- Verify that save/confirm requests run in the component owning the action. Completion events and automatic close must follow successful API completion; rejected requests must not trigger them. Verify that all close-time cleanup is in `watch.visible.handler(value)` under `value === false`, without duplicates in close/cancel/save handlers, dialog events or the parent. Keep the parent's pre-open detail query and search/list responsibilities intact.
- Check the main `index.vue` Add button for `$t('MES00001F')`. Verify that editable inputs use `clearable` and read-only or disabled inputs use only permitted suffix actions. Test hover, opening and clearing where applicable, and ensure view mode cannot change values.
- For paginated lists, compare the entire pagination block with the fixed template. Check that changing the page size returns to page one and changing pages preserves filters.
- Exercise applicable paths: search resets page; view cannot write; copy cannot overwrite the source; cancel sends nothing; save failure preserves input and releases loading; reopen does not retain stale data; scans validate the required inputs; leaving the page stops listeners/polling.
- Reject an API file with an unapproved import, extra declaration or any function body other than a single direct request return. For each missing endpoint verify its URL/comment and check that no caller invokes it (including lifecycle hooks and watchers). Keep it on the pending list.
- Use available target-project lint/build/tests and UI checks. Distinguish observed results from static inspection and unavailable tests in delivery.
