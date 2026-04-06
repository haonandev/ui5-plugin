---
name: authorization
description: Use when implementing authorization-based button/feature visibility in SAP UI5 OData V2 — covers loading a userAuth JSONModel from a function import on app init, double-gating button visibility with both userAuth flags and viewModel state flags, and hiding everything on auth load failure
---

# Authorization — userAuth JSONModel + Double-Gated Button Visibility

## UI5 Components Used
- `sap.ui.model.json.JSONModel` — `userAuth` model set on the Component (global, accessible from all views)
- `sap.ui.define` — function import call via `callFunction` or direct OData call
- `sap.m.Button` — visibility bound to both `userAuth>/CanXYZ` and `viewModel>/btnXVisible`

## Pattern Overview

On app init (`Component.js`), call a function import (e.g. `GetUserAuth`) that returns permission flags. Store the result in a `userAuth` JSONModel on the Component so all controllers can access it via `this.getModel("userAuth")`.

Button visibility is **double-gated**: both the auth flag AND a page-state flag must be true. This separates two concerns:
- `userAuth>/CanEdit` — does this user have the authorization?
- `viewModel>/editBtnVisible` — is it appropriate to show the button in the current page state (e.g. only in display mode)?

If auth loading fails, the model defaults to all `false` — all sensitive buttons are hidden.

## Sample Source Code

### Component.js — Load userAuth on init

```javascript
// In Component.js init or createContent:

// 1. Set default model with all flags false (fail-safe)
var oAuthModel = new JSONModel({
    CanCreate: false,
    CanEdit:   false,
    CanDelete: false,
    CanUpload: false,
    CanApprove: false,
    CanReject:  false
});
this.setModel(oAuthModel, "userAuth");

// 2. Load actual flags from backend function import
var oDataModel = this.getModel();  // default OData model
oDataModel.callFunction("/GetUserAuth", {
    method: "GET",
    success: function (oData) {
        var oResult = oData.GetUserAuth || oData;  // handle different response shapes
        oAuthModel.setData({
            CanCreate:  oResult.CanCreate  === true || oResult.CanCreate  === "X",
            CanEdit:    oResult.CanEdit    === true || oResult.CanEdit    === "X",
            CanDelete:  oResult.CanDelete  === true || oResult.CanDelete  === "X",
            CanUpload:  oResult.CanUpload  === true || oResult.CanUpload  === "X",
            CanApprove: oResult.CanApprove === true || oResult.CanApprove === "X",
            CanReject:  oResult.CanReject  === true || oResult.CanReject  === "X"
        });
    },
    error: function () {
        // Auth load failed — all flags remain false, all buttons remain hidden
    }
});
```

### View (XML) — Double-gated button visibility

```xml
<!-- Edit button: visible only when in display mode AND user has CanEdit -->
<Button
    text="Edit"
    icon="sap-icon://edit"
    press=".onEdit"
    visible="{= !${viewModel>/editable} &amp;&amp; !${viewModel>/isNew} &amp;&amp; ${userAuth>/CanEdit} }"
/>

<!-- Delete button: same guards + CanDelete -->
<Button
    text="Delete"
    icon="sap-icon://delete"
    type="Reject"
    press=".onDelete"
    visible="{= !${viewModel>/editable} &amp;&amp; !${viewModel>/isNew} &amp;&amp; ${userAuth>/CanDelete} }"
/>

<!-- Upload button in list page toolbar: only auth check needed (no page-state gate) -->
<Button
    text="Upload"
    icon="sap-icon://upload"
    press=".onUpload"
    visible="{userAuth>/CanUpload}"
/>

<!-- Approve button: gated by both status-driven visibility and auth -->
<Button
    text="Approve"
    icon="sap-icon://accept"
    type="Accept"
    press=".onApprove"
    visible="{= ${viewModel>/approveBtnVisible} &amp;&amp; ${userAuth>/CanApprove} }"
/>
```

### Controller — Setting viewModel btn flags based on record status

```javascript
// After loading the record, set button visibility flags based on business rules
_setButtonVisibility: function (sStatus) {
    var oVM = this.getModel("viewModel");
    // Example: Approve only available in "Pending" status
    oVM.setProperty("/approveBtnVisible", sStatus === "01");
    oVM.setProperty("/rejectBtnVisible",  sStatus === "01");
    // Delete only in Draft/Pending
    oVM.setProperty("/deleteBtnVisible",  sStatus === "01" || sStatus === "00");
},
```

### Controller — Checking auth before executing an action

```javascript
onApprove: function () {
    // Secondary guard in controller (belt and suspenders)
    if (!this.getModel("userAuth").getProperty("/CanApprove")) {
        this.showError("You are not authorized to approve");
        return;
    }
    // ... proceed with approve logic ...
},
```

## Key Rules
- Initialize the `userAuth` model with all flags set to `false` **before** the async call — this ensures buttons are hidden during loading.
- SAP ABAP function imports may return boolean flags as `"X"` (string) or `true` (boolean) — handle both.
- The `userAuth` model should be set on the **Component** (not a view) so all controllers can access it globally.
- Double-gate sensitive buttons: `userAuth>/CanXYZ` (permanent auth) AND `viewModel>/btnVisible` (transient page state).
- Use XML expression binding `{= ... }` for compound conditions — it is evaluated at runtime and reacts to model changes.
- In expression bindings, use `&amp;&amp;` for `&&` in XML attributes.
- Never rely solely on button visibility for security — always re-check auth in the controller action handler before executing.
