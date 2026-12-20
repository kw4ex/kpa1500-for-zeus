# Changelog: Elecraft KPA1500 for Zeus

Versions of the KPA1500 feature (`com.kw4ex.zeus.kpa1500`). Newest first.
No warranty; use at your own risk (see the README).

## 1.5.0
- The top line no longer wraps when the TX or AMP KEYED tags appear, so the display does not move.
- **Software key** (new, **on by default**): with amp firmware **3.07 or newer** the panel keys the amp over the network while the radio transmits (`^TX30`, renewed every 10 s, `^RX` when the radio stops, at disconnect, when switched off and at exit; `^TQ` is read back and the command sent again if the amp does not report keyed). The amp lets go by itself after 30 s if Zeus stops talking. It is held off only while Standby-on-Tune has the amp in STANDBY for a TUNE (with Standby-on-Tune off, a TUNE keys the amp like any transmission) and is never keyed by the amp's own power reading. The KEY IN cable keeps working. With older firmware (for example 3.06) nothing is sent and nothing is shown. The top line shows **AMP KEYED · NET / CABLE / CABLE+NET** when the amp itself reports that it is keyed (^TQ, firmware 3.07+), whatever keys it. Switch it off in Settings under "Key the amplifier over the network". Same behaviour as the software key in the KPA1500 SDR Bridge.

## 1.4.4
- Buttons to open the browser page: **Open the panel in my web browser** and **Open the help in my web browser**, in Settings (under Browser page) and in the Help. The help page links back to the panel. (The Help's old "Open as a web page" button is replaced.)

## 1.4.3
- Help: "Open in my web browser" now opens your default browser straight to the help page (served by the add-on's browser page), instead of failing inside Zeus. It needs the Browser page turned on (the default).

## 1.4.2
- Documentation: the in-panel Help, the browser help page, the PDF guide, the READMEs and this changelog now cover FlexRadio support, the small view, the browser page and network access. No behaviour change.

## 1.4.1
- The browser page's password is optional. *Ask for a password* is ticked by default; unticking it lets anyone on the network use the page (the settings warn about this).

## 1.4.0
- Other computers, tablets and phones can use the browser page (Settings → Browser page → *Allow other computers…*; off by default). Password sign-in, 12-hour session, lock-out after five wrong passwords, password stored only as a salted hash.

## 1.3.1
- The browser page fills the window; favicon route.

## 1.3.0
- New: browser page at `http://127.0.0.1:8081/` (this computer only) showing the same panel, plus a full help page at `/help`. Settings: on/off and port.

## 1.2.3
- Lit buttons keep readable text when the mouse hovers over them.

## 1.2.2
- FlexRadio: the receive level and the No-antenna check work when TCI is on (use the Flex TCI port, normally 40002).

## 1.2.1
- Number boxes in Settings accept typing only (no mouse-wheel or arrow-key changes).
- Clearer radio picker wording; the stale "TCI says…, ignored" note is hidden in Flex mode.

## 1.2.0
- New: *My radio is* → *A FlexRadio* reads a FlexRadio directly (frequency, mode, transmit/tune), following the Flex Zeus is connected to, with a picker when several FlexRadios are on the network. Fixes the amp not following the VFO on Zeus Link Flex.

## 1.1.13
- Fixed: a stale stored radio frequency no longer overrides Zeus's change events.

## 1.1.11 – 1.1.12
- New: built-in plain-language Help page; small two-line view (⇕), remembered per panel, with selectable items.
- Fixes to following the radio on Zeus builds that give plugins a stale frequency; a constant receive level no longer causes a false "No antenna?" warning.

## 1.1.10 and earlier
- The original feature: telemetry, controls, amp follows the VFO, Standby on Tune, "No antenna?" check, Wake-on-LAN, discovery, USB serial, with a no-warranty notice.
