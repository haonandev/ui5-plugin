---
name: detail-page
description: Use when building a detail page in SAP UI5 that supports display, edit, and create modes via a route mode parameter — covers ObjectPageLayout with dynamic header, viewModel state, bindObject with dataReceived, footer Save/Cancel, and Edit/Delete button visibility
---

# Detail Page — Display / Edit / Create Modes

## UI5 Components Used
- `sap.uxap.ObjectPageLayout` — main layout with lazy loading and optional footer
- `sap.uxap.ObjectPageDynamicHeaderTitle` — expanded/snapped title with action buttons
- `sap.uxap.ObjectPageSection` / `sap.uxap.ObjectPageSubSection` — content sections
- `sap.ui.layout.form.SimpleForm` — form layout inside sections
- `sap.m.OverflowToolbar` — footer toolbar with Save/Cancel buttons
- `sap.ui.model.json.JSONModel` — `viewModel` for UI state (`isNew`, `editable`, `title`, valueState fields)

## Pattern Overview

The route includes a `mode` parameter: `"display"`, `"edit"`, or `"create"`. The controller reads `mode` in `_onRouteMatched` and sets `viewModel>/isNew` and `viewModel>/editable` accordingly.

- **Display mode:** `bindObject` to the OData entity path using `createKey`. Display fields read directly from OData model. Edit/Delete buttons are visible when `!editable && !isNew`.
- **Edit mode:** Same bind, but `editable=true`. Footer with Save/Cancel appears. On Save: `createOData` to an upsert endpoint; on Cancel: `resetChanges()`.
- **Create mode:** No `bindObject`. All key fields are F4-only. Data collected into a `newCustomer` JSONModel. On Save: `createOData` then navigate to display mode.

## Sample Source Code

### View (XML) — `MyDetail.view.xml`

```xml
<mvc:View
    controllerName="yourns.controller.MyDetail"
    xmlns="sap.m"
    xmlns:mvc="sap.ui.core.mvc"
    xmlns:uxap="sap.uxap"
    xmlns:f="sap.ui.layout.form"
>
    <Page showNavButton="true" navButtonPress=".onNavBack" title="{viewModel>/title}">
        <uxap:ObjectPageLayout
            id="objectPage"
            showFooter="{viewModel>/editable}"
            enableLazyLoading="true"
        >
            <uxap:headerTitle>
                <uxap:ObjectPageDynamicHeaderTitle>
                    <uxap:expandedHeading>
                        <Title text="{viewModel>/title}" wrapping="true" />
                    </uxap:expandedHeading>
                    <uxap:snappedHeading>
                        <Title text="{viewModel>/title}" />
                    </uxap:snappedHeading>
                    <uxap:actions>
                        <!-- Edit button: visible in display mode, hidden when creating -->
                        <Button
                            text="Edit"
                            icon="sap-icon://edit"
                            press=".onEdit"
                            visible="{= !${viewModel>/editable} &amp;&amp; !${viewModel>/isNew} &amp;&amp; ${userAuth>/CanEdit} }"
                        />
                        <Button
                            text="Delete"
                            icon="sap-icon://delete"
                            type="Reject"
                            press=".onDelete"
                            visible="{= !${viewModel>/editable} &amp;&amp; !${viewModel>/isNew} &amp;&amp; ${userAuth>/CanDelete} }"
                        />
                    </uxap:actions>
                </uxap:ObjectPageDynamicHeaderTitle>
            </uxap:headerTitle>

            <uxap:sections>
                <uxap:ObjectPageSection title="General Information">
                    <uxap:subSections>
                        <uxap:ObjectPageSubSection>
                            <f:SimpleForm editable="{viewModel>/editable}" layout="ResponsiveGridLayout">
                                <f:content>
                                    <Label text="Name" />
                                    <Input
                                        value="{Name}"
                                        editable="{viewModel>/editable}"
                                        valueState="{viewModel>/nameValueState}"
                                        valueStateText="{viewModel>/nameValueStateText}"
                                    />
                                    <Label text="Status" />
                                    <!-- Display mode -->
                                    <ObjectStatus
                                        text="{path: 'Status', formatter: '.formatter.formatStatusText'}"
                                        state="{path: 'Status', formatter: '.formatter.formatStatusState'}"
                                        visible="{= !${viewModel>/editable} }"
                                    />
                                    <!-- Edit/Create mode -->
                                    <Select
                                        selectedKey="{Status}"
                                        visible="{viewModel>/editable}"
                                    >
                                        <items>
                                            <core:Item xmlns:core="sap.ui.core" key="01" text="Active" />
                                            <core:Item xmlns:core="sap.ui.core" key="02" text="Inactive" />
                                        </items>
                                    </Select>
                                </f:content>
                            </f:SimpleForm>
                        </uxap:ObjectPageSubSection>
                    </uxap:subSections>
                </uxap:ObjectPageSection>
            </uxap:sections>

            <uxap:footer>
                <OverflowToolbar>
                    <ToolbarSpacer />
                    <Button text="Save"   type="Emphasized" press=".onSave" />
                    <Button text="Cancel" press=".onCancel" />
                </OverflowToolbar>
            </uxap:footer>
        </uxap:ObjectPageLayout>
    </Page>
</mvc:View>
```

### Controller (JS) — `MyDetail.controller.js`

