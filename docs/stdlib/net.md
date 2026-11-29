# `std::net`

Status: experimental

TCP/UDP networking primitives.

## Items

| Item | Signature | Description |
|---|---|---|
| `UnixListener` | `type UnixListener` | Unix-domain socket listener. |
| `UnixStream` | `type UnixStream` | Connected Unix-domain byte stream. |
| `TcpListener` | `type TcpListener` | Accepts incoming TCP connections. |
| `TcpStream` | `type TcpStream` | Bidirectional TCP byte stream; supports read/write, TLS upgrade, close, and read/write timeout setters. |
| `UdpSocket` | `type UdpSocket` | Bound UDP socket for datagram I/O. |
| `lookup` | `fn lookup(host: String) -> Result<Vec<String>, errors::Error>` | Resolves a hostname to its IP addresses. |
| `lookup_mx` | `fn lookup_mx(name: String, server: Option<String> = None) -> Result<Vec<net::Mx>, errors::Error>` | Mail exchangers for a domain, by preference. `server:` names a nameserver (`host` or `host:port`) in place of the system's. |
| `lookup_txt` | `fn lookup_txt(name: String, server: Option<String> = None) -> Result<Vec<String>, errors::Error>` | Text records for a name, each record's strings joined. |
| `lookup_srv` | `fn lookup_srv(name: String, server: Option<String> = None) -> Result<Vec<net::Srv>, errors::Error>` | Service records for a name such as `_sip._tcp.example.com`, by priority. |
| `lookup_cname` | `fn lookup_cname(name: String, server: Option<String> = None) -> Result<String, errors::Error>` | The canonical name an alias stands for. |
| `lookup_addr` | `fn lookup_addr(ip: String, server: Option<String> = None) -> Result<Vec<String>, errors::Error>` | The names an IP address maps back to (PTR records). |
| `Mx` | `type Mx` | A mail exchanger: `host` and `preference` (lower first). |
| `Srv` | `type Srv` | A service location: `target`, `port`, `priority`, and `weight`. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
