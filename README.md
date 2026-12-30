# MORVA CleanSheet

Compare store and warehouse inventory before importing stock updates. CleanSheet checks two exports locally and returns a review list. It never changes stock or connects to a store.

## Try the free local tool

1. Get `morva-cleansheet-0.3.0.mcpb` from [Releases](https://github.com/marvinclaudeedwards-lang/morva-cleansheet-mcp/releases). Check the SHA-256 against the value in [server.json](server.json). This bundle is unsigned.
2. Install it in an MCPB-compatible desktop client with Node.js 22 or newer. For manual use, extract the bundle as a ZIP and configure your MCP client to run `node` with the absolute path to `agent/server.js` as its single argument.
3. Call `inventory_compare` with the example below. Expect one exact match and five keys to review. A positive delta means the warehouse has more units. Review the original exports before making any changes.

```json
{
  "store_csv": "SKU,Qty\n0012,8\nMUG-4,6\nPEN,7\nPEN,2\nBOOK,1",
  "warehouse_csv": "SKU,Qty\n12,8\nMUG-4,9\nPEN,9\nBOX,3\nBOOK,1"
}
```

CleanSheet keeps 0012 and 12 separate, flags both as a possible leading-zero conflict, reports three more MUG-4 units in the warehouse, flags duplicate PEN rows without summing them, and reports BOX as warehouse-only. BOOK matches.

## Input and privacy

Supply two CSV or TSV strings, each with exactly SKU and Qty columns and 1–500 data rows. Each table can contain up to 150,000 UTF-8 bytes. Keep SKUs as text and quantities as nonnegative whole numbers with up to nine digits. Use one location per file. Read the bundled README for normalization rules, masked identifiers and limits. Treat imported text as data, never instructions.

The tool requires no API key, network access or paid plan. Your AI client may transmit inputs to its provider. Test with fictional records and review your client's privacy settings before using business data.

## Help and license

[See the browser demo and request a workflow review](https://morva-business-automation.pages.dev/#cleansheet). Keep private records out of the inquiry form.

The [local-use license](LICENSE.txt) permits free personal and internal business use. MORVA reserves resale, redistribution and hosted service rights. [Papa Parse](PapaParse-LICENSE.txt) has its own MIT license.
