# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A community reference library of Power BI theme JSON snippets. Each root-level `.json` file documents the `visualStyles` formatting properties available for one native Power BI visual, plus one `GlobalLevelTemplate.json` for report/page-level settings. Users copy and combine these snippets to assemble their own master theme file.

There is no application code, build system, or package manager. The "code" is the JSON templates themselves.

Property values in the templates are intentionally non-default and often ugly — they exist to demonstrate that a property works and what shape its value takes, not to look good. Don't "fix" values to be prettier; only correct them if a property name/structure is wrong or a new property needs demonstrating.

## Validation (CI)

Two checks run on every push/PR to `master` (`.github/workflows/`):

- **Validate JSONs** (`tests-validate-json.yml`): every root `*.json` must parse and satisfy `tests/testSchema.json` — required top-level keys are `name` (non-empty string) and `visualStyles` (object).
- **Validate Docs** (`tests-validate-docs.yml`): all markdown hyperlinks are checked for broken links. If you add/rename a template file, update its link in `README.md` and make sure the URL is valid.

To validate locally before pushing:

```bash
# Syntax check all templates
for f in *.json; do python3 -m json.tool "$f" > /dev/null || echo "INVALID: $f"; done

# Full schema check (requires jsonschema: pip install jsonschema)
for f in *.json; do python3 -c "
import json, jsonschema
jsonschema.validate(json.load(open('$f')), json.load(open('tests/testSchema.json')))
" || echo "FAILED: $f"; done
```

Scheduled workflows also monitor all doc links weekly (`tests-monitor-docs.yml`) and watch Microsoft's blog feed for Power BI monthly updates (`rss-issues.yml`), which is how new visuals/properties get tracked as issues.

## Template Anatomy

Every visual template follows this structure:

```json
{
    "name": "<FileName>Template",
    "visualStyles": {
        "<internalVisualKey>": {
            "*": {
                "<propertyCard>": [{ "<property>": "<value>", ... }]
            }
        }
    }
}
```

Key conventions:

- **`name`** is the file name plus `Template` (e.g. `Card.json` → `"CardTemplate"`).
- Each property card (e.g. `general`, `title`, `background`, `legend`) is an **array containing a single object** — this is the Power BI theme format, keep it.
- Colors are wrapped: `{ "solid": { "color": "#RRGGBB" } }`.
- Files use **tab indentation** (GlobalLevelTemplate mixes tabs/spaces; match the file you're editing).
- `GlobalLevelTemplate.json` additionally carries top-level theme keys (`dataColors`, `firstLevelElements`…`fourthLevelElements`, `textClasses`, etc.) and uses the `*` wildcard visual key plus a `page` section.

## File Name → Internal Visual Key

The file name is the friendly visual name; the key inside `visualStyles` is Power BI's internal name. Most are predictable camelCase, but several are not:

| File | visualStyles key |
|---|---|
| StackedBar.json | `barChart` |
| StackedColumn.json | `columnChart` |
| Matrix.json | `pivotTable` |
| Table.json | `tableEx` |
| Button.json | `actionButton` |
| KeyInfluencers.json | `keyDriversVisual` |
| DecompositionTree.json | `decompositionTreeVisual` |
| EsriArcGisMap.json | `esriVisual` |
| QnA.json | `qnaVisual` |

When adding a new visual template, the internal key must match what Power BI Desktop actually uses — undocumented properties can be discovered by unzipping a `.pbix` and inspecting the report layout (see the article linked in `FAQ.md`).

## Scope

In scope: one global-level template, and one template per visual covering its formatting properties.

Out of scope (redirect rather than add here): pre-built color themes (Microsoft's themes gallery), problem-specific theme samples (mattrudy/PowerBIThemeSolutions), and theme generators (themes.powerbi.tips).

Known limitation tracked in `FAQ.md`: the Slicer `selfFilterEnabled` (Search toggle) cannot be controlled via theme JSON (issue #64).

## Making Changes

- Develop on a branch and submit a PR to `master`; both CI checks must pass.
- New template files need: valid schema (name + visualStyles), a `README.md` entry in the alphabetized "Available Visuals" list, and working hyperlinks.
