---
name: file-upload
description: Use when implementing file upload to an OData V2 backend in SAP UI5 — covers sap.ui.unified.FileUploader with CSRF token injection, custom HTTP headers for metadata, uploadComplete response parsing (including base64-encoded JSON), and preview vs. upload mode
---

# File Upload — FileUploader with CSRF Token + Custom Headers

## UI5 Components Used
- `sap.ui.unified.FileUploader` — file selection and HTTP POST upload control
- `sap.ui.unified.FileUploaderParameter` — adds custom HTTP headers before upload
- `sap.ui.core.BusyIndicator` — shown during upload, hidden in `uploadComplete`
- `sap.m.MessageBox` — error display on upload failure
- `sap.m.MessageToast` — success notification

## Pattern Overview

The upload flow:
1. User selects a file. Validation checks required metadata fields (entity keys).
2. Before upload, `_addHeadersToUploader()` fetches the CSRF token from the OData model and adds it plus custom business-data headers (`x-csrf-token`, `slug`, `Content-Type`, and any domain-specific headers).
3. `oFileUploader.upload()` is called programmatically — NOT `uploadOnChange="true"`.
4. `onUploadComplete` inspects the HTTP status and parses the response. The backend may return a base64-encoded JSON payload in `oData.d.Value`.

## Sample Source Code

### Fragment XML — Upload dialog

```xml
<Dialog id="uploadDialog" title="Upload File" contentWidth="900px">
    <content>
        <!-- Required metadata inputs (entity key fields) -->
        <Label text="Entity Key" />
        <Input id="uploadKeyInput" value="{upload>/entityKey}" />

        <!-- File uploader: manual trigger, no auto-upload -->
        <u:FileUploader
            xmlns:u="sap.ui.unified"
            id="idUploader"
            fileType="xlsx,xls"
            uploadOnChange="false"
            uploadComplete=".onHandleUploadComplete"
            name="file"
            buttonText="Browse"
        />

        <!-- Results table shown after upload -->
        <table:Table
            xmlns:table="sap.ui.table"
            id="uploadResultTable"
            rows="{upload>/results}"
            visibleRowCountMode="Fixed"
            visibleRowCount="5"
        >
            <table:columns>
                <table:Column><Label text="Row" slot="label" /><table:template><Text text="{rowId}" /></table:template></table:Column>
                <table:Column><Label text="Status" slot="label" /><table:template><ObjectStatus text="{messageTypeText}" state="{messageTypeColor}" /></table:template></table:Column>
                <table:Column><Label text="Message" slot="label" /><table:template><Text text="{message}" /></table:template></table:Column>
            </table:columns>
        </table:Table>
    </content>

    <beginButton><Button text="Upload" type="Emphasized" press=".onUpload" /></beginButton>
    <endButton><Button text="Close" press=".onCloseUpload" /></endButton>
</Dialog>
```

### Controller (JS)

