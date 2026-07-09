# lfdt
A no_std rust crate to parse and access the Flattened Devicetrees.

Example:

```rust
// Parse the device tree and fill internal structure with data
parse_dtb_file(dtb_addr);
// Get the node from compatible field.
fdt_get_node_by_compatible("ns16550a");
// Other helpers function available in helpers module.
// More documentation coming soon.
```
