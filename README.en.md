# PS5 HDMI Tool

🇧🇷 **[Ler em português](README.md)**

Made by **Tech MeoW** — [techmeow.app](https://techmeow.app/ps5-hdmi-tool/en/) ·
Instagram [@tech_meow.oficial](https://www.instagram.com/tech_meow.oficial)
Creator: **Jefferson Honorio**

**Free** Windows program that converts the **PS5 Slim** NOR file (`.bin`)
between the **Realtek RTD2175P** and **Nuvoton/Panasonic MN864739** HDMI
chips, keeping all of the console's data.

## 🔍 Classic symptom: faulty Realtek

The PS5 **turns on**, shows the **blue light**, goes to the **white light**,
but gives **no picture**. The technician replaces the HDMI port and there is
**still no picture**.

If the board has the **Realtek RTD2175P** HDMI chip, this is the classic
sign that it may be the main cause of the fault. The fix is to remove the
Realtek, install the **[Tech MeoW Interposer](https://techmeow.app/ps5-hdmi-tool/en/)**
with a **Nuvoton** or **Panasonic** (MN864739) chip and convert the NOR with
this program.

![PS5 HDMI Tool main screen](docs/assets/screenshot-en.png)

## ⬇️ Download

### **[Download PS5_HDMI_Tool.exe (latest version)](https://github.com/MeoWDev-MOD/ps5-hdmi-tool/releases/latest/download/PS5_HDMI_Tool.exe)**

- **Portable program:** no installation needed. Just download and open it
  (Windows 10 or 11, 64-bit).
- Windows may show *"Windows protected your PC"*, because the program has no
  paid digital signature. Click **More info → Run anyway**.
- The program tells you by itself when a new version is out.
- Older versions and what changed in each one: [releases page](https://github.com/MeoWDev-MOD/ps5-hdmi-tool/releases).

## 🎯 What it is for

When the PS5 Slim's **Realtek RTD2175P** HDMI chip dies and no replacement
can be found, an **MN864739** (Nuvoton/Panasonic) can take its place with the
**[Tech MeoW Interposer](https://techmeow.app/ps5-hdmi-tool/en/)**. But the
factory NOR only talks to the Realtek: without the conversion, the console
gives no video with the new chip.

PS5 HDMI Tool does this conversion **on the file**: you read the NOR with
your programmer, convert it here and write it back. Serial, MAC, model,
region and everything else on the console stay the same.

## 🛠️ How to use

1. **Read the NOR** from the console with your programmer (e.g. a CH341A
   with its own software) and keep that original file as a backup. Tip:
   read it twice and compare both files; if they differ, the clip or socket
   has a bad contact.
2. **Open the `.bin`** in PS5 HDMI Tool. It checks the file (size, signature
   and both NOR checksums) and shows the board data: current HDMI chip,
   model, board family, serials and MAC. Check it against the console label.
3. **Pick the new chip:** **Nuvoton**, **Panasonic** or **Realtek** (to go
   back to the original).
4. The converted file is saved **next to the original**, with the chip in
   its name (e.g. `PS5 Slim_NUVOTON.bin`). The original file is never
   changed.
5. **Write the new file** to the NOR with your programmer.

The program can also change the **console type** (Disc / Digital / Slim
Edition).

## 📍 Before touching the NOR: points map

Check that every interposer point has continuity, as shown in the schematic:

**[📄 Interposer points map (PDF)](https://techmeow.app/ps5-hdmi-tool/pdf/mapa-de-pontos-interposer-en.pdf)**
· [Español](https://techmeow.app/ps5-hdmi-tool/pdf/mapa-de-pontos-interposer-es.pdf)
· [Русский](https://techmeow.app/ps5-hdmi-tool/pdf/mapa-de-pontos-interposer-ru.pdf)

In the program, the **"Points map"** button opens the PDF in the screen
language.

## 🔧 Tech MeoW Interposer

The physical chip swap is done with the Tech MeoW Interposer, a board made to
fit the MN864739 in place of the RTD2175P.

- 🌐 **[See the interposer on our website](https://techmeow.app/ps5-hdmi-tool/en/)**
- 📘 **[Installation guide](https://techmeow.app/ps5-hdmi-tool/en/guia/)** (for bench and micro-soldering technicians)

### 🛒 Buy directly from us

Outside Brazil, we sell directly. **Minimum order: 50 pieces.**

**[💬 Talk to us on WhatsApp](https://wa.me/5521966547296?text=Hi%21%20I%27d%20like%20to%20buy%20PS5%20HDMI%20interposers%20directly%20from%20you%20%28minimum%2050%20pieces%29.)** — +55 21 96654-7296

## 🌎 Languages

Portuguese, English, Spanish and Russian: the small flags in the corner of
the screen switch the language instantly.

## ⚠️ No video after using an old version?

If you converted the NOR with a version older than **1.1.0** and the console
gives no video, download the new version and convert again **from the
console's original read** (the backup), not from a file made by the old
version.

If you installed an old version with the installer: download
`PS5_HDMI_Tool.exe` from the link above and use it directly. You can
uninstall the old version from Windows.

## 📋 Notes

- Free program. If you paid for it, you were scammed.
- Always keep the original NOR read before writing anything.
- The conversion involves hardware rework and is meant for experienced bench
  technicians. Use at your own risk.

Uses the Inter font (SIL Open Font License 1.1) and the Pillow library
(MIT-CMU license).

**Related searches:** PS5 HDMI repair, PS5 Slim no video, PS5 blue light
then white light no picture, replaced HDMI port still no picture, PS5 HDMI chip
swap, Realtek RTD2175P out of stock, replace RTD2175P with MN864739, Nuvoton
MN864739, Panasonic MN864739, PS5 Slim HDMI interposer, PS5 NOR patch, PS5
NOR conversion, CH341A programmer PS5.