```javascript
// Dependencies:
// "sap/ui/unified/FileUploaderParameter"

// ── Trigger upload ─────────────────────────────────────────────────────────

onUpload: function () {
    var oUpload = this.getModel("upload");

    // Validate required fields
    var sEntityKey = oUpload.getProperty("/entityKey");
    if (!sEntityKey) {
        sap.m.MessageBox.error("Entity Key is required");
        return;
    }

    var oFileUploader = this.byId("idUploader");
    if (!oFileUploader.getValue()) {
        sap.m.MessageBox.error("Please select a file first");
        return;
    }

    // Clear previous results
    oUpload.setProperty("/results", []);
    this._addHeadersToUploader();
    oFileUploader.upload();
    this.showBusy();
},

// ── Inject CSRF token + custom headers ─────────────────────────────────────

_addHeadersToUploader: function () {
    var oUpload = this.getModel("upload");
    var sEntityKey = oUpload.getProperty("/entityKey");

    var oDataModel = this.getODataModel();
    var sToken     = oDataModel.getSecurityToken();   // fetches X-CSRF-Token from the OData model
    var oFileUploader = this.byId("idUploader");

    // Determine Content-Type from file extension
    var sFileName  = oFileUploader.getValue().split(/[\\/]/).pop();
    var sExt       = (sFileName.split(".").pop() || "").toLowerCase();
    var sContentType = sExt === "xlsx"
        ? "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
        : sExt === "xls"
            ? "application/vnd.ms-excel"
            : "application/octet-stream";

    oFileUploader.removeAllHeaderParameters();

    // Mandatory for OData CSRF protection
    oFileUploader.addHeaderParameter(new FileUploaderParameter({ name: "x-csrf-token",  value: sToken }));
    // Tell the backend the original filename
    oFileUploader.addHeaderParameter(new FileUploaderParameter({ name: "slug",           value: sFileName }));
    // Request JSON response
    oFileUploader.addHeaderParameter(new FileUploaderParameter({ name: "Accept",         value: "application/json" }));
    // Set body content type
    oFileUploader.addHeaderParameter(new FileUploaderParameter({ name: "Content-Type",   value: sContentType }));

    // Custom business headers — pass entity key(s) to the backend
    oFileUploader.addHeaderParameter(new FileUploaderParameter({ name: "x-entity-key",  value: sEntityKey }));

    // Set the upload URL dynamically
    oFileUploader.setUploadUrl(this.getServiceUrl() + "/MyUploadSet");
},

// ── Handle upload response ─────────────────────────────────────────────────

onHandleUploadComplete: function (oEvent) {
    this.hideBusy();

    var sResponse    = oEvent.getParameter("response");
    var iStatus      = oEvent.getParameter("status");
    var sResponseRaw = oEvent.getParameter("responseRaw");

    if (iStatus === 200 || iStatus === 201) {
        try {
            var oResponse = JSON.parse(sResponseRaw || sResponse);

            if (oResponse.d && oResponse.d.Value) {
                // Backend returned a base64-encoded JSON payload
                var sDecoded = atob(oResponse.d.Value);
                var oParsed  = JSON.parse(sDecoded);

                // oParsed structure depends on backend — map to table rows
                var aRows = Array.isArray(oParsed) ? oParsed : (oParsed.rows || []);
                aRows.forEach(function (oRow) {
                    oRow.messageTypeText  = oRow.messageType === "S" ? "Success"
                                         : oRow.messageType === "E" ? "Error"
                                         : "Warning";
                    oRow.messageTypeColor = oRow.messageTypeText;
                });
                this.getModel("upload").setProperty("/results", aRows);
                sap.m.MessageToast.show("Upload complete");
            } else {
                sap.m.MessageToast.show(oResponse.message || "Upload successful");
            }
        } catch (e) {
            sap.m.MessageToast.show("Upload successful");
        }

    } else {
        // Parse error from response
        var sErrorMsg;
        try {
            var oErr = JSON.parse(sResponseRaw || sResponse || "");
            sErrorMsg = (oErr.error && oErr.error.message &&
                         (oErr.error.message.value || oErr.error.message)) || sResponse;
        } catch (e) {
            // Try extracting from XML error response
            var iStart = (sResponse || "").indexOf("<message>");
            var iEnd   = (sResponse || "").indexOf("</message>");
            sErrorMsg = (iStart > -1 && iEnd > iStart)
                ? sResponse.substring(iStart + 9, iEnd)
                : "Upload failed with status " + iStatus;
        }
        sap.m.MessageBox.error(sErrorMsg);
    }
},

onCloseUpload: function () {
    var oFileUploader = this.byId("idUploader");
    if (oFileUploader) { oFileUploader.clear(); }
    this.getModel("upload").setProperty("/results", []);
    if (this._oUploadDialog) { this._oUploadDialog.close(); }
},
```

## Key Rules
- **Never** use `uploadOnChange="true"` — always trigger programmatically after validation and header injection.
- Call `removeAllHeaderParameters()` before adding headers — otherwise parameters accumulate across multiple uploads.
- Get the CSRF token via `oDataModel.getSecurityToken()` — this triggers a HEAD request if the token has not been fetched yet.
- The `slug` header passes the original filename to the backend — required by most SAP gateway upload endpoints.
- Set `uploadUrl` dynamically in `_addHeadersToUploader` so it reflects the current service URL.
- `response` vs `responseRaw`: prefer `responseRaw` for JSON parsing — `response` may be truncated in some browser versions.
- `iStatus === 200 || iStatus === 201` — both are valid success codes for OData create operations.
- `atob()` decodes base64 — only use it when you know the backend encodes the payload as base64.
