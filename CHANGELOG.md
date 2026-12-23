# Changes

## 2026.12.23 / 6.18.71, 7.3.11

- Record 6.18.71 and 7.3.11 against the patches they already use; each still
  applies at fuzz 0.
- Both stages passed for every release above in each form it ships, so
  `SUPPORTED.md` now lists the 2026-12-23 releases.

## 2026.12.22 / 7.4

- Add `v7.x/cjktty-code-7.4.patch` for Linux 7.4, carrying the bytes the 7.4-rc3
  code patch already had; it applies at fuzz 0. Linux 7.4 is published in split
  form only: apply `cjktty-font-unifont-18.0.01.patch`, then the code patch.
- Both stages passed for 7.4, so `SUPPORTED.md` now lists it.

## 2026.12.21 / 6.18.70

- Record 6.18.70 against the patch it already uses; it still applies at
  fuzz 0.
- Both stages passed for 6.18.70 in each form it ships, so
  `SUPPORTED.md` now lists it.

## 2026.12.20 / 6.1.196, 6.6.166, 6.12.123, 6.18.69, 7.3.10

- Record 6.1.196, 6.6.166, 6.12.123, 6.18.69 and 7.3.10 against the patches
  they already use; each still applies at fuzz 0.
- Both stages passed for every release above in each form it ships, so
  `SUPPORTED.md` now lists these releases.

## 2026.12.15 / 6.1.195, 6.6.165, 6.12.122, 6.18.68, 7.3.9, 7.4-rc7

- Record 6.1.195, 6.6.165, 6.12.122, 6.18.68, 7.3.9 and 7.4-rc7 against the
  patches they already use; each still applies at fuzz 0.
- Both stages passed for every release above in each form it ships, so
  `SUPPORTED.md` now lists the 2026-12-15 releases.

## 2026.12.06 / 6.1.194, 6.6.164, 6.12.121, 6.18.67, 7.3.8, 7.4-rc5

- Record 6.1.194, 6.6.164, 6.12.121, 6.18.67 and 7.3.8 against the patches
  they already use; each still applies at fuzz 0.
- Linux 5.10 and 5.15 reached end of life with 5.10.276 and 5.15.227 and leave
  the matrix. Both final releases still apply, build and render with the
  patches they already use.
- Both stages passed for every release above in each form it ships, so
  `SUPPORTED.md` now lists the 2026-12-06 releases.

## 2026.12.01 / 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.120, 6.18.66, 7.3.7, 7.4-rc5

- Record 6.12.120, 6.18.66, 7.3.7 and 7.4-rc5 against the patches they already
  use; each still applies at fuzz 0.
- Both stages passed for every release above in each form it ships, so
  `SUPPORTED.md` now lists the 2026-12-01 releases.

## 2026.11.23 / 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65, 7.3.6, 7.4-rc4

- Add `v6.x/cjktty-6.6.163.patch`, `v6.x/cjktty-6.1.193.patch`,
  `v5.x/cjktty-5.15.226.patch` and `v5.x/cjktty-5.10.275.patch` with their code
  patches. These releases added `#include "fbcon_rotate.h"` to `bitblit.c`, which
  moved the context of the first hunk there; every other hunk is unchanged.
- Record 6.12.119, 6.18.65, 7.3.6 and 7.4-rc4 against the patches they already
  use; each still applies at fuzz 0.
- Both stages passed for every release above in each form it ships, so
  `SUPPORTED.md` now lists the 2026-11-23 releases.

## 2026.11.17 / 5.10.274, 5.15.225, 6.1.192, 6.6.162, 6.12.118, 6.18.64, 7.3.5, 7.4-rc3

- Record 6.12.118, 6.18.64 and 7.3.5 against the patches they already use.
  6.12.118 and 6.18.64 changed `drivers/video/fbdev/core/fbcon_rotate.c` so that
  `fbcon_rotate_font()` rebuilds the rotated font when `par->fontbuffer` is NULL;
  the change is outside the patched hunks.
- Both stages passed with `cjktty-font-unifont-18.0.01.patch` and those code
  patches, and with the combined 6.12.117 and 6.18.63 patches, so `SUPPORTED.md`
  now lists the 2026-11-17 releases.

