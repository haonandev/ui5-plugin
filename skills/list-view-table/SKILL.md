---
name: list-view-table
description: Use when building a list page with sap.ui.table.Table in SAP UI5 — covers the bind/unbind rows pattern, cellClick row navigation, onBeforeHide cleanup, and integration with a JSONModel data source
---

# List View — sap.ui.table.Table Bind/Unbind + Row Click Navigation

## UI5 Components Used
- `sap.ui.table.Table` — grid table with `visibleRowCountMode="Auto"` and `cellClick` event
- `sap.ui.table.Column` — column definition with label and template
- `sap.m.Text` — cell template for string values
- `sap.m.ObjectNumber` — cell template for numeric/currency values
- `sap.m.ObjectStatus` — cell template for status with text and state
- `sap.ui.model.json.JSONModel` — `dataModel` holding `{ data: [] }`

## Pattern Overview

The table is **not** bound at startup. `onBeforeHide` clears the table and resets pagination when navigating away. Data is loaded only after the user clicks "Go" in the filter bar. The `cellClick` event provides the row's binding context for navigation.

## Sample Source Code

### View (XML) — Table definition

```xml
<table:Table
    xmlns:table="sap.ui.table"
    id="myTable"
    visibleRowCountMode="Auto"
    selectionMode="None"
    cellClick=".onRowPress"
>
    <table:columns>
        <table:Column width="14rem">
            <Label text="Document No" slot="label" />
            <table:template>
                <Text text="{DocumentNo}" wrapping="false" />
            </table:template>
        </table:Column>

        <table:Column width="10rem">
            <Label text="Status" slot="label" />
            <table:template>
                <ObjectStatus
                    text="{path: 'Status', formatter: '.formatter.formatStatusText'}"
                    state="{path: 'Status', formatter: '.formatter.formatStatusState'}"
                />
            </table:template>
        </table:Column>

        <table:Column width="14rem" hAlign="End">
            <Label text="Amount" slot="label" />
            <table:template>
                <ObjectNumber
                    number="{
                        parts: ['Amount', 'Currency'],
                        type: 'sap.ui.model.type.Currency'
                    }"
                    unit="{Currency}"
                />
            </table:template>
        </table:Column>

        <table:Column width="14rem">
            <Label text="Created Date" slot="label" />
            <table:template>
                <Text text="{path: 'CreatedDate', formatter: '.formatter.formatDate'}" wrapping="false" />
            </table:template>
        </table:Column>
    </table:columns>
</table:Table>
```

### Controller (JS)

```javascript
// In onInit:
this.setModel(new JSONModel({ data: [] }), "dataModel");

// Attach cleanup delegate when navigating away
this.getView().addEventDelegate({
    onBeforeHide: function () {
        // Clear table — unbind first to destroy row contexts cleanly
        var oTable = this.byId("myTable");
        if (oTable) {
            oTable.unbindRows();
        }
        this.getModel("dataModel").setProperty("/data", []);

        // Reset pagination (if using pagination pattern)
        this._resetPagination();

        // Reset filter value states
        ["field1Input", "field2Input"].forEach(function (sId) {
            var oInput = this.byId(sId);
            if (oInput) {
                oInput.setValueState("None");
                oInput.setValueStateText("");
            }
        }, this);
    }.bind(this)
});

// ── Load data and bind rows ───────────────────────────────────────────────

_loadData: function () {
    var that = this;
    // ... build aFilters, iPageSize, iSkip ...

    this.getODataModel().read("/MyEntitySet", {
        filters:       aFilters,
        urlParameters: { "$top": String(iPageSize), "$skip": String(iSkip), "$inlinecount": "allpages" },
        success: function (oData) {
            that.getModel("dataModel").setData({ data: oData.results || [] });

            var oTable = that.byId("myTable");
            if (oTable) {
                oTable.unbindRows();
                oTable.bindRows({ path: "dataModel>/data" });
                oTable.setFirstVisibleRow(0);
            }
            // ... update pagination model ...
        },
        error: function () {
            that.getModel("dataModel").setProperty("/data", []);
        }
    });
},

// ── Row press / cellClick ─────────────────────────────────────────────────

onRowPress: function (oEvent) {
    var oContext = oEvent.getParameter("rowBindingContext");
    if (!oContext) { return; }  // clicked on empty row — ignore

    var sKeyValue = oContext.getProperty("DocumentNo");
    this.getRouter().navTo("detailRoute", { documentNo: sKeyValue });
},
```

## Key Rules
- Use `cellClick` (not `rowSelectionChange` or `press`) on `sap.ui.table.Table` for row navigation — it fires on any cell click.
- Always check `if (!oContext) { return; }` — clicking a blank row returns `null`.
- Call `unbindRows()` before `bindRows()` to avoid stale data being shown briefly.
- After rebinding, call `setFirstVisibleRow(0)` so the list scrolls back to the top.
- In `onBeforeHide`: clear the data model (`setProperty("/data", [])`) and call `unbindRows()` so the table is empty when re-entering the page.
- Set `visibleRowCountMode="Auto"` so the table fills available screen height automatically.
- Set `selectionMode="None"` when row clicks are handled via `cellClick` — avoids confusing selection highlighting.
