---
name: app-shell
description: Use when building an SAP UI5 application shell with a side navigation panel, header toolbar, and a router-managed page container using sap.tnt.ToolPage and sap.tnt.SideNavigation
---

# App Shell — ToolPage + SideNavigation

## UI5 Components Used
- `sap.tnt.ToolPage` — root layout with header, side nav, and main content slots
- `sap.tnt.ToolHeader` — top application header bar
- `sap.tnt.SideNavigation` — collapsible left-side navigation, `selectedKey` bound to a view model
- `sap.tnt.NavigationList` — container for nav items
- `sap.tnt.NavigationListItem` — individual nav item with `key`, `text`, and `icon`
- `sap.m.App` — router-managed page container placed in `tnt:mainContents`
- `sap.ui.model.json.JSONModel` — view model holding `selectedKey`

## Pattern Overview

The app shell uses `sap.tnt.ToolPage` as the root. Navigation items map 1:1 to router route names. The `App.controller.js` listens to all routes and syncs the `selectedKey` so the correct nav item is highlighted — including when on a detail page (detail routes map back to their parent list key).

## Sample Source Code

### View (XML) — `App.view.xml`

```xml
<mvc:View
    controllerName="yourns.controller.App"
    xmlns="sap.m"
    xmlns:mvc="sap.ui.core.mvc"
    xmlns:tnt="sap.tnt"
    displayBlock="true"
    height="100%"
>
    <tnt:ToolPage id="toolPage">
        <tnt:header>
            <tnt:ToolHeader id="shellHeader">
                <Image src="sap-icon://home" width="2rem" />
                <Title text="{i18n>appTitle}" />
            </tnt:ToolHeader>
        </tnt:header>

        <tnt:sideContent>
            <tnt:SideNavigation
                id="sideNavigation"
                selectedKey="{view>/selectedKey}"
                itemSelect=".onItemSelect"
            >
                <tnt:NavigationList id="navigationList">
                    <tnt:NavigationListItem
                        text="{i18n>navHome}"
                        icon="sap-icon://home"
                        key="home"
                    />
                    <tnt:NavigationListItem
                        text="{i18n>navListPage}"
                        icon="sap-icon://folder"
                        key="listPage"
                    />
                    <tnt:NavigationListItem
                        text="{i18n>navMasterData}"
                        icon="sap-icon://database"
                        key="masterData"
                    />
                </tnt:NavigationList>
            </tnt:SideNavigation>
        </tnt:sideContent>

        <tnt:mainContents>
            <App id="pageContainer" />
        </tnt:mainContents>
    </tnt:ToolPage>
</mvc:View>
```

### Controller (JS) — `App.controller.js`

```javascript
sap.ui.define([
    "yourns/controller/BaseController",
    "sap/ui/model/json/JSONModel"
], function (BaseController, JSONModel) {
    "use strict";

    return BaseController.extend("yourns.controller.App", {

        onInit: function () {
            // View model drives the SideNavigation selectedKey binding
            var oViewModel = new JSONModel({ selectedKey: "home" });
            this.getView().setModel(oViewModel, "view");

            // Attach _onRouteMatched to every route so the nav highlights correctly
            var oRouter = this.getOwnerComponent().getRouter();
            ["home", "listPage", "listDetail", "masterData", "masterDetail"].forEach(function (sRoute) {
                oRouter.getRoute(sRoute).attachMatched(this._onRouteMatched, this);
            }, this);
        },

        onItemSelect: function (oEvent) {
            var sKey = oEvent.getParameter("item").getKey();
            this.getOwnerComponent().getRouter().navTo(sKey);
        },

        _onRouteMatched: function (oEvent) {
            var sRouteName = oEvent.getParameter("name");
            var oViewModel = this.getView().getModel("view");

            // Map detail routes back to their parent list key for correct highlighting
            var mDetailToParent = {
                "listDetail":   "listPage",
                "masterDetail": "masterData"
            };
            var sKey = mDetailToParent[sRouteName] || sRouteName;
            oViewModel.setProperty("/selectedKey", sKey);
        }
    });
});
```

## Key Rules
- `selectedKey` on `SideNavigation` must be bound two-way to a `view` JSONModel property.
- The `key` attribute of each `NavigationListItem` must exactly match the route name it navigates to.
- Detail routes (e.g. `listDetail`) do NOT appear in the nav — map them to their parent in `_onRouteMatched`.
- The `App` control (`id="pageContainer"`) is the target for all router targets; it must sit inside `tnt:mainContents`.
- Attach `_onRouteMatched` to **all** routes in `onInit`, not just top-level ones.
