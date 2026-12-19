# Notes about the Atari Portfolio

I discovered the [Atari Portfolio](https://en.wikipedia.org/wiki/Atari_Portfolio) in late 2022.
It's a bit late, I know.
As of now up-to-date information is hard to find online since quite a few sites have disappeared. Plus, computers and technology have also changed since 1989. Thus, I started to take some notes and look for information online. These are my notes. Maybe they are helpful to you, too.\
Enjoy...

L. Hennigs, 09/22

Last Update: 12/26

## Overview

### Atari Portfolio Specs

- The Atari Portfolio is (one of) the first Palmtop computers.
- It was sold from 1989 to 1993.
- The portfolio was described to be the size of a videotape, an unhelpful description for today, as few people remember the size of a videotape.
- The operating system was described to be [MS-DOS 2.11](https://en.wikipedia.org/wiki/MS-DOS#MS-DOS_2.x) compatible.
- It runs on an Intel [80C88](https://en.wikipedia.org/wiki/Intel_8088) with 4.9152 MHz.
- Most Atari Portfolios have 128k RAM. The HPC-004-512 is a factory model with 512k RAM, see the [PofoWiki product list](http://www.pofowiki.de/doku.php?id=hardware:orginal:zubehoer) (German), and there is a [video about it](https://www.youtube.com/watch?v=e7jp3VnlqmM). The HPC-011 is listed with 512k below, but PofoWiki does not confirm that.
- It has 256k ROM (with the system and additional applications such as a text editor, diary, address book, ...).
- It has an [MDA](https://en.wikipedia.org/wiki/IBM_Monochrome_Display_Adapter) (i.e. monochrome) compatible LCD, with a 240x64 pixels resolution.
- It can display 40x8 characters.
- The Portfolio runs on three AA batteries.
- ...and its two minutes of movie fame took place in [Terminator 2](https://www.youtube.com/watch?v=yB82FNPoiPM).

### Knowledge & Skills

- Like, and be able to use the DOS command line.
- Some knowledge about setting up DOS and maybe some batch (.BAT) programming skills.
- Be able to research stuff online (most sites about the Portfolio are 20ish years old). Or willing to talk to an LLM. They know.
- ...and if you want to mod an Atari Portfolio: soldering skills and fearlessness.

### Needed Hardware / Code Setup

- To be able to use the Portfolio today, you need...
  - a proprietary memory card (a BEE card), and ...
  - its parallel interface (that's an addon),
  - a power adapter.
- You need the memory card to store data more permanently, as the Portfolio will lose all data shortly after its batteries die.
- The parallel interface is the only way to (initially) copy data on the portfolio. Without it, the Portfolio is basically a brownish grey brick the size of a videotape.
- And the power adapter protects you from data loss (dying batteries) and adds convenience.

## Hardware

### Power

- The Portfolio uses 3 AA batteries.
- In addition, you have the power brick that provides power to the Portfolio.
- When your portfolio's batteries die, you have about 3-5 minutes to attach it to power (or to switch batteries) to keep your data.
- Thus, you do need the power adapter.
- The parallel and serial adapters also consume a "lot" of power, another reason to get a power adapter.
- The Memory Cards (see below) are also non-permanent storage – they are battery-buffered  SRAM memory.
- The take-away: nothing is permanent on the Portfolio, so have a backup strategy.

### The Power Adapter

- The power adapter should provide 6V and 1A
- It has a 2.5mm barrel jack. The tip's polarity is positive, with GND outside.
- Reversing the polarity will fry your Portfolio: there is no protection diode.
- Repair, if it happens: a wrongly wired adapter often destroys the small component marked "OK 9X/9Y" (transistor 2SC3736) on the power connector board. It can be replaced with a BC337. The DOIT archive page lists the pad connections, see [Online Sources](#online-sources). Not tested by me.
- A generic 6 V adapter with the tip set to positive (e.g. the HE+ Universal) is reported to work.

### ROM

- The Portfolio has 256 KB of ROM.
- It contains the OS, the built-in applications, and the DOS commands.

### RAM

- Most Portfolios have 128 KB of RAM. The HPC-004-512 and a hardware modification have 512 KB (see the [model table](#portfolio--bios-versions) and below).
- 4 KB of it is used by the display.
- The rest is split between program memory and the RAM drive `C:`. At least 8 KB goes to the drive. With the default split, less than 100 KB is left for programs.
- `FDISK` lets you choose that split: more drive space means less program memory, and the other way round. See [First Steps with the Portfolio](#first-steps-with-the-portfolio).
- Disk buffers also use RAM. If you get a "Memory full" error, see [The CONFIG.SYS](#the-configsys).
- RAM is volatile: when the batteries die, everything in it is lost (see [Power](#power)).
- Expanding it:
  - A hardware modification extends the RAM to 512 KB (see [Hardware Mods & Hacks](#hardware-mods--hacks), "512k RAM").
  - The Memory Expander+ ([HPC-104](https://www.atari-computermuseum.de/hpc_peri.htm#hpc104)) adds 256 KB and a second card slot. It is bulky and rare today.
  - The apfRam APF-MaXed adds 512 KB (see [Memory Cards](#memory-cards)).

### Drives

- `A:` is the memory card slot. A card holds your files across power loss, as long as its own battery lasts. See [Memory Cards](#memory-cards).
- `B:` is the second card slot of the Memory Expander+. A plain Portfolio only has `A:` and `C:`. Accessing `B:` stalls it with "Insert disk for drive B:" until you press a key (source: *Undocumented Atari Portfolio*, p. 61).
- `C:` is the RAM drive, taken from the RAM above. Its size is set with `FDISK`, and changing it erases the drive. Everything on it is lost when the power is lost.
- So keep your files on `A:`, and back up `A:` as well.

### Memory Cards

- You DO need one for backup and more permanent storage. (Or you only own pretty brick).
- The cards are called [BEE Cards](https://en.wikipedia.org/wiki/Bee_Card) or Credit-Card Memory (CCM).
- They are designed for MSX computers and are older (and incompatible) to PCMCIA cards.
- They are battery-buffered SRAM cards and come in sizes from 32k - 128k.
- Third-party cards went up to 4MB.
- These are your "external" drives, i.e. drive A.
- There is no way to read a BEE card with modern computers, except with the Greek-made [apfRam](https://apfram.com/) products below. (Emulators are the exception: MAME and Portfoliator load 128 KB FAT12 card images, see Emulators below.)
- Drive `B:` is covered under [Drives](#drives).
- But beware: the card's battery dies after six to nine months – thus nothing is permanent on a Portfolio.
- The battery in the standard cards is a CR2016 coin cell (3 V lithium, 20 mm × 1.6 mm). Replace it every 6 months or so; the card loses its data without it, so back up first. Atari's own tip (A.P.B. newsletter) is to mark a date 8–10 months ahead on the card label when you fit the battery.
  - You can change it without losing the data: put the card in a Portfolio that runs on the AC adapter, press a key to turn the screen on, and swap the battery before the screen shuts off again (pressing a key now and then keeps it on longer). To be safe, copy the files to `C:` first. (Write the last changed battery date on the card.)
- There used to be a "Card Reader" ([PC Card, Drive HPC-301](https://retrostuff.org/2022/10/09/atari-portfolio-pc-card-drive-hpc-301/)), but that came with its own ISA card that needs Win 9x and dedicated drivers.
- [apfRam](https://apfram.com/) (Greece, also sold on eBay) makes new USB hardware that you can read and write from a Windows PC with their free apfRam Utility (Windows only).

### Hardware Map (I/O ports)

The Portfolio's hardware sits at I/O ports `8000h` to `807Fh` (source: DIP Technical Reference, as reprinted in the [DOIT archive](https://mikrosk.github.io/doitarchive/doit_st/0701.htm), not checked by me):

Ports | Hardware
--- | ---
`8000h`–`800Fh` | Keyboard
`8010h`–`801Fh` | LCD controller (Hitachi HD61830 or compatible)
`8020h` | Tone generator (speaker)
`8040h`–`805Fh` | Timers
`8060h` | LCD contrast
`8070h` | Bus extender (expansion bus)

- Check the LCD controller's busy flag before every access. A read needs a dummy read first.
- The update programs also use ports `8050h` and `8051h` (see the patch table); what they do is not documented in the sources I found.
- The same page also lists the specs: 197 × 26 × 98 mm, about 495 g with batteries, operating temperature 0–35 °C, storage −20 to 50 °C. Power: 170 µA off, 50 mA standby, 130 mA running.

### Display

- The LCD controller is an HD61830. The graphics mode is 240x64 pixels.
- Video RAM is at `B000:0000` (two pages, the second at `B000:0800`). It is not shown by itself: a program has to ask for a refresh (`INT 61H`, `AH=12H`).
- The text modes can use a virtual screen larger than 40x8 (*static*, or *tracked* where the window follows the cursor).
- Source: Technical Reference Guide and the libPofo sources, not checked on a real Portfolio.

### The Parallel Interface

- The addon [parallel interface](https://www.atari-computermuseum.de/hpc_peri.htm#hpc101) is needed to (initially) get data on your portfolio, as it has a built-in data transfer program for the parallel port.
- The Protocol is described on the [PofoWiki](http://www.pofowiki.de/doku.php?id=software:vorstellung:exchanges:transfolio) (German). It is not really parallel: it is a 4-wire bit-serial link (a clock and a data line per direction, 2 bits per clock edge).
- There used to be a DOS program called `FT.COM` to transfer data but a more modern version is [Transfolio (Github)](https://github.com/skudi/transfolio) that runs on Windows, Linux and a Raspberry Pi.
- Known bug: when sending a file to the Portfolio, Transfolio's year is relative to 2000, while the Portfolio counts from 1980, so copied files get a date 20 years too early. Seconds are also not halved, as DOS stores them. Check with `DIR` after a copy.
- As parallel (D-SUB 25) ports are kind of rare nowadays, but they do allow you to send data.
- Quirks of the Portfolio's built-in transfer server (seen in an emulator and in recordings by [FutureJames](https://github.com/FutureJames/Atari-Portfolio_Server), not checked on every BIOS version):
  - A 28,672-byte upload hangs it.
  - Hidden and system files look missing or new.
  - File names must be 8.3, a longer name is silently cut.
  - Drive `B:` stalls the Portfolio (see Memory Cards).
  - It is not clear whether the cancel code is `00` or `09`.

### The Serial Interface

- The [serial interface](https://www.atari-computermuseum.de/hpc_peri.htm#hpc102) is also an addon hardware interface.
- If you want to use it for file transfer you need some terminal program on the Portfolio, as this is not preinstalled.
- You also need to set up the data connection in the Portfolio's settings (Atari + S &rarr; RS-232 Port), and initialise the port there. Use the same baud rate on both computers.
- **Cable:** the interface has a 9-pin D-sub connector with the standard PC (AT) serial pinout, so ordinary modems and IBM AT serial cables fit. The cable needs a female DB9 on the Portfolio side. The manual's connection diagrams are wrong.
  - Pins: 1 CD, 2 RD, 3 TD, 4 DTR, 5 GND, 6 DSR, 7 RTS, 8 CTS, 9 RI.
  - To a PC: a normal AT null-modem cable (with a DB25–DB9 adapter if the PC has a 25-pin port).
  - Atari offered a null-modem cable for the ST and other machines (HPC-409, female DB9 to female DB25) and a Mac cable (HPC-407).
  - To an Atari 8-bit: a null-modem cable with a different pinout, since the 8-bit interface (850, P:R: Connection or MIO) is not standard. Test with a terminal at 300 baud, 8 data bits, no parity, 1 stop bit, then type `COPY CON AUX` on the Portfolio.
- Sources: PORT.FAQ (1992) and an Atari 8-bit newsletter article, not tested by me.

### Portfolio & BIOS Versions

HW Model | Keyboard | BIOS Version | RAM
--- | --- | --- | ---
HPC-003 | – | 1.052 | 128 KB
HPC-004 | US (also built with a German one) | 1.052, 1.056 or 1.072 | 128 KB
HPC-004-512 | US | – | 512 KB
HPC-005 | French | 1.130 | 128 KB
HPC-006 | German | 1.072 | 128 KB
HPC-007 | Italian ("PC folio") | 1.130 | 128 KB
HPC-008 | Spanish ("PC folio") | 1.130 | 128 KB
HPC-009 | Swedish / Danish | 1.130 | 128 KB
HPC-010 | Swiss (German / French) | 1.130 | 128 KB
HPC-011 | – | 1.130 | 512 KB (unconfirmed)

- The BIOS versions in this table are the commonly quoted ones. [PofoWiki](http://www.pofowiki.de/doku.php?id=hardware:orginal:zubehoer) says such tables are wrong for the HPC-004, which shipped with 1.052, 1.056 *or* 1.072. Treat the other rows as unverified and check with `VER`. BIOS 1.133 (multilanguage keyboards) is not assigned to any model above; no source says which one shipped with it.
- The keyboard variants of the HPC-007 to HPC-010 are from the same PofoWiki list, where they are marked as unverified.
- ROM dumps exist for [MAME](https://www.mamedev.org/). Look for these file names:
  - `pofo.zip`: the Portfolio (machine `pofo`), BIOS 1.072. In a merged set it also holds the Portfolio 2 (machine `pofo2`, BIOS 1.68).
  - `hd61830.zip`: the display chip's character ROM, which `pofo` needs too (only a bad dump exists - but it can be used and works on MAME).
  
### BIOS Versions

Bios Version | Comment
--- | ---
1.052 | Some `.EXE` files cannot be started because of their header. It does not allow internal memory extensions. It does not run stable. There were also problems with zero-byte files and text files that ended with a CR. Run both `PORTDIV.COM` and `UPDATE.COM`.
1.056 | No notes yet. Shipped with the HPC-004.
1.072 | Most common and stable version after you run `PORTDIV.COM` and `UPDATE.COM`.
1.130 | No known bugs. Problems with `INPUT.COM`, the path variable did not get set. `PGFLIX` animations won't stop repeating. Do NOT run `PORTDIV.COM` and `UPDATE.COM`.
1.133 | Similar to 1.130 but supports multilanguage keyboards.

### How To Check your Version

- Type in `VER`
- In a batch file, use `BIOSVER.COM`: it reports the BIOS version as `ERRORLEVEL` (see [BIOSVER.COM](#biosvercom--the-bios-version-as-errorlevel) and the `TOOLS` folder of the [repository](https://github.com/LennartHennigs/Atari-Portfolio-Notes/tree/main/TOOLS)).

## Firmware, OS & Software

### Known Bugs and Updates

Older BIOS versions crash on a division by zero. Three small programs deal with it. They are in the [UPDATES folder](https://github.com/LennartHennigs/Atari-Portfolio-Notes/tree/main/UPDATES) of this repository.

#### Which ones to run

- **Run `PORTDIV.COM` and `UPDT107.COM` on BIOS 1.052, 1.056 and 1.072. Run neither on 1.130 and 1.133.**
- `UPDT104.COM` is not needed: `UPDT107` has all its patches plus two more.
- Start them from your `AUTOEXEC.BAT`, see [The AUTOEXEC.BAT](#the-autoexecbat). It uses `BIOSVER.COM` to skip them on newer BIOS versions.

#### PORTDIV.COM

- "Portfolio Divide-Fault Handler V2.0" by Centennial Software Systems (1990), a small resident program.
- A program that divides by zero (or whose result does not fit) makes the CPU raise a divide error. On the older BIOS versions nothing handles it properly, so the Portfolio can hang and lose data.
- `PORTDIV` hooks that error: it stays in memory, shows "Divide Fault!" and lets the Portfolio carry on.
- Run it once per boot. If you run it again, it says "Handler already installed!".
- If you still get a "Divide by zero" or "System error": warm boot, copy the files from `C:` to a memory card, then do a cold boot (see [Reboot](#reboot)) to clear the problem internally (Atari tip).
- From the file's text and a look at its code, not tested on a real Portfolio.

#### UPDATE.COM (UPDT107.COM and UPDT104.COM)

- Atari's own note (`UPDT107.TXT`, German) says that `UPDATE.COM` prevents the "division by zero" message and the data loss it can cause.
- Other sources describe `UPDATE` (as the self-extracting `UPDATE.EXE`) as a BIOS fix that installs only on BIOS versions below 1.130. It fixes the editor crash when the last character is a space, errors with recurring daily Diary appointments, and minor bugs ([DOIT archive](https://mikrosk.github.io/doitarchive/doit_st/0701.htm)). Run it again after every cold or warm boot, it is not permanent.
- It ships in two builds, `UPDT104.COM` and `UPDT107.COM`. `UPDT107` has all patches of `UPDT104` plus two more (INT 13h and INT 24h).
- It patches BIOS interrupt vectors. Each patch installs only on BIOS versions below its own limit (1.040 to 1.090), so the program does nothing on newer BIOS.
- The division fix is probably the one that wraps INT 4Ah (BIOS below 1.080) with a temporary divide-error handler.
- The table shows what it patches (from a disassembly, not tested on a real Portfolio).

Interrupt | What it does | Applies to BIOS below | UPDT104 | UPDT107
--- | --- | --- | --- | ---
INT 05h (Print Screen) | Replaces Print Screen: reads every screen cell through INT 10h and sends it to the printer line by line, control characters as spaces. | 1.060 | ✓ | ✓
INT 08h (timer) | Saves one byte from address `0000:8030` (a hardware area), then calls the original. | 1.070 | ✓ | ✓
INT 08h (timer) | Pulses bit 4 of port `8050h` (and sets bits in `8051h`) after the original. A hardware workaround. | 1.052 | ✓ | ✓
INT 09h (keyboard) | Saves one byte from address `0000:8030`, then calls the original. | 1.070 | ✓ | ✓
INT 09h (keyboard) | Same pulse on ports `8050h`/`8051h` as the timer. | 1.052 | ✓ | ✓
INT 13h (disk) | If the caller is ROM address `FF00:02CF`, sets a byte on the caller's stack to 1, then calls the original. | 1.060 | – | ✓
INT 15h (system services) | Hardware workaround on port `8050h` (clears bit 4) when flags at `0000:0525` are set. | 1.052 | ✓ | ✓
INT 15h (system services) | Pulse on bit 4 of port `8050h`, only when SS is `0040`. | 1.040 | ✓ | ✓
INT 17h (printer) | Waits up to 65,536 polls for the printer to be ready before printing a character, to avoid lost characters. | 1.060 | ✓ | ✓
INT 21h, function 26h (create PSP) | Recalculates the "bytes available in segment" fields of the new program header (max. 64 KB). | 1.080 | ✓ | ✓
INT 21h, function 3Fh (read) | For one device type, trims a stray space before the CR in the data read. This matches a known bug: loading a text file that ends in space + return into the editor locks up the Portfolio, and `UPDATE` fixes it (PORT.FAQ). | 1.080 | ✓ | ✓
INT 24h (critical error) | Calls INT 61h function 2401h before and after the original handler. Purpose unknown. | 1.090 | – | ✓
INT 2Ah (DOS hook) | If a stack parameter is 3Fh, writes FFh to a flag byte at `03BF`. Purpose unclear. | 1.060 | ✓ | ✓
INT 4Ah (user alarm) | Installs a temporary divide-error handler around the original routine. Probably the division-by-zero fix Atari mentions. | 1.080 | ✓ | ✓
INT 61h (BIOS services) | Saves the same byte at `0000:8030` for function 2Dh; a restore routine is registered too. | 1.070 | ✓ | ✓

Interrupt names are the standard PC ones, see [Ralf Brown's interrupt list](https://www.ctyme.com/rbrown.htm). Patches "below 1.052" or "below 1.040" apply to no known release. Port and address meanings are guesses.

### Problems running .EXE files

- Symptom: "Exec error" ("EXEC-FEHLER" on German units) when you start an `.EXE`, while `.COM` files run. The manual (Appendix D, [German version](https://pofowiki.de/doku.php?id=hardware%3Adoku%3Ahandbuchpofo%3Aanhangd)) says the file is damaged or there is not enough free RAM.
- Causes and fixes:
  - **Old BIOS (1.052):** the [PofoWiki FAQ](http://www.pofowiki.de/doku.php?id=hilfe%3Afaq) says `.EXE` files with a certain header cannot be started. `PORTDIV.COM` and `UPDATE.COM` bring it "somewhat under control" (see above). From 1.072 on there are no such `.EXE` errors. If you only use the built-in applications and `.COM` files, 1.052 is fine.
  - **Not enough free RAM:** check with `CHKDSK`. On a 128 KB Portfolio, very large `.EXE` files do not fit. Make drive `C:` smaller with `FDISK` (see [Drives](#drives); this erases `C:`, so copy your files to the card first). One user with a shrunk `C:` and two cards still had the error, so this does not always help ([AtariAge thread](https://forums.atariage.com/topic/378828-problem-with-exe-files/)).
  - **Fragmented RAM drive:** a 1995 *Atari Inside* tip: copy everything from `C:` to a card, run `FDISK` again, copy it back ([article](https://www.stcarchiv.de/ai1995/04/tips-portfolio), German).
  - **Damaged file:** copy it again.
  - **Programs that use PC hardware directly** do not run at all, because the Portfolio's I/O ports and interrupts differ (Technical Reference Guide, [section 3](https://pofowiki.de/doku.php?id=hardware%3Adoku%3Atechrefguide%3Aabschnitt3)).
  - **Last resort:** convert a small `.EXE` to `.COM` by hand (cut the code out with `DEBUG` on a PC). PofoWiki describes this in its [assembler course](https://pofowiki.de/doku.php?id=software%3Adiy%3Aassembler%3Akkurs) (German).
- Sources: PofoWiki, AtariAge and *Atari Inside*, from search results and summaries. I could not open the PofoWiki and AtariAge pages directly, and none of this is tested on a real Portfolio.

### The CONFIG.SYS

- You need a `CONFIG.SYS` on drive C.  
- The `CONFIG.SYS` needs specific entries, or the Portfolio will write a random byte to memory on boot – this is called the "ShotGun bug".
- Recommended `CONFIG.SYS`:

    ```text
    FILES=20
    BUFFERS=32
    COUNTRY=049
    ```

- `FILES=` is how many files DOS can have open at the same time. Each one costs a little RAM.
- `BUFFERS=` is how many disk buffers DOS keeps in RAM (one buffer holds one disk sector, about 0.5 KB, plus a small header). More buffers speed up disk access, but on a Portfolio they eat scarce RAM, which is why fewer buffers fix "Memory full".
- `COUNTRY=` sets date, time and currency formats and the character table (049 is Germany).
- Adjust the country code to your liking.
- If you get a "Memory full" error try adjusting the buffers to `BUFFERS=8` and reboot

### The AUTOEXEC.BAT

- The `AUTOEXEC.BAT` can be on drive C or on drive A (i.e. a memory card)
- Recommended `AUTOEXEC.BAT`:

```bat
@echo off
prompt=$p$g
a:\biosver
if errorlevel 130 goto skip
a:\updt107
a:\portdiv
:skip
cls
app
```

- `UPDT107` (Atari's `UPDATE`, see above) and `PORTDIV` are only for the older BIOS versions (1.052, 1.056 and 1.072, see the table above) and must not run on 1.130. `BIOSVER.COM` (below) lets the batch file decide.
- If you do not want to use `BIOSVER.COM`, check `VER` once by hand and keep only the lines your version needs.

### BIOSVER.COM – the BIOS version as ERRORLEVEL

- DOS on the Portfolio has no `FIND` and `VER` sets no ERRORLEVEL, so a batch file cannot read the version from `VER`.
- `BIOSVER.COM` (81 bytes, [source, binary and notes](https://github.com/LennartHennigs/Atari-Portfolio-Notes/tree/main/TOOLS)) scans the BIOS ROM for the version string that `VER` prints and exits with the number after the dot as ERRORLEVEL.

BIOS | ERRORLEVEL
--- | ---
1.052 | 52
1.056 | 56
1.072 | 72
1.130 | 130
1.133 | 133
not found | 255

- `IF ERRORLEVEL n` is true for n *or higher*, so test the highest value first.
- Tested only on BIOS 1.072 in an emulator (Portfoliator running the real ROM). The other versions are assumed to print the version the same way. Not yet run on a real Portfolio.

### The DOS Operating System

*Work in progress.*

- The Portfolio is a slimmed-down version of MS-DOS 2.11 called DIP DOS
- It is compatible but some files are missing:
  - `SORT.COM`
  - `DEBUG.COM`
- The Portfolio also offers some additional commands such as
  - `VER`
  - `OFF` &rarr; turns off the display
  - `APP` &rarr; shows the main menu (similar to Atari + Z)
- Besides the PC-style BIOS calls (`INT 10H`, `11H`, `16H`, `1AH`, `21H`), the Portfolio has its own services on `INT 60H` and `INT 61H`. Example: the display is only redrawn when a program asks for it with `INT 61H`, `AH=12H` (see Display). [libPofo](https://github.com/Stefanie80/libPofo) wraps all of these calls for C programs (also listed under Programming Tools).
- There is no [INT 08H: Timer Interrupt](http://www.techhelpmanual.com/105-int_08h__timer_interrupt.html) on the Portfolio, and no [INT 15H: System Services](https://www.ctyme.com/intr/int-15.htm) (cassette, memory and power functions on a PC). [INT 1AH: Time of Day](https://www.ctyme.com/intr/int-1a.htm) only supports the functions `00H` to `07H`.
- The clock is not a separate chip. The time is kept in RAM and advanced by an NMI that fires 2 times per second (2 Hz).
  - NMI means "non-maskable interrupt": a CPU interrupt that software cannot switch off, so the Portfolio can rely on it to count time.
  - A standard IBM PC counts time differently: its timer chip fires INT 08H about 18.2 times per second.
  - The Portfolio's tick is therefore much slower and works differently. PC programs that rely on the PC timer (delay loops, timing, animation speed, or hooking INT 08H) can run at the wrong speed or break. See the INT 08H note above.
  - `INT 21H` (`2BH`/`2DH`) and `INT 1AH` set the same clock. It is lost with the RAM, so set `DATE` and `TIME` again after every power loss (checked on the real ROM in an emulator, not on a real Portfolio).

### File types

- `.COM` and `.EXE`: normal DOS programs, loaded into RAM.
- `.RUN`: a program image that runs directly from a memory card, leaving all RAM free (for example `PBRUN.RUN`, the PowerBASIC run-time library, and `PB.RUN`, the PowerBASIC compiler). It must be stored in consecutive sectors, see [Power Basic Card](#power-basic-card). Start it with `RUN file.RUN`.
- `.HOO`: a program that runs from inside the built-in editor. Press `F6` in the editor to list the `.HOO` files.
- `.PGC`: "Portfolio Graphics Compressed", a graphics and animation format (made by Don Messerli, Software Vineyard). `PGSHOW` displays it, and PBASIC can show it too.
- `.PGX`: a graphics animation file, shown with `PGFLIX`.
- `.PGT` and `.PGF`: text and graphics screen captures made by `PGCAP` (a small TSR, Alt+S).
- `.ZIP` and `.ARC`: compressed archives, not usable on the Portfolio itself.
- Source: PORT.FAQ (1992). Not tested.

### DIP DOS commands

From Atari's A.P.B. command summary (1990/91). `HELP` lists the commands but no syntax.

Command | What it does
--- | ---
`APP [/A /C /D /E /S /W]` | Opens one built-in application: Address book, Calculator, Diary, Editor, Setup, Worksheet.
`BREAK [ON/OFF]` | Without argument: shows the state. `ON`: Fn+B stops at once. `OFF`: stops at the next screen or keyboard activity.
`CD [dir]` | Change directory (`CD \` root, `CD ..` up).
`CHKDSK [disk] [/P]` | Memory usage of a disk, a page at a time with `/P`.
`CLS` | Clears the screen.
`COPY`, `DEL`, `REN` | As in DOS; wildcards `*` and `?` work. Both names of `REN` need the same path.
`DATE`, `TIME` | Show and set date and time.
`DIR [path] [/P] [/W]` | Directory with size, date and time. `/P` a page at a time, `/W` names only.
`FDISK [n]` | Sets the size of the RAM drive `C:` to n KB, minimum 8 KB. It does a cold start, so all files in RAM are deleted.
`FORMAT [disk] [/V]` | Formats a card, all data is lost. `/V` asks for a volume name.
`MD`, `RD` | Make and remove a directory (it must be empty).
`OFF` | Puts the Portfolio on standby.
`PATH [path1];[path2]` | Search path for commands; `PATH ;` resets it.
`PROMPT [text]` | Sets the prompt: `$p` path, `$d` date, `$t` time, `$v` DOS version, `$n` drive, `$g` >, `$l` <, `$b` \|, `$_` CR-LF, `$s` space, `$h` backspace.
`RUN [path]file` | Starts a program on a card. Only for certain Portfolio card programs (`.RUN`).
`SET [a]=[b]` | Sets an environment variable; `SET` alone lists them, `SET NAME=` removes one.
`TYPE [path]file [/P]` | Shows a text file.
`VERIFY [ON/OFF]` | File write verification.
`VER` | DOS version.
`VOL [disk]` | Shows the volume label.

- Redirection with `<` and `>` works with the devices `PRN` or `LPT1` (parallel port), `AUX` or `COM1` (serial port), `CON` (console) and `NUL`, or with a file name.
- This list is from the newsletter and is not checked on a real Portfolio.

### Turning it on

- Press any key

### Turning it off

- Type in `OFF` or press `FN`+ `O`

### Reboot

There are three ways to reboot, from mild to hard (source: Atari's A.P.B. newsletter and Atari support, 1991):

1. **Warm boot:** press `Ctrl` + `Alt` + `Delete`.
2. **Reset button:** press the switch in the small hole on the underside, above the Atari label, with a paperclip.
3. **Cold boot:** it takes the Portfolio back to its state when new. Everything on drive `C:` is lost and it asks for the language again.
   - Remove the AC adapter and the batteries (and the memory card if you want to check the result).
   - In the battery compartment there are three notches. In the rightmost one (label side up) is a metal plate. Press it in gently with a paperclip, not a ballpoint pen, and hold it for about 10 seconds.
   - Put the batteries back. If the copyright screen and then the language request do not appear, the cold boot did not work. Try again.
   - Run `UPDATE.COM` right after every cold or warm boot (see [Known Bugs and Updates](#known-bugs-and-updates)). An `AUTOEXEC.BAT` does that for you.
   - A Portfolio that has sat unused for a long time can need a cold boot "to bring it back up to speed".

### Tips and Troubleshooting

From Atari's A.P.B. newsletter (1991). Nothing here is tested by me.

- Insert cards and attach peripherals only while the screen is off. That avoids static and makes sure the Portfolio notices them. If you insert a card with the screen on and get a "Device write error", do a warm boot or save to `C:` first.
- "Device write error" when saving to `A:`: check the write-protect switch of the card, whether the card is full, and whether the root directory has too many files (use subdirectories).
- With a memory card, set `C:` to 8 KB (16 KB if you use the Diary alarms) with `FDISK` and keep your files on `A:`.
- If an application fails to reload its last file, delete `PERMDATA.DAT` in the `SYSTEM` directory on `C:`, lower the `BUFFERS` in `CONFIG.SYS`, or start the application outside the File Manager, which needs RAM too. `DIARY.DRY` must stay in `SYSTEM` for alarms to sound.
- When leaving an application, answer "NO" to "Save?" and use the F1 menu "Save As" instead. "YES" overwrites the file on the card, even if the copy in memory is damaged.
- "Off" is not completely off: the Portfolio still watches alarms, date and time. In the Setup menu, keep all display modes on normal, or a periodic "blip" on the screen while "off" drains the batteries faster.
- Serial transfers: initialise the RS-232 port in the Setup menu and set the same baud rate on both computers.
- Unreliable batteries: gently tilt the Portfolio, or bend the positive metal contact in the battery compartment outwards for a tighter fit. Clean oxidised contacts with alcohol or a pencil eraser. Replace low batteries at once, even on the AC adapter. The "Battery low" message only shows under certain conditions, so do not depend on it.
- Use `DIR` to see the free space; `CHKDSK` gives confusing numbers.
- File prompt: when a built-in application asks for a file name to load, type `*` and Return to list that application's files (PORT.FAQ).
- Easter egg: in the editor press `Fn`+`F2` for the help menu, `K` for Keyboard Help, then `Alt`+`[` to see who developed the machine (PORT.FAQ).
- Screen flashes while the Portfolio is "off": it wakes up about every two minutes to check the Diary alarms.
- PC programs: in Setup, Display, set External mode to TRACKED, Refresh to BOTH and Speed to FAST. Programs that count timer ticks at start-up can otherwise seem to hang. FAST uses more battery.
- Serial or parallel interface in use: use the AC adapter, the ports draw about as much power as the Portfolio itself.

### Emulators

- [MAME](https://www.mamedev.org/) (`mame pofo`) and [Portfoliator](https://github.com/delysio/portfoliator) (JavaScript) emulate the whole machine and run the real ROM, which you have to supply yourself. The ROM they use is BIOS 1.072 with DIP-DOS.
- Both load a memory card as a 128 KB FAT12 image. [create_atari-portfolio_roms](https://github.com/FollyMaddy/create_atari-portfolio_roms) builds such images from DOS files for MAME (`-memcard`).
- MAME cannot reach the parallel port from outside: its parallel interface only offers printer-style devices.

### Programming Tools

- A86 (Eric Isaacson's assembler) assembles `.A86` files to `.COM`. It is said to run on the Portfolio itself; we use it under DOSBox-X.
- [DeSmet C](http://www.desmet-c.com/): a C compiler for 8088 DOS (free, GPL). Several versions can be downloaded there:
  - [DeSmet C 3.1N](http://www.desmet-c.com/ver_31n.shtml): the version libPofo was compiled with.
  - [DeSmet C 2.51](http://www.desmet-c.com/ver_251.shtml): libPofo should compile with it too.
- Tools from PORT.FAQ (1992), not tested:
  - **A86** version 3.12 was tested on the Portfolio; some earlier versions crash it.
  - **LZEXE** and **PKLITE** compress programs to about two thirds of their size, which matters on a small drive.
  - **PBASIC** (freeware BASIC interpreter, runs on the Portfolio and the PC, no random-access files). `ALTR.COM` saves the editor file, exits the editor and starts PBASIC. `PBE20.ZIP` is a PC editor with Portfolio emulation. Atari's compiled alternative is **PowerBASIC** (see below).
  - **Turbo Pascal 3.01A** waits for timer ticks at start-up and seems to hang for a long time; `PURBO.TXT` describes a `DEBUG` patch. Turbo Pascal 5.5 and 6 run if you avoid the CRT unit (a replacement, "The Portfolio Unit", exists).
  - **Turbo C** works if `DIRECTVIDEO` is set to 0. **QuickBASIC** works with Refresh set to BOTH but makes large programs.
  - **FORTH-83** from Essex Marketing Services (8 KB kernel), also for PC and HP 95LX.
  - **ACOM** and **XTERM** are serial terminal programs with XMODEM. Normal PC communication programs do not work because the serial port is different.
  - **FT** is Atari's PC-side file transfer program and **FTMENU** a menu front end for it.
  - **PGCAP** (screen capture), **PGFLIX** (animations) and **PREAD** (turns a text file into a self-reading, compressible program).
- [Typecast-Pofo](https://github.com/Miasmark/Typecast-Pofo): a markdown editor for the Portfolio, written in 8088 assembly.
- [libPofo](https://github.com/Stefanie80/libPofo): C wrappers for the BIOS calls (`INT 10H`, `11H`, `16H`, `1AH`, `21H`, `60H`, `61H`).
- [BIOSVER.COM](https://github.com/LennartHennigs/Atari-Portfolio-Notes/tree/main/TOOLS): the BIOS version as ERRORLEVEL (see above).

## Power Basic Card

- [Power Basic Card Manual](https://archive.org/details/atariportfoliopowerbasiccardmanual1991/page/n15/mode/2up)
- Power Basic allows you to compile source files into `.COM` files.
- But unfortunately, the compiled files are not stand-alone.
- You need to provide the PBRUN file either on the card (as `PBRUN.RUN`) or as `PBRUN.COM`

### Contents on the Power Basic Card

- On the official Power Basic card, there are two .run files.
  - `PB.RUN` (Compiler)
  - `PBRUN.RUN` (Run Time Library)
- `.RUN` files can only be executed from a card.
- The two `.RUN` files can be copied to other cards. There is no copy protection.

> A .RUN file is an exact sequential byte-for-byte image of an executable program. Since a Portfolio memory card is treated just like any other portion of the machine's main memory, rather than like a separate disk device, a program image which is stored on a card does not need to be loaded into a separate area of memory before it can begin running. It is always present in main memory while the card is plugged into the Portfolio, in a form which is ready to execute; it can simply "run in place."
>
> (taken from the Manual)

### Details

- Source files can be located on drive A or C.
- To compile a .BAS file you do something like this: “run pb c:test.bas”.
- The compile command does not work from C (the `.RUN` files can only be executed from a card).
- The resulting `TEST.COM` file can be then only executed when `PBRUN.RUN` is on the card. Otherwise, there will be an error.
- You can rename both `.RUN` files to `.COM`.
- ...and then copy them to C and execute them from there.
- But `PBRUN.COM` must always be executed once before a compiled Basic file, as it loads data into memory that Power Basic compiled files need.
- This results in less available memory and you also have to pass on the two files.
- Compiled `.COM` files can also be renamed to `.RUN` and copied to cards with `PBRUN.RUN`.
- But there are major warnings about changing content on a card with `.RUN` files. Defragmentation is said to be fatal.
- A `.RUN` file must be stored in consecutive sectors, so a plain `COPY` onto a used card can break it. To copy one safely, format the target card first and copy the `.RUN` file before anything else (PORT.FAQ).

## First Steps with the Portfolio

Work in progress.

- Put a memory card with a fresh battery in your Portfolio
- Decide how large your drive C should be - type in `FDISK` to see the available (RAM) space and set it. Afterward, the Portfolio will reboot and all data on your C drive will be lost. A common setting was 80k, which is set with: `FDISK 80`.
- Create a `CONFIG.SYS` file on drive A (so you only need to do it once) and copy it to drive C
- Create an `AUTOEXEC.BAT` file on drive A
- Pledge to store all files on drive A, as your Portfolio batteries will eventually kill your data on drive C
- Get some essential software...
  - `UPDATE` AND `PORTDIV`
  - Work in progress.
- ...and upload it to your Portfolio using the parallel interface (or via the serial interface [after some detours](http://palmtop.cosi.com.pl/category/atari-portfolio/)).

- Set up your portfolio (Atari Key + S)
  - Keyboard Sound? (Sounds &rarr; Key Click)
  - OS language (Application &rarr; Language)
  - Keyboard Language (Application &rarr; Keyboard)
- Set `DATE` and `TIME`.
- Remember to backup your data on drive A, too. The battery of your memory card will also run out!

### Transferring Data using a Raspberry Pi

- As modern computers don't have a parallel port, data transfer has become the major obstacle for using the Portfolio.
- This section follows [How to Connect an Atari Portfolio](https://lennarthennigs.de/how-to-connect-an-atari-portfolio/) on my blog.
- The simplest way is to use a Raspberry Pi (e.g. a [Zero WH](https://www.amazon.com/Raspberry-Pi-Raspberry-PI-ZeroW-Zero-W/dp/B07C7FHJDX/)), a [DB25 **Male** Breakout Adapter](https://amzn.eu/d/8amgcYw), and a few [male-female breadboard wires](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78/).
- First, install Raspbian Pi Buster Lite (yes Buster, not the current one). `wiringpi=2.50` is the newest `wiringpi` package in the Raspberry Pi archive; newer releases of Pi OS do not have it. WiringPi lives on as [WiringPi/WiringPi](https://github.com/WiringPi/WiringPi) (3.x), not tested with `rpfolio`.
- Next, download and compile [Transfolio](http://www.pofowiki.de/doku.php?id=software:vorstellung:exchanges:transfolio) (German) using the following steps:

    ```text
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install git git-core
    sudo apt install wiringpi=2.50
    git clone https://github.com/skudi/transfolio.git
    cd transfolio
    make rpfolio
    chmod +x rpfolio
    sudo cp rpfolio /usr/local/bin/
    cd 
    sudo rm -r transfolio
    ```

- You now have a `rpfolio` command on the Pi
- Consider [installing Samba](https://www.raspberrypi.com/documentation/computers/remote-access.html#installing-samba-support) to create a shared network folder on the Pi
- Wire the Raspberry Pi to the DB25 connector

    [Pi Pin](https://pinout.xyz/) | DB Pin
    --- | ---
    GPIO 4 | 3
    GND (#9) | 25
    GPIO 17 | 2
    GPIO 27 | 12
    GPIO 22 | 13

- Turn on the Portfolio, enter the *System / Data Transfer / Server* mode, and type in `rpfolio` on the Pi to get the help text
- Copy data!
- For a web interface instead of the command line, use [PiPortfolioDaemon](https://github.com/LennartHennigs/PiPortfolioDaemon) (work in progress, MIT). It is a Node.js server on the Pi (port 3000) to list, upload and download files, and it sends files dropped into a Samba folder to the Portfolio. It needs `rpfolio` from above.

## Links

### Official Manuals (free downloads)

- [Portfolio Manual – 1989](https://archive.org/details/atariportfoliomanual1989)
- [Portfolio Manual – 1998](https://archive.org/details/manual_PORTFOLIO_OM_ATARI_DE/) (German)
- [Portfolio Manual – 1991](https://archive.org/details/AtariPortfolioOwnersManual1991)
- [Parallel Interface](https://archive.org/details/atariportfolioparallelinterfacemanual1989)
- [Serial Interface](https://archive.org/details/atariportfolioserialinterfacemanual1989german) (German)
- [Memory Expander Plus](https://archive.org/details/atariportfoliomemoryexpanderplusmanual1989)
- [Memory Card Manual](https://archive.org/details/atariportfoliomemorycardmanual1989)
- [Power Basic Card Manual](https://archive.org/details/atariportfoliopowerbasiccardmanual1991)
- [Chess Card Manual](https://archive.org/details/atariportfoliochesscardmanual1991)
- [Atari Portfolio Technical Reference Guide](https://archive.org/details/atari-portfolio-technical-reference-guide)
- [Technical Reference Guide, full text](https://archive.org/stream/Protfolio_Technical_Reference_Guide_1st_Edition_Sep_1989/Protfolio_Technical_Reference_Guide_1st_Edition_Sep_1989_djvu.txt)

### Books

- [The story behind the creation of the Atari Portfolio](https://www.amazon.de/story-behind-creation-Portfolio-English-ebook/dp/B09H13ZKLX/), x86vet (Kindle)
- [Undocumented Atari Portfolio – Technical Reference Supplement](https://www.amazon.de/dp/B0F6MYQ1V2), x86vet (Kindle)
- [Das große Buch zum Atari Portfolio](https://archive.org/details/das-grosse-buch-zum-atari-portfolio-data-becker), Michael Müller (German)
- [Das Portfolio Praxis Buch](https://archive.org/details/das-portfolio-praxisbuch-markt-technik), Andreas Grote (German)
- [Portfolio Programmier Praxis](https://archive.org/details/portfolio-programmierpraxis-markt-und-technik), Frank Riemenschneider (German)
- Complete Beginner's Guide to the Atari Portfolio, Barry Thomas
- The Complete Guide to the ATARI Portfolio (English version of the M. Müller book)

### Hardware Mods & Hacks

- [How to Disassemble the Portfolio](http://palmtop.cosi.com.pl/2013/09/28/atari-portfolio-disassembly-guide/)
- Replace the 4.9 MHz Quartz with a 6.6,144M one (to get 33% more speed) (**TODO: add link**)
- LCD Backlight
  - [LCD Backlight Kit](https://www.backlight4you.com/EL-Panels/Backlight-Kits/LED-Backlight-Kit-for-the-ATARI-Portfolio-warm-white::1110.html?language=en) by backlight4you
  - [How-To Video](https://www.youtube.com/watch?v=Hp4umffW8Oo) by SolderGirl
  - [Einschaltverzögerung fürs PoFo-Backlight](http://www.pofowiki.de/doku.php?id=hardware:diy:display:einschbacklight) (German)
- 512k RAM
  - [PofoWiki](http://pofowiki.de/doku.php?id=hardware:diy:speicher:512kb) (German)
- Zip Drive
  - [PofoWiki](http://www.pofowiki.de/doku.php?id=hardware:3rd:drives:zipdrive) (German)
  - [RetoCosm](https://retrocosm.net/2011/08/23/atari-portfolio-zip-drive/)
- CF Adapter
  - [vlastikd.webz.cz](https://web.archive.org/web/20031020010252/http://vlastikd.webz.cz/atari/cf_pofo/cfkarta_hw.htm)
  - [PofoWiki](http://www.pofowiki.de/doku.php?id=hilfe:tipps:sonstiges:pcdcfadapter&s[]=%2Acf%2A)
  - [Erweiterte Nutzung des Flashspeichers auf dem CF-Adapter (German)](http://www.pofowiki.de/doku.php?id=hilfe:tipps:sonstiges:pcdcfadapter:koestercfflash) (German)
  - [Atari-Forum](https://forum.atari-home.de/index.php?topic=12866.0) (German)
- [Add Parallel port to serial Interface](http://www.pofowiki.de/doku.php?id=hardware:diy:sonstige:ser_erweiterung) (German)
- An Interface for Portable Battery-Backed RAM | Circuit Cellar Ink Magazine #18

### Data Transfer Tools

- [Transfolio](https://github.com/skudi/transfolio): Klaus Peichl's original PC-side tool.
- [Transfolio fork](https://github.com/LennartHennigs/transfolio): struct-based packets and file timestamps (see the timestamp bug above).
- [PiPortfolioDaemon](https://github.com/LennartHennigs/PiPortfolioDaemon): Raspberry Pi web interface for transfers (see above).
- [PofoDuino_Lite](https://github.com/peterstark-code/PofoDuino_Lite): Arduino Micro adaptation.
- [PofoSmartCable](https://github.com/petrkr/PofoSmartCable): ESP32 Arduino library for the same protocol.
- [POFOSCAB / PFTD](https://github.com/petrkr/POFOSCAB): a Portfolio-side TSR (`PFTD.COM`) that adds commands to the ROM server (extended list, mkdir, delete, rename, copy, clock). Tested on MAME only.
- [POFOUDSK](https://github.com/petrkr/POFOUDSK): USB flash disk support. A DOS driver (`POFOUDSK.SYS`) plus a status tool for a custom expansion-bus card (PID `75h`, a peripheral ID the BIOS uses to find the card) with a CH375 USB host chip. Where to get such a card is not documented. FAT12 only, up to 4 partitions as drive letters, MIT licence. Tested on real hardware with BIOS 1.072 only.
- [Atari-Portfolio_Server](https://github.com/FutureJames/Atari-Portfolio_Server): `SERVER.COM`, a replacement for the ROM server, plus recorded ROM behaviour.
- [atari-portfolio-ai](https://github.com/daxx2k/atari-portfolio-ai): bitmap output over the serial port (no licence).

### Emulators and ROMs

- [MAME `pofo.cpp`](https://github.com/mamedev/mame/blob/master/src/mame/atari/pofo.cpp) and [`hpc101.cpp`](https://github.com/mamedev/mame/blob/master/src/devices/bus/pofo/hpc101.cpp): the Portfolio and its parallel interface in MAME.
- [Portfoliator, hosted copy](https://portfoliator.atari.org.pl/)
- [ROM set listing (PlanetEmu)](https://www.planetemu.net/en/rom/mame-roms-merged/pofo)
- [Atari-Forum emulation thread](https://www.atari-forum.com/viewtopic.php?t=39773)

### Software Downloads

- <https://archive.org/details/AtariPortfolio>
- [The Atari Portfolio Website – Downloads](https://www.idealine.info/portfolio/library/tx-downloads.html)

### Online Sources

- [Atari Portfolio Subreddit](https://www.reddit.com/r/AtariPortfolio/)
- [DOIT archive, Atari Portfolio page (7.1)](https://mikrosk.github.io/doitarchive/doit_st/0701.htm): specs, hardware map, power adapter repair, Atari tips (German/English).
- [Portfolio Frequently Asked Questions, PORT.FAQ](http://www.blinkenlights.com/classiccmp/portfolio.txt)
- [Das PofoWiki](http://www.pofowiki.de/doku.php?id=start) (German)
- [Atari Forum](https://forum.atari-home.de/index.php?board=39.0) (German)
- [Verein zum Erhalt klassischer Computer e.V. | Forum](https://forum.classic-computing.de/forum/index.php?board/62-st-tt-falcon/) (German)