## 2026.11.16 / 5.10.274, 5.15.225, 6.1.192, 6.6.162, 6.12.117, 6.18.63, 7.3.4, 7.4-rc3

- Add `v7.x/cjktty-code-7.4-rc3.patch`, ported from `cjktty-code-7.3.4.patch`.
  7.4 replaced `fbcon_fill_cursor_mask()` with `fbcon_cursor_glyph()`, and the
  patch's `font_bits()` declaration in `fbcon.h` sat beside the old prototype,
  so that hunk takes the new context. Every other hunk is unchanged: the CJK
  cursor code changes the cursor image, not the mask that 7.4 rewrote.
- Both stages passed with `cjktty-font-unifont-18.0.01.patch` and the new code
  patch.
- Both stages passed for 5.10.274, 5.15.225, 6.1.192, 6.6.162, 6.12.117, 6.18.63
  and 7.3.4 with `cjktty-font-unifont-18.0.01.patch` and the code patches they
  already use, so `SUPPORTED.md` now lists the 2026-11-16 releases.

## 2026.11.15 / 5.10.272, 5.15.223, 6.1.190, 6.6.160, 6.12.114, 6.18.58, 7.2.12, 7.3

- Add `cjktty-font-unifont-18.0.01.patch`, the 16x16 font data rebuilt from GNU
  Unifont 18.0.01. The split form now applies it before the code patch. 1,004 BMP
  glyphs differ from 15.1.04: 447 Hangul jamo, 162 Arabic, 75 Bopomofo and 84 CJK
  ideograph glyphs, and 236 glyphs in other scripts. The nine glyphs that
  `tools/check-console.py` compares are identical in both releases.
- `cjktty-font-unifont-15.1.04.patch` keeps its bytes because released ebuilds
  fetch it by name. The combined patches and the 32x32 data patch still carry
  Unifont 15.1.04.
- `tools/patch_selection.py` serves the font patch with the highest Unifont
  version, and `tools/gen-font.py --format patch` writes a font patch in the
  layout of the 15.1.04 patch, so the two differ only in changed glyphs.
- Both stages passed with the new font patch and the code patch of each kernel
  listed above. `LICENSE` carries the Unifont 18.0.01 copyright notice.

## 2026.11.11 / 5.10.274, 5.15.225, 6.1.192, 6.6.162, 6.12.117, 6.18.63, 7.3.4

- Add `v6.x/cjktty-6.12.117.patch` and `v6.x/cjktty-6.18.63.patch` with their code
  patches. Both releases added `#include "fbcon_rotate.h"` to `bitblit.c`, which
  moved the context of the patch's first hunk there; every other hunk is unchanged.
- Add `v7.x/cjktty-code-7.3.4.patch`. 7.3.4 moved the rotated-font state into
  `struct fbcon_rotated` and made `fbcon_do_set_font()` rebuild it and free the
  replaced buffer. The CJK buffer fields now sit in that struct, and a font change
  frees the CJK buffer too, with `kvfree()` because the patch allocates both buffers
  with `kvmalloc_array()`.
- Record 5.10.274, 5.15.225, 6.1.192 and 6.6.162 against the patches they
  already use. 6.1.191 changed `drivers/tty/vt/vt.c` and `fbcon.c`, both outside
  the patched hunks.
- `SUPPORTED.md` still lists the 2026-10-22 releases, because kernel.org now lists
  7.4-rc2 and no patch serves it yet.

## 2026.10.22 / 5.10.272, 5.15.223, 6.1.190, 6.6.160, 6.12.114, 6.18.58, 7.2.12, 7.3

- Record 6.6.160, 6.12.114, 6.18.58 and 7.2.12 against the patches they already
  use. 6.6.160 changed `drivers/tty/vt/vt.c` and `fbcon.c`, and 6.12.114 changed
  `fbcon.c`, all outside the patched hunks.

## 2026.10.20 / 7.3

- Add `v7.x/cjktty-code-7.3.patch` for Linux 7.3, carrying the bytes the 7.3-rc1
  code patch already had. Linux 7.3 is published in split form only: apply
  `cjktty-font-unifont-15.1.04.patch`, then the code patch. The combined form ended
  with Linux 7.2, so there is no `cjktty-7.3.patch`.

## 2026.10.17 / 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.57, 7.2.11, 7.3-rc7

