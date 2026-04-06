---
name: base-controller
description: Use when creating or extending a BaseController in SAP UI5 OData V2 applications — provides Promise-wrapped OData CRUD helpers, busy indicator with timeout, OData error parsing, navigation helpers, and confirmation dialogs
---

# BaseController — OData Helpers, Busy Indicator, Error Handling

## UI5 Components Used
- `sap.ui.core.mvc.Controller` — base class to extend
- `sap.ui.core.UIComponent` — used to get the router
- `sap.ui.core.routing.History` — for browser-back navigation
- `sap.m.MessageBox` — error and confirmation dialogs
- `sap.m.MessageToast` — success toasts
- `sap.ui.core.BusyIndicator` — global busy overlay with timeout protection

## Pattern Overview

All controllers extend `BaseController`. It provides:
- `getRouter` / `getModel` / `setModel` / `getResourceBundle` — convenience accessors
- `showBusy` / `hideBusy` — global busy indicator with a 60-second timeout that auto-hides and shows an error
- `showSuccess` / `showError` / `showConfirmation` — standardized user feedback
- `_parseErrorMessage` — parses OData V2 error responses (handles `responseText`, `response.body`, `message`, `statusText`)
- `readOData` / `createOData` / `updateOData` / `deleteOData` / `callFunction` — Promise-wrapped wrappers around `oModel.read/create/update/remove/callFunction` that auto-show/hide busy

## Sample Source Code

### Controller (JS) — `BaseController.js`

