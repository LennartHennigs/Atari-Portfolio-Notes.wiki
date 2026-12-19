# Notes about the Atari Portfolio

I discovered the [Atari Portfolio](https://en.wikipedia.org/wiki/Atari_Portfolio) in late 2022.
It's a bit late, I know.
As of now up-to-date information is hard to find online since quite a few sites have disappeared. Plus, computers and technology have also changed since 1989. Thus, I started to take some notes and look for information online. These are my notes. Maybe they are helpful to you, too.\
Enjoy...

L. Hennigs, 09/22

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
- Be able to research stuff online (most sites about the Portfolio are 20ish years old).
- ...and if you want to mod an Atari Portfolio: soldering skills and fearlessness.

### Needed Hardware / Code Setup

- To be able to use the Portfolio today, you need...
  - a proprietary memory card (a BEE card), and ...
  - its parallel interface (that's an addon),
  - a power adapter.
- You need the memory card to store data more permanently, as the Portfolio will lose all data shortly after its batteries die.
- The parallel interface is the only way to (initially) copy data on the portfolio. Without it, the Portfolio is basically a pretty brick the size of a videotape.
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

- A non-standard power adapter should provide 6V and 1A
- It has a 2.5mm barrel jack. The tip's polarity is positive, with GND outside.
- Reversing the polarity will fry your Portfolio.

### ROM

- The Portfolio has 256 KB of ROM.
- It contains the OS, the built-in applications, and the DOS commands.

### RAM

- The Portfolio comes with 128k RAM.
- It is mapped as drive C.
- 4k of the RAM is taken by the display, and at least 8K is used as a ramdisk, ...
- ...usually there is less than 100k available for programs.
- As soon as the Portfolio loses power, all data on drive C will be lost.
- Therefore a memory card (a drive A) is crucial for your inner peace.
- There is a modification to extend the RAM to 512k (see below).
- There is a memory expansion ([Memory Expander+, HPC-104](https://www.atari-computermuseum.de/hpc_peri.htm#hpc104)) that adds 256K and another memory card slot. But it's bulky and also kind of rare nowadays.

### Display

- The LCD controller is an HD61830. The graphics mode is 240x64 pixels.
- Video RAM is at `B000:0000` (two pages, the second at `B000:0800`). It is not shown by itself: a program has to ask for a refresh (`INT 61H`, `AH=12H`).
- The text modes can use a virtual screen larger than 40x8 (*static*, or *tracked* where the window follows the cursor).
- Source: Technical Reference Guide and the libPofo sources, not checked on a real Portfolio.

### Memory Cards

- You DO need one for backup and more permanent storage.
- The cards are called [BEE Cards](https://en.wikipedia.org/wiki/Bee_Card) or Credit-Card Memory (CCM).
- They are designed for MSX computers and are older (and incompatible) to PCMCIA cards.
- They are battery-buffered SRAM cards and come in sizes from 32k - 128k.
- Third-party cards went up to 4MB.
- These are your "external" drives, i.e. drive A.
- There is no way to read a BEE card with modern computers. (Emulators are the exception: MAME and Portfoliator load 128 KB FAT12 card images, see Emulators below.)
- Drive `B:` is the second card slot of the Memory Expander+. A plain Portfolio only has `A:` and `C:`. Accessing `B:` stalls it with "Insert disk for drive B:" until you press a key (source: *Undocumented Atari Portfolio*, p. 61).
- There used to be a "Card Reader" ([PC Card, Drive HPC-301](https://retrostuff.org/2022/10/09/atari-portfolio-pc-card-drive-hpc-301/)), but that came with its own ISA card that needs Win 9x and dedicated drivers.
- But beware: the card's battery dies after six to nine months – thus nothing is permanent on a Portfolio.
- The coin battery in the standard cards is a CR-2016.

### The Parallel Interface

- The addon [parallel interface](https://www.atari-computermuseum.de/hpc_peri.htm#hpc101) is needed to (initially) get data on your portfolio, as it has a built-in data transfer program for the parallel port.
- The Protocol is described on the [PofoWiki](http://www.pofowiki.de/doku.php?id=software:vorstellung:exchanges:transfolio) (German). It is not really parallel: it is a 4-wire bit-serial link (a clock and a data line per direction, 2 bits per clock edge).
- There used to be a DOS program called `FT.COM` to transfer data but a more modern version is [Transfolio (Github)](https://github.com/skudi/transfolio) that runs on Windows, Linux and a Raspberry Pi.
- Known bug (found by reading the source, not yet confirmed on a real Portfolio): when sending a file to the Portfolio, Transfolio's year is relative to 2000, while the Portfolio counts from 1980, so copied files get a date 20 years too early. Seconds are also not halved, as DOS stores them. Check with `DIR` after a copy.
- As parallel (D-SUB 25) ports are kind of rare nowadays, but they do allow you to send data.
- Quirks of the Portfolio's built-in transfer server (seen in an emulator and in recordings by [FutureJames](https://github.com/FutureJames/Atari-Portfolio_Server), not checked on every BIOS version):
  - A 28,672-byte upload hangs it.
  - Hidden and system files look missing or new.
  - File names must be 8.3, a longer name is silently cut.
  - Drive `B:` stalls the Portfolio (see Memory Cards).
  - It is not clear whether the cancel code is `00` or `09`.

### The Serial Interface

- The [serial interface](https://www.atari-computermuseum.de/hpc_peri.htm#hpc102) is also an addon interface.
- If you want to use it for file transfer you need some terminal program on the Portfolio, as this is not preinstalled.
- You also need to set up the data connection in the Portfolio's settings (Atari + S &rarr; RS-232 Port).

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

## Firmware, OS & Software

### Known Bugs and Updates

- There is a `UPDATE.COM` program that fixes certain bugs on older firmware versions.
- There are update programs for the older BIOS versions (`UPDT104.COM` and `UPDT107.COM`). 1.130 and later need none. Which one fits which BIOS is not documented.
- `PORTDIV.COM` is a program that prevents the Portfolio from crashing after a "Divide by Zero" error. It is a divide-fault handler by Centennial Software Systems (1990).
- Atari's own note (`UPDT107.TXT`, German) says that `UPDATE.COM` prevents the "division by zero" message and the data loss it can cause.
- The [UPDATES folder](https://github.com/LennartHennigs/Atari-Portfolio-Notes/tree/main/UPDATES) of this repository has `UPDT104.COM`, `UPDT107.COM` (Atari's `UPDATE.COM`) and `PORTDIV.COM`. Which update fits which BIOS is not documented there.
- Call both programs in your `AUTOEXEC.BAT`.

### The CONFIG.SYS

- You need a `CONFIG.SYS` on drive C.  
- The `CONFIG.SYS` needs specific entries, or the Portfolio will write a random byte to memory on boot – this is called the "ShotGun bug".
- Recommended `CONFIG.SYS`:

    ```text
    FILES=20
    BUFFERS=32
    COUNTRY=049
    ```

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

- `UPDT107` (Atari's `UPDATE`, see above) and `PORTDIV` are only for the older BIOS versions (1.052 and 1.072, see the table above) and must not run on 1.130. `BIOSVER.COM` (below) lets the batch file decide.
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

Work in progress.

- The Portfolio is a slimmed-down version of MS-DOS 2.11 called DIP DOS
- It is compatible but some files are missing:
  - `SORT.COM`
  - `DEBUG.COM`
- The Portfolio also offers some additional commands such as
  - `VER`
  - `OFF` &rarr; turns off the display
  - `APP` &rarr; shows the main menu (similar to Atari + Z)
- There is no [INT 08H: Timer Interrupt](http://www.techhelpmanual.com/105-int_08h__timer_interrupt.html) on the Portfolio, and no `INT 15H`. `INT 1AH` only supports the functions `00H` to `07H`.
- The clock is not a separate chip: the time is kept in RAM and advanced by a 2 Hz NMI. `INT 21H` (`2BH`/`2DH`) and `INT 1AH` set the same clock. It is lost with the RAM, so set `DATE` and `TIME` again after every power loss (checked on the real ROM in an emulator, not on a real Portfolio).

### Turning it on

- Press any key

### Turning it off

- Type in `OFF` or press `FN`+ `O`

### Reboot

- Press `Ctrl` + `Alt` + `Delete`

### Emulators

- [MAME](https://www.mamedev.org/) (`mame pofo`) and [Portfoliator](https://github.com/delysio/portfoliator) (JavaScript) emulate the whole machine and run the real ROM, which you have to supply yourself. The ROM they use is BIOS 1.072 with DIP-DOS.
- Both load a memory card as a 128 KB FAT12 image. [create_atari-portfolio_roms](https://github.com/FollyMaddy/create_atari-portfolio_roms) builds such images from DOS files for MAME (`-memcard`).
- MAME cannot reach the parallel port from outside: its parallel interface only offers printer-style devices.

### Programming Tools

- A86 (Eric Isaacson's assembler) assembles `.A86` files to `.COM`. It is said to run on the Portfolio itself; we use it under DOSBox-X.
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
- [Portfolio Frequently Asked Questions, PORT.FAQ](http://www.blinkenlights.com/classiccmp/portfolio.txt)
- [Das PofoWiki](http://www.pofowiki.de/doku.php?id=start) (German)
- [Atari Forum](https://forum.atari-home.de/index.php?board=39.0) (German)
- [Verein zum Erhalt klassischer Computer e.V. | Forum](https://forum.classic-computing.de/forum/index.php?board/62-st-tt-falcon/) (German)
