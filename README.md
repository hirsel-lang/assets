# hirsel.ai/assets

`hirsel.ai/assets@1` serves static HTTP assets and SPA shells, and can build
responses for a site on a WebSocket listener. It depends on `std@1` and
`hirsel.ai/mime@1`, and requests no ambient authority.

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
`respond_site(method, target, site, report)`. The optional stderr grant receives
diagnostics for selection or file lookup errors. Only GET and HEAD select files.
Site replies carry `Cache-Control: no-store` and
`X-Content-Type-Options: nosniff`. For a fixed body such as a readiness reply,
`static_response(ready, content_type, take body)` builds a 200 or 503 with the
same headers. A caller can pass either response to
`std.http.write_stream_response`, with body suppression enabled for HEAD. The
connection handles framing and streams file spans through its own buffer.

With `sdk: true`, a path the callback leaves unclaimed can select a file under
`/sdk/<package>/`. The file must be a JavaScript or WebAssembly module, or named
`manifest.json` or `modules.json`, and it must be listed in that package's
`modules.json`. The inventory may be at most 64 KiB. An oversized or malformed
inventory produces 500. Unlisted and invalid paths produce 404.

## Laws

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