- Record 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.57 and 7.2.11 against
  the patches they already use. 6.12.113 changed `drivers/tty/vt/vt.c` and 6.18.57
  changed `fbcon.c`, both outside the patched hunks.

## 2026.10.12 / 6.18.56, 7.2.10, 7.3-rc7

- Record 6.18.56, 7.2.10 and 7.3-rc7 against the patches they already use.
  Each changed `drivers/tty/vt/vt.c` and `selection.c` only outside the patched hunks.

## 2026.10.3 / 5.10.271, 5.15.222, 6.1.189, 6.6.158, 6.12.112, 6.18.55, 7.2.9, 7.3-rc5

- Record the current point releases and 7.3-rc5 against the patches they already use.
  None of them changed a file the patch touches.

## 2026.9.26 / 5.10.270, 5.15.221, 6.1.188, 6.6.157, 6.12.111, 6.18.54, 7.2.8, 7.3-rc4

- Record 6.18.54 and 7.2.8 against the patches they already use. Neither changed a
  file the patch touches, so `cjktty-6.18.45.patch` and `cjktty-7.2.patch` still apply.

## 2026.9.22 / 5.10.270, 5.15.221, 6.1.188, 6.6.157, 6.12.111, 6.18.53, 7.2.7, 7.3-rc4

- Record 6.12.111, 6.18.53, 7.2.7 and 7.3-rc4 against the patches they already use.
  6.12.111 and 6.18.53 changed a file the patch touches: `fbcon_suspended()` and
  `fbcon_resumed()` in `fbcon.c` now act only on a visible `KD_TEXT` console, below
  every cjktty hunk, so `cjktty-6.12.104.patch` and `cjktty-6.18.45.patch` still apply.

## 2026.9.15 / 5.10.270, 5.15.221, 6.1.188, 6.6.157, 6.12.110, 6.18.52, 7.2.6, 7.3-rc3

- Record the current point releases against the patches they already use. Only 6.1.188
  changed a file the patch touches: `unsigned char` became `u8` on two `vt.c` write
  helpers, outside every cjktty hunk, so `cjktty-6.1.184.patch` still applies.

## 2026.9.9 / 5.15.220, 6.1.187, 6.6.156, 6.12.109, 6.18.50, 7.2.4, 7.3-rc2

- Take the codepoint from `vc_uni_lines` instead of a private plane reached by pointer
  arithmetic past the screen buffer. One store cannot fall out of step with itself, so the
  five synchronisation sites and the two-word `con_putc()` workaround are gone with it.
- Clamp every glyph index to `vc_font.charcount` on the fallback path, choose a provider by
  font geometry rather than by cell byte size, and treat glyph slots 254 and 255 as
  continuation markers only where a fallback codepoint is actually stored.
- Ask the loaded font before falling back, so a font that maps a codepoint above U+00FF keeps
  its own glyph.
- Fail the build when `CONFIG_FONT_CJK_32x32` is set without
  `cjktty-add-cjk32x32-font-data.patch`. It used to compile a font whose descriptor reported
  glyphs the empty data did not hold. `CONFIG_FONT_CJK_16x16` no longer defaults on.
- Linux 5.10 keeps the previous patch. Its `struct fbcon_ops` renderer is too far from
  `struct fbcon_par` for a mechanical port, and the series is near end of life.

## 2026.9.3 / 5.10.269, 5.15.220, 6.1.187, 6.6.156, 6.12.108, 6.18.49, 7.1.13, 7.2.3, 7.3-rc1

- Record the 2026-09-02 point releases against the patches they already use.
  Upstream left every file cjktty touches unchanged, so no patch needed one.
- Add a patch for Linux 7.3-rc1. The 7.2 patch applies to the 7.3 merge window
  with one hunk offset and no reject, so the new files carry the same changes.
- Linux 7.1 reached end of life on 2026-09-02 and leaves the matrix. Its final
  release still applies, builds and renders.
- Teach `tools/regen.sh` the marker this repository actually uses for a new
  file, a `-0,0` hunk rather than `--- /dev/null`, so a port can regenerate.

## 2026.8.29 / 5.10.268, 5.15.219, 6.1.186, 6.6.155, 6.12.107, 6.18.48, 7.1.12, 7.2.2

