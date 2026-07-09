# lfdt
A no_std rust crate to parse and access the Flattened Devicetrees.

This was, originally based in the AldecaldOS kernel. Move it into an external crate because it can be cool for other people.
Not very friendly and well, good for now.

I'll work on it when I want to.

Example:

```rust
// Parse the device tree and fill internal structure with data
parse_dtb_file(dtb_addr);
// Get the node from compatible field.
fdt_get_node_by_compatible("ns16550a");
// Other helpers function available in helpers module.
// More documentation coming soon.
```
