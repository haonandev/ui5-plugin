---
name: value-help-dialog
description: Use when implementing F4 / value help dialogs in SAP UI5 OData V2 — provides a reusable _openValueHelpDialog helper that creates a ValueHelpDialog with a basic-search FilterBar, binds an OData table, and handles token confirmation including the rowSelectionChange fallback for externally-bound tables
---

# Generic Value Help Dialog — `_openValueHelpDialog`

## UI5 Components Used
- `sap.ui.comp.valuehelpdialog.ValueHelpDialog` — F4-style search and select dialog
- `sap.ui.comp.filterbar.FilterBar` — basic search bar embedded inside the VHD
- `sap.m.SearchField` — free-text search inside the filter bar
- `sap.ui.table.Column` — columns for the VHD inner table
- `sap.m.Label` / `sap.m.Text` — column header and cell template
- `sap.ui.model.Filter` / `sap.ui.model.FilterOperator` — dynamic filter on search

## Pattern Overview

A single `_openValueHelpDialog(oConfig)` helper on `BaseController` (or per-controller) opens a `ValueHelpDialog`, attaches a `FilterBar` with a `SearchField`, binds the inner table to an OData entity set, and calls `oConfig.onConfirm` with the selected token.

**rowSelectionChange fallback:** When the table is bound externally (not via VHD's own binding), the VHD may return empty tokens on OK. The pattern captures the clicked row via `rowSelectionChange` and uses it as a fallback, exposing the same `getKey()`/`getText()` API as a token.

**Key-suffix stripping:** VHDs append `" (key)"` to the description text. Strip it to get the bare name.

## Sample Source Code

### Controller (JS) — `_openValueHelpDialog` helper

```javascript
// Dependencies to declare in sap.ui.define:
// "sap/ui/comp/valuehelpdialog/ValueHelpDialog",
// "sap/ui/comp/filterbar/FilterBar",
// "sap/ui/table/Column",
// "sap/m/Label",
// "sap/m/Text",
// "sap/m/SearchField",
// "sap/ui/model/Filter",
// "sap/ui/model/FilterOperator"

/**
 * Opens a single-select ValueHelpDialog.
 *
 * @param {object}   oConfig
 * @param {string}   oConfig.title           Dialog title
 * @param {string}   oConfig.key             OData field name used as token key
 * @param {string}   [oConfig.descriptionKey] OData field used as token text
 * @param {string}   oConfig.entitySet       Entity set name (without leading /)
 * @param {Array}    oConfig.columns         [{label, field, width?}]
 * @param {Filter[]} [oConfig.baseFilters]   Applied on open + search
 * @param {Function} oConfig.onConfirm       Called with (token, rowData?) on OK
 */
_openValueHelpDialog: function (oConfig) {
    var that = this;
    var aBaseFilters    = oConfig.baseFilters || [];
    var oSearchField    = new SearchField({ showSearchButton: false });
    var oCapturedRowData = null;  // fallback when VHD returns empty tokens

    var oVHD = new ValueHelpDialog({
        title:              oConfig.title,
        key:                oConfig.key,
        descriptionKey:     oConfig.descriptionKey || oConfig.key,
        supportMultiselect: false,

        ok: function (oEvent) {
            var aTokens = oEvent.getParameter("tokens");
            if (aTokens && aTokens.length && aTokens[0].getKey()) {
                // Normal path — VHD built a proper token
                oConfig.onConfirm(aTokens[0], oCapturedRowData);
            } else if (oCapturedRowData) {
                // Fallback: VHD did not populate tokens (externally-bound table)
                var sKey  = oCapturedRowData[oConfig.key] || "";
                var sText = oCapturedRowData[oConfig.descriptionKey || oConfig.key] || "";
                oConfig.onConfirm(
                    { getKey: function () { return sKey; }, getText: function () { return sText; } },
                    oCapturedRowData
                );
            }
            oVHD.close();
        },

        cancel: function () { oVHD.close(); },

        afterClose: function () { oVHD.destroy(); }
    });

    // Propagate OData model and i18n so the dialog can resolve bindings
    oVHD.setModel(that.getODataModel());
    oVHD.setModel(that.getModel("i18n"), "i18n");
    that.getView().addDependent(oVHD);

    // open() must be called BEFORE getTableAsync() so the inner table is created
    oVHD.open();

    oVHD.getTableAsync().then(function (oTable) {

        // Capture the clicked row's full data object via rowSelectionChange.
        // This fires before ok, so the data is ready when ok runs.
        oTable.attachRowSelectionChange(function () {
            var iSel = oTable.getSelectedIndex();
            if (iSel >= 0) {
                var oCtx = oTable.getContextByIndex(iSel);
                oCapturedRowData = oCtx ? oCtx.getObject() : null;
            } else {
                oCapturedRowData = null;
            }
        });

        var fnApplySearch = function () {
            var sQuery   = oSearchField.getValue();
            var aFilters = aBaseFilters.slice();
            if (sQuery) {
                aFilters.push(new Filter(oConfig.key, FilterOperator.Contains, sQuery));
            }
            oTable.getBinding("rows").filter(aFilters);
        };

        var oFilterBar = new FilterBar({
            advancedMode:       true,
            filterBarExpanded:  false,
            showGoOnFB:         true,
            basicSearch:        oSearchField,
            search:             fnApplySearch
        });
        oVHD.setFilterBar(oFilterBar);
        oSearchField.attachSearch(fnApplySearch);

        // Add columns
        oConfig.columns.forEach(function (oCol) {
            oTable.addColumn(new Column({
                label:    new Label({ text: oCol.label }),
                template: new Text({ text: "{" + oCol.field + "}" }),
                width:    oCol.width || ""
            }));
        });

        // Bind rows to OData
        oTable.bindRows({
            path:    "/" + oConfig.entitySet,
            filters: aBaseFilters
        });

        oVHD.update();
    });
},
```

### Usage example — calling the helper

```javascript
onMyFieldVHRequest: function () {
    var oModel = this.getModel("myModel");
    var that   = this;

    this._openValueHelpDialog({
        title:          "Select Item",
        key:            "ItemCode",
        descriptionKey: "ItemDescription",
        entitySet:      "MyItemVH",
        baseFilters:    [],          // or pre-filter by parent key
        columns: [
            { label: "Code",        field: "ItemCode",        width: "12rem" },
            { label: "Description", field: "ItemDescription" }
        ],
        onConfirm: function (oToken, oRowData) {
            var sKey  = oToken.getKey();
            // Strip the " (key)" suffix VHD appends to the description
            var sRaw  = oToken.getText() || "";
            var sDesc = sRaw.endsWith(" (" + sKey + ")") ? sRaw.slice(0, -(sKey.length + 3)) : sRaw;
            // Or use oRowData.ItemDescription directly if available
            oModel.setProperty("/itemCode", sKey);
            oModel.setProperty("/itemDescription", oRowData ? oRowData.ItemDescription : sDesc);
            that.byId("myInput").setValueState("None");
        }
    });
},
```

## Key Rules
- Call `oVHD.open()` **before** `oVHD.getTableAsync()` — the table is only created after `open()`.
- Always call `oVHD.destroy()` in `afterClose` to prevent memory leaks.
- Use `addDependent` so the dialog is destroyed with the view if the user navigates away.
- `oCapturedRowData` solves the empty-token problem that occurs when the table is externally bound (`bindRows`).
- Strip the `" (key)"` suffix from `oToken.getText()` when you need the bare description.
- Set `supportMultiselect: false` for single-select value help fields.
- Pass `baseFilters` to both the initial `bindRows` call **and** the `fnApplySearch` filter array so filters are preserved during search.
