---
name: filter-bar-cascade
description: Use when building a filter bar with cascading (dependent) input fields in SAP UI5 — level 1 drives level 2 which drives level 3, each with F4 value help, manual-type validation, and auto-select when only one match exists downstream
---

# Filter Bar with 3-Level Cascading Inputs

## UI5 Components Used
- `sap.ui.comp.filterbar.FilterBar` — filter bar container with "Go" and "Reset" buttons
- `sap.ui.comp.filterbar.FilterGroupItem` — wraps each filter input inside the filter bar
- `sap.m.Input` — filter input with `showValueHelp="true"` and `valueHelpRequest` handler
- `sap.ui.model.json.JSONModel` — `filters` model holding the current filter values
- `sap.ui.model.Filter` / `sap.ui.model.FilterOperator` — OData filter construction

## Pattern Overview

Three cascade levels: **Level1** → **Level2** → **Level3** (e.g. Region → Company → CostCenter).

Rules:
- Level2 is filtered by Level1; Level3 is filtered by Level1 + Level2.
- When Level1 changes (typed or F4), Level2 and Level3 are reset.
- When Level2 changes, Level3 is reset.
- After Level1 or Level2 change, if only one record exists downstream, it is auto-selected.
- Manual typing validates against the backend (`_validateInputAsync`). If invalid → `ValueState.Error`.

## Sample Source Code

### View (XML) — Filter bar section

```xml
<fb:FilterBar
    xmlns:fb="sap.ui.comp.filterbar"
    id="filterBar"
    search=".onSearch"
    reset=".onReset"
>
    <fb:filterGroupItems>
        <fb:FilterGroupItem
            groupName="Basic"
            name="level1"
            label="Level 1"
            visibleInFilterBar="true"
        >
            <fb:control>
                <Input
                    id="level1Input"
                    value="{filters>/level1}"
                    showValueHelp="true"
                    valueHelpRequest=".onLevel1VHRequest"
                    change=".onLevel1Change"
                    placeholder="Enter Level 1"
                />
            </fb:control>
        </fb:FilterGroupItem>

        <fb:FilterGroupItem
            groupName="Basic"
            name="level2"
            label="Level 2"
            visibleInFilterBar="true"
        >
            <fb:control>
                <Input
                    id="level2Input"
                    value="{filters>/level2}"
                    showValueHelp="true"
                    valueHelpRequest=".onLevel2VHRequest"
                    change=".onLevel2Change"
                    placeholder="Enter Level 2"
                />
            </fb:control>
        </fb:FilterGroupItem>

        <fb:FilterGroupItem
            groupName="Basic"
            name="level3"
            label="Level 3"
            visibleInFilterBar="true"
        >
            <fb:control>
                <Input
                    id="level3Input"
                    value="{filters>/level3}"
                    showValueHelp="true"
                    valueHelpRequest=".onLevel3VHRequest"
                    change=".onLevel3Change"
                    placeholder="Enter Level 3"
                />
            </fb:control>
        </fb:FilterGroupItem>
    </fb:filterGroupItems>
</fb:FilterBar>
```

### Controller (JS) — cascade logic

