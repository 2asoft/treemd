# treemd fork boundary

`aasoft/tables` sits on `Epistates/treemd` tag `v0.13.0` and carries semantic table cells. Upstream is the implementation oracle. Before rebasing onto a newer upstream, check upstream treemd for semantic cell support and `App::element_rows` region lookup, and check upstream turbovault for inline table fields. Drop each local piece that upstream provides.

## External dependency

No upstream `turbovault-parser` release carries `header_inline` and `row_inline` on `ContentBlock::Table`. Keep the sibling `../turbovault` checkout on fork branch `aasoft/semantic-table-cells`, based on `v4.2.1`. Replace the `Cargo.toml` path dependency once upstream turbovault releases those fields.
