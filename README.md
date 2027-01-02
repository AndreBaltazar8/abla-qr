# Abla QR

Creates and reads QR codes, in plain Abla with no dependencies beyond the
standard library.

## Start

With [Abla](https://abla.dev) installed, make a project and add the package:

```sh
ablac new my-app
cd my-app
ablac package add AndreBaltazar8/abla-qr
```

Replace `src/main.ab` with this program, which writes a code and reads it back:

```abla
import github("AndreBaltazar8/abla-qr")
import "abla/fs"
import "abla/io"

fun main: int {
    val matrix = qrEncode("https://example.com/ticket/1", QrOptions(errorCorrection = qrEcQuartile)).matrix
    if (matrix == null) return 1
    if (!Path("ticket.svg").writeTextAtomic(qrSvg(matrix)) || !Path("ticket.png").writeTextAtomic(qrPng(matrix))) {
        eprintln("could not write the files")
        return 1
    }

    // The reader takes the bytes of a PNG or JPEG file, such as a photograph.
    val read = qrReadImageFile(Path("ticket.png").readText())
    val decoded = read.decoded
    if (decoded == null) {
        eprintln(read.error)
        return 1
    }
    println(decoded.data)
    0
}
```

`ablac run` prints the address and leaves `ticket.svg` and `ticket.png`.

## Creating

`qrEncode(data, options)` takes text or bytes and picks the most compact of
numeric, alphanumeric and byte mode. `qrEncodeBytes` always uses byte mode, and
`qrEncodeSegments` mixes modes by hand. A result has `succeeded`, `error`
(`data_too_long`, `invalid_mask`, ...) and `matrix`.

| `QrOptions` | Default | |
|---|---|---|
| `errorCorrection` | `qrEcMedium` | `qrEcLow`, `qrEcMedium`, `qrEcQuartile`, `qrEcHigh` |
| `minVersion`, `maxVersion` | 1, 40 | the smallest version in the range that fits is used |
| `mask` | -1 | 0 to 7; -1 picks the lowest penalty as the standard describes |
| `boostErrorCorrection` | false | raise the level when the version has room |
| `utf8Eci` | false | mark byte data as UTF-8 with ECI 26 |

Strings hold bytes, so UTF-8 text goes in as it is. Most readers take byte mode to
be UTF-8 without being told. A few don't, and that is what `utf8Eci` is for, but
some older readers trip over the marker.

Output, from a `QrMatrix`:

- `matrix.dark(x, y)`, `matrix.size`, `.version`, `.errorCorrection`, `.mask`, and `qrMatrixText(matrix)`
- `qrSvg(matrix, render)` merges modules into one path, so it has no seams
- `qrPng(matrix, render)` writes a one-bit PNG

`QrRenderOptions` sets `scale` (default 8), `border` (default 4, the quiet zone the
standard asks for), `darkColor` and `lightColor` as `0xRRGGBB`, and
`transparentBackground`.

## Reading

| Function | |
|---|---|
| `qrReadImageFile(bytes)` | one code from a PNG or JPEG file's bytes, told apart by their first bytes |
| `qrReadPng(bytes)` | one code from a PNG file's bytes |
| `qrReadJpeg(bytes)` | one code from a JPEG file's bytes |
| `qrRead(image)` | one code from a `QrImage` |
| `qrReadAll(image)` | every code it finds |
| `qrPngDecode(bytes, maxPixels)` | PNG to `QrImage`: any colour type or depth, Adam7, transparency |
| `qrJpegDecode(bytes, maxPixels)` | JPEG to `QrImage`: baseline, extended and progressive, any sampling, restart markers |
| `qrIsJpeg(bytes)` | whether bytes start like a JPEG file (`qrPngSignature()` is PNG's) |
| `qrImageFromBytes(width, height, channels, data)` | raw gray, gray and alpha, RGB or RGBA to `QrImage` |
| `qrDecodeMatrix(matrix)` | when you already have the modules |

A `QrReadResult` has `succeeded`, `error` (`not_found`, `undecodable`, a PNG or
JPEG error, or `unknown_format` from `qrReadImageFile`), `decoded` and
`corners`, the code's four corners in the image. `decoded` is a `QrDecoded`: `data`, `version`, `errorCorrection`, `mask`, `segments`,
`correctedErrors` and `mirrored`.

The reader tries a global threshold, then local thresholds for uneven light, then
blurred versions for noise, then inverted colours. It finds finder patterns by
their 1:1:3:1:1 runs, fits a perspective transform to the known patterns and, for
bent codes, corrects it locally from the alignment patterns. Reed-Solomon repairs
what remains. Numeric, alphanumeric, byte, Kanji, ECI, FNC1 and structured-append
symbols all read. Kanji comes out as its Shift JIS bytes, and non-UTF-8 ECI data
as stored: `segments[i].eci` says which.

Malformed files and images return errors. The PNG and JPEG decoders treat every
length as untrusted and refuse images over `maxPixels` (100 million by default)
before allocating, and the reader bounds its work, about ten seconds at worst on
a 12 megapixel image of pure noise on the machine it was measured on.

The JPEG decoder handles Huffman-coded baseline (SOF0), extended sequential
(SOF1) and progressive (SOF2) files with 8-bit samples: any sampling factors
(4:4:4, 4:2:2, 4:2:0, 4:1:1, ...), restart intervals, several quantization and
Huffman tables, 16-bit quantization tables, and APPn, COM and EXIF segments,
which it skips. It decodes gray only. For gray and YCbCr files that is the Y
component, which it reconstructs with libjpeg's accurate integer IDCT, so the
pixels equal `djpeg -grayscale`'s. Chroma is Huffman-decoded to keep the stream
in step and then dropped, and progressive scans of chroma alone are skipped. RGB
and Adobe CMYK files are converted to luma; Adobe YCCK uses Y and K. A 12
megapixel 4:2:0 photo decodes in about 0.25 seconds baseline and 0.4 seconds
progressive (release ablac 0.2.30, i9-13900K). Errors are `not_jpeg`,
`truncated`, `too_large`, `bad_frame`, `bad_table`, `bad_scan`, `bad_data`,
`bad_marker`, `bad_restart`, `missing_table`, `no_frame`, `no_data`,
`too_many_scans` (over 64) and the `unsupported_` ones below.

### Limits

- JPEG: arithmetic coding (`unsupported_arithmetic`), 12-bit samples
  (`unsupported_12_bit`), lossless (`unsupported_lossless`), hierarchical
  (`unsupported_hierarchical`) files and a height given only in a DNL marker
  (`unsupported_dnl`) are refused, and so are two-component files
  (`unsupported_components`). EXIF orientation is not applied: the image comes
  out as stored, which the reader doesn't mind, since it reads codes at any angle.
  Like PNG, colour becomes luma, so a code that differs from its background only
  in hue, not in brightness, won't read.
- Other formats (HEIC, WebP, GIF) aren't decoded: pass pixels to `qrImageFromBytes`.
- All three finder patterns must be found, though each can lose part of itself. A
  code with a finder wholly covered won't be located.
- A code bowed by more than about 2.5 modules fails. ZXing reads somewhat more.
- No Micro QR, and no creation of Kanji segments.
- Structured-append symbols read one at a time. Nothing joins them.

## Tests

`make test` builds the examples and runs the unit tests: tables against the
standard, Reed-Solomon, the matrix of the standard's Annex I, PNG, JPEG,
rendering, and reader tests on images the tests warp themselves. They include
noise fuzzing against panics. The JPEG files in `tests/fixtures/jpeg` hold one of
this library's codes in each layout (sampling, progressive, restart markers,
quality 12 to 90, EXIF, RGB, CMYK); their gray must equal libjpeg's, or for RGB
and CMYK come within 2 of it, and their code must read.

`make test` compares the encoder with two others, bit for bit: `tests/reference_test.ab` holds the module
matrices segno (alphanumeric payloads) and python-qrcode (byte payloads) made for all 160 versions and levels, and for every
mask on nine versions (`tests/reference/README.md` says how).

`make interop` checks against independent implementations, from Nix (zbar and librsvg):

- zbar reads all 160 codes this library creates from PNG, and from SVG (rendered by rsvg-convert). ZXing, which this check
  once also ran, has no command line tool in nixpkgs and is not run any more.
- The reader reads codes made by python-qrcode, segno and qrencode, including Kanji, ECI and structured append (35 images
  committed in `tests/interop/other-encoders`, made once by those tools).
- It reads 153 **synthesized** images, with 28 harder ones measured but not required (`tools/make-fixtures.ab`, seeded, so the
  images are the same every run): rotation, perspective, skew, curved paper, blur, noise, uneven light, JPEG-like block
  artifacts, damage. These imitate photographs but aren't photographs, and no real camera shots are in the suite. A table
  compares zbar on the same images.

## License

Mozilla Public License 2.0. See [LICENSE](LICENSE).
