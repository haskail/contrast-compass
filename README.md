# Contrast Compass

An offline workbench for checking solid color pairs. Open `index.html` in a modern browser with JavaScript enabled. No install, server, build, dependencies, tracking or network requests. The app keeps edits in memory and writes to the clipboard only when you choose Copy.

## Try it

1. Type `#777` on `#fff` or use the swatches. Three or six hex digits work with or without `#`. Swap reverses the preview.
2. Choose **Add pair**, then **Adjust color** and select 4.5:1. Apply `#767676` and add it to compare the two grays. The search samples mixes toward black and white. It does not optimize perceptual distance.
3. Edit the sample text, load or remove pairs, or copy results or CSS. **Copy all** includes every listed pair, including any remaining examples. A selectable text box appears if the clipboard is blocked.
4. Use Tab and Shift+Tab to move, Enter or Space on buttons, and Escape to close dialogs. Reload to reset.

## Reading the result

The tool linearizes sRGB channels at 0.04045, weights them by 0.2126, 0.7152 and 0.0722, then divides lighter luminance plus 0.05 by darker luminance plus 0.05. Decisions use the unrounded ratio. `<4.50:1` means a near miss.

| WCAG 2.2 contrast check | AA | AAA |
| --- | --- | --- |
| Normal text | 4.5:1 | 7:1 |
| Large text (18pt or 14pt bold and up) | 3:1 | 4.5:1 |
| Required UI details and meaningful graphics against adjacent colors | 3:1 | No separate threshold |

See [WCAG 2.2](https://www.w3.org/TR/WCAG22/) criteria 1.4.3, 1.4.6 and 1.4.11. Button text uses text thresholds. Checks assume opaque, uniform sRGB. Transparency, gradients, images, font rendering, interaction states and exceptions need separate review. The samples are static. A passing pair cannot establish accessibility conformance.

## Test and contribute

Choose **Run self-tests** for reference colors, transfer-function branches, exact thresholds, near misses, validation and adjustment cases. Report problems with the browser version, colors, steps, expected result and actual result. For patches, add a regression case in `runTests()`, run the suite, check keyboard navigation and narrow screens, and keep the page self-contained.

## License · Zero-Clause BSD (0BSD)

Permission to use, copy, modify, and/or distribute this software for any purpose with or without fee is hereby granted.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
