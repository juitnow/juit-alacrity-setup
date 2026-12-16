# Alacrity Barcode Scanner Configuration

A little web interface to configure Alacrity barcode scanners.

See it live [here](https://juitnow.github.io/juit-alacrity-setup/).

> **Note on firmware:** Command descriptions and extended `BA` subcommands include
> details documented for the `LW-6.01P` / `LW-6.00B` controller firmware (`CPU:LW-3311`).
> Support for specific layouts (`5F`–`6E`) and extended `BA` subcodes may vary on other
> Alacrity-compatible firmware builds.

#### All Commands

* `%%SpecCode00`: **Not Working**: No feedback from the scanner
* `%%SpecCode01`: **Not Working**: No feedback from the scanner
* `%%SpecCode02`: **Not Working**: No feedback from the scanner
* `%%SpecCode03`: **Not Working**: No feedback from the scanner
* `%%SpecCode04`: **Not Working**: No feedback from the scanner
* `%%SpecCode05`: **Not Working**: No feedback from the scanner
* `%%SpecCode06`: **Not Working**: No feedback from the scanner
* `%%SpecCode07`: **Not Working**: No feedback from the scanner
* `%%SpecCode08`: **Not Working**: No feedback from the scanner
* `%%SpecCode09`: **Not Working**: No feedback from the scanner
* `%%SpecCode0A`: **Not Working**: No feedback from the scanner
* `%%SpecCode0B`: **Not Working**: No feedback from the scanner
* `%%SpecCode0C`: **Not Working**: No feedback from the scanner
* `%%SpecCode0D`: **Not Working**: No feedback from the scanner
* `%%SpecCode0E`: **Not Working**: No feedback from the scanner
* `%%SpecCode0F`: **Not Working**: No feedback from the scanner
* `%%SpecCode10`: Scanning Mode / Immediate Mode
* `%%SpecCode11`: Scanning Mode / Inventory Mode
* `%%SpecCode12`: Scanning Mode / Automatic (No-Loss) Mode
* `%%SpecCode13`: **Not Working**: No feedback from the scanner
* `%%SpecCode14`: **Not Working**: No feedback from the scanner
* `%%SpecCode15`: Scanner Status / Battery Level
* `%%SpecCode16`: Scanning Mode / Inventory Mode / Upload Scanned Barcodes
* `%%SpecCode17`: Scanning Mode / Inventory Mode / Count Scanned Barcodes
* `%%SpecCode18`: Scanning Mode / Inventory Mode / Delete Scanned Barcodes
* `%%SpecCode19`: **Not Working**: No feedback from the scanner
* `%%SpecCode1A`: iOS Keyboard / Toggle iOS Keyboard
* `%%SpecCode1B`: Scanner Status / Timestamp
* `%%SpecCode1C`: Sleep Timeout / Keepalive (Refresh Timer) *(commits config and refreshes inactivity timer)*
* `%%SpecCode1D`: **Not Working**: No feedback from the scanner
* `%%SpecCode1E`: **Not Working**: No feedback from the scanner
* `%%SpecCode1F`: **Not Working**: No feedback from the scanner
* `%%SpecCode20`: **Not Working**: No feedback from the scanner
* `%%SpecCode21`: **Not Working**: No feedback from the scanner
* `%%SpecCode22`: **Not Working**: No feedback from the scanner
* `%%SpecCode23`: **Not Working**: No feedback from the scanner
* `%%SpecCode24`: **Not Working**: No feedback from the scanner
* `%%SpecCode25`: **Not Working**: No feedback from the scanner
* `%%SpecCode26`: **Not Working**: No feedback from the scanner
* `%%SpecCode27`: **Not Working**: No feedback from the scanner
* `%%SpecCode28`: Haptics / Feedback Pattern: Scanner Head *(clears alternate feedback pattern; see notes)*
* `%%SpecCode29`: Haptics / Feedback Pattern: Master MCU *(sets alternate feedback pattern, default; see notes)*
* `%%SpecCode2A`: **Not Working**: No feedback from the scanner
* `%%SpecCode2B`: **Not Working**: No feedback from the scanner
* `%%SpecCode2C`: **Not Working**: No feedback from the scanner
* `%%SpecCode2D`: **Not Working**: No feedback from the scanner
* `%%SpecCode2E`: **Not Working**: No feedback from the scanner
* `%%SpecCode2F`: **Not Working**: No feedback from the scanner
* `%%SpecCode30`: Sleep Timeout / 30 seconds
* `%%SpecCode31`: Sleep Timeout / 1 minute
* `%%SpecCode32`: Sleep Timeout / 2 minutes
* `%%SpecCode33`: Sleep Timeout / 5 minutes
* `%%SpecCode34`: Sleep Timeout / 10 minutes
* `%%SpecCode35`: Sleep Timeout / 30 minutes
* `%%SpecCode36`: Sleep Timeout / Turn off sleep timeout
* `%%SpecCode37`: **Not Working**: No feedback from the scanner
* `%%SpecCode38`: Sleep Timeout / Initiate sleep NOW
* `%%SpecCode39`: Scanner Status / Version Info
* `%%SpecCode3901`: Scanner Status / Version Info / With Burn Timestamp
* `%%SpecCode3902`: Scanner Status / Version Info / With Production Info
* `%%SpecCode39035A`: Scanner Status / Version Info / With CPU Identifier
* `%%SpecCode3904AA`: Scanner Status / Version Info / With Internal Flash Size
* `%%SpecCode3A`: **Not Working**: No feedback from the scanner
* `%%SpecCode3B`: **Not Working**: No feedback from the scanner
* `%%SpecCode3C`: **Not Working**: No feedback from the scanner
* `%%SpecCode3D`: **Not Working**: No feedback from the scanner
* `%%SpecCode3E`: **Not Working**: No feedback from the scanner
* `%%SpecCode3F`: **Not Working**: No feedback from the scanner
* `%%SpecCode40`: Keyboard Emulation / English (US)
* `%%SpecCode41`: Keyboard Emulation / German
* `%%SpecCode42`: Keyboard Emulation / French
* `%%SpecCode43`: Keyboard Emulation / Spanish
* `%%SpecCode44`: Keyboard Emulation / Italian
* `%%SpecCode45`: Keyboard Emulation / Japanese
* `%%SpecCode46`: Keyboard Emulation / International Universal
* `%%SpecCode47`: Keyboard Emulation / Belgian
* `%%SpecCode48`: Keyboard Emulation / Portuguese (Portugal)
* `%%SpecCode49`: Keyboard Emulation / English (UK)
* `%%SpecCode4A`: Keyboard Emulation / German (iOS)
* `%%SpecCode4B`: Keyboard Emulation / Portuguese (Brazil)
* `%%SpecCode4C`: Keyboard Emulation / Russian
* `%%SpecCode4D`: Keyboard Emulation / Czech
* `%%SpecCode4E`: Keyboard Emulation / Italian (142 layout)
* `%%SpecCode4F`: Keyboard Emulation / Turkish (Q layout)
* `%%SpecCode50`: Keyboard Emulation / Turkish (F layout)
* `%%SpecCode51`: Keyboard Emulation / Swedish / Finnish
* `%%SpecCode52`: Keyboard Emulation / Spanish (Mexico)
* `%%SpecCode53`: Keyboard Emulation / Danish
* `%%SpecCode54`: Keyboard Emulation / Norwegian
* `%%SpecCode55`: Keyboard Emulation / Croatian / Serbian
* `%%SpecCode56`: Keyboard Emulation / German (Switzerland)
* `%%SpecCode57`: Keyboard Emulation / French (Switzerland)
* `%%SpecCode58`: Keyboard Emulation / Dutch
* `%%SpecCode59`: Keyboard Emulation / Hungarian
* `%%SpecCode5A`: Keyboard Emulation / Polish
* `%%SpecCode5B`: Keyboard Emulation / French (Canada)
* `%%SpecCode5C`: Keyboard Emulation / Spanish (Argentina and Latin America)
* `%%SpecCode5D`: Keyboard Emulation / Slovak
* `%%SpecCode5E`: Keyboard Emulation / Thai
* `%%SpecCode5F`: **Unknown** *(Keyboard layout index 31 on `LW-6.01P`; language undocumented)*
* `%%SpecCode60`: **Firmware-Dependent**: Keyboard layout index 32 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode61`: **Firmware-Dependent**: Keyboard layout index 33 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode62`: **Firmware-Dependent**: Keyboard layout index 34 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode63`: **Firmware-Dependent**: Keyboard layout index 35 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode64`: **Firmware-Dependent**: Keyboard layout index 36 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode65`: **Firmware-Dependent**: Keyboard layout index 37 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode66`: **Firmware-Dependent**: Keyboard layout index 38 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode67`: **Firmware-Dependent**: Keyboard layout index 39 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode68`: **Firmware-Dependent**: Keyboard layout index 40 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode69`: **Firmware-Dependent**: Keyboard layout index 41 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode6A`: **Firmware-Dependent**: Keyboard layout index 42 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode6B`: **Firmware-Dependent**: Keyboard layout index 43 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode6C`: **Firmware-Dependent**: Keyboard layout index 44 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode6D`: **Firmware-Dependent**: Keyboard layout index 45 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode6E`: **Firmware-Dependent**: Keyboard layout index 46 on `LW-6.01P` *(language undocumented; no feedback on originally tested scanner)*
* `%%SpecCode6F`: **Not Working**: No feedback from the scanner
* `%%SpecCode70`: **Not Working**: No feedback from the scanner
* `%%SpecCode71`: **Not Working**: No feedback from the scanner
* `%%SpecCode72`: **Not Working**: No feedback from the scanner
* `%%SpecCode73`: **Not Working**: No feedback from the scanner
* `%%SpecCode74`: **Not Working**: No feedback from the scanner
* `%%SpecCode75`: **Not Working**: No feedback from the scanner
* `%%SpecCode76`: Haptics / Vibration OFF
* `%%SpecCode77`: Haptics / Vibration ON
* `%%SpecCode78`: Connection / Pairing / Disable Button Pairing
* `%%SpecCode79`: Connection / Pairing / Enable Button Pairing
* `%%SpecCode7A`: iOS Keyboard / Disable Double-Press Toggle
* `%%SpecCode7B`: iOS Keyboard / Enable Double-Press Toggle
* `%%SpecCode7C`: Haptics / Tone LOW (2 kHz)
* `%%SpecCode7D`: Haptics / Tone HIGH (2.7 kHz)
* `%%SpecCode7E`: **Not Working**: No feedback from the scanner
* `%%SpecCode7F`: **Not Working**: No feedback from the scanner
* `%%SpecCode80`: Connection / 2.4 GHz Radio Power / Preset 0 (`RF_SETUP` `0xE9`)
* `%%SpecCode81`: Connection / 2.4 GHz Radio Power / Preset 1 (-1 dBm, `RF_SETUP` `0xEA`)
* `%%SpecCode82`: Connection / 2.4 GHz Radio Power / Preset 2 (`RF_SETUP` `0xCB`)
* `%%SpecCode83`: Connection / 2.4 GHz Radio Power / Preset 3 (+4 dBm, `RF_SETUP` `0xD4`)
* `%%SpecCode84`: Connection / 2.4 GHz Radio Power / Preset 4 (+5 dBm, `RF_SETUP` `0xEC`)
* `%%SpecCode85`: Connection / 2.4 GHz Radio Power / Preset 5 (+9 dBm, `RF_SETUP` `0xD5`)
* `%%SpecCode86`: Connection / 2.4 GHz Radio Power / Preset 6 (Default, `RF_SETUP` `0xE6`)
* `%%SpecCode87`: Connection / 2.4 GHz Radio Power / Preset 7 (+11 dBm, `RF_SETUP` `0xE7`)
* `%%SpecCode88YYYYMMDDhhmmss`: Scanner Status / Timestamp / Set Timestamp *(14 decimal digits, year `2000`–`2100`; bare `%%SpecCode88` has no effect)*
* `%%SpecCode89`: **Not Working**: No feedback from the scanner
* `%%SpecCode8A`: **Not Working**: No feedback from the scanner
* `%%SpecCode8B`: **Not Working**: No feedback from the scanner
* `%%SpecCode8C`: **Not Working**: No feedback from the scanner
* `%%SpecCode8D`: **Not Working**: No feedback from the scanner
* `%%SpecCode8E`: **Not Working**: No feedback from the scanner
* `%%SpecCode8F`: **Not Working**: No feedback from the scanner
* `%%SpecCode90`: **Not Working**: No feedback from the scanner
* `%%SpecCode91`: **Not Working**: No feedback from the scanner
* `%%SpecCode92`: Save Settings *(saves user defaults and reloads them)*
* `%%SpecCode93`: Reset Scanner
* `%%SpecCode94`: Haptics / Sound OFF
* `%%SpecCode95`: Haptics / Sound LOW
* `%%SpecCode96`: Haptics / Sound MID
* `%%SpecCode97`: Haptics / Sound ON
* `%%SpecCode98`: **Not Working**: No feedback from the scanner
* `%%SpecCode99`: Connection / Pairing / Start Pairing
* `%%SpecCode9A`: Prefix and Suffix Settings / Set Prefix
* `%%SpecCode9B`: Prefix and Suffix Settings / Set Suffix
* `%%SpecCode9C`: Barcode Termination / Add CR
* `%%SpecCode9D`: Barcode Termination / Add LF
* `%%SpecCode9E`: Barcode Termination / Add CR+LF
* `%%SpecCode9F`: Barcode Termination / No Termination
* `%%SpecCodeA0`: Prefix and Suffix Settings / Strip Characters / Strip prefix
* `%%SpecCodeA1`: Prefix and Suffix Settings / Strip Characters / Strip suffix
* `%%SpecCodeA2`: Barcode Termination / Add HT
* `%%SpecCodeA3`: Case Conversion / All lowercase
* `%%SpecCodeA4`: Case Conversion / All uppercase
* `%%SpecCodeA5`: Case Conversion / No case conversion
* `%%SpecCodeA6`: Case Conversion / Case swap
* `%%SpecCodeA7`: Connection / Dongle / Virtual BT + USB Serial (Aux Status)
* `%%SpecCodeA8`: Connection / Dongle Keyboard
* `%%SpecCodeA9`: Connection / Virtual Bluetooth
* `%%SpecCodeAA`: Connection / Bluetooth HID *(without starting pairing; optional arg `00`–`02`)*
* `%%SpecCodeAA01`: Connection / Bluetooth BLE HID
* `%%SpecCodeAB`: Connection / Bluetooth SPP
* `%%SpecCodeAC`: Connection / Bluetooth BLE
* `%%SpecCodeAD`: Connection / Bluetooth SPP (Android Input)
* `%%SpecCodeAE`: Connection / USB Virtual COM (Serial) *(CH34x-compatible `1A86:7523`, 9600 8N1)*
* `%%SpecCodeAF`: Connection / Virtual Bluetooth + USB Serial (COM)
* `%%SpecCodeB0`: Communication Speed / Fast *(pacing value 0)*
* `%%SpecCodeB1`: Communication Speed / Medium *(pacing value 10)*
* `%%SpecCodeB2`: Communication Speed / Slower *(pacing value 30)*
* `%%SpecCodeB3`: Communication Speed / Slowest *(pacing value 100)*
* `%%SpecCodeB4`: Keyboard Emulation / Character Encoding / UTF / Unicode Mode *(see notes)*
* `%%SpecCodeB5`: Keyboard Emulation / Character Encoding / GBK / Code Page Mode *(default; see notes)*
* `%%SpecCodeB6`: **Not Working**: No feedback from the scanner
* `%%SpecCodeB7`: **Not Working**: No feedback from the scanner
* `%%SpecCodeB8`: **Not Working**: No feedback from the scanner
* `%%SpecCodeB9`: **Not Working**: No feedback from the scanner
* `%%SpecCodeBA0000`: Prefix and Suffix Settings / Special Characters / Character Set 0
* `%%SpecCodeBA0001`: Prefix and Suffix Settings / Special Characters / Character Set 1
* `%%SpecCodeBA0002`: Prefix and Suffix Settings / Special Characters / Character Set 2
* `%%SpecCodeBA0003`: Prefix and Suffix Settings / Special Characters / Character Set 3
* `%%SpecCodeBA0004`: Prefix and Suffix Settings / Special Characters / Character Set 4
* `%%SpecCodeBA<subaddr><args>`: Extended Command Family *(bare `%%SpecCodeBA` has no effect; see table below)*
* `%%SpecCodeBB`: **Not Working**: No feedback from the scanner
* `%%SpecCodeBC`: **Not Working**: No feedback from the scanner
* `%%SpecCodeBD`: **Not Working**: No feedback from the scanner
* `%%SpecCodeBE`: **Not Working**: No feedback from the scanner
* `%%SpecCodeBF`: **Not Working**: No feedback from the scanner
* `%%SpecCodeC0`: Prefix and Suffix Settings / Timestamp / Disable timestamps
* `%%SpecCodeC1`: Prefix and Suffix Settings / Timestamp / Timestamp prefix
* `%%SpecCodeC2`: Prefix and Suffix Settings / Timestamp / Timestamp suffix
* `%%SpecCodeC3`: **Not Working**: No feedback from the scanner
* `%%SpecCodeC4`: **Not Working**: No feedback from the scanner
* `%%SpecCodeC5`: **Not Working**: No feedback from the scanner
* `%%SpecCodeC6`: **Not Working**: No feedback from the scanner
* `%%SpecCodeC7`: **Not Working**: No feedback from the scanner
* `%%SpecCodeC8`: **Not Working**: No feedback from the scanner
* `%%SpecCodeC9`: **Not Working**: No feedback from the scanner
* `%%SpecCodeCA`: **Not Working**: No feedback from the scanner
* `%%SpecCodeCB`: **Not Working**: No feedback from the scanner
* `%%SpecCodeCC`: **Not Working**: No feedback from the scanner
* `%%SpecCodeCD`: **Not Working**: No feedback from the scanner
* `%%SpecCodeCE`: **Not Working**: No feedback from the scanner
* `%%SpecCodeCF`: **Not Working**: No feedback from the scanner
* `%%SpecCodeD0`: **Not Working**: No feedback from the scanner
* `%%SpecCodeD1`: **Not Working**: No feedback from the scanner
* `%%SpecCodeD2`: **Not Working**: No feedback from the scanner
* `%%SpecCodeD3`: **Not Working**: No feedback from the scanner
* `%%SpecCodeD4`: **Not Working**: No feedback from the scanner
* `%%SpecCodeD5`: **Not Working**: No feedback from the scanner
* `%%SpecCodeD6`: **Not Working**: No feedback from the scanner
* `%%SpecCodeD7`: **Not Working**: No feedback from the scanner
* `%%SpecCodeD8`: **Not Working**: No feedback from the scanner
* `%%SpecCodeD9`: **Not Working**: No feedback from the scanner
* `%%SpecCodeDA`: **Not Working**: No feedback from the scanner
* `%%SpecCodeDB`: **Not Working**: No feedback from the scanner
* `%%SpecCodeDC`: **Not Working**: No feedback from the scanner
* `%%SpecCodeDD`: **Not Working**: No feedback from the scanner
* `%%SpecCodeDE`: **Not Working**: No feedback from the scanner
* `%%SpecCodeDF`: **Not Working**: No feedback from the scanner
* `%%SpecCodeE0`: **Not Working**: No feedback from the scanner
* `%%SpecCodeE1`: **Not Working**: No feedback from the scanner
* `%%SpecCodeE2`: **Not Working**: No feedback from the scanner
* `%%SpecCodeE3`: **Not Working**: No feedback from the scanner
* `%%SpecCodeE4`: **Not Working**: No feedback from the scanner
* `%%SpecCodeE5`: **Not Working**: No feedback from the scanner
* `%%SpecCodeE6`: **Not Working**: No feedback from the scanner
* `%%SpecCodeE7`: **Not Working**: No feedback from the scanner
* `%%SpecCodeE8`: **Not Working**: No feedback from the scanner
* `%%SpecCodeE9`: **Not Working**: No feedback from the scanner
* `%%SpecCodeEA`: Connection / Bluetooth HID (Quick Pair) *(enters pairing mode and switches to Immediate Mode)*
* `%%SpecCodeEB`: **Not Working**: No feedback from the scanner
* `%%SpecCodeEC`: Device Name
* `%%SpecCodeED`: Scanner Status / Bluetooth Name
* `%%SpecCodeEE`: GS/FNC1 Character / Strip GS character
* `%%SpecCodeEF`: GS/FNC1 Character / Convert GS character
* `%%SpecCodeF0`: **Not Working**: No feedback from the scanner
* `%%SpecCodeF1`: **Not Working**: No feedback from the scanner
* `%%SpecCodeF2`: **Not Working**: No feedback from the scanner
* `%%SpecCodeF3`: **Not Working**: No feedback from the scanner
* `%%SpecCodeF4`: **Not Working**: No feedback from the scanner
* `%%SpecCodeF5`: **Not Working**: No feedback from the scanner
* `%%SpecCodeF6`: **Not Working**: No feedback from the scanner
* `%%SpecCodeF7`: **Not Working**: No feedback from the scanner
* `%%SpecCodeF8`: **Unknown** *(clears unresolved persistent `configuration_flags` bit 16 on `LW-6.01P`)*
* `%%SpecCodeF9`: **Unknown** *(sets unresolved persistent `configuration_flags` bit 16 on `LW-6.01P`)*
* `%%SpecCodeFA`: **Unknown** *(writes `0` to unresolved config byte at offset `0x68` on `LW-6.01P`)*
* `%%SpecCodeFB`: **Unknown** *(writes `1` to unresolved config byte at offset `0x68` on `LW-6.01P`)*
* `%%SpecCodeFC`: **Not Working**: No feedback from the scanner
* `%%SpecCodeFD`: Save Settings / Exit Config Session (`%%ExitSet`) *(sets config session flag on `LW-6.01P`)*
* `%%SpecCodeFE`: Save Settings / Enter Config Session (`%%EnterSet`) *(clears config session flag and saves modified config on `LW-6.01P`)*
* `%%SpecCodeFF`: **Not Working**: No feedback from the scanner

#### Extended `BA` Commands (`LW-6.01P`)

Syntax notes:
* Commands can be chained with `|` (for example, `%%SpecCodeBA3E0202F9|92`).
* `%%EnterSet` maps to `%%SpecCodeFE` and `%%ExitSet` maps to `%%SpecCodeFD`.
* In 2.4 GHz dongle mode while disconnected, `LW-6.01P` rejects SpecCodes.

| Syntax | Description |
| :--- | :--- |
| `%%SpecCodeBA00<mm>` | Control-character map (`00`–`04`). Map `00` binds custom key slots 1–4 to `0x04`–`0x07`. |
| `%%SpecCodeBA05<aaaaaaaa>` | Set 4-byte 2.4 GHz dongle link address (recalculates checksum, switches to dongle mode, resets radio). |
| `%%SpecCodeBA06<ss><vv>` | **Caution:** 2.4 GHz radio test & channel control (`0000` exit, `0001`/`0002` test submode, `0100`/`0101` channel sweep, `02<ch>` channel `00`–`50`). |
| `%%SpecCodeBA08<ss>` | Query radio/BT IDs: `00` dongle link address (4 B), `01` BT advertising/control ID (4 B), `02` base radio address (6 B), `03` base radio address with last byte `+ 1` (6 B). |
| `%%SpecCodeBA0D<mm><uu>` | Inject a single HID keystroke: modifier `mm` + HID usage `uu` (`FF` rejected; e.g., `BA0D0068` = `F13`). |
| `%%SpecCodeBA0EAA` | **Warning:** Reboot to bootloader (`LW-6.00B`; magic `AA` required). Auto-reboots to application after 61 s of inactivity if the app header is valid. |
| `%%SpecCodeBA11<ss>` | Arm custom key slot (`01`–`04`); consumes two follow-up barcodes: `%%MM` (modifier `00`–`07`) and `%%KK` (HID usage). |
| `%%SpecCodeBA13<xx>AA55` | **Warning:** Service / OTA transport switch. `00` restores backed-up transport and **erases inventory**; `01` switches to BT SPP and **clears inventory**; `02` switches to BT BLE OTA staging mode. |
| `%%SpecCodeBA14<xx>` | Russian Cyrillic code page for layout `%%SpecCode4C`: `00` = CP1251, `01` = KOI8-R. |
| `%%SpecCodeBA16<mm><12-hex>` | Direct BT peer pairing (requires no active USB session): `00` = BT HID, `01` = BT SPP, plus 6-byte peer address. |
| `%%SpecCodeBA18<hh><ll>` | Custom 16-bit sleep timeout (`00FF` rejected). |
| `%%SpecCodeBA1A<xx>` | Custom wireless pacing gate: `00` = disable, `01` = enable. |
| `%%SpecCodeBA1B<vv>` | Custom inter-character pacing value `00`–`7F` (`0`–`127` decimal). |
| `%%SpecCodeBA1C<xx>` | Trigger scan mode: `00` = hold-to-scan, `01` = timed scan after release. |
| `%%SpecCodeBA1D<vv>` | Optional trailing dongle status byte `00`–`60` (enabled by `%%SpecCodeA7`, cleared by `%%SpecCodeAE`). |
| `%%SpecCodeBA1E<len><hex...>` | **Warning:** Raw internal UART pass-through to the optical decoder (`len` = `01`–`10`, 1–16 bytes). |
| `%%SpecCodeBA1F<xx>` | Suppress USB session: `00` = normal, `01` = permit wireless output and pairing while cabled. |
| `%%SpecCodeBA2500<vv>` | Timed scan duration `00`–`FF` (ticks = `floor(vv * 50 / 8)`). |
| `%%SpecCodeBA26<xx>` | Unresolved persistent flag (`configuration_flags` bit 23): `00` = clear, `01` = set. |
| `%%SpecCodeBA2E<vv>` | BT keyboard report RSSI/quality cutoff `00`–`FF` (`00` defaults to `86`). |
| `%%SpecCodeBA2F<xx>` | Linux Unicode entry (`Ctrl+Shift+U` + 4 hex digits + `Enter`): `00` = disable, `01` = enable. |
| `%%SpecCodeBA30<xx>` | Suppress sleep feedback pattern: `00` = play feedback, `01` = skip feedback and wait. |
| `%%SpecCodeBA31` | Enable GS conversion with replacement byte `0xFF` (`<GS>`). |
| `%%SpecCodeBA3B<xx>` | Prefer alternate BLE HID (`AB Shutter3` profile) for `AA`/`EA`/long-press pairing: `00` = disable, `01` = enable. |
| `%%SpecCodeBA3E<sel><len><data>` | Direct formatting/slot setter (`len` is hex-char count up to `0x40`, except `05` where it is byte count up to `0x10`): `00` prefix, `01` suffix, `02` GS replacement (`len=02`; `00`=discard, `1D`=literal, `FC`=`#`, `FD`=`{}`, `FE`=`[]`, `FF`=`<GS>`), `03` leading strip (`len=02`), `04` trailing strip (`len=02`), `05` literal ASCII device name (<=16 B), `06` custom key slot (`len=06`: `<slot 01-04><mod><usage>`). |
| `%%SpecCodeBA42<xx>` | Escape-prefixed 4-nibble entry: `00` = disable, `01` = enable (clears `BA2F` Linux Unicode). |
| `%%SpecCodeBA44<ss><dddddddd>` | **Caution:** Temporary BLE advertising of 4 hex bytes (`ss` = `00` restores previous transport when active; `00`–`04` when USB session is clear). |
| `%%SpecCodeBA50<xx>` | Bluetooth name mode suffix: `00` = include (`HID`/`spp`/`BLE`/`HG`), `01` = omit. |
| `%%SpecCodeBA52<ss>` | **Warning:** Reset radio records / clear BT peer: `00` dongle link address, `01`/`02` BT advertising/control record, `03` clear BT HID peer, `04` clear BT general peer. |

#### Notes: communication modes

* `%%SpecCodeA7`: Enables the optional trailing dongle status byte (`BA1D`) and
  USB Virtual COM (`1A86:7523`), switches to Dongle / Virtual Bluetooth, and restarts USB.
* `%%SpecCodeA9`: Selects Virtual Bluetooth mode (framed packet transport) with
  USB Virtual COM disabled.
* `%%SpecCodeAA` (optional `00`–`02`): Selects Bluetooth HID (`01` or `BA3B01`
  selects alternate BLE HID) without entering pairing mode or switching to Immediate Mode
  (unlike `%%SpecCodeEA`, which is Quick Pair).
* `%%SpecCodeAD`: Selects Bluetooth SPP with the Android input option enabled.
* `%%SpecCodeAE`: Enables USB Virtual COM (`1A86:7523`, 9600 8N1) with the dongle
  auxiliary status byte disabled, and restarts USB.
* `%%SpecCodeAF`: Selects Virtual Bluetooth mode with USB Virtual COM enabled,
  and restarts USB.

#### Notes: feedback pattern (`28` / `29`)

* `%%SpecCode28`: Clears `CFG_ALTERNATE_FEEDBACK_PATTERN` (scanner head feedback
  instead of master MCU tone). On tested units this disables the sound *only* when
  scanning normal barcodes (settings barcodes remain unchanged). Altering the volume
  doesn't restore the sound, only `%%SpecCode29` does.
* `%%SpecCode29`: Sets `CFG_ALTERNATE_FEEDBACK_PATTERN` (master MCU tone; factory
  default), restoring normal barcode sound after `%%SpecCode28`.

#### Notes: non-ASCII character conversion

* `%%SpecCodeB4`: Selects the UTF / Unicode conversion path (`CFG_UTF_ENCODING_SELECT = 1`).
* `%%SpecCodeB5`: Selects the GBK / code page conversion path (`CFG_UTF_ENCODING_SELECT = 0`,
  factory default).

Here is some anecdotal evidence on barcode processing using the US keyboard
(`%%SpecCode40`) and International keyboard (`%%SpecCode46`), in conjunction
with the "UTF mode" vs "Plain mode" above:

* `%%SpecCode46` (INTL keyboard) and `%%SpecCodeB4` (UTF mode)
  * The string "FOÖBÄR" becomes `ALT{70}` `ALT{79}` `ALT{1410}` `ALT{274}`
* `%%SpecCode46` (INTL keyboard) and `%%SpecCodeB5` (PLAIN mode)
  * The string "FOÖBÄR" becomes `ALT{70}` `ALT{79}` `ALT{0214}` `ALT{66}` `ALT{0196}` `ALT{82}`"
  * This is the correct string, entered via keyboard each character as alternate
* `%%SpecCode40` (US keyboard) and `%%SpecCodeB4` (UTF mode)
  * The string "FOÖBÄR" becomes `F` `O` `ALT{1410}` `ALT{274}`
* `%%SpecCode40` (US keyboard) and `%%SpecCodeB5` (PLAIN mode)
  * The string "FOÖBÄR" becomes `F` `O` `ALT{54850}` `ALT{50258}`

Here `ALT{xxxx}` means

1) Left Alt goes down
2) Digits are entered as keypad characters, one by one
3) Left Alt goes up

In other words, if you need to *reliably* read non-ASCII characters, your best
bet is to go with the *International Keyboard* in *PLAIN mode*.
