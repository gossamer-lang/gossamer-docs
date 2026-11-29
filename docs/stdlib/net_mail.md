# `std::net::mail`

Status: experimental

Email addresses (RFC 5322): parse a mailbox or an address list, and write one in the form a header carries.

## Items

| Item | Signature | Description |
|---|---|---|
| `parse_address` | `fn parse_address(text: String) -> Result<mail::Address, errors::Error>` | `parse_address(text) -> Result<Address, errors::Error>`: the one mailbox `text` names, `Name <local@domain>` or a bare `local@domain` (a trailing comment is read as the name), or the one member of a group. An encoded word (RFC 2047) in the name is decoded. More than one address, or text that is not one, is an `Err`. |
| `parse_address_list` | `fn parse_address_list(text: String) -> Result<Vec<mail::Address>, errors::Error>` | `parse_address_list(text) -> Result<Vec<Address>, errors::Error>`: the mailboxes of an address list (`Ann <ann@example.com>, team: bob@example.com;`), groups flattened and empty entries skipped. A malformed entry, or two entries with no comma between them, is an `Err`. |
| `Address` | `type Address` | A mailbox: `name` (the display name, empty when there is none) and `email`. `{}` writes the form a header field takes: `Name <email>`, the name quoted when it holds a character an atom cannot and written as RFC 2047 encoded words when it is not printable ASCII, and the bare address when there is no name. |