- Record the 2026-08-28 point releases against the patches they already use.
  Upstream left every file cjktty touches unchanged, so no patch needed one.

## 2026.8.28 / 5.10.267, 5.15.218, 6.1.185, 6.6.154, 6.12.106, 6.18.47, 7.1.11, 7.2.1

- Record the 2026-08-27 point releases against the patches they already use.
  Upstream left every file cjktty touches unchanged except `fbcon.c` in 7.1.11,
  where it only removed two `EXPORT_SYMBOL` lines, so no patch needed a change.

## 2026.8.24 / 6.1.184, 5.15.217

- Add patches for the two point releases above. The other five in the same
  batch reuse their existing patch: upstream left every file cjktty touches
  unchanged.
- Upstream 2026-08-23 backported the `struct fbcon_ops` to `struct fbcon_par`
  rename into 6.1 and 5.15, so the fbcon front end rejected both patches. The
  6.1 patch takes its fbcon family from 6.12.104; the 5.15 tree differs too
  much for that, so its rejected hunks carry the rename instead.

## 2026.8.20 / 5.10.265, 5.15.216, 6.1.183, 6.6.152, 6.12.104, 6.18.45, 7.1.9

- Add patches for the point releases above.
- Upstream 2026-08-19 clamps the cursor glyph index to `vc_font.charcount` in
  `bit_cursor()`, so seven branches rejected the hunk. `font_bits()` gains the
  bound the 6.1, 5.15 and 5.10 patches already carry.

## 2026.8.17 / 7.2

- Add patches for Linux 7.2. The 7.2-rc7 patch applies to 7.2 unchanged, so the
  new files carry the same bytes under the release name and a 7.2 tree no longer
  applies a file named after a release candidate.
- The combined form is planned to end with Linux 7.3. From that series the shared
  font patch and the per-kernel code patch become the only published form.

## 2026.8.12 / 5.10.264, 5.15.215, 6.1.182, 6.6.151, 6.12.103, 6.18.44, 7.1.8, 7.2-rc7

- When the primary cell held a marker, `screen_glyph()` returned the private-plane
  codepoint. The selection test `(screen_glyph(...) & 0xff) == 0xfe` therefore
  compared that codepoint's low byte and copied a CJK character twice unless the low
  byte happened to be `0xfe`. The new
  `is_cjk_continuation()` reads the raw primary word and compares
  `glyph & (vc_hi_font_mask | 0xff)` with `0xfe`.
- Glyph `0x1fe` was tested before `vc_hi_font_mask` restored bit 8, so it was
  mistaken for a continuation cell. `is_cjk_continuation()` now compares the
  complete glyph value including the high-font bit.
- The `continue` after assigning the marker skipped the value upstream retains in
  the second cell: a space through 6.12 and `U+200B` from 6.18. As a result,
  `/dev/vcsu` returned the codepoint in both cells of a CJK glyph. The Unicode
  screen now keeps the upstream value, and only the private plane receives the codepoint.
- On Linux 5.10 through 6.12, an in-range unimap result bypassed the marker
  assignment inside the glyph-not-found branch, so one half of a glyph could come
  from a loaded font and the other from the built-in CJK font. The marker assignment
  no longer depends on that branch.
- `utf8_pos()` reads the second word of its argument, but `con_putc()` supplies
  one `u16` from 6.6 onward and supplied a zero second word before that. The software
  cursor over a CJK cell therefore drew from the wrong font-table entry.
  `add_softcursor()` and `hide_softcursor()` now pass both cells through `con_putcs()`.
- The auxiliary rotated buffer is built only for a loaded font, leaving
  `fd_size_utf` at zero for the built-in font. Every lookup then fell back to the
  main rotated buffer's `0xff` or `0xfe` entry, so a rotated console drew the
  marker entry instead of the corresponding CJK half. `font_bits()` now bounds the
  offset against the buffer it indexes.
- The auxiliary rotation helper's `-ENOENT` or `-ENOMEM` was discarded, and its
  cache key had already been updated so the operation could not retry. A failed
  auxiliary rotation therefore reported success. The status is now returned and
  propagated, and fbcon falls back to unrotated rendering.
