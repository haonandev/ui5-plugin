---
name: editable-inline-list
description: Use when building an editable inline list inside a detail page in SAP UI5 — covers adding and deleting rows in a JSONModel array with the replace-whole-array trick to trigger binding refresh, including an optional per-row F4 value help
---

# Editable Inline List — Add / Delete Rows in JSONModel Array

## UI5 Components Used
- `sap.m.Table` — responsive table bound to a JSONModel array
- `sap.m.ColumnListItem` — row template with editable cells
- `sap.m.Input` — editable cell with optional F4 value help (`showValueHelp="true"`)
- `sap.m.Button` — per-row Delete button and toolbar Add button
- `sap.m.OverflowToolbar` — table toolbar with "Add" button
- `sap.ui.model.json.JSONModel` — `viewModel` holding the list array (e.g. `/emailList`, `/itemList`)

## Pattern Overview

The list is stored as a plain JS array in the `viewModel` JSONModel (e.g. `viewModel>/itemList`). Because JSONModel does not observe nested object mutations, you must **replace the entire array** (`setProperty("/itemList", aNewList)`) to trigger binding refresh.

For Add: `.slice()` the array, `push` a blank object, and `setProperty` with the new array.
For Delete: `.slice()` the array, `splice` the index out, and `setProperty` with the new array.
For F4 per-row: read the row index from the binding context path, open VHD, then replace the whole array.

## Sample Source Code

### View (XML) — Inline list with Add and Delete

```xml
<!-- Inside an ObjectPageSection or SimpleForm -->
<Table
    id="itemTable"
    items="{viewModel>/itemList}"
>
    <headerToolbar>
        <OverflowToolbar>
            <Title text="Items" />
            <ToolbarSpacer />
            <Button
                icon="sap-icon://add"
                text="Add"
                press=".onAddItem"
                visible="{viewModel>/editable}"
            />
        </OverflowToolbar>
    </headerToolbar>

    <columns>
        <Column><Text text="Code" /></Column>
        <Column><Text text="Description" /></Column>
        <Column><Text text="" /></Column>
    </columns>

    <items>
        <ColumnListItem>
            <cells>
                <!-- F4-enabled input: editable in edit mode -->
                <Input
                    value="{viewModel>itemCode}"
                    showValueHelp="{viewModel>/editable}"
                    valueHelpRequest=".onItemCodeVHRequest"
                    editable="{viewModel>/editable}"
                    placeholder="Code"
                />
                <!-- Plain editable input -->
                <Input
                    value="{viewModel>itemDescription}"
                    editable="{viewModel>/editable}"
                    placeholder="Description"
                />
                <!-- Delete button — visible in edit mode only -->
                <Button
                    icon="sap-icon://delete"
                    type="Reject"
                    press=".onDeleteItem"
                    visible="{viewModel>/editable}"
                />
            </cells>
        </ColumnListItem>
    </items>
</Table>
```

### Controller (JS)

```javascript
// In onInit / route matched — initialise the list:
this.getModel("viewModel").setProperty("/itemList", []);

// ── Add row ───────────────────────────────────────────────────────────────

onAddItem: function () {
    var oVM  = this.getModel("viewModel");
    var aList = oVM.getProperty("/itemList").slice();  // clone array
    aList.push({ itemCode: "", itemDescription: "" }); // blank row
    oVM.setProperty("/itemList", aList);              // replace → triggers binding refresh
},

// ── Delete row ────────────────────────────────────────────────────────────

onDeleteItem: function (oEvent) {
    var oVM   = this.getModel("viewModel");
    var oCtx  = oEvent.getSource().getBindingContext("viewModel");
    // Path is "viewModel>/itemList/3" — take the last segment as index
    var iIdx  = parseInt(oCtx.getPath().split("/").pop(), 10);
    var aList = oVM.getProperty("/itemList").slice();
    aList.splice(iIdx, 1);
    oVM.setProperty("/itemList", aList);
},

// ── Per-row F4 value help ─────────────────────────────────────────────────

onItemCodeVHRequest: function (oEvent) {
    var oVM   = this.getModel("viewModel");
    var oCtx  = oEvent.getSource().getBindingContext("viewModel");
    var iIdx  = parseInt(oCtx.getPath().split("/").pop(), 10);

    this._openValueHelpDialog({
        title:     "Select Item",
        key:       "ItemCode",
        descriptionKey: "ItemDescription",
        entitySet: "MyItemVH",
        baseFilters: [],
        columns: [
            { label: "Code",        field: "ItemCode",        width: "12rem" },
            { label: "Description", field: "ItemDescription" }
        ],
        onConfirm: function (oToken, oRowData) {
            var sKey  = oToken.getKey() || "";
            var sName = oRowData ? (oRowData.ItemDescription || "") : "";
            // Strip " (key)" suffix if present
            var sSuffix = " (" + sKey + ")";
            if (!sName) {
                sName = oToken.getText() || "";
                if (sName.endsWith(sSuffix)) { sName = sName.slice(0, -sSuffix.length); }
            }
            // Replace whole array so binding refreshes
            var aList = oVM.getProperty("/itemList").slice();
            aList[iIdx] = { itemCode: sKey, itemDescription: sName };
            oVM.setProperty("/itemList", aList);
        }
    });
},

// ── Build deep-link payload for Save ──────────────────────────────────────

_buildItemPayload: function () {
    return this.getModel("viewModel")
        .getProperty("/itemList")
        .filter(function (oItem) { return oItem.itemCode; })  // skip blank rows
        .map(function (oItem, iIndex) {
            return {
                ItemCode:        oItem.itemCode,
                ItemDescription: oItem.itemDescription,
                ItemNumber:      String(iIndex + 1).padStart(3, "0")  // "001", "002", …
            };
        });
},
```

## Key Rules
- **Always replace the entire array** with `setProperty("/itemList", aList)` after mutation — JSONModel does not detect in-place mutations.
- Extract the row index from the binding context path: `parseInt(oCtx.getPath().split("/").pop(), 10)`.
- Use `.slice()` to clone the array before mutating — never mutate the array returned by `getProperty` directly.
- The table's `items` binding must use the named model prefix: `items="{viewModel>/itemList}"`.
- Cell bindings inside `ColumnListItem` must also use the named model prefix: `value="{viewModel>itemCode}"` (no leading slash — relative to the item context).
- For F4 per-row: after confirm, replace the item at `aList[iIdx]` (not `push`) so the row updates in-place.
- Filter out blank/empty rows in `_buildItemPayload` before sending to the backend.
