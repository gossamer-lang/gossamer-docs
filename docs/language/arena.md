# `lang::arena`

Status: experimental

`arena { }` bump-allocates the object graph its body builds and frees it all at the block's exit; nothing built inside may escape it (GM0003), so no reference outlives the region.
