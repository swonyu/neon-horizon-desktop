# Neon Horizon · Mac Makeover

Use the Sakura Park wallpaper on its own, preview a dark desktop with a magenta accent, or sort the apps within your Dock groups. Each has its own setup and undo steps. The still wallpaper needs no extra software.

![Sakura park with cherry blossoms and a winding stone pathway](wallpaper/sakura-park.png)

[Setup guide](docs/SETUP.md) · [Animated wallpaper](#animated-wallpaper) · [Undo](#undo) · [Offline checks](#compatibility-and-checks)

## Use it

Keep the whole folder together. Double-click [Start.command](Start.command) and choose one option per run. Wallpaper preview and the manual guide work without Python. The other options need [Python 3](https://www.python.org/downloads/macos/).

| What you want | Preview | Apply | Undo |
| - | - | - | - |
| Sakura Park | 4 | [System Settings → Wallpaper](#default-wallpaper-sakura-park) | Pick the previous image |
| All 39 preferences | 1 | 2 | 3 |
| Personalized Dock layout | 6 | 7 | 8 |

**The full preset enables seven days of clipboard history and Option Hot Corners.** macOS decides which copied items it retains. Options 2 and 7 show the proposed changes and wait for you to type `yes`.

To try just Finder, open Terminal in the repository folder and run the preview as your normal user.

```sh
python3 makeover.py plan --groups finder
```

Look for **Show Finder path bar**. If the saved value is already true, the preview counts it as a match. Review all nine Finder settings before applying the group.

```sh
python3 makeover.py apply --groups finder --confirm
```

Without a group argument, [makeover.py](makeover.py) uses `appearance`, `dock`, `finder`, `desktop` and `calendar`. Combine groups with commas, as in `appearance,dock,finder`. The `all` selection adds `clipboard` and `corners`. See [every preference](preset.json) or choose **5** for the [manual guide](docs/SETUP.md). The preset leaves pinned apps, wallpaper and key repeat alone. It creates the screenshot folder when needed and leaves existing files in place.

## One Dock layout, your apps

The Dock preference group changes size and behavior. The separate [layout tool](dock.py) puts **Screen Sharing** immediately after Finder. It sorts each group by Spotlight use count and breaks ties by last-used date. Pins without counts keep their relative order after the measured apps. The tool reads no Screen Time data.

With no existing groups, the tool adds balanced gaps around roughly four apps per group, up to four groups. It removes duplicate paths and redundant gaps, preserves folder stacks and runs only on request. If it cannot find Screen Sharing, it stops without changing the layout.

```sh
python3 dock.py plan
python3 dock.py apply --confirm
```

Optional discovery can add up to three unpinned apps with positive usage counts from `/Applications` and `~/Applications`. Check the proposed additions before applying.

```sh
python3 dock.py plan --discover
python3 dock.py apply --discover --confirm
```

## Default wallpaper (Sakura Park)

Preview [the original 1558 × 1010 PNG](wallpaper/sakura-park.png). Save your current wallpaper choice, then select the file under **System Settings → Wallpaper → Add Photo → Choose File**. Use **Fill Screen** for proportional coverage. The crop depends on your display. The [generation prompts](wallpaper/sakura-park-prompt.txt) are included.

## Animated wallpaper

Open [wallpaper/index.html](wallpaper/index.html) locally to see the neon city at dusk. Rain hits the promenade, traffic crosses the bridges and boats move through the sunset's reflection. The scene uses a 1536 × 1024 painting and a 768 × 256 boat sprite. Both are embedded in the page. It runs offline without sound or tracking.

The page pauses when the browser reports it hidden. Reduce Motion keeps the scene still. Add `#calm` to the local address for one-third speed. Battery use is unmeasured. To stop animation on battery, use [Plash](https://sindresorhus.com/plash) and its deactivate-on-battery option.

Follow [the animation setup](docs/SETUP.md#optional-alternative-animated-neon-horizon) for Plash or its optional local host. Plash cannot animate the Lock Screen. Use [the matching still](wallpaper/still.png) there.

<details>
<summary>Rebuild the animated scene</summary>

Edit [the source files](wallpaper/build) and regenerate the HTML. The reference build uses Python 3.12 with Pillow and NumPy. You only need these packages to prepare the images.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install 'Pillow==12.3.0' 'numpy==2.3.5'
.venv/bin/python wallpaper/build/prepare_images.py && .venv/bin/python wallpaper/build/build.py
.venv/bin/python tests/build-selfcheck.py
```

[Image preparation](wallpaper/build/prepare_images.py) stages the encoded files before replacing them individually. The [builder](wallpaper/build/build.py) replaces the HTML after successful assembly. Encoder versions can change the compressed bytes. See the [design notes](docs/WALLPAPER.md) for cropping, image checks and rendering limits.

</details>

## Undo

If setup stops partway through, list the backups first. Both tools store backups outside the repository under `~/Library/Application Support/Neon Horizon Makeover`. Restore the latest relevant file first. Replace the quoted path with the exact path from the matching list.

```sh
python3 makeover.py backups
python3 makeover.py undo --backup "PATH_TO_PRESET_BACKUP.json"
```

The preset records each value before writing it. Undo restores only values that still match what that run applied. It removes keys that were originally absent and keeps later edits, backups and created folders.

```sh
python3 dock.py backups
python3 dock.py undo --backup "PATH_TO_DOCK_BACKUP.plist"
```

The Dock layout restores as a whole. If any tile changed, even through a macOS metadata update, undo leaves the current layout alone. Log out and back in when convenient to refresh the display. See [Setup](docs/SETUP.md#6-undo-and-verify) for manual settings, profiles, Plash and Hammerspoon.

## Compatibility and checks

The design targets Macs with an M5 Pro or a higher-tier or newer Pro, Max or Ultra chip. The native preset checks for macOS 26.1 through 27. Some keys are undocumented and compatibility across versions and hardware is unverified. The optional [two-second edge switch](docs/SETUP.md#5-optional-two-second-desktop-edge-switch) requires Hammerspoon and one attached display. Switching desktops with Accessibility permission still needs a live test.

Run these offline checks from the repository root without changing desktop preferences.

```sh
python3 tests/dock-selfcheck.py
python3 tests/build-selfcheck.py
```

Expect `OK` from the [mocked Dock tests](tests/dock-selfcheck.py). The [wallpaper checks](tests/build-selfcheck.py) compare the rebuilt HTML with the shipped page and report skipped image checks if Pillow or NumPy is missing.

For broader coverage, `python3 tests/check.py` uses a disposable preference domain on macOS and a temporary loopback port for the local host. Node.js enables the simulated browser checks. Use Lua 5.4 or 5.5 to test the optional controls against a simulated Hammerspoon host.

```sh
(cd tests && lua edge-selfcheck.lua && lua shortcuts-selfcheck.lua)
```

## License

The [MIT license](LICENSE) covers the code and included generated artwork. Both wallpapers were created with AI. The cyberpunk artwork was then composed into the animated scene. No third-party app binaries or Apple symbol images are distributed. The optional [icon generator](controls/folder-icons.swift) uses system symbols locally. Apple, Plash and Hammerspoon names identify their respective products. This project is independent.
