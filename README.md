# IconMaskBerth 1.0

[配布ZIPをダウンロード](./IconMaskBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A free, offline workbench for packaging separately authored game/editor/application icon sizes in a single **ICO** file. Supply each desired resolution as its own straight-RGBA PNG. Choose per-slot compatibility policies and optional encoding locks. The tool tests every eligible candidate's actual payload length and emits the smallest combination, preserving every stored RGBA sample and the DIB AND mask invariant. No resampling, color quantization, or hidden RGB erasure.

**Windows caveat:** this is tested on installed Linux image readers, not a Windows shell or resource compiler. Microsoft's ICO PNG explanation specifies a 32-bit ARGB embedded PNG. For conservative PNG output use policy portable with lock png-rgba; other PNG color types are experimental with respect to Windows, even if all tested readers accept them. The name portable means the three tested image readers, not universal ICO compatibility.

## Start here

Python 3.10+ and Pillow 13.0.0 (free). No connection or account. Work in a copy of trusted local images. Supply metadata-free, non-interlaced, square RGBA8 PNGs of 8–256 pixels, one unique size per slot, 1–6 slots. PNG filenames must be simple basenames in the manifest directory.

```sh
python3 icon_mask.py examples/case-00.json my-icons.ico --report my-icons.json
```

See the example manifests. A minimal input:

```json
{
  "slots": [
    {"file": "icon16.png", "policy": "dib-mask"},
    {"file": "icon32.png", "policy": "portable", "lock": "png-rgba"}
  ],
  "max_bytes": 50000
}
```

All paths must be new and distinct. Exit 0 means APPROVED; the result ICO and JSON report are emitted. Exit 2 HOLD means a policy/lock/byte budget cannot be met, or profile input is unsupported. No output ICO on HOLD. Argument/path collision errors are reported by the parser. Budget covers the whole ICO directory and payloads. Source files remain unchanged.

## Policies

- **portable**: the recommended tested-reader mode. Candidate PNGs: RGBA, opaque RGB, gray, gray+alpha and opaque indexed 1/2/4/8-bit. DIB 1/4/8/24/32-bit can be used with binary alpha and black RGB under transparent samples. PNG with non-RGBA color type has a Windows warning in the report.
- **dib-mask**: classic DIB 1/4/8/24-bit only. Requires binary alpha and black transparent RGB; otherwise HOLD. DIB pixels are bottom-up XOR color rows with 4-byte alignment; separate 1-bit bottom-up AND plane is 1 exactly for alpha zero, with zero padding. Header height is double. Palette sized to the full depth. Does not assert old Windows experience without a real Windows test.
- **dib-alpha**: explicit DIB32 only, partial alpha allowed, black RGB under alpha zero required. Exact straight samples are stored, but Qt's premultiplied conversion can round raw RGB. Binary-mask fallback cannot represent partial alpha faithfully.
- **frame-api**: portable candidates plus indexed PNG with per-entry transparency. The stored RGBA remains exact, however installed Pillow 13.0.0's regular ICO read drops the palette transparency. Use the explicit Pillow frame API or the portable mode instead. Current upstream development source includes differing behavior; do not generalize.
- Optional `lock` is one of dib1, dib4, dib8, dib24, dib32, png-rgba, png-rgb, png-gray, png-ga, png-i1, png-i2, png-i4, png-i8. This cannot override the mode's restrictions.

## Exact optimization

Each eligible DIB uses fixed BI_RGB layout with full palette (where relevant), bottom-up padded scanlines and an independent AND plane. DIB transparency is admitted only if alpha-zero RGB is black: XOR of a nonblack pixel with a preserved background is not transparency in an original AND/XOR consumer. For PNGs, exact feasible color types and depths are tried with fixed lexicographic palette ordering and uniform None, Sub or Paeth filter, zlib level 9. Indexed records may preserve repeated RGB with differing alpha only in frame-api mode. This is a finite candidate family, not a globally optimal PNG encoder. No palette reordering, adaptive filters, interlacing, other DEFLATE parameters, tRNS color-key forms, reduced grayscale depths, RLE-DIB, CUR, multiple entries of the same dimensions, or ICO input editing. There is no color-management conversion or profile preservation; source PNGs with any ancillary chunks are held.

For n distinct resolutions, overhead is 6+16n bytes. Entries keep source manifest order, occupy separate payloads and cannot share them. Selecting the smallest candidate per entry gives the exact minimum for the combined file in this family, including policies and locks. Ties select kind then filter lexicographically. The JSON witness enumerates every eligible size, RGBA hash, selected encoding and relevant observed-reader warnings. There is no optimizer guarantee beyond these candidates, and no performance or universal compatibility claim.

## Verified measurements

28 of 31 synthetic bundles approved, three HOLD. 85 icon entries, 166,434 exact stored RGBA samples, including 4,485 nonblack hidden RGB pixels, and 24,437 independently reconstructed AND bits. All 13 encoding kinds exercised. Independent candidate-size calculation checked 588 feasible fixture candidates plus 671 small grids / 5,657 generated candidates / 240,915 candidate pixel checks / 70,899 AND checks, and 18 malformed/guard HOLD cases.

The 50 unlocked portable entries shrink from an unfiltered RGBA PNG payload comparator of 88,133 to 58,786 bytes. **The mixed policy/lock full output is 120,371 B versus 117,248 B all-RGBA-unfiltered comparator.** Legacy/locked requirements may cost space. A separately labelled all-portable alternative ignoring the original locks/policies is 79,064 B across all 28 bundles (32.6% smaller than that comparator). It is a comparison, not a replacement complying with original requirements.

Native read tests: Pillow 13.0.0 regular and explicit ICO frame API, ImageMagick 7.1.1-43 Q16 CLI, and Qt 5.15.15 QImageReader. The baseline and all-portable alternative each preserve all 166,434 RGBA pixels in all readers. Mixed-policy result: Pillow frame API and ImageMagick preserve all; Qt premultiplied and alpha samples all match. Explicit frame-api indexed-alpha entries cause 9,298 regular Pillow pixel differences across five entries; explicit partial DIB32 causes 417 straight-RGB pixel differences across three Qt entries (max channel 124, premultiplied difference zero). This is an observed version-specific behavior, not a statement about other versions. The altered 1-bit mask changes one visible pixel in all readers. One hidden-RGB error is caught by raw comparisons in all three and not by premultiplied check. The stale AND mask in a 32-bit DIB is rejected by the independent mask witness, even though these alpha-aware native readers did not detect a changed alpha/premultiplied pixel. Negative files are intentional test controls, not deliverable icons for use.

No Windows executable/Explorer, resource compiler, browser, physical device or demand/performance test. For Windows builds test the actual deployment consumer.

## Replay and artifacts

- `icon_mask.py`: production CLI (Pillow plus standard library)
- `make_examples.py`, `examples/`, `outputs/`: deterministic synthetic source PNGs, manifests, reports, approved ICOs
- `native_artifacts/`: baseline, all-portable alternatives and **negative test controls**; not policy-compliant replacements
- `oracle-result.json`, `native-result.json`: independent/native evidence
- `SOURCES.md`, `README.ja.md`, `overview.pdf`: reference, Japanese guide, visual proof
- `tests/`: full replay

```sh
bash tests/verify_release.sh /path/to/new/proof-directory
```

Replay uses Python, Pillow, native ImageMagick and the system Python PyQt5 Qt image loader, no installs or network. The MIT license applies to the original implementation, documents and synthetic fixtures. No claims about Windows or third-party licenses.
