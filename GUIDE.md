# Keyboard guide

How to use this Corne (nice!nano v2, ZMK firmware). Everything here describes `config/corne.keymap`; the keyboard only behaves this way after that keymap is built and flashed (see [Updating the firmware](#updating-the-firmware)).

## The idea

The board has 42 keys and four layers. The base layer is for typing. Two thumb keys, **LWR** and **RSE**, switch layers while held:

| Hold          | Layer  | What it is for                            |
| ------------- | ------ | ----------------------------------------- |
| nothing       | Base   | Letters and modifiers                     |
| `LWR`         | Lower  | Numbers, arrows, window tiling, Bluetooth |
| `RSE`         | Raise  | Symbols                                   |
| `LWR` + `RSE` | Adjust | tmux pane control                         |

Release the thumb key and you are back on the base layer. A blank cell in the tables below means the key does the same as on the layer underneath.

## Base layer

```
| TAB  |  Q  |  W  |  E  |  R  |  T  |   |  Y  |  U  |  I  |  O  |  P  | BSPC |
| SHFT |  A  |  S  |  D  |  F  |  G  |   |  H  |  J  |  K  |  L  |  ;  |  '   |
| CTRL |  Z  |  X  |  C  |  V  |  B  |   |  N  |  M  |  ,  |  .  |  /  | ESC  |
                   | GUI | LWR | SPC |   | ENT | RSE | ALT |
```

- **Shift** is on the home row and **Ctrl** is below it, on the left edge.
- **GUI** is the Super/Windows key. **ALT** is the right Alt key.
- **ESC** is at the bottom right; **Backspace** is at the top right.

## Lower layer (hold `LWR`)

```
| TAB  |  1  |  2  |  3  |  4  |  5  |   |  6    |  7  |  8  |  9  |  0  | BSPC |
|      |     | W-L | W-T | W-B | W-R |   | LEFT  | DWN | UP  | RGT |     |      |
| CTRL | P_# | WTL | WBL | WTR | WBR |   | BTCLR | BT1 | BT2 | BT3 | BT4 |      |
                   | GUI |     | SPC |   | ENT   |     | ALT |
```

### Numbers and arrows

- **Numbers** `1`–`0` run along the top row.
- **Arrows** are on `H` `J` `K` `L`: left, down, up, right (the vim order).

### Window tiling

These move the focused window on the Linux desktop (Ubuntu's Tiling Assistant).

| `LWR` + key | Window goes to       | Sends            |
| ----------- | -------------------- | ---------------- |
| `S`         | Left half            | `Super+←`        |
| `D`         | Top half             | `Super+Numpad 8` |
| `F`         | Bottom half          | `Super+Numpad 2` |
| `G`         | Right half           | `Super+→`        |
| `X`         | Top-left quarter     | `Super+Numpad 7` |
| `C`         | Bottom-left quarter  | `Super+Numpad 1` |
| `V`         | Top-right quarter    | `Super+Numpad 9` |
| `B`         | Bottom-right quarter | `Super+Numpad 3` |

The top/bottom halves and the quarters use numpad shortcuts. If they do nothing, try turning Num Lock on, or rebind them in the Tiling Assistant settings and update the keymap to match.

### tmux pane numbers

`LWR` + `Z` sends `Ctrl+b` then `q`, which makes tmux show a number on every pane for a moment. Keep `LWR` held and press that number on the top row to jump to the pane. See `tmux.md` for the full list of tmux keys.

### Bluetooth

The keyboard remembers four hosts (computers, phones, tablets).

| `LWR` + key | Action                                   |
| ----------- | ---------------------------------------- |
| `M`         | Switch to profile 1                      |
| `,`         | Switch to profile 2                      |
| `.`         | Switch to profile 3                      |
| `/`         | Switch to profile 4                      |
| `N`         | Clear the pairing of the current profile |

To pair a new device: switch to an unused profile, then pick the keyboard in that device's Bluetooth settings. If a device refuses to reconnect, clear the profile with `LWR` + `N`, remove the keyboard from the device's Bluetooth list, and pair again.

## Raise layer (hold `RSE`)

```
| TAB  |  !  |  @  |  #  |  $  |  %  |   |  ^  |  &  |  *  |  (  |  )  | BSPC |
| SHFT |     |     |     |     |     |   |  -  |  =  |  [  |  ]  |  \  |  `   |
| CTRL |     |     |     |     |     |   |  _  |  +  |  {  |  }  |  |  |  ~   |
                   | GUI |     | SPC |   | ENT |     | ALT |
```

- The **top row** is the shifted number row: `!` is above `1`, `@` above `2`, and so on.
- The **right hand** has the remaining symbols. The bottom row is the shifted version of the row above it (`-` → `_`, `=` → `+`, `[` → `{`, `]` → `}`, `\` → `|`, `` ` `` → `~`).

## Adjust layer (hold `LWR` + `RSE`)

Every key on this layer sends the tmux prefix (`Ctrl+b`) and then one more key, so each is a complete tmux command in a single press.

```
|      |      |      |      |      | P_LR |   |      |      |      |      |     |      |
|      |      | RS_L | RS_U | RS_D | RS_R |   | P_LT | P_DN | P_UP | P_RT |     | P_TB |
|      | P_ZM | P_KL |      |      |      |   |      |      |      |      |     |      |
```

| `LWR` + `RSE` + key | tmux action                        | Sends after the prefix |
| ------------------- | ---------------------------------- | ---------------------- |
| `T`                 | Split left/right                   | `%`                    |
| `'`                 | Split top/bottom                   | `"`                    |
| `H`                 | Move to the pane on the left       | `←`                    |
| `J`                 | Move to the pane below             | `↓`                    |
| `K`                 | Move to the pane above             | `↑`                    |
| `L`                 | Move to the pane on the right      | `→`                    |
| `S`                 | Resize pane left by 1 cell         | `Ctrl+←`               |
| `D`                 | Resize pane up by 1 cell           | `Ctrl+↑`               |
| `F`                 | Resize pane down by 1 cell         | `Ctrl+↓`               |
| `G`                 | Resize pane right by 1 cell        | `Ctrl+→`               |
| `Z`                 | Zoom pane to full window, and back | `z`                    |
| `X`                 | Kill pane (tmux asks `y/n`)        | `x`                    |

These assume tmux's default prefix, `Ctrl+b`. If you change the prefix in `~/.tmux.conf`, change the `tmux` macro in the keymap too.

## Changing the keymap

All of this lives in `config/corne.keymap`.

- **Change a key:** find the layer's `bindings` block and replace the entry at that position. `&kp X` sends a key, `&trans` means "same as the layer below".
- **Add a tmux shortcut:** use `&tmux <key>` on any layer, for example `&tmux C` for "new window". To give it a name, add a `#define P_...` line at the top of the file next to the others.
- **Add another kind of macro:** define it in the `macros` block near the top of the file. The ZMK docs describe the syntax: <https://zmk.dev/docs/behaviors/macros>.

## Updating the firmware

1. Commit and push your changes. GitHub Actions builds the firmware automatically.
2. Open the finished run under the repository's **Actions** tab and download the firmware artifact. It contains one `.uf2` file per half (`corne_left` and `corne_right`) plus a `settings_reset` file.
3. Connect one half by USB and double-press its reset button. It appears as a USB drive.
4. Copy that half's `.uf2` file onto the drive. The half restarts by itself.
5. Repeat for the other half.

If the halves stop talking to each other after an update, flash the `settings_reset` file to both halves, then flash the normal firmware again.
