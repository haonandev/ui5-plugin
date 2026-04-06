---
name: pagination
description: Use when implementing manual client-driven pagination in SAP UI5 with OData V2 using $top, $skip, and $inlinecount — includes a JSONModel for page state, Prev/Next toolbar buttons, and reset-on-search behavior
---

# Manual Pagination — $top / $skip / $inlinecount

## UI5 Components Used
- `sap.ui.model.json.JSONModel` — `pagination` model holding `currentPage`, `totalCount`, `totalPages`, `prevEnabled`, `nextEnabled`
- `sap.m.Toolbar` — pagination toolbar with Prev/Next buttons and page info text
- `sap.m.Button` — Prev and Next buttons with `enabled` bound to pagination model
- `sap.m.Text` — displays current page / total pages

## Pattern Overview

All data reads use `$top` and `$skip` OData parameters. Page size is fixed (e.g. 100). The backend must support `$inlinecount=allpages` to return the total record count. A `pagination` JSONModel drives button enabled states and the page indicator text.

On search/filter change: always reset `currentPage` to 1 before loading data.

## Sample Source Code

### View (XML) — Pagination toolbar

```xml
<Toolbar id="paginationToolbar">
    <Button
        id="prevButton"
        icon="sap-icon://navigation-left-arrow"
        text="Previous"
        press=".onPreviousPage"
        enabled="{pagination>/prevEnabled}"
    />
    <Text text="Page {pagination>/currentPage} of {pagination>/totalPages} ({pagination>/totalCount} records)" />
    <ToolbarSpacer />
    <Button
        id="nextButton"
        icon="sap-icon://navigation-right-arrow"
        iconFirst="false"
        text="Next"
        press=".onNextPage"
        enabled="{pagination>/nextEnabled}"
    />
</Toolbar>
```

### Controller (JS)

```javascript
// In onInit:
this.setModel(new JSONModel({
    currentPage:  1,
    pageSize:     100,
    totalCount:   0,
    totalPages:   1,
    prevEnabled:  false,
    nextEnabled:  false
}), "pagination");

// ── Load data (called by onSearch and onPreviousPage/onNextPage) ───────────

_loadData: function () {
    var aFilters    = this._buildFilters();   // your filter array
    var oPagination = this.getModel("pagination");
    var iPage       = oPagination.getProperty("/currentPage");
    var iPageSize   = oPagination.getProperty("/pageSize");
    var iSkip       = (iPage - 1) * iPageSize;
    var that        = this;

    this.getODataModel().read("/MyEntitySet", {
        filters:       aFilters,
        urlParameters: {
            "$top":         String(iPageSize),
            "$skip":        String(iSkip),
            "$inlinecount": "allpages"
        },
        success: function (oData) {
            var aResults    = oData.results || [];
            var iTotalCount = parseInt(oData.__count || "0", 10);
            var iTotalPages = Math.max(1, Math.ceil(iTotalCount / iPageSize));

            // Update data model
            that.getModel("dataModel").setData({ data: aResults });

            // Update pagination state
            oPagination.setData({
                currentPage:  iPage,
                pageSize:     iPageSize,
                totalCount:   iTotalCount,
                totalPages:   iTotalPages,
                prevEnabled:  iPage > 1,
                nextEnabled:  iPage < iTotalPages
            });

            // Rebind table rows
            var oTable = that.byId("myTable");
            if (oTable) {
                oTable.unbindRows();
                oTable.bindRows({ path: "dataModel>/data" });
                oTable.setFirstVisibleRow(0);
            }
        },
        error: function () {
            that.getModel("dataModel").setProperty("/data", []);
            sap.m.MessageBox.error("Failed to load data");
        }
    });
},

// ── Search: always reset to page 1 ────────────────────────────────────────

onSearch: function () {
    // ... validation ...
    this.getModel("pagination").setProperty("/currentPage", 1);
    this._loadData();
},

// ── Pagination buttons ─────────────────────────────────────────────────────

onPreviousPage: function () {
    var oPagination = this.getModel("pagination");
    var iPage = oPagination.getProperty("/currentPage");
    if (iPage > 1) {
        oPagination.setProperty("/currentPage", iPage - 1);
        this._loadData();
    }
},

onNextPage: function () {
    var oPagination = this.getModel("pagination");
    var iPage       = oPagination.getProperty("/currentPage");
    var iTotalPages = oPagination.getProperty("/totalPages");
    if (iPage < iTotalPages) {
        oPagination.setProperty("/currentPage", iPage + 1);
        this._loadData();
    }
},

// ── Reset pagination state (called in onReset / onBeforeHide) ─────────────

_resetPagination: function () {
    this.getModel("pagination").setData({
        currentPage:  1,
        pageSize:     100,
        totalCount:   0,
        totalPages:   1,
        prevEnabled:  false,
        nextEnabled:  false
    });
},
```

## Key Rules
- Always pass `"$inlinecount": "allpages"` — without it, `oData.__count` is undefined and pagination breaks.
- `oData.__count` is a **string** from the OData response — always `parseInt(..., 10)` before arithmetic.
- Reset `currentPage` to 1 on every new search/filter — otherwise the user ends up on an out-of-range page.
- After binding new rows, call `oTable.setFirstVisibleRow(0)` to scroll back to top.
- Use `unbindRows()` before `bindRows()` to prevent stale row binding context issues.
- `totalPages` must be at least 1 (`Math.max(1, ...)`) to avoid showing "Page 1 of 0".