- The private plane moved inside `vc_uniscr_scroll()`, while
  `SCROLL_PAN_REDRAW` subsequently passed the pre-scroll rows to the console driver.
  Scrolling therefore paired a primary row with the wrong private row. The private
  move now occurs after that callback.
- A write updated only the target cell, so writing a character through `/dev/vcs`
  or `/dev/vcsa` left half of the old glyph beside the new character.
  `vcs_scr_writew()` now invalidates the touched private cell and its marker partner
  and redraws both, while leaving the private plane unchanged for an attribute-only write.
- Linux 6.1's unique `is_double_width()` table did not match the Unifont 15.1.04
  used to generate the arrays. It marked 21 narrow glyphs as wide and missed 16 wide
  glyphs, so U+2648 consumed a blank second cell and U+2605 lost its right half. The
  table is now rebuilt from the same font as the arrays.
- The console buffer was validated against `KMALLOC_MAX_SIZE` and then allocated at
  twice that size, so a geometry accepted by the check could not be allocated with
  `CONFIG_FONT_CJK` enabled. The limit now matches the allocation size.
- `c_utf` is a `u16`, while the descriptor's `charcount` is `65536 * 2`, so
  `c_utf >= font->charcount` never rejected a glyph. Any descriptor-based bound has
  the same problem, so the condition was removed without a replacement.
- Each patch had 17 to 21 `IS_ENABLED(CONFIG_FONT_CJK)` conditions inside
  `#ifdef CONFIG_FONT_CJK`, where they could not be false. The rotated-buffer
  allocation flags also differed between 5.x and 6.x without a kernel requirement.
  The redundant conditions are removed and the allocation flags are now consistent.

- Add patches for all eight kernels listed by kernel.org on 2026-08-11.
- Rebuild the 5.10, 5.15 and 6.1 fonts from Unifont 15.1.04, so all eight
  kernels now draw the same glyphs.
- Ship a split form for every maintained kernel: one shared font patch and a
  33–44 KB code patch, against a 12 MB combined file.
- Name the font source in `font_cjk_16x16.c` and `font_cjk_32x32.c`.

- Preallocate the rotated 32x32 buffer with `kvmalloc_array` on 7.1.x, which
  otherwise drew two glyphs and reported success.
- Build no CJK font objects when both CJK font options are off.
- Default `CONFIG_FONT_CJK_32x32` off. Earlier patches carried no 32x32 font data, so `font_cjk_32x32.h` was empty, while the option had defaulted to on since it arrived in 2021; the build therefore compiled 8 MiB of zeros into the kernel and reported success.
- Order the 5.10 `font_cjk_32x32` descriptor like every other patch, so the 32x32 data patch
  applies there at all.
- Advance `clear` with `dst` and `src` when scrolling, so the second `memset`
  clears the Unicode plane instead of overwriting the erase character.
- Skip the cell after a CJK glyph according to the glyph's `0xfe` marker rather than any
  codepoint above U+0080; the previous test lost the character beside a narrow glyph.
- Redraw a highlighted CJK cell through `con_putcs`, since Linux 6.6 narrowed
  the `fbcon_putc` argument to one `u16`.
- Set `FB_CUR_SETIMAGE` on the rotated cursor paths, which a hardware cursor
  backend needs to pick up a new bitmap.
- Describe both font options in four lines of help, and state what each costs.
- Move the Unicode plane with the primary plane. Inserting cells into a line holding CJK
  lost the first glyph and left a stray character at the end;
  `vc_uniscr_insert()`, `vc_uniscr_delete()`, `vc_uniscr_clear_line()`,
  `vc_uniscr_clear_lines()`, and `vc_uniscr_scroll()` cover `CSI @`, `CSI P`,
  insert mode, clears, and the alternate screen.
- Address the Unicode plane from `vc_screenbuf` rather than `vc_pos`, so the plane
  points into allocated memory instead of memory held by the console driver.

## 2026.8.8 / 6.12.102, 6.18, 7.1.7

- Add patches for linux 6.12.102 and 6.18.
- Update for linux 7.1.7.
- Free the CJK font buffers with `kvfree`, and release `fontbuffer_utf`, which
  was never freed.
- Fix the builds of 6.12.63, 6.16 and 6.17.8.

## 2026.7.27 / 7.1.2

- Fix `CONFIG_FRAMEBUFFER_CONSOLE_ROTATION` lost.

