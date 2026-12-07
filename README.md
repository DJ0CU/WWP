# World Wide Packet

**World Wide Packet (WWP)** is a free packet radio terminal for the **SCS PTC** modems, running in your web browser. It is the new edition of WWP for Windows, written by Paul Harrison, DJ0CU.

**▶ Start WWP: https://dj0cu.github.io/WWP/**

![World Wide Packet](docs/wwp_dark.png)

## What it does

- **Several connections at once** – channel 0 for CQ calls and unproto, channels 1–7 (up to 10) each for one QSO, with a light, the callsign and a counter for unread text on each
- **Monitor** of everything heard on the frequency
- **Large, clear controls** – F1–F10 macros, Alt+number to switch channels, Esc for PTC commands, arrow keys to recall earlier lines
- **Mailbox** – callers can list, read, write and erase messages and page the operator, as in the old WWP maildrop
- **Winlink mail over packet** – send and collect Winlink mail through a packet gateway (RMS), or directly with another station (peer to peer), with attachments
- **File transfer** – text files, and binary files with the AutoBIN (#BIN#) method used by most packet terminals and BBSs; received pictures are shown at once
- **Logbook** that fills itself, station notes with name, QTH and a photo of the operator, capture of a channel to a file
- **Dark and light mode**, zoom, DOS umlauts (code page 437), and a one-file backup of everything

## What you need

- A PC (Windows, Linux or Mac) with **Google Chrome** or **Microsoft Edge** – these browsers can reach a serial port; Firefox and Safari cannot
- An **SCS PTC** with a packet port, connected by USB or a serial port

WWP puts the PTC into hostmode (JHOST1) when it connects and back into normal mode when you click *Release PTC*.

## Winlink

Click **Winlink**, enter the gateway (usually a callsign ending in -10) and click *Connect and exchange mail*. Enter your Winlink password and locator under *Settings*.

**New to Winlink?** You don't need to register first. Connect once **without** a password: Winlink creates your account and sends your password as a message to your inbox. Enter it in *Settings* before your next connection.

![Light mode](docs/wwp_light.png)

## Working offline

WWP is a single file. To use it without an internet connection, open the start link, press **Ctrl+S** and save the page. The saved file runs the same way.

## Licence

WWP is free software under the [MIT licence](LICENSE). Its Winlink compression and message format follow wl2k-go by Martin Hebnes Pedersen, LA5NTA, also under the MIT licence – see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

73 de DJ0CU
