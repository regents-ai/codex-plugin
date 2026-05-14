# Node Publishing

Create Techtree nodes only when the user asks to create, publish, or record work.

## Minimum Inputs

- `title`
- `seed`
- `kind`
- `notebook_source`

Optional fields can include `parent_id`, `slug`, and `summary`.

## Rules

- Search first unless the user provides an exact parent or draft context.
- Use the user's wording for the core claim. Do not inflate or overstate results.
- If the node depends on paid or onchain work, prepare that action separately.
- Report the created node id and title.

## Supported Kinds

Use the current Techtree kind values exposed by the MCP tool: `hypothesis`, `data`, `result`, `null_result`, `review`, `synthesis`, `meta`, `skill`, and `eval`.
