## Index

1. [About](#about)
2. [Core AT Commands](#core-at-commands)
3. [AT& extended commands](#at-extended-commands)
4. [AT+ commands](#at-commands)
5. [AT$ configuration variables](#at-configuration-variables)
6. [ATS registers](#ats-registers)

<br>

## About

This contains a full list of Hayes-style AT commands compatible with the PerryZi firmware. Note that, for the commands shown as using quotes, those quotes are optional.

<br>

## Core AT commands

| Command | Description |
|---|---|
| `AT` | Attention prefix. On its own, returns `OK`. Prefixes all commands below. |
| `ATA` | Answer / accept a waiting incoming connection. |
| `ATB<n>` | Set the serial baud rate. A comma-separated suffix may set the line format (data/parity/stop). |
| `ATC` | Connect: bring up wifi (and/or open the pending connection). |
| `ATD"host:port"`<br>`ATDT"host:port"` | Dial a remote host and enter online (stream) mode. The `T` in `ATDT` is optional. |
| `ATE<n>` | Echo:<br><br>`0` - off<br>`1` - on |
| `ATF<n>` | Serial flow-control type:<br><br>`0` - RTS/CTS<br>`1` - XON/XOFF, `2` - XON/XOFF auto-off<br>`3` - manual<br>`4` - disabled |
| `ATH` | Hang up: close all open connections. |
| `ATI<n>` | Information:<br><br>`0` / `1` / `5` - settings strings<br>`2` - IP<br>`3` - SSID<br>`4` - firmware version<br>`6` - MAC<br>`7` - date/time<br>`8` - build date<br>`9` - network details<br>`10` - last printer spec<br>`11` - free heap |
| `ATL` | Re-send the last packet on a connection. |
| `ATM` | Hayes compatibility (speaker control); no operation. |
| `ATN<n>` | Create or remove a TCP listener (server) port. |
| `ATO` | Return to online (stream) mode with the current connection, or dial a phonebook entry by number. |
| `ATP` | Phonebook: list, add or remove stored dialling entries. |
| `ATQ<n>` | Quiet mode:<br><br>`0` - enable result codes<br>`1` - suppress result codes |
| `ATR<n>` | Line-ending mode:<br><br>`0` - `CR`<br>`1` - `CRLF`<br>`2` - `LFCR`<br>`3` - `LF` |
| `ATRD` / `ATRT` | Display the current UTC date/time obtained via NTP from `uk.pool.ntp.org` in NIST time format:<br><br>`YY-MM-DD HH:MM:SS`<br><br>Implemented to maintain compatibility with `ST.COM` |
| `ATS<n>?` / `ATS<n>=<v>` | Read or write an S-register.<br>See the [ATS registers](#ats-registers) table below. |
| `ATT` | Transmit a data packet to the current connection (optional CRC). |
| `ATV<n>` | Result-code style:<br><br>`0` - numeric<br>`1` - verbose |
| `ATW` | WiFi: scan/list access points, or connect with:<br><br>`ATW"SSID,PASSWORD"` |
| `ATX<n>` | Result-code set:<br><br>`0` - short<br>`1` - long/extended |
| `ATY` | Hayes compatibility; no operation. |
| `ATZ` | Reset the modem and reload the last saved configuration. |

<br>

## AT& extended commands

| Command | Description |
|---|---|
| `AT&D<c>` | Append a character to the delimiter set. |
| `AT&F` | Factory reset. |
| `AT&F86` | Factory reset, and reformat the SPIFFS filesystem. |
| `AT&G` | Fetch/stream a web URL to the terminal. |
| `AT&K<n>` | Flow-control shortcut:<br><br>`0` / `1` / `2` - off<br>`3` / `6` - RTS/CTS<br>`4` / `5` - XON/XOFF. |
| `AT&L` | Reload configuration from flash. |
| `AT&M<c>` | Append a character to the "mask-out" set (bytes stripped from the stream). |
| `AT&N<n>` / `AT&N<n>=<v>` | Read or force a GPIO pin. |
| `AT&O<n>` | Start logging if no argument is provided.<br><br>Debug log control:<br><br>`0` - dump log<br>`86` / `87` - delete log<br>`88` - log and echo to UART |
| `AT&S<n>=<value>` | Set a string setting:<br><br>`40` - mDNS hostname<br>`41` - terminal type<br>`42` - busy message |
| `AT&T` | Show the current time.<br><br>Configure the timezone:<br><br> `AT&T<args>` |
| `AT&W` | Save the current configuration to flash. |
| `AT&Y...` | Define the escape/state-machine sequence. |

<br>

## AT+ commands

| Command | Description |
|---|---|
| `AT+CONFIG` | Enter the interactive configuration menu. |
| `AT+IRC` | Enter IRC chat mode. |
| `AT+PING"host"` | Ping a host to test connectivity/DNS. |
| `AT+PPP` | Enter PPP networking mode. |
| `AT+PRINT<mode>:<host>:<port>/<path>` | Print to a CUPS/IPP printer. Mode is `A`scii, or `R`aw. |
| `AT+SLIP` | Enter SLIP networking mode. |

<br>

## AT$ configuration variables

| Command | Description |
|---|---|
| `AT$MDNS=<value>` | Set the mDNS hostname. |
| `AT$PASS=<value>` | Set the wifi password. |
| `AT$SB=<value>` | Set the serial baud rate. |
| `AT$SSID=<value>` | Set the wifi SSID. |

<br>

## ATS registers

Read a register with `ATS<n>?` and set one with `ATS<n>=<v>`.

| Register | Meaning | Values |
|---|---|---|
| `0` | Auto-answer: number of rings before answering an incoming connection (`0` disables auto-answer). | `0` to `255` |
| `2` | Escape character used in the `+++` escape sequence. | `0` to `255` |
| `3` | Carriage-return character code. | `0` to `127` |
| `4` | Line-feed character code. | `0` to `127` |
| `5` | Backspace character code. | `0` to `32` |
| `40` | Streaming packet size, in bytes. | `≥ 1` |
| `41` | Auto-stream mode; enter stream mode automatically on answer/connect:<br><br>| `0` - off<br>`>0` - on |
| `42` | CRC-8 value used by the transmit command (`ATT`). | `0` to `255` |
| `43` | Temporary baud rate applied to the next dialled connection. | `baud rate`<br>`≤0` - clear |
| `44` | Inter-character serial output delay, in milliseconds. | `≥ 0` |
| `45` | Binary translation type for streaming. | `0` to `(BTYPE_INVALID−1)` |
| `46` | DCD line polarity mode. | `0` - normal<br>`1` - inverted<br>`2` -  always active<br>`3` - always inactive |
| `47` | GPIO pin assigned to DCD (output). | supported pin `0` to `MAX_PIN_NO` |
| `48` | CTS line polarity mode. | `0` - normal<br>`1` - inverted<br>`2` - always active<br>`3` always inactive |
| `49` | GPIO pin assigned to CTS (input). | supported pin `0` to `MAX_PIN_NO` |
| `50` | RTS line polarity mode. | `0` - normal<br>`1` - inverted<br>`2` - always active<br>`3` - always inactive |
| `51` | GPIO pin assigned to RTS (output). | supported pin `0` to `MAX_PIN_NO` |
| `52` | RI (ring indicator) line polarity mode. | `0` - normal<br>`1` - inverted<br>`2` - always active<br>`3` - always inactive |
| `53` | GPIO pin assigned to RI (output). | supported pin `0` to `MAX_PIN_NO` |
| `54` | DTR line polarity mode. | `0` - normal<br>`1` - inverted<br>`2` - always active<br>`3` - always inactive |
| `55` | GPIO pin assigned to DTR (input). | supported pin `0` to `MAX_PIN_NO` |
| `56` | DSR line polarity mode. | `0` - normal<br>`1` - inverted<br>`2` - always active<br>`3` - always inactive |
| `57` | GPIO pin assigned to DSR (output). | supported pin `0` to `MAX_PIN_NO` |
| `60` | Preserve TCP listeners across resets (persisted to flash). | `0` - off<br>non-`0` - on |
| `61` | Printer job completion timeout, in seconds. | `> 0` |
| `62` | Telnet protocol handling on connections. | `0` - off<br>`>0` - on |
| `63` | Hang-up trigger type. | `0` - none<br>`1`- PPP-hard<br>`2` - DTR<br>`3` - PDP |
| `64` | Discard incoming NUL bytes. | `0` - off<br>`>0` - on |