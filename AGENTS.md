# zmk-config

ZMK firmware config for Samy's **Kyria v2**: wireless, two nice!nano halves, used on macOS only.

He also has a **Kyria v1** (wired, QMK, keymap in his qmk_firmware checkout at `keyboards/splitkb/kyria/keymaps/dinduks/keymap.c`, not here). Always say which Kyria you mean, never "your Kyria".

## Workflow

- No pull requests in this repo, ever. Once Samy approves, finished work goes straight onto `main` as a fast-forward push. Ask before pushing.
- The main checkout may hold uncommitted keymap edits that are already flashed on the keyboard. Before building, flashing or pulling, run `git status` there. Never build from a copy that lacks those edits without saying so: flashing it reverts them on the keyboard.

## Keymap (`config/kyria_rev2.keymap`)

- Every layer needs 50 bindings: 12 + 12 + 16 + 10. A shorter list doesn't fail the build: the bindings shift into the wrong keys, and the missing keys at the end fall through to the layers below.
- The third row's 16 bindings are: 6 left keys, the left half's 2 inner keys, the right half's 2 inner keys, then 6 right keys. Those 4 keys sit at the top of each half's thumb cluster, not in a block in the middle of the keyboard. Samy presses them with his index fingers, not his thumbs. Check ZMK's `kyria-layouts.dtsi` before drawing the layout.
- Layer order decides priority: the highest active layer wins. Put layers you switch to with `&to` (Colemak) below LOWER and RAISE, or the thumb layer keys can't open them. Gaming sits above them on purpose.
- The Colemak layer sends Colemak letters itself. The Mac must be on U.S. input while it's on, or letters get remapped twice.
- `&kp LC(LEFT)` / `LC(RIGHT)` switch macOS desktops (Spaces). They don't jump words.
- The Kyria v1 and v2 share the same F-key layout. When one changes, ask whether to change the other.

## Testing on the Mac

- The Mac is set to use F1, F2, etc. as standard function keys, so F-keys reach apps, except F11: macOS still uses it for Show Desktop, which is its own shortcut under Keyboard Shortcuts → Mission Control. A key tester not showing F11 doesn't mean the keyboard is wrong.

## Building and flashing

- GitHub Actions builds with ZMK `main`. Local builds have been pinned to an older ZMK commit to match the installed Zephyr SDK, so the two can differ.
- If `zephyr/` is missing, restore it without moving ZMK: temporarily set `revision:` in `config/west.yml` to the commit `zmk/` is on, run `west update --narrow -o=--depth=1`, then put `west.yml` back. Don't use `--fetch-opt=--filter=tree:0`: a dropped connection leaves a checkout that fetches files one at a time.
- Build with `west build -p -s zmk/app -d build/<left|right> -b nice_nano_v2 -- -DSHIELD=kyria_rev2_<left|right> -DZMK_CONFIG=<repo>/config -DZephyr_DIR=<repo>/zephyr/share/zephyr-package/cmake`. Without `Zephyr_DIR`, CMake can't find Zephyr.
- Flash by copying `zmk.uf2` onto the `NICENANO` drive (double-tap reset). A copy error at the end is normal: the board reboots mid-copy. Both halves mount under the same name, so flash left first, then right.
- A script that waits for the drive can't tell which half mounted. Flash one half per request and say which half to reset each time.
- If double-tapping reset doesn't bring up the drive, keep waiting for it rather than asking for another try: it can take a minute or more to appear.
- If the right half stops working after a flash and pressing both resets at once doesn't help, flash the `settings_reset` shield to both halves, then the normal firmware. This also clears the Bluetooth pairing with the Mac.