```javascript
sap.ui.define([
    "sap/ui/core/mvc/Controller",
    "sap/ui/core/UIComponent",
    "sap/ui/core/routing/History",
    "sap/m/MessageBox",
    "sap/m/MessageToast",
    "sap/ui/core/BusyIndicator",
    "yourns/model/formatter"
], function (Controller, UIComponent, History, MessageBox, MessageToast, BusyIndicator, formatter) {
    "use strict";

    var BUSY_DELAY   = 0;
    var BUSY_TIMEOUT = 60000; // 60 s

    return Controller.extend("yourns.controller.BaseController", {
        formatter: formatter,

        getRouter: function () {
            return UIComponent.getRouterFor(this);
        },

        getModel: function (sName) {
            return this.getView().getModel(sName);
        },

        setModel: function (oModel, sName) {
            return this.getView().setModel(oModel, sName);
        },

        getResourceBundle: function () {
            return this.getOwnerComponent().getModel("i18n").getResourceBundle();
        },

        onNavBack: function (sDefaultRoute) {
            var sPreviousHash = History.getInstance().getPreviousHash();
            if (sPreviousHash !== undefined) {
                window.history.go(-1);
            } else {
                this.getRouter().navTo(sDefaultRoute || "home", {}, true);
            }
        },

        // ── Busy Indicator ────────────────────────────────────────────────────

        showBusy: function (iTimeout) {
            var that = this;
            if (this._busyTimeout) {
                clearTimeout(this._busyTimeout);
                this._busyTimeout = null;
            }
            BusyIndicator.show(BUSY_DELAY);
            this._busyTimeout = setTimeout(function () {
                that.hideBusy();
                that.showError("Request timed out");
            }, iTimeout || BUSY_TIMEOUT);
        },

        hideBusy: function () {
            BusyIndicator.hide();
            if (this._busyTimeout) {
                clearTimeout(this._busyTimeout);
                this._busyTimeout = null;
            }
        },

        // ── User Feedback ─────────────────────────────────────────────────────

        showSuccess: function (sMessage) {
            MessageToast.show(sMessage);
        },

        showError: function (vError, sTitle) {
            MessageBox.error(this._parseErrorMessage(vError), {
                title: sTitle || "Error"
            });
        },

        showConfirmation: function (sMessage, fnConfirm, fnCancel, sTitle) {
            MessageBox.confirm(sMessage, {
                title: sTitle || "Confirm",
                onClose: function (oAction) {
                    if (oAction === MessageBox.Action.OK) {
                        if (fnConfirm) { fnConfirm(); }
                    } else {
                        if (fnCancel) { fnCancel(); }
                    }
                }
            });
        },

        // ── OData Error Parser ────────────────────────────────────────────────

        _parseErrorMessage: function (vError) {
            if (typeof vError === "string") { return vError; }
            if (!vError) { return "An unknown error occurred"; }
            try {
                if (vError.responseText) {
                    var o = JSON.parse(vError.responseText);
                    if (o.error && o.error.message) {
                        return o.error.message.value || o.error.message;
                    }
                }
                if (vError.response && vError.response.body) {
                    var b = JSON.parse(vError.response.body);
                    if (b.error && b.error.message) {
                        return b.error.message.value || b.error.message;
                    }
                }
                if (vError.message)    { return vError.message; }
                if (vError.statusText) { return vError.statusText; }
            } catch (e) {
                if (vError.responseText) { return vError.responseText.substring(0, 200); }
            }
            return "An error occurred while processing your request";
        },

        // ── OData Accessors ───────────────────────────────────────────────────

        getODataModel: function () {
            return this.getOwnerComponent().getModel();
        },

        getServiceUrl: function () {
            var oModel = this.getODataModel();
            return oModel ? oModel.sServiceUrl : "";
        },

        // ── Promise-wrapped OData Operations ─────────────────────────────────

        readOData: function (sPath, oParameters) {
            var oModel = this.getODataModel();
            var that   = this;
            oParameters = oParameters || {};
            return new Promise(function (resolve, reject) {
                that.showBusy();
                oModel.read(sPath, {
                    filters:       oParameters.filters || [],
                    sorters:       oParameters.sorters || [],
                    urlParameters: oParameters.urlParameters || {},
                    success: function (oData)  { that.hideBusy(); resolve(oData); },
                    error:   function (oError) { that.hideBusy(); reject(oError); }
                });
            });
        },

        createOData: function (sPath, oData) {
            var oModel = this.getODataModel();
            var that   = this;
            return new Promise(function (resolve, reject) {
                that.showBusy();
                oModel.create(sPath, oData, {
                    success: function (oResult) { that.hideBusy(); resolve(oResult); },
                    error:   function (oError)  { that.hideBusy(); reject(oError); }
                });
            });
        },

        updateOData: function (sPath, oData) {
            var oModel = this.getODataModel();
            var that   = this;
            return new Promise(function (resolve, reject) {
                that.showBusy();
                oModel.update(sPath, oData, {
                    success: function (oResult) { that.hideBusy(); resolve(oResult); },
                    error:   function (oError)  { that.hideBusy(); reject(oError); }
                });
            });
        },

        deleteOData: function (sPath) {
            var oModel = this.getODataModel();
            var that   = this;
            return new Promise(function (resolve, reject) {
                that.showBusy();
                oModel.remove(sPath, {
                    success: function ()       { that.hideBusy(); resolve(); },
                    error:   function (oError) { that.hideBusy(); reject(oError); }
                });
            });
        },

        callFunction: function (sFunctionName, oParameters) {
            var oModel = this.getODataModel();
            var that   = this;
            return new Promise(function (resolve, reject) {
                that.showBusy();
                oModel.callFunction("/" + sFunctionName, {
                    method: "POST",
                    urlParameters: oParameters,
                    success: function (oResult) { that.hideBusy(); resolve(oResult); },
                    error:   function (oError)  { that.hideBusy(); reject(oError); }
                });
            });
        },

        // ── Cleanup ────────────────────────────────────────────────────────────

        onExit: function () {
            if (this._busyTimeout) {
                clearTimeout(this._busyTimeout);
                this._busyTimeout = null;
            }
            BusyIndicator.hide();
        }
    });
});
```

### Usage in a child controller

```javascript
sap.ui.define(["yourns/controller/BaseController"], function (BaseController) {
    "use strict";
    return BaseController.extend("yourns.controller.MyPage", {
        onSave: function () {
            this.createOData("/MyEntitySet", { Field1: "value" })
                .then(function (oResult) {
                    this.showSuccess("Saved successfully");
                }.bind(this))
                .catch(function (oError) {
                    this.showError(oError);
                }.bind(this));
        }
    });
});
```

## Key Rules
- `formatter` must be importable at `yourns/model/formatter` — the entire controller chain fails if it does not exist.
- Always call `hideBusy()` in both `success` and `error` callbacks — never leave the overlay open.
- The `_busyTimeout` ensures a frozen request never locks the UI permanently.
- Use `_parseErrorMessage` for all OData errors — it handles the nested JSON structure of V2 error responses.
- `callFunction` uses `method: "POST"` by default; change to `"GET"` for read-only function imports.
- Clean up `_busyTimeout` in `onExit` to prevent memory leaks.
