# Wizy Vision Gen 1 to Gen 2 App Conversion Guide

## Overview

This guide documents the process and rules for converting Wizy Vision Gen 1 application exports into Gen 2 format for successful import.

---

## Input / Output

- **Input**: Gen 1 app exported as JSON (same structural schema as Gen 2 exports)
- **Output**: Gen 2 compatible JSON ready for import
- **Reference file**: `testing-gen2-export-2026-03-19.json` (known working Gen 2 export)

---

## Conversion Rules

### 1. App Type

Change `type` from `1` (standard/Gen 1) to the appropriate Gen 2 type:

| Type | Description | Use Case | responseTemplates |
|------|-------------|----------|-------------------|
| `1` | Standard (Gen 1) | **DO NOT USE** — redirects to Gen 1 interface | N/A |
| `3` | Standard (Gen 2) | Standard forms, data collection, shift handovers | `null` |
| `4` | Inspection (Gen 2) | Audit/inspection apps with scoring | Required (4 default templates) |

```json
// Gen 1
"type": 1

// Gen 2 Standard
"type": 3

// Gen 2 Inspection
"type": 4
```

> **Why**: `type: 1` apps redirect to the Gen 1 interface. Use `type: 3` for standard apps or `type: 4` for inspection apps to stay in the Gen 2 interface.
>
> **How to choose**: Use `type: 3` when the app is a standard form (data entry, shift handovers, logs). Use `type: 4` when the app has audit/inspection scoring needs.

**Reference files**:
- Gen 2 Standard (`type: 3`): `ogp-cro---soso-gen2-export-2026-03-19.json`
- Gen 2 Inspection (`type: 4`): `testing-gen2-export-2026-03-19.json`

---

### 2. Prefix

The `prefix` must be **unique** across both Gen 1 and Gen 2 environments. If the Gen 1 prefix (e.g., `"WV"`) already exists, use a new one.

```json
// Example: Gen 1 used "WV", Gen 2 needs a unique prefix
"prefix": "OGPT"
```

> **Validation error if not unique**: `Import failed: Prefix already exists or is invalid`

---

### 3. Default Privacy ID

The import requires `defaultPrivacyId` as a **number**. Gen 1 exports use `defaultFilePrivacyId` which may be `null`. Add both fields with a default value of `3`.

```json
"defaultFilePrivacyId": 3,
"defaultPrivacyId": 3
```

> **Validation error if missing**: `defaultPrivacyId: Invalid input: expected number, received undefined`

---

### 4. Statuses

Regardless of app type, the import **only accepts** `"open"` and `"closed"` as `systemId` values (lowercase). The system auto-generates inspection-specific statuses (In Progress/Completed/Archive) after import for `type: 4` apps.

```json
"statuses": [
  {
    "name": "Open",
    "position": 10000,
    "color": "#818181",
    "systemId": "open",
    "intl": {
      "en": "Open",
      "fr": "Ouvert"
    },
    "type": "SYSTEM"
  },
  {
    "name": "Closed",
    "position": 20000,
    "color": "#4F546A",
    "systemId": "closed",
    "intl": {
      "en": "Closed",
      "fr": "Fermé"
    },
    "type": "SYSTEM"
  }
]
```

**Key points**:
- `systemId` must be **lowercase** (`"open"`, not `"OPEN"`)
- Only `"open"` and `"closed"` are valid options
- Do NOT use `"inspection_inprogress"`, `"inspection_completed"`, etc. — these cause validation errors

> **Validation error if wrong**: `statuses.0.systemId: Invalid option: expected one of "open"|"closed"`

---

### 5. Field Settings Cleanup

Strip Gen 1-style settings from **custom fields** (`isSystem: false`). Remove these properties:

- `scanner`
- `scanningOrder` (only on custom fields; keep on system `FILES` field)
- `canAttachFile`
- `canAddRemarks`
- `isMultipleScan`
- `formulaType`
- `isTracked`
- `threshold`

Set `settings` to `{}` after cleanup.

```json
// Gen 1 custom field settings
"settings": {
  "scanner": null,
  "canAttachFile": false,
  "canAddRemarks": false,
  "isMultipleScan": false,
  "formulaType": null,
  "isTracked": false
}

// Gen 2 custom field settings
"settings": {}
```

> **Note**: System fields retain their original settings (e.g., `FILES` field keeps `{"scanningOrder": 1.1}`).

---

### 6. Add Missing Gen 2 System Fields

Gen 2 apps require two additional system fields not present in Gen 1. Add them after the `title` field:

#### Site Field
```json
{
  "dataType": "SITE",
  "description": null,
  "descriptionIntl": null,
  "helper": null,
  "helperTextIntl": null,
  "intl": { "en": "Site" },
  "iconName": "apartment",
  "instructionText": null,
  "isRequired": false,
  "isSystem": true,
  "isVisible": true,
  "key": "site",
  "label": "Site",
  "logics": null,
  "lookupSettings": null,
  "position": 150000,
  "readOnly": false,
  "selectOptions": null,
  "defaultValue": null,
  "attachmentSettings": null,
  "remarkSettings": null,
  "settings": null,
  "shownInList": false,
  "validations": null,
  "layoutWebFormPosition": null,
  "layoutMobileFormPosition": null,
  "layoutCaseListPosition": null,
  "layoutPrintPosition": null,
  "layoutCaseCardVisibility": false,
  "linkableAppIds": null,
  "linkableAppMapping": null
}
```

#### Contributors Field
```json
{
  "dataType": "PEOPLE_LIST",
  "description": null,
  "descriptionIntl": null,
  "helper": null,
  "helperTextIntl": null,
  "intl": { "en": "Contributors" },
  "iconName": "groups",
  "instructionText": null,
  "isRequired": false,
  "isSystem": true,
  "isVisible": true,
  "key": "contributors",
  "label": "Contributors",
  "logics": null,
  "lookupSettings": null,
  "position": 160000,
  "readOnly": true,
  "selectOptions": null,
  "defaultValue": null,
  "attachmentSettings": null,
  "remarkSettings": null,
  "settings": null,
  "shownInList": false,
  "validations": null,
  "layoutWebFormPosition": null,
  "layoutMobileFormPosition": null,
  "layoutCaseListPosition": null,
  "layoutPrintPosition": null,
  "layoutCaseCardVisibility": false,
  "linkableAppIds": null,
  "linkableAppMapping": null
}
```

> **Note**: Custom field positions should be renumbered to start at `170000+` to avoid conflicts with these new system fields.

---

### 7. Layouts

Gen 1 exports have `"layouts": null`. Gen 2 requires a populated `layouts` object with 5 sections: `form`, `list`, `card`, `report`, and `flow`.

#### How to Generate Layouts

Build each layout from field position values on the field objects:

| Layout | Source Field Property | Sort By |
|--------|----------------------|---------|
| `form` | `layoutWebFormPosition` (non-null) | ascending position |
| `list` | `layoutCaseListPosition` (non-null) | ascending position |
| `card` | `layoutCaseCardVisibility` (`true`) | field order |
| `report` | `layoutPrintPosition` (non-null) | ascending position |
| `flow` | — | always empty |

#### Layout Field Format

Each field in a layout **must** have 4 properties:

```json
{
  "id": 1,
  "key": "field_key",
  "dataType": "STRING",
  "label": "Field Label"
}
```

- `id` — sequential number (unique within the entire layouts object)
- `key` — matches the field's `key` property
- `dataType` — matches the field's `dataType` property
- `label` — matches the field's `label` property

> **Validation error if missing**: `layouts.form.fields.0.id: Invalid input` and `layouts.form.fields.0.label: Invalid input: expected string, received undefined`

#### Layout Structure

```json
"layouts": {
  "form": {
    "kind": "form",
    "fields": [ /* fields sorted by layoutWebFormPosition */ ]
  },
  "list": {
    "kind": "list",
    "fields": [ /* fields sorted by layoutCaseListPosition */ ]
  },
  "card": {
    "kind": "card",
    "fields": [ /* fields with layoutCaseCardVisibility: true */ ]
  },
  "report": {
    "kind": "report",
    "fields": [ /* fields sorted by layoutPrintPosition */ ]
  },
  "flow": {
    "kind": "flow",
    "fields": []
  }
}
```

---

### 8. Response Templates

**Only required for `type: 4` (inspection) apps.** For `type: 3` (standard) apps, set `"responseTemplates": null`.

For inspection apps, add the 4 default response templates:

1. **Good / Not Good / N/A**
2. **Compliant / Not Compliant / N/A**
3. **Yes / No**
4. **Pass / Fail / N/A**

