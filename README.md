# hirsel.ai/assets

`hirsel.ai/assets@1` [embeds files in Hirsel source](#embedding-at-build-time),
[deduplicates asset packs with FastCDC](#content-defined-chunks),
serves static HTTP assets and SPA shells, and builds responses for a site on a
WebSocket listener. It depends on `std@1` and `hirsel.ai/mime@1` and requests
no ambient authority.

```hirsel
fn asset(req: std.http.Request, scratch: Region, mut out: std.http.Responder,
    files: assets.Manifest) -> Result[std.http.Outcome, std.http.HandlerError] waits {
    Ok(Reply(assets.respond(req, files)?))
}

// At startup:
let files = assets.from_dir(web, list.new(), InPlace)? // mount at /
std.router.add(mut routes, "GET", "/{path...}", std.router.raw(asset))?
// Pass `files` as the router state to std.http.serve.
```

## Embedding at build time

Bind `hirsel.ai/assets@1` as `assets` in both the build tool and the consuming
package. The dependency ceiling is `authority: [Dir, Stderr]` because the
package also exports site serving. The `assets.embed` module uses only
`std@1`. Its file operations take a `Dir` explicitly. Generated accessors
need no grants.

For example, give a build tool `Program(module: Some("main"), grants: Some([Dir(".")]))`.
With `cull.spv` and a 1024 × 256 R8 `atlas.r8` in the working directory,
run this entry point with `hirsel run build` before compiling the client.

```hirsel
pub fn main(d: Dir) -> Result[(), Exit] waits {
    let mut shader: Bytes = list.new()
    let mut atlas: Bytes = list.new()
    result.unwrap(std.file.read_bounded(d, mut shader, "cull.spv", 1048576))
    result.unwrap(std.file.read_bounded(d, mut atlas, "atlas.r8", 262144))
    assert(list.len(atlas) == 262144)
    let mut b = assets.embed.bundle(Private, false)
    result.unwrap(assets.embed.add_provenance(mut b, "shader entry cs_voxel_cull"))
    result.unwrap(assets.embed.add_constant(mut b, "STENCIL_ATLAS_WIDTH", U32(1024), Public))
    result.unwrap(assets.embed.add_constant(mut b, "STENCIL_ATLAS_HEIGHT", U32(256), Public))
    let entry = b"cs_voxel_cull"
    result.unwrap(assets.embed.add_dispatch(mut b, "shader_voxel_cull", shader, Raw, entry))
    result.unwrap(assets.embed.add_optional(mut b, "metal_library", None, Raw))
    result.unwrap(assets.embed.add(mut b, "stencil_atlas_bytes", atlas, Zlib))
    result.unwrap(assets.embed.write_module(b, d, "client/assets.hirsel"))
    Ok(())
}
```

List `("assets.hirsel", "main")` in the client's sources. In that module,
`shader_voxel_cull(false)` returns the shader, `shader_voxel_cull(true)` returns
the entry name, and `stencil_atlas_bytes()` returns the original pixels.
`metal_library()` returns `None` here. Pass `Some(take library)` to embed an
available library. Check format-specific requirements such as the `MTLB`
magic in the build tool.

* `bundle(Public, true)` exports the accessors and adds
  `get(name: String) -> Option[Bytes]`. Lookup uses the primary dispatch
  bytes and returns `None` for absent or unknown assets. Constants take
  their own visibility and support `U32`, `U64` and `Text`.
* `add_file(mut b, "ui_font", d, "fonts/ui.ttf", Zstd, 4194304)` reads
  one regular file. `add_dir(mut b, "ui", d, Raw, 8388608)` walks a tree
  with one total input byte limit. Each relative path becomes the prefix,
  an underscore, then the path with each non-ASCII-alphanumeric byte
  replaced by an underscore. For example, `fonts/ui.ttf` becomes
  `ui_fonts_ui_ttf`. A failed import leaves the bundle unchanged.
* Use relative paths without empty, dot or parent components, control
  bytes, colons or backslashes. Links are refused. Names must be ASCII
  Hirsel identifiers of at most 64 bytes. Invalid names, reserved names,
  duplicates, path errors and I/O failures return typed `BuildError` values.
* `render_module(b)` returns the source. It sorts comments and declarations
  by byte order and records the raw length, stored length, compression and
  lowercase SHA-256 of each original payload. Add one provenance line per
  call, for example a compiler version or `assets.embed.sha256_hex(source)`.
  `write_module` replaces its destination atomically in an existing directory.
* `Raw`, `Zlib` (level 9) and `Zstd` (level 3) use padded base64.
  `decode_base64`, `decode_zlib` and `decode_zstd` accept that text and an
  exact raw byte count and return `Result[Bytes, DecodeError]`. Decoding
  bounds decompression by that count and rejects short output. Accessors
  unwrap the generated literals and decode on each call. Keep the result
  when reusing a large asset. Digests are build metadata.

## Asset packs

`assets.pack` stores many payloads in one deterministic file. Each entry has a
name, a `Kind`, an alignment, a SHA-256 and the entries it depends on. The same
entries always give the same bytes, whatever order they were added in. The module
uses only `std@1` and takes no authority.

```hirsel
fn level(take crate: Bytes, take skin: Bytes, mut b: assets.embed.Bundle) {
    let mut p = assets.pack.builder()
    result.unwrap(assets.pack.add(mut p, "crate.glb", Model, 16, take crate, ["skin.png"]))
    result.unwrap(assets.pack.add(mut p, "skin.png", Image, 256, take skin, list.new()))
    let file = result.unwrap(assets.pack.build(p))
    let packed = result.unwrap(assets.pack.open_embedded(take file))
    result.unwrap(assets.embed.add_pack(mut b, "level", packed, true))
}
```

* `build` returns `FrozenBytes`. It refuses missing, repeated and cyclic
  dependencies. Payload offsets are multiples of the entry's alignment, which is
  a power of two up to 65536. Offsets count from the start of the pack.
* `open` checks an untrusted pack against `Limits` without copying or hashing its
  payloads. `verify` hashes them. `open_expected` requires the SHA-256 of the
  whole pack. `find` returns an entry's index, `payload` borrows its bytes and
  `load_order` lists an entry's dependencies before it.
* `embed.add_pack(mut b, "level", packed, true)` generates `level()`, which opens
  the pack from a static constant without copying it. For `crate.glb` it generates
  `level_crate_glb_index` and `level_crate_glb(p)`, which borrows the payload.
  With `false` the module holds only the pack's SHA-256, and
  `level(take data)` accepts exactly that pack at run time. Packs are not part of
  the bundle's `get`.

## Content-defined chunks

`assets.fastcdc` splits a byte sequence at content-dependent boundaries. It
uses the FastCDC 2020 two-byte Gear scan with level 1 normalization. It skips
the minimum prefix, tests a stricter mask up to the target size and a looser
one thereafter, and forces a cut at the maximum. All three sizes must be
strictly increasing powers of two. The minimum may be 64 B to 1 MiB, the
target 256 B to 4 MiB, and the maximum 1 KiB to 16 MiB.

```hirsel
fn split(data: Bytes) -> List[assets.fastcdc.Chunk] {
    let cfg = result.unwrap(assets.fastcdc.config(2048, 8192, 32768))
    assets.fastcdc.chunk_bytes(data, cfg)
}

fn split_stream(parts: List[Bytes]) -> List[assets.fastcdc.Chunk] {
    let cfg = result.unwrap(assets.fastcdc.config(2048, 8192, 32768))
    let mut c = assets.fastcdc.chunker(cfg)
    let mut out: List[assets.fastcdc.Chunk] = list.new()
    for part in parts {
        assets.fastcdc.feed(mut c, part, mut out)
    }
    assets.fastcdc.finish(mut c, mut out)
    take out
}
```

Both functions return the same `offset` and `length` ranges for the same
concatenated input. Empty input yields no ranges. The last range can be
shorter than the minimum. The chunker holds constant space and retains no
input bytes. Consumers can drain `out` after each feed. Keep the unconsumed
bytes separately if you need the payloads. Call `finish` to emit the tail
and reset the offset for the next asset.

`assets.pack.add_chunked(mut b, data, cfg)` stores each distinct payload
as a `Data` entry named `chunks/<lowercase SHA-256>`. It returns the ordered
list of names, including repeats. Keep that list with the asset and
concatenate `pack.payload(p, option.unwrap(pack.find(p, name)))` in order
to recover it. The pack's dependency list is sorted and cannot represent
repetitions. Calls with the same builder share chunks across assets.
A conflicting entry returns `DuplicateName` without changing the builder.

The [benchmark](bench/README.md) measures one-shot and streaming throughput.

## Building a manifest

`assets.from_dir(web, take mount, edits)` takes a `Dir` rooted at the public files,
a `List[String]` of decoded URL path segments and how the files can change. For `/vm/assets/r1/`, pass the
three segments `vm`, `assets` and `r1`. A file named `x` directly in `web` then
serves at `/vm/assets/r1/x`. Pass `list.new()` to mount at `/`.

The builder walks subdirectories and assigns a media type by file extension,
ignoring ASCII case. Unknown extensions use `application/octet-stream`. A read
failure, symbolic link, or collision between an original and fingerprinted URL
fails the build.

For text, JavaScript, JSON, SVG and WebAssembly, the directory may hold `.gz`
and `.br` siblings beside the original. Every sibling must be bound by a
`.hirsel-codings` file at the root of `web`:

```text
hirsel-codings 1
br <identity sha256> <sidecar sha256> <path>
gzip <identity sha256> <sidecar sha256> <path>
```

Digests are lowercase hex. `<path>` is the original's path relative to `web`,
with `/` separators and no control characters. Lines are sorted in byte order,
one per line, each ending in a newline. The build fails with
`StaleSidecar(name)` when a sibling has no record, a record names a missing
sibling, or either digest differs from the bytes on disk. It fails with
`BadCodings(line)` when the file is malformed; line 0 means the file as a whole.
`.hirsel-codings` itself is never served. Any encoder may produce the siblings;
the build checks only the binding, and `hirsel pack`, deploy and the server need
no encoder.

## Serving

`respond` matches whole decoded segments and looks up the suffix relative to
`web`. An exact path wins. Since 1.1.0, the mount root (with or without a final
slash) tries `index.html` then `200.html`. An unmatched extensionless route
tries `200.html` then `index.html`. The chosen shell uses `no-cache` and its
ordinary MIME type, ETag, and ranges. Paths outside the mount, unknown filenames
with extensions, and unknown dotfiles receive an empty 404. `std.http` rejects
raw and percent-encoded dot segments before the handler runs. A handler composing
other routes with `respond` can inspect the status with `std.http.response_status`.

The builder hashes each file in 8 KiB chunks and stores only paths, lengths,
modification times and validators. A version of a file is its size,
modification time and inode.

For each request, `respond` compares the selected file with the hashed version.
If any of them changed, `respond` hashes the file again and
answers with the file's current bytes, length and ETag under its original name,
while the fingerprinted name of the old version gets 404. The hash reads the
file in 1 KiB blocks, so it fits a 4096-byte `handler_bytes` for a file of any
size. The manifest is not updated: a changed file is hashed on every request
for it. A name that no longer holds a regular file gets 404. Any other read
failure fails the handler, which `std.http` logs with the route and answers
with 500.

This check is the whole mechanism, so `hirsel dev` and other long-running
servers need no file watcher. Two limits follow from what a version is. An edit
in place that keeps the size and lands in the same file system timestamp tick as the
hashed version is not seen.

Each sibling has its own validator and file version. Before serving any
representation, `respond` checks the original and the selected sibling. If the
original changed, its siblings no longer apply: the response is the current
original, `no-cache`, under its new ETag, and the old fingerprint gets 404. If
only a sibling changed or disappeared, the response is the original. Rewrite the
siblings and their binding and rebuild the manifest after an edit.

The connection opens the file under the manifest's read-only grant and sends its
byte span through its existing output buffer. `std.http` compares the open file
with the version the head describes:

- Before the head is sent. If the file changed between `respond` and the send,
  the response is a 500 and no part of the stale head is sent. The next request
  hashes the new version.
- Before the last block of the body is sent. A sent head cannot be taken back,
  so if the file changed during the send, the connection ends short of the
  declared `Content-Length`. HTTP/1.1 makes that an incomplete message (RFC 9112
  §8), which clients reject instead of using.

So a complete 200 or 206 carries the bytes its length and ETag describe, with one
exception that `edits` controls:

- `InPlace` copies every file before it is sent. Choose it when you are not sure.
- `ReplacedOnly` promises that every change writes a new file and renames it over the
  old one. The kernel may then send a large file's pages without copying them. If such a
  file is edited or truncated in place anyway, a reply of the right length can carry
  changed or zeroed bytes.
For a release, keep the directory unchanged and build a manifest for a fresh
directory. Whole and ranged embedded responses borrow the same shared bytes
through `std.http.response_slice` without copying the payload.

## Caching and ranges

The original path uses `no-cache`. The alias includes the first eight hex digits
of the identity SHA-256 and uses `public, max-age=31536000, immutable`.
`Accept-Encoding` selects a representation before conditionals and ranges are
evaluated by `std.http1.negotiate` (Hirsel 0.6.0 and later). The highest q-value
among the available codings wins; ties prefer `br`, then `gzip`, then identity.
`x-gzip` counts as `gzip`, coding names ignore case, and a coding listed more
than once takes its greatest q. `*` covers every coding not listed. An explicit
q, including `q=0`, overrides `*`. Identity remains acceptable at the lowest
preference unless `identity;q=0` or `*;q=0` excludes it. A missing or empty
`Accept-Encoding` selects identity. When nothing available is acceptable, the
response is 406.

Each representation's quoted SHA-256 is its strong ETag. Every 200, 206, 304,
406, 412 and 416 asset response carries `Vary: Accept-Encoding`. `If-Match` uses
strong comparison against the selected representation and gives 412 when no tag
matches, before any other condition. `If-None-Match` uses weak comparison and
gives 304. No `Last-Modified` is sent, so date conditions are ignored. Asset
representations include `X-Content-Type-Options: nosniff`.

GET accepts a single inclusive, open-ended, or suffix byte range. A 206 includes
the media type and `Content-Range` for the selected representation, counted in
its encoded bytes. `If-Range` uses strong comparison with the selected
representation's ETag. An unsatisfiable range gives 416 with
`Content-Range: bytes */length`. A positive
suffix on an empty file gives an empty 200. Multiple ranges or a mismatched
`If-Range` give the full 200 response. HEAD reports the full representation
length and omits the body.

## Live sites on a WebSocket listener

Construct a `Site` with a `Dir` for the stable parent, a relative `path` to the
public directory, a `find` callback, and `sdk` set to enable the SDK mount.
The callback accepts raw path bytes, with the query and fragment removed, and
returns a `SiteAsset(name, content_type)` for a file relative to the public
directory. Use an empty path or `.` for the parent itself. A final slash on the
directory is optional. Files resolve against the parent on each request, so
replacing the public directory takes effect on the next request.

Before an upgrade, route ordinary site requests to
`respond_site_request(req, site, report)` (or `respond_site(method, target, site, report)`
when no request headers are available, or `respond_site_encoded(method, target, weights, site, report)`
with parsed `Accept-Encoding` weights). The optional stderr grant receives
diagnostics for selection or file lookup errors. Only GET and HEAD select files.
Site replies carry `Cache-Control: no-store` and
`X-Content-Type-Options: nosniff`. For a fixed body such as a readiness reply,
`static_response(ready, content_type, take body)` builds a 200 or 503 with the
same headers. A caller can pass either response to
`std.http.write_stream_response`, with body suppression enabled for HEAD. The
connection handles framing and streams file spans through its own buffer.

With `sdk: true`, a path the callback leaves unclaimed can select a file under
`/sdk/<package>/`. The file must be a JavaScript or WebAssembly module, a
`.js.map` source map, or named `manifest.json` or `modules.json`, and it must be
listed in that package's `modules.json`. The inventory may be at most 64 KiB. An
oversized or malformed inventory produces 500. Unlisted and invalid paths (including
direct `.br` or `.gz` URLs) produce 404. Through `respond_site_request` or
`respond_site_encoded`, if regular `.br` or `.gz` siblings sit beside a listed SDK
file, `Accept-Encoding` negotiates the representation via `std.http1.negotiate`
and sends `Content-Encoding` and `Vary: Accept-Encoding` (or 406 when nothing
available is acceptable).

## Laws

`fastcdc_laws.hirsel` checks boundaries against Rust FastCDC 5.0.0, reconstructs
inputs up to 4 MiB and varies the feed size from one byte to 64 KiB. After
an insertion or deletion it checks that at least 90% of downstream ranges
match at their shifted offsets with the same lengths and SHA-256 hashes.
It also reconstructs a deduplicated pack and checks insertion-order independence.

`embed_laws.hirsel` round-trips empty, one-byte, all-byte and 256 KiB
payloads through all three encodings. It checks the generated source,
formatting boundaries, SHA-256 and length metadata, invalid inputs, sorted
directory imports, link refusal and atomic replacement.

`laws.hirsel` serves a scratch directory over loopback HTTP and checks byte
ranges against RFC 9110 §14, strong validators and `If-None-Match`, and the
build-time memory budget with a non-root mount. Edits before a request must
serve the current file under its SHA-256 ETag within a 4096-byte handler
budget. The old fingerprint must return 404. When the client grows or
rewrites a file after reading the head, any complete body must match the
version that head describes. The SPA law checks both shell orders, mount
boundaries, status inspection, and conditional requests. The site laws exercise
the pre-upgrade HTTP writer over loopback, including HEAD, directory replacement,
and SDK inventory enforcement.

`sidecar_laws.hirsel` serves fixed Brotli 1.2.1 and zlib 1.3 output for a fixed input.
It checks negotiation, validators, ranges and `Vary` on each representation,
and that sidecars and the binding file never serve under their own names. It
checks each binding refusal and the drift of a sibling or an original after the
build. `conformance_laws.hirsel` holds the `Accept-Encoding`
and precondition tables. `replace_laws.hirsel` replaces files by rename, with an unchanged
size and modification time and under concurrent ranged, conditional and compressed
requests. `path_laws.hirsel` maps every pair of a table of encoded names, inside and
outside a mount, and checks that symbolic links are refused, using a simulated
filesystem. `request_laws.hirsel` combines each sidecar with GET and HEAD, `If-Match`,
`If-None-Match`, `If-Range` and boundary ranges.

## License

MIT. See [LICENSE](LICENSE).
