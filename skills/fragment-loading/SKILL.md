---
name: fragment-loading
description: Use when lazily loading an XML fragment dialog in SAP UI5 — covers Fragment.load with a cached _oDialog reference, addDependent for view lifecycle management, and open/close/destroy patterns
---

# Fragment Loading — Lazy Dialog with Cache

## UI5 Components Used
- `sap.ui.core.Fragment` — loads XML fragment files on demand
- `sap.m.Dialog` — the dialog control defined in the fragment
- `sap.ui.core.mvc.View#addDependent` — attaches the dialog to the view lifecycle

## Pattern Overview

Dialogs are loaded the first time they are needed (`Fragment.load`) and cached in `this._oMyDialog`. Subsequent opens reuse the cached instance. The fragment file has a separate XML file and the controller is passed so event handlers resolve correctly.

For dialogs that should be **fully reset** on each open, destroy and recreate (do not cache). For dialogs that should preserve state across opens, keep the cache.

## Sample Source Code

### Fragment XML — `fragment/MyDialog.fragment.xml`

```xml
<core:FragmentDefinition
    xmlns="sap.m"
    xmlns:core="sap.ui.core"
    xmlns:f="sap.ui.layout.form"
>
    <Dialog
        id="myDialog"
        title="My Dialog"
        contentWidth="600px"
        contentHeight="400px"
        resizable="true"
        draggable="true"
    >
        <content>
            <f:SimpleForm layout="ResponsiveGridLayout">
                <f:content>
                    <Label text="Field 1" />
                    <Input id="dialogField1" value="{dialogModel>/field1}" />
                </f:content>
            </f:SimpleForm>
        </content>

        <beginButton>
            <Button text="Confirm" type="Emphasized" press=".onDialogConfirm" />
        </beginButton>
        <endButton>
            <Button text="Cancel" press=".onDialogCancel" />
        </endButton>
    </Dialog>
</core:FragmentDefinition>
```

### Controller (JS) — open and close

```javascript
// Dependencies: "sap/ui/core/Fragment"

// ── Open dialog (lazy load + cache) ──────────────────────────────────────

onOpenMyDialog: function () {
    var oView = this.getView();
    var that  = this;

    if (!this._oMyDialog) {
        Fragment.load({
            id:         oView.getId(),       // namespace fragment controls under the view ID
            name:       "yourns.fragment.MyDialog",
            controller: this                  // so press=".onDialogConfirm" resolves to this controller
        }).then(function (oDialog) {
            that._oMyDialog = oDialog;
            oView.addDependent(oDialog);      // destroyed with the view if user navigates away
            oDialog.open();
        });
    } else {
        this._oMyDialog.open();
    }
},

// ── Confirm ───────────────────────────────────────────────────────────────

onDialogConfirm: function () {
    // ... process dialog data from dialogModel ...
    this._oMyDialog.close();
},

// ── Cancel / Close ────────────────────────────────────────────────────────

onDialogCancel: function () {
    this._oMyDialog.close();
},
```

### When to destroy instead of cache

```javascript
// Use this pattern when the dialog must always start fresh:

onOpenFreshDialog: function () {
    var oView = this.getView();
    var that  = this;

    // Destroy any existing instance first
    if (this._oFreshDialog) {
        this._oFreshDialog.destroy();
        this._oFreshDialog = null;
    }

    Fragment.load({
        id:         oView.getId(),
        name:       "yourns.fragment.FreshDialog",
        controller: this
    }).then(function (oDialog) {
        that._oFreshDialog = oDialog;
        oView.addDependent(oDialog);
        // Reset dialog model before opening
        that.getModel("dialogModel").setData({ field1: "" });
        oDialog.open();
    });
},
```

## Key Rules
- Pass `id: oView.getId()` in `Fragment.load` so fragment control IDs are namespaced under the view — prevents ID collisions when the view is navigated back to.
- Always call `addDependent(oDialog)` — this ensures the dialog is destroyed when the view is destroyed.
- Pass `controller: this` so `press=".onXYZ"` event handlers in the fragment XML resolve to the current controller.
- Cache in `this._oMyDialog` to avoid recreating the DOM on every open (for stateful dialogs).
- If a dialog must always be fresh (e.g. a wizard or confirmation), destroy and recreate it each time.
- Do NOT use `Fragment.load` without `id` when the same fragment could be opened multiple times — duplicate ID errors will occur.
- In `onExit`, destroy any cached dialogs:
  ```javascript
  onExit: function () {
      if (this._oMyDialog) { this._oMyDialog.destroy(); }
      BaseController.prototype.onExit.call(this);
  }
  ```