```javascript
// In onInit:
this.setModel(new JSONModel({
    level1: "",
    level2: "",
    level3: ""
}), "filters");

// ── Search ─────────────────────────────────────────────────────────────────

onSearch: function () {
    var oFilters = this.getModel("filters");
    var sL1 = oFilters.getProperty("/level1");
    var sL2 = oFilters.getProperty("/level2");
    var sL3 = oFilters.getProperty("/level3");
    var oL1Input = this.byId("level1Input");
    var aErrors = [];

    oL1Input.setValueState("None");

    if (!sL1) {
        oL1Input.setValueState("Error");
        oL1Input.setValueStateText("Level 1 is required");
        aErrors.push("Level 1 is required.");
    }
    if (aErrors.length > 0) {
        sap.m.MessageBox.error(aErrors.join("\n"));
        return;
    }
    // Reset to page 1 and load data
    this._loadData();
},

onReset: function () {
    this.getModel("filters").setData({ level1: "", level2: "", level3: "" });
    ["level1Input", "level2Input", "level3Input"].forEach(function (sId) {
        var oInput = this.byId(sId);
        if (oInput) { oInput.setValueState("None"); oInput.setValueStateText(""); }
    }, this);
},

// ── Change handlers ────────────────────────────────────────────────────────

onLevel1Change: function (oEvent) {
    var oInput = oEvent.getSource();
    var sValue = oInput.getValue().trim().toUpperCase();
    oInput.setValue(sValue);
    var oFilters = this.getModel("filters");
    var that = this;

    if (!sValue) {
        oFilters.setProperty("/level1", "");
        oFilters.setProperty("/level2", "");
        oFilters.setProperty("/level3", "");
        this.byId("level2Input").setValueState("None");
        this.byId("level3Input").setValueState("None");
        return;
    }

    this._validateInputAsync(oInput, "Level1EntityVH", "Level1Key", sValue).then(function (bValid) {
        if (!bValid) { return; }
        oFilters.setProperty("/level1", sValue);
        oFilters.setProperty("/level2", "");
        oFilters.setProperty("/level3", "");
        that.byId("level2Input").setValueState("None");
        that.byId("level3Input").setValueState("None");
        that._autoSelectLevel2IfSingle(sValue);
    });
},

onLevel2Change: function (oEvent) {
    var oInput = oEvent.getSource();
    var sValue = oInput.getValue().trim();
    var oFilters = this.getModel("filters");
    var sL1 = oFilters.getProperty("/level1");
    var that = this;

    if (!sValue) {
        oFilters.setProperty("/level2", "");
        oFilters.setProperty("/level3", "");
        this.byId("level3Input").setValueState("None");
        return;
    }
    var aExtra = sL1 ? [new Filter("Level1Key", FilterOperator.EQ, sL1)] : [];
    this._validateInputAsync(oInput, "Level2EntityVH", "Level2Key", sValue, aExtra).then(function (bValid) {
        if (!bValid) { return; }
        oFilters.setProperty("/level2", sValue);
        oFilters.setProperty("/level3", "");
        that.byId("level3Input").setValueState("None");
        that._autoSelectLevel3IfSingle(sL1, sValue);
    });
},

onLevel3Change: function (oEvent) {
    var oInput = oEvent.getSource();
    var sValue = oInput.getValue().trim();
    var oFilters = this.getModel("filters").getData();
    var aExtra = [];
    if (oFilters.level1) { aExtra.push(new Filter("Level1Key", FilterOperator.EQ, oFilters.level1)); }
    if (oFilters.level2) { aExtra.push(new Filter("Level2Key", FilterOperator.EQ, oFilters.level2)); }
    this._validateInputAsync(oInput, "Level3EntityVH", "Level3Key", sValue, aExtra);
},

// ── Async validation ───────────────────────────────────────────────────────

_validateInputAsync: function (oInput, sEntitySet, sField, sValue, aExtraFilters) {
    if (!sValue) {
        oInput.setValueState("None");
        oInput.setValueStateText("");
        return Promise.resolve(true);
    }
    var aFilters = [new Filter(sField, FilterOperator.EQ, sValue)].concat(aExtraFilters || []);
    var that = this;
    return new Promise(function (resolve) {
        that.getODataModel().read("/" + sEntitySet, {
            urlParameters: { "$top": "1", "$select": sField },
            filters: aFilters,
            success: function (oData) {
                if (oData.results.length > 0) {
                    oInput.setValueState("None");
                    oInput.setValueStateText("");
                    resolve(true);
                } else {
                    oInput.setValueState("Error");
                    oInput.setValueStateText(sField + " not found");
                    resolve(false);
                }
            },
            error: function () {
                oInput.setValueState("Error");
                oInput.setValueStateText(sField + " not found");
                resolve(false);
            }
        });
    });
},

// ── Auto-select downstream when only one match ─────────────────────────────

_autoSelectLevel2IfSingle: function (sL1) {
    if (!sL1) { return; }
    var that = this;
    this.getODataModel().read("/Level2EntityVH", {
        filters: [new Filter("Level1Key", FilterOperator.EQ, sL1)],
        urlParameters: { "$top": "2", "$select": "Level2Key" },
        success: function (oData) {
            if (oData.results && oData.results.length === 1) {
                that.getModel("filters").setProperty("/level2", oData.results[0].Level2Key);
                that.byId("level2Input").setValueState("None");
                that._autoSelectLevel3IfSingle(sL1, oData.results[0].Level2Key);
            }
        },
        error: function () { /* silently fail — user can select manually */ }
    });
},

_autoSelectLevel3IfSingle: function (sL1, sL2) {
    if (!sL1 || !sL2) { return; }
    var that = this;
    this.getODataModel().read("/Level3EntityVH", {
        filters: [
            new Filter("Level1Key", FilterOperator.EQ, sL1),
            new Filter("Level2Key", FilterOperator.EQ, sL2)
        ],
        urlParameters: { "$top": "2", "$select": "Level3Key" },
        success: function (oData) {
            if (oData.results && oData.results.length === 1) {
                that.getModel("filters").setProperty("/level3", oData.results[0].Level3Key);
                that.byId("level3Input").setValueState("None");
            }
        },
        error: function () { /* silently fail */ }
    });
},

// ── Value Help requests ────────────────────────────────────────────────────

onLevel1VHRequest: function () {
    var oFilters = this.getModel("filters");
    var that = this;
    this._openValueHelpDialog({
        title: "Level 1",
        key: "Level1Key",
        descriptionKey: "Level1Name",
        entitySet: "Level1EntityVH",
        baseFilters: [],
        columns: [
            { label: "Key",  field: "Level1Key",  width: "10rem" },
            { label: "Name", field: "Level1Name" }
        ],
        onConfirm: function (oToken) {
            oFilters.setProperty("/level1", oToken.getKey());
            oFilters.setProperty("/level2", "");
            oFilters.setProperty("/level3", "");
            that.byId("level1Input").setValueState("None");
            that.byId("level2Input").setValueState("None");
            that.byId("level3Input").setValueState("None");
            that._autoSelectLevel2IfSingle(oToken.getKey());
        }
    });
},

onLevel2VHRequest: function () {
    var oFilters = this.getModel("filters");
    var sL1 = oFilters.getProperty("/level1");
    var that = this;
    this._openValueHelpDialog({
        title: "Level 2",
        key: "Level2Key",
        descriptionKey: "Level2Name",
        entitySet: "Level2EntityVH",
        baseFilters: sL1 ? [new Filter("Level1Key", FilterOperator.EQ, sL1)] : [],
        columns: [
            { label: "Level 1", field: "Level1Key", width: "10rem" },
            { label: "Key",     field: "Level2Key", width: "12rem" },
            { label: "Name",    field: "Level2Name" }
        ],
        onConfirm: function (oToken) {
            oFilters.setProperty("/level2", oToken.getKey());
            oFilters.setProperty("/level3", "");
            that.byId("level2Input").setValueState("None");
            that.byId("level3Input").setValueState("None");
            that._autoSelectLevel3IfSingle(sL1, oToken.getKey());
        }
    });
},

onLevel3VHRequest: function () {
    var oFilters = this.getModel("filters");
    var sL1 = oFilters.getProperty("/level1");
    var sL2 = oFilters.getProperty("/level2");
    var aBase = [];
    if (sL1) { aBase.push(new Filter("Level1Key", FilterOperator.EQ, sL1)); }
    if (sL2) { aBase.push(new Filter("Level2Key", FilterOperator.EQ, sL2)); }
    var that = this;
    this._openValueHelpDialog({
        title: "Level 3",
        key: "Level3Key",
        entitySet: "Level3EntityVH",
        baseFilters: aBase,
        columns: [
            { label: "Level 1", field: "Level1Key", width: "10rem" },
            { label: "Level 2", field: "Level2Key", width: "12rem" },
            { label: "Key",     field: "Level3Key", width: "14rem" }
        ],
        onConfirm: function (oToken) {
            oFilters.setProperty("/level3", oToken.getKey());
            that.byId("level3Input").setValueState("None");
        }
    });
},
```

## Key Rules
- The `filters` JSONModel is separate from any upload/dialog model — never write filter field values into another model.
- `_validateInputAsync` uses `$top=1` and `$select` with just the key field for performance.
- Auto-select checks with `$top=2` — if the result count is exactly 1, set the value; if > 1, leave blank for the user.
- Always clear downstream fields when an upstream field changes, even if the value is valid (cascade reset).
- Reset `ValueState` to `"None"` after a successful F4 selection.
- On page `onBeforeHide`, clear table data, reset pagination, and reset filter value states to `"None"`.
