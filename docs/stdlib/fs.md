# `std::fs`

Status: experimental

Filesystem reading, writing, and traversal (Rust std::fs shape).

## Items

| Item | Signature | Description |
|---|---|---|
| `TempDir` | `type TempDir` | A fresh folder that removes itself, and everything in it, when the last reference to it goes (Python's `TemporaryDirectory`): `TempDir::new(prefix)?` in the system temporary root, or inside a chosen folder with `TempDir::new(prefix, parent: Some(dir))?`; `path()`, `join(name)`, and `keep()`, which leaves the folder in place and answers its path. An early `return` or `?` removes it too. |
| `TempFile` | `type TempFile` | A fresh file that removes itself when the last reference to it goes (Python's `NamedTemporaryFile`): `TempFile::new(prefix)?` in the system temporary root, or inside a chosen folder with `TempFile::new(prefix, parent: Some(dir))?`; `path()`, `file()` (the open `fs::File`), and `keep()`, which leaves the file in place and answers its path. |
| `File` | `type File` | Streaming file handle. Reads and writes at the handle's own cursor (read, read_to_string, write, write_bytes, seek), positionally (read_at, read_at_into, write_at), and reports size (len, set_len). Durability is sync_all / sync_data; multi-process safety is the try_lock_* / unlock family. The file closes at `close()` or with its last handle. `std::term` and `os::fd` calls take the file itself, which keeps it open while they use it; `fd()` answers the OS descriptor (a handle on Windows) for a foreign call, and `File::from_raw(raw)` takes ownership of one a foreign call answered, as Go's `os.NewFile` does. |
| `DirInfo` | `type DirInfo` | Directory entry yielded by read_dir and walk_dir; carries path, name, is_file, is_dir, is_symlink, size, and modified_ms (milliseconds since the Unix epoch). |
| `Metadata` | `type Metadata` | What `metadata(path)` answers about a file: size, is_file, is_dir, is_symlink, readonly, and modified_unix_ms (milliseconds since the Unix epoch). |
| `OpenOptions` | `type OpenOptions` | Builder for opening files with read/write/append/create/truncate flags. |
| `open` | `fn open(path: String) -> Result<fs::File, io::Error>` | Opens a file for streaming reads. |
| `create` | `fn create(path: String) -> Result<fs::File, io::Error>` | Creates or truncates a file and returns a streaming file handle. |
| `temp_dir` | `fn temp_dir(prefix: String, parent: Option<String> = None) -> Result<String, io::Error>` | `temp_dir(prefix, parent: Option<String> = None) -> Result<String, io::Error>`: creates a fresh folder and answers its path; the caller removes it. Without `parent` it lands in the system temporary root as `gossamer-prefix-...`; with one it is made inside that folder as `prefix-...`, as Go's `os.MkdirTemp(dir, pattern)` does, so it can be renamed within that filesystem. `prefix` must be a single path component. |
| `temp_file` | `fn temp_file(prefix: String, parent: Option<String> = None) -> Result<(fs::File, String), io::Error>` | `temp_file(prefix, parent: Option<String> = None) -> Result<(fs::File, String), io::Error>`: creates a fresh file, open for reading and writing, and answers it with its path; the caller removes it. Without `parent` it lands in the system temporary root, with one inside that folder, named as `temp_dir` names its folders. |
| `read` | `fn read(path: String) -> Result<Vec<u8>, io::Error>` | Reads an entire file into memory as bytes. |
| `read_to_string` | `fn read_to_string(path: String) -> Result<String, io::Error>` | Reads an entire file into memory as UTF-8 text. |
| `write` | `fn write(path: String, contents: Vec<u8>) -> Result<(), io::Error>` | Writes bytes to a file, creating or truncating it. |
| `read_dir` | `fn read_dir(path: String) -> Result<Vec<fs::DirInfo>, io::Error>` | Returns immediate children as DirInfo values. Inspect their metadata fields directly; each path can be passed back to filesystem APIs. |
| `walk_dir` | `fn walk_dir(path: String, visit: Fn(fs::DirInfo) -> Result<(), io::Error>) -> Result<(), io::Error>` | Recursively visits every descendant entry. |
| `create_dir` | `fn create_dir(path: String) -> Result<(), io::Error>` | Creates a single directory. Fails if any parent is missing. |
| `create_dir_all` | `fn create_dir_all(path: String) -> Result<(), io::Error>` | Creates a directory and any missing ancestors. |
| `create_dir_mode` | `fn create_dir_mode(path: String, mode: i64) -> Result<(), io::Error>` | Creates a single directory with exactly this mode, whatever the umask is. On Windows only the owner write bit is meaningful: it sets the read-only attribute. |
| `create_dir_all_mode` | `fn create_dir_all_mode(path: String, mode: i64) -> Result<(), io::Error>` | Creates a directory and any missing ancestors, giving each one it creates exactly this mode. |
| `write_mode` | `fn write_mode(path: String, contents: Vec<u8>, mode: i64) -> Result<(), io::Error>` | Writes a file and leaves it at exactly this mode, whatever the umask is. |
| `permissions` | `fn permissions(path: String) -> Result<i64, io::Error>` | The permission bits of a path, in the chmod(2) encoding. On Windows the read-only attribute is widened into the bits an equivalent Unix path would carry. |
| `set_permissions` | `fn set_permissions(path: String, mode: i64) -> Result<(), io::Error>` | Sets the permission bits of a path, in the chmod(2) encoding. On Windows only the owner write bit is meaningful: it sets or clears the read-only attribute. |
| `remove_file` | `fn remove_file(path: String) -> Result<(), io::Error>` | Removes a single file. |
| `remove_dir` | `fn remove_dir(path: String) -> Result<(), io::Error>` | Removes an empty directory. |
| `remove_dir_all` | `fn remove_dir_all(path: String) -> Result<(), io::Error>` | Recursively removes a directory and its contents. |
| `copy` | `fn copy(src: String, dst: String) -> Result<i64, io::Error>` | Copies a file, creating parent dirs as needed. |
| `rename` | `fn rename(src: String, dst: String) -> Result<(), io::Error>` | Renames a file or directory. |
| `exists` | `fn exists(path: String) -> bool` | Returns whether a path exists on the filesystem. |
| `is_file` | `fn is_file(path: String) -> bool` | Returns whether a path exists and is a regular file. |
| `is_dir` | `fn is_dir(path: String) -> bool` | Returns whether a path exists and is a directory. |
| `is_symlink` | `fn is_symlink(path: String) -> bool` | Returns whether a path exists and is a symbolic link. |
| `file_size` | `fn file_size(path: String) -> i64` | Returns the file's size in bytes; 0 on error. |
| `metadata` | `fn metadata(path: String) -> Result<fs::Metadata, io::Error>` | `metadata(path) -> Result<Metadata, io::Error>`: the size, kind, permissions, and modification time of the file at `path`. |
| `sync_dir` | `fn sync_dir(path: String) -> Result<(), io::Error>` | Makes a directory's own entries durable - the barrier a create, rename, or delete needs after the file itself is synced. On Windows this is satisfied by NTFS metadata ordering and performs no flush. |
| `SEEK_SET` | `const SEEK_SET` | File::seek whence: the offset is absolute from the start of the file. |
| `SEEK_CUR` | `const SEEK_CUR` | File::seek whence: the offset is relative to the current position. |
| `SEEK_END` | `const SEEK_END` | File::seek whence: the offset is relative to the end of the file. |
| `canonicalize` | `fn canonicalize(path: String) -> Result<String, io::Error>` | Resolves a path to an absolute, symlink-free canonical form. |
| `symlink` | `fn symlink(target: String, link: String) -> Result<(), io::Error>` | Creates `link`, a symbolic link to `target`; a relative target is read from the link's directory. On Windows, creating a link needs Developer Mode or privilege. |
| `hard_link` | `fn hard_link(original: String, link: String) -> Result<(), io::Error>` | Creates `link`, a second name for the file `original` on the same filesystem. |
| `read_link` | `fn read_link(path: String) -> Result<String, io::Error>` | The target a symbolic link names, as written. |
| `copy_dir` | `fn copy_dir(src: String, dst: String) -> Result<i64, io::Error>` | Copies the directory `src` and everything below it to `dst`, which must not exist, answering the bytes copied. Links are copied as links and permissions are kept; `dst` inside `src` is refused. |
| `move` | `fn move(src: String, dst: String) -> Result<(), io::Error>` | Moves a file, link, or directory: a rename on one filesystem, otherwise a copy followed by removing `src`. |
| `chown` | `fn chown(path: String, uid: Option<i64> = None, gid: Option<i64> = None) -> Result<(), io::Error>` | `chown(path, uid: Option<i64> = None, gid: Option<i64> = None)` sets a file's owner and group on Unix, leaving an id given as `None` unchanged; other platforms answer `Err`. |
| `disk_space` | `fn disk_space(path: String) -> Result<fs::DiskSpace, io::Error>` | The space of the filesystem holding a path, as a `DiskSpace`. |
| `DiskSpace` | `type DiskSpace` | A filesystem's space in bytes: `total`, `free`, and `available` (free to an unprivileged caller). |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
