---
name: filter-bar
description: Use when adding a filter bar to an SAP UI5 list page — covers sap.ui.comp.filterbar.FilterBar with FilterGroupItem-wrapped inputs, a filters JSONModel for two-way binding, Go/Reset handlers, and Enter-key search via the submit event
---

# Filter Bar — sap.ui.comp.filterbar.FilterBar

## UI5 Components Used
- `sap.ui.comp.filterbar.FilterBar` — container that renders "Go" and "Reset" buttons and manages filter items
- `sap.ui.comp.filterbar.FilterGroupItem` — wrapper for each individual filter control inside the bar
- `sap.m.Input` — filter input; `submit` event fires on Enter key
- `sap.ui.model.json.JSONModel` — `filters` model holding all current filter values

## Pattern Overview

All filter field values live in a dedicated `filters` JSONModel (`{ field1: "", field2: "", ... }`). Each input is two-way bound to that model. The FilterBar fires `search` when the user clicks **Go** or calls `fireSearch()`, and fires `reset` when the user clicks **Reset**. Adding `submit=".onSearch"` to each `Input` makes the Enter key trigger the same search handler.

**Required:** add `"sap.ui.comp": {}` to `sap.ui5 > dependencies > libs` in `manifest.json`.

## Sample Source Code

### manifest.json — add library dependency

```json
"sap.ui5": {
    "dependencies": {
        "libs": {
            "sap.m": {},
            "sap.ui.core": {},
            "sap.ui.comp": {}
        }
    }
}
```

### View (XML) — FilterBar with inputs

```xml
<mvc:View controllerName="myapp.controller.List"
    xmlns:mvc="sap.ui.core.mvc"
    xmlns="sap.m"
    xmlns:fb="sap.ui.comp.filterbar">

    <Page title="List">
        <content>
            <fb:FilterBar
                id="filterBar"
                search=".onSearch"
                reset=".onReset">
                <fb:filterGroupItems>
                    <fb:FilterGroupItem
                        groupName="Basic"
                        name="field1"
                        label="Field 1"
                        visibleInFilterBar="true">
                        <fb:control>
                            <Input
                                id="field1Input"
                                value="{filters>/field1}"
                                placeholder="Enter Field 1"
                                submit=".onSearch" />
                        </fb:control>
                    </fb:FilterGroupItem>

                    <fb:FilterGroupItem
                        groupName="Basic"
                        name="field2"
                        label="Field 2"
                        visibleInFilterBar="true">
                        <fb:control>
                            <Input
                                id="field2Input"
                                value="{filters>/field2}"
                                placeholder="Enter Field 2"
                                submit=".onSearch" />
                        </fb:control>
                    </fb:FilterGroupItem>
                </fb:filterGroupItems>
            </fb:FilterBar>

            <!-- table goes here -->
        </content>
    </Page>
</mvc:View>
```

### Controller (JS) — onInit, onSearch, onReset

```javascript
sap.ui.define([
    "myapp/controller/BaseController",
    "sap/ui/model/json/JSONModel",
    "sap/ui/model/Filter",
    "sap/ui/model/FilterOperator"
], function (BaseController, JSONModel, Filter, FilterOperator) {
    "use strict";

    return BaseController.extend("myapp.controller.List", {

        onInit: function () {
            // One model holds all filter values
            this.setModel(new JSONModel({
                field1: "",
                field2: ""
            }), "filters");

            this.setModel(new JSONModel({ data: [] }), "dataModel");
        },

        onSearch: function () {
            var oFilters = this.getModel("filters");
            var sField1 = oFilters.getProperty("/field1").trim();
            var sField2 = oFilters.getProperty("/field2").trim();

            var aFilters = [];
            if (sField1) {
                aFilters.push(new Filter("Field1", FilterOperator.EQ, sField1));
            }
            if (sField2) {
                aFilters.push(new Filter("Field2", FilterOperator.Contains, sField2));
            }

            this._loadData(aFilters);
        },

        onReset: function () {
            this.getModel("filters").setData({ field1: "", field2: "" });
            // Optionally clear ValueState on inputs
            ["field1Input", "field2Input"].forEach(function (sId) {
                var oInput = this.byId(sId);
                if (oInput) {
                    oInput.setValueState("None");
                    oInput.setValueStateText("");
                }
            }, this);
        },

        _loadData: function (aFilters) {
            // ... read from OData or REST and bind table rows ...
        }
    });
});
```

## Key Rules
- Always declare `xmlns:fb="sap.ui.comp.filterbar"` in the view root element.
- Always add `"sap.ui.comp": {}` to `manifest.json` libs — the library is not auto-loaded.
- Use a dedicated `filters` JSONModel — never mix filter values into `dataModel` or a `viewModel`.
- Wire `search=".onSearch"` on `FilterBar` (Go button) **and** `submit=".onSearch"` on each `Input` (Enter key) — both must point to the same handler.
- Wire `reset=".onReset"` on `FilterBar` and reset the model with `setData({...})` so all bindings update in one pass.
- Read filter values from the model in `onSearch` (`getProperty`), not from `oInput.getValue()` — the model is the source of truth.
- For cascading filters (Level1 → Level2 → Level3 with F4 value help), use the `ui5-skills:filter-bar-cascade` skill instead.