## 2026.6.17 / 7.1

- Update for linux 7.1

## 2026.4.14 / 7.0

- Update for linux 7.0

## 2026.2.14 / 6.19

- Update for linux 6.19

## 2025.8.2 / 6.16

- Update for linux 6.16

## 2024.5.15 / 6.9

- Update for linux-6.9.y

## 2023.10.30 / 6.6

- Resync for linux-6.6.y
- Update font data to Unifont 15.1.04
- Update double width tables to Unicode 15.1.0

## 2023.06.26 / 6.4

- Resync for linux-6.4.y
- Update font data to Unifont 15.0.06

## 2023.04.24 / 6.3

- Resync for linux-6.3.y
- Rename scroll variables `t`, `b`, `s`, and `d` to `top`, `bottom`, `src`, and
  `dst`, and cache the row count in `con_scroll()` (upstream)
  - [torvalds/linux@424c82a](https://github.com/torvalds/linux/commit/424c82af26b1b8ca6c0be06987a4e6d18c9a92dd)
  - [torvalds/linux@bf8baa0](https://github.com/torvalds/linux/commit/bf8baa00668dbc4fcfca5ac49ae8a3059c795e4e)

## 2022.10.03 / 6.0

- Resync for linux-6.0.y
- Update font data to Unifont 15.0.01
- Update double width tables to Unicode 15.0.0
- Minor cleanups

## 2022.08.01 / 5.19

- Resync for linux-5.19.y
- Update font data to Unifont 14.0.04
- Update double width tables to Unicode 14.0.0
- Fix cutoff issue for double width glyphs from Unifont (e.g.`①  ②  ③ `)
- Avoid unnecessary check of characters width
- Remove workaround from [gentoo-zh/linux-cjktty@6caf83a](https://github.com/gentoo-zh/linux-cjktty/commit/6caf83a638886220d1e1880c92e8b18243c3965a)

## 2022.05.23 / 5.18

- Resync for linux-5.18.y
- Fix build warnings with GCC 12 (`-Wbidi-chars=unpaired`)

## 2022.03.21 / 5.17

- Resync for linux-5.17.y
- Update font data to Unifont 14.0.02
- Revert scroll acceleration code (upstream)
  - [torvalds/linux@1148836](https://github.com/torvalds/linux/commit/1148836fd3226c20de841084aba24184d4fbbe77)

## 2022.01.10 / 5.16

- Resync for linux-5.16.y
- Remove scroll acceleration code (upstream)
  - [torvalds/linux@b3ec8cd](https://github.com/torvalds/linux/commit/b3ec8cdf457e5e63d396fe1346cc788cf7c1b578)

## 2021.09.17 / 5.14.5

- Update font data to Unifont 14.0.01
- Replace original 16x16 font with Unifont for better unicode support

## 2021.02.22 / 5.11

- Resync for linux-5.11.y
- Update CJK 32x32 font data to Unifont 13.0.06
- Reduce checkpatch.pl complaints
- Remove charcount changes after upstream implemented `charcount`
  - [torvalds/linux@4ee5730](https://github.com/torvalds/linux/commit/4ee573086bd88ff3060dda07873bf755d332e9ba)
  - [torvalds/linux@a1ac250](https://github.com/torvalds/linux/commit/a1ac250a82a5e97db71f14101ff7468291a6aaef)

## 2020.12.14 / 5.10

- Resync for linux-5.10.y
- Update glyphs for some Chinese punctuation marks
- Support display rotation
- Support `setfont`. cjktty expects 8x16 or 16x32 cell geometry; other sizes may display incorrectly
- Fix display for some single width characters
- Fix line wrap for double width characters (<https://github.com/zhmars/cjktty-patches/issues/1>)
- Workaround from [gentoo-zh/linux-cjktty@6caf83a](https://github.com/gentoo-zh/linux-cjktty/commit/6caf83a638886220d1e1880c92e8b18243c3965a)
- Support 32x32 font size for high resolution screens (experimental, make sure the font data patch is applied)

## 2020.09.18 / 5.8.10

- Resync for linux-5.8.10
- Remove soft scrollback code (upstream)
  - [torvalds/linux@5014547](https://github.com/torvalds/linux/commit/50145474f6ef4a9c19205b173da6264a644c7489)