```json
"responseTemplates": [
  {
    "id": 1,
    "answers": [
      { "id": 1, "intl": { "en": "Good", "es": "Bueno", "fr": "Bon" }, "color": "#20D056", "label": "Good", "point": 1, "position": 10000 },
      { "id": 2, "intl": { "en": "Not Good", "es": "No Bueno", "fr": "Pas Bon" }, "color": "#D85642", "label": "Not Good", "point": 0, "position": 20000 },
      { "id": 3, "intl": { "en": "N/A" }, "color": "#818181", "label": "N/A", "point": null, "position": 30000 }
    ]
  },
  {
    "id": 2,
    "answers": [
      { "id": 1, "intl": { "en": "Compliant", "es": "Obediente", "fr": "Conforme" }, "color": "#20D056", "label": "Compliant", "point": 1, "position": 10000 },
      { "id": 2, "intl": { "en": "Not Compliant", "es": "No Cumple", "fr": "Non Conforme" }, "color": "#D85642", "label": "Not Compliant", "point": 0, "position": 20000 },
      { "id": 3, "intl": { "en": "N/A" }, "color": "#818181", "label": "N/A", "point": null, "position": 30000 }
    ]
  },
  {
    "id": 3,
    "answers": [
      { "id": 1, "intl": { "en": "Yes", "es": "Sí", "fr": "Oui" }, "color": "#20D056", "label": "Yes", "point": 1, "position": 10000 },
      { "id": 2, "intl": { "en": "No", "es": "No", "fr": "Non" }, "color": "#D85642", "label": "No", "point": 0, "position": 20000 }
    ]
  },
  {
    "id": 4,
    "answers": [
      { "id": 1, "intl": { "en": "Pass", "es": "Aprobar", "fr": "Passer" }, "color": "#20D056", "label": "Pass", "point": 1, "position": 10000 },
      { "id": 2, "intl": { "en": "Fail", "es": "Fallar", "fr": "Échouer" }, "color": "#D85642", "label": "Fail", "point": 0, "position": 20000 },
      { "id": 3, "intl": { "en": "N/A" }, "color": "#818181", "label": "N/A", "point": null, "position": 30000 }
    ]
  }
]
```

---

### 9. Fields to Preserve As-Is

The following should be carried over from Gen 1 without modification:

- Custom field `key`, `label`, `intl`, `dataType`
- `selectOptions` on SELECT/CHECKBOX fields
- `logics` (conditional field logic)
- `layoutWebFormPosition`, `layoutMobileFormPosition`, `layoutCaseListPosition`, `layoutPrintPosition`, `layoutCaseCardVisibility` values on field objects
- `_exportMeta`

---

### 10. STATUS_ID Field

Remove the nested `statuses` array from the `STATUS_ID` field object if present (it contains database-specific IDs from the Gen 1 export that are not needed for import).

---

## Conversion Checklist

| # | Step | Details |
|---|------|---------|
| 1 | Change `type` | `1` → `3` (standard) or `4` (inspection) |
| 2 | Set unique `prefix` | Must not exist in Gen 1 or Gen 2 |
| 3 | Add `defaultPrivacyId` | Set to `3` (number, required) |
| 4 | Set `defaultFilePrivacyId` | Set to `3` (number) |
| 5 | Fix statuses | Use only `"open"` / `"closed"` systemIds (lowercase) |
| 6 | Strip custom field settings | Remove Gen 1 settings, set to `{}` |
| 7 | Add `site` system field | `SITE` dataType, position `150000` |
| 8 | Add `contributors` system field | `PEOPLE_LIST` dataType, position `160000` |
| 9 | Renumber custom field positions | Start at `170000+` |
| 10 | Generate `layouts` object | Build from field position values with `id`, `key`, `dataType`, `label` |
| 11 | Add `responseTemplates` | 4 default templates (type 4 only); `null` for type 3 |
| 12 | Clean `STATUS_ID` field | Remove nested `statuses` array if present |

---

## Common Errors and Solutions

| Error | Cause | Fix |
|-------|-------|-----|
| `defaultPrivacyId: expected number, received undefined` | Missing `defaultPrivacyId` field | Add `"defaultPrivacyId": 3` |
| `statuses.0.systemId: Invalid option: expected one of "open"\|"closed"` | Uppercase or inspection-specific systemIds | Use lowercase `"open"` / `"closed"` only |
| `layouts.*.fields.*.id: Invalid input` | Missing `id` on layout field entries | Add sequential `id` numbers |
| `layouts.*.fields.*.label: expected string, received undefined` | Missing `label` on layout field entries | Add `label` matching field's label |
| `Import failed: Prefix already exists or is invalid` | Prefix conflicts with existing app | Use a unique prefix |
| App redirects to Gen 1 interface | `type` is still `1` | Change to `type: 3` (standard) or `type: 4` (inspection) |

---

## Files

- `testing-gen2-export-2026-03-19.json` — Gen 2 reference export (known working)
- `ogp-ptw-export-2026-03-19.json` — Gen 1 source (OGP PTW)
- `ogp-ptw-gen2-converted.json` — Successfully converted Gen 2 output
- `ogp-field-soso-export-2026-03-19.json` — Gen 1 source (OGP FIELD SOSO)
- `ogp-field-soso-gen2-converted.json` — Converted Gen 2 output
- `ogp-cro---soso-gen2-export-2026-03-19.json` — Gen 2 standard app reference (`type: 3`, known working)
