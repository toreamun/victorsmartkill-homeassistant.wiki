# The cloud "kill switch" in first-version (firmware 1.x) traps

The two hardware versions of the M1/M2 boards behave very differently when the
Victor cloud rotates its TLS certificate. The **first version (firmware 1.x,
e.g. 1.3.2)** can be permanently cut off from the cloud by a certificate change
alone — with no user error, and no known way for the owner to fix it from the
app. This page explains why.

## Why it happens

The first version does TLS in its network module, the Atmel/Microchip
**ATWINC1510**, not in the STM32 host MCU. The WINC validates the server's
certificate chain against a **trusted-root store that is flashed into the WINC
at manufacture**. That store is a fixed region in the module's own flash.

We have found no evidence that the trap firmware ever updates that store, but we
have not proven that it cannot. The module family does allow it: the host MCU can
[erase and write the WINC flash](https://github.com/arduino-libraries/WiFi101/blob/8e2b572575eb1021c91ede8dd4e6f31e803fe4e8/examples/FirmwareUpdater/FirmwareUpdater.ino#L108-L121),
including the [root certificate region](https://github.com/arduino-libraries/WiFi101/blob/8e2b572575eb1021c91ede8dd4e6f31e803fe4e8/src/spi_flash/include/spi_flash_map.h#L146-L147).
An update mechanism would therefore have been a firmware design choice. A trap
that has already lost its cloud connection could not receive such an update from
the cloud.

Microchip documents the resulting behaviour explicitly:

> "Before connecting to a TLS Server, the root certificate of the server must be
> installed on the ATWINC15x0. If this is not done, the TLS connection to the
> server is locally aborted by the WINC."
> — ATWINC15x0 TLS User's Guide, *Adding a Certificate to the WINC Trusted Root
> Certificate Store*

So when the cloud's certificate chain is rotated to a root (or cross-signed path)
that is **not** in the trap's factory root store, the WINC silently aborts every
TLS connection. The trap keeps waking, joining Wi-Fi and trying to report — but
every HTTPS attempt dies in the handshake. To the owner it looks like the trap
simply "went quiet".

Root expiries such as **DST Root CA X3** (Sept 2021) and **Baltimore CyberTrust
Root** (May 2025) can cut off devices built on this module. Whether a
specific root expiry is what severed any individual trap is hard to prove after
the fact.

## Why the second version is not affected

The **second version (firmware 2.x)** uses an Espressif **ESP8266EX** with Wi-Fi
built in. In the units observed it does **not** validate the server certificate
chain the way the WINC does, so a cloud certificate rotation does not lock it out
in the same way. (As a side effect, a second-version trap will happily talk to a
local HTTPS server presenting a self-signed certificate; a first-version trap
will not.)

## What this means after the cloud shuts down

Woodstream has announced the Victor cloud will shut down. For local-only use
(e.g. with this integration's local companion project):

- **Second-version traps (ESP8266)** can be pointed at a local server, because
  they do not reject a self-signed certificate.
- **First-version traps (ATWINC1510)** will reject a local server's certificate
  exactly as they reject any untrusted one. Capturing the trap's API token is
  **not** enough on its own — the trap will never complete TLS to the local
  server. To make a first-version trap report locally, your own CA must be added
  to the WINC trusted-root store. The method Microchip documents is its
  `root_certificate_downloader` tool (DER format), which needs a wired connection
  to the module. Custom host firmware that writes the store should also be
  possible, but has not been tested on these traps.

## Evidence (packet capture, Dec 2026)

A first-version trap (firmware 1.3.2) was pointed at a logging TLS server. In the
capture the trap:

- offered TLS 1.2 with RSA/DHE cipher suites and both AES-128 **GCM** and CBC
  (`009e 009c 0067 0033 003c 002f`), **no ECDHE**, and **no SNI**;
- accepted the server's chosen cipher, read the full certificate, and then closed
  the connection with a plain TCP FIN and **no TLS alert** — around 45 ms after
  receiving the certificate.

The server had selected cipher `009c` (AES-128-GCM) — one the trap itself
advertised — so a cipher/TLS-parameter mismatch is ruled out, and the behaviour matches the
Microchip-documented "locally aborted by the WINC" behaviour for an untrusted
root. The ATWINC default cipher set (RSA/DHE, optional ECC disabled) matches the
trap's ClientHello exactly.

## References

- ATWINC15x0 TLS User's Guide (Microchip)
- ATWINC1500 Wi-Fi Network Controller Software Design Guide (Atmel-42420)
- [Arduino WiFi101 library](https://github.com/arduino-libraries/WiFi101/tree/8e2b572575eb1021c91ede8dd4e6f31e803fe4e8) (host access to the WINC1500 flash, flash map)
- ATWINC15x0 Software Release Notes (TLS cipher suites, TLS 1.2 support)