```javascript
// Blank view model — reset to this on each route match
var _oBlankViewModel = {
    isNew:               false,
    editable:            false,
    title:               "",
    // Field-level validation state (replicate for each validated field)
    nameValueState:      "None",
    nameValueStateText:  ""
};

return BaseController.extend("yourns.controller.MyDetail", {

    onInit: function () {
        this.setModel(new JSONModel(Object.assign({}, _oBlankViewModel)), "viewModel");
        this.setModel(new JSONModel({}), "newItem");  // for create mode

        this.getRouter()
            .getRoute("myDetailRoute")
            .attachMatched(this._onRouteMatched, this);
    },

    _onRouteMatched: function (oEvent) {
        var oArgs = oEvent.getParameter("arguments");
        var sMode = oArgs.mode;  // "create" | "edit" | "display"
        var oBundle = this.getResourceBundle();

        if (sMode === "create") {
            this.getModel("viewModel").setData(Object.assign({}, _oBlankViewModel, {
                isNew:    true,
                editable: true,
                title:    oBundle.getText("createTitle")
            }));
            this.getModel("newItem").setData({ Status: "01" });
            this.getView().unbindObject();
            this._sCurrentPath = null;

        } else {
            var sKey1 = oArgs.Key1;
            var sKey2 = oArgs.Key2;
            var bEdit = (sMode === "edit");

            this.getModel("viewModel").setData(Object.assign({}, _oBlankViewModel, {
                isNew:    false,
                editable: bEdit,
                title:    oBundle.getText(bEdit ? "editTitle" : "displayTitle")
            }));
            this._bindView(sKey1, sKey2);
        }
    },

    _buildEntityPath: function (sKey1, sKey2) {
        return this.getODataModel().createKey("/MyEntitySet", {
            Key1: sKey1,
            Key2: sKey2
        });
    },

    _bindView: function (sKey1, sKey2) {
        var that  = this;
        var sPath = this._buildEntityPath(sKey1, sKey2);

        this.getView().bindObject({
            path: sPath,
            urlParameters: { "$select": "Key1,Key2,Name,Status" },
            events: {
                dataReceived: function (oEvent) {
                    var oData = oEvent.getParameter("data");
                    if (oData) {
                        // Copy computed/display-only fields into viewModel
                        var oVM = that.getModel("viewModel");
                        if (oData.RelatedDescription) {
                            oVM.setProperty("/relatedDescription", oData.RelatedDescription);
                        }
                    }
                }
            }
        });
        this._sCurrentPath = sPath;
    },

    onEdit: function () {
        var oVM = this.getModel("viewModel");
        oVM.setProperty("/editable", true);
        oVM.setProperty("/title", this.getResourceBundle().getText("editTitle"));
    },

    onSave: function () {
        var oVM   = this.getModel("viewModel");
        var that  = this;

        if (oVM.getProperty("/isNew")) {
            if (!this._validateCreate()) { return; }

            var oPayload = Object.assign(
                { Key1: oVM.getProperty("/key1"), Key2: oVM.getProperty("/key2") },
                this.getModel("newItem").getData()
            );
            this.createOData("/MyEntitySet", oPayload)
                .then(function () {
                    that.showSuccess("Created successfully");
                    that.getRouter().navTo("myDetailRoute", { mode: "display", Key1: oPayload.Key1, Key2: oPayload.Key2 });
                })
                .catch(function (oError) { that.showError(oError); });

        } else {
            var oCtx  = this.getView().getBindingContext();
            var oData = oCtx.getObject();
            // For upsert endpoint: POST to a "MasterSet" entity
            this.createOData("/MyEntitySet", oData)
                .then(function () {
                    that.showSuccess("Saved successfully");
                    oVM.setProperty("/editable", false);
                    oVM.setProperty("/title", that.getResourceBundle().getText("displayTitle"));
                    that.getView().getElementBinding().refresh();
                })
                .catch(function (oError) { that.showError(oError); });
        }
    },

    onCancel: function () {
        var oVM = this.getModel("viewModel");
        if (oVM.getProperty("/isNew")) {
            this.getRouter().navTo("myListRoute");
        } else {
            this.getODataModel().resetChanges();
            oVM.setProperty("/editable", false);
            oVM.setProperty("/title", this.getResourceBundle().getText("displayTitle"));
            // Clear all validation state
            ["name"].forEach(function (sField) {
                oVM.setProperty("/" + sField + "ValueState", "None");
                oVM.setProperty("/" + sField + "ValueStateText", "");
            });
        }
    },

    onDelete: function () {
        var that = this;
        this.showConfirmation("Delete this record?", function () {
            that.deleteOData(that._sCurrentPath)
                .then(function () {
                    that.showSuccess("Deleted successfully");
                    that.getRouter().navTo("myListRoute");
                })
                .catch(function (oError) { that.showError(oError); });
        });
    },

    _validateCreate: function () {
        var oVM    = this.getModel("viewModel");
        var bValid = true;
        if (!oVM.getProperty("/key1")) {
            oVM.setProperty("/key1ValueState", "Error");
            oVM.setProperty("/key1ValueStateText", "Key 1 is required");
            bValid = false;
        }
        return bValid;
    },

    onNavBack: function () {
        if (!this.getModel("viewModel").getProperty("/isNew")) {
            this.getODataModel().resetChanges();
        }
        this.getRouter().navTo("myListRoute");
    }
});
```

## Key Rules
- `_oBlankViewModel` is defined outside `return` as a module-level constant and cloned with `Object.assign({}, ...)` on each route match — never mutate it directly.
- Use `createKey` to build entity paths — it handles URL encoding of composite keys.
- Use `dataReceived` on `bindObject` to copy read-only/computed fields into `viewModel` (they are not two-way bindable via OData).
- `showFooter` is bound to `viewModel>/editable` so the Save/Cancel footer only appears in edit/create mode.
- Edit/Delete button visibility uses the expression `!editable && !isNew && userAuth>/CanXYZ` — triple-gated.
- On Cancel (edit mode): call `resetChanges()` on the OData model to discard pending changes.
- For an upsert backend: use `createOData` for both create and edit — the backend handles insert-or-update logic.
