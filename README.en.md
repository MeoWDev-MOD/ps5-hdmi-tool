<p align="center">
  <img src="images/banner-en.png" alt="PS5 HDMI Tool by Tech MeoW: free NOR converter that goes with the Interposer Tech MeoW, from Realtek RTD2175P to Nuvoton/Panasonic MN864739" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Version" src="https://img.shields.io/github/v/release/MeoWDev-MOD/ps5-hdmi-tool?label=version&color=7c3aed"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4">
  <a href="../../releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/MeoWDev-MOD/ps5-hdmi-tool/total?label=downloads&color=5a3cf0"></a>
  <a href="../../graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/MeoWDev-MOD/ps5-hdmi-tool?label=contributors&color=a78bfa"></a>
  <a href="../../issues"><img alt="Issues" src="https://img.shields.io/github/issues/MeoWDev-MOD/ps5-hdmi-tool?label=issues&color=c026d3"></a>
  <a href="https://techmeow.app/ps5-hdmi-tool/en/termos/"><img alt="License: freeware" src="https://img.shields.io/badge/license-freeware-2563eb"></a>
</p>

<p align="center">
  <a href="https://github.com/MeoWDev-MOD/ps5-hdmi-tool/releases/latest/download/PS5_HDMI_Tool.exe"><b>⬇️ Download PS5 HDMI Tool</b></a> ·
  <a href="https://techmeow.app/ps5-hdmi-tool/en/">Website</a> ·
  <a href="#-interposer-tech-meow">Interposer</a> ·
  <a href="#-buy-the-interposer">Buy</a> ·
  <a href="README.md">Português</a>
</p>

**PS5 HDMI Tool** is the **free** Windows program that goes with the **Interposer Tech MeoW**. It converts the **PS5 Slim** NOR file (`.bin`) between the **Realtek RTD2175P** and **Nuvoton/Panasonic MN864739** HDMI chips, keeping all of the console's data.

Made by **Tech MeoW** · [techmeow.app](https://techmeow.app/ps5-hdmi-tool/en/) · Instagram [@tech_meow.oficial](https://www.instagram.com/tech_meow.oficial) · Creator: **Jefferson Honorio**

> **Free program.** If you paid for it, you were scammed.

## 🔍 Classic symptom: faulty Realtek

The PS5 **turns on**, shows the **blue light**, goes to the **white light**, but gives **no picture**. The technician replaces the HDMI port and there is **still no picture**.

If the board has the **Realtek RTD2175P** HDMI chip, this is the classic sign that it may be the main cause of the fault. The fix is to remove the Realtek, install the **Interposer Tech MeoW** with a **Nuvoton** or **Panasonic** (MN864739) chip and convert the NOR with this program.

## 🔧 Interposer Tech MeoW

The part that lets the MN864739 take the place of the RTD2175P. The bottom side has the Realtek pinout; the top side has the Nuvoton/Panasonic one. The technician solders the part to the board, solders the chip on top and converts the NOR.

<table>
  <tr>
    <td width="33%" align="center">
      <img src="docs/img/interposer-ps5-flex-transparente-na-placa.webp" width="100%" alt="Real photo: transparent flex Interposer Tech MeoW on the PS5 Slim board">
      <br><sub>Real photo: the board shows through the flex.</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/img/ci-hdmi-nuvoton-mn864739-soldado-na-interposer.webp" width="100%" alt="Real photo: Nuvoton MN864739 chip soldered on the Interposer Tech MeoW, already on the PS5 Slim board">
      <br><sub>Real photo: MN864739 soldered on the board.</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/img/interposers-ps5-flex-frente-e-verso.webp" width="100%" alt="Real photo: several Interposers Tech MeoW, front and back">
      <br><sub>Real photo: the part, front and back.</sub>
    </td>
  </tr>
</table>

| On the part | What it means on the bench |
|---|---|
| 🔍 **Transparent flex** | You can see the board pads underneath and align by looking, not guessing. |
| ⚡ **1.8 V regulator already soldered** | U1 (TI TLV71318) uses the 3.3 V at the Realtek pad and delivers the 1.8 V the MN864739 needs. |
| 🧵 **No wires on the board** | The 1.8 V does not come from another point of the board. An overload in the video section stays contained in the part. |
| 🔋 **Power sequencing** | The regulator EN pin is on the 0.9 V trace: the 1.8 V only rises once the 0.9 V is already there. |
| 🧩 **Passives mounted** | Capacitors C1 to C7 come already on the part. Just solder and go. |
| 📍 **Pin 1 marked** | A triangle on both sides and an arrow for the new chip, so it is not mounted reversed. |

**The repair math:** part only, the Realtek RTD2175P costs about **R$1,700** (Brazilian reais), and the MN864739 about **R$80** on average. With labor, the repair with the Realtek gets close to R$3,000 for the customer. The interposer is what makes it possible to use the cheaper chip on this board. *Reference prices: they change with the market.*

- 🌐 **[See the interposer on our website](https://techmeow.app/ps5-hdmi-tool/en/)** (with a 3D model of the part)
- 📘 **[Installation guide](https://techmeow.app/ps5-hdmi-tool/en/guia/)** (for bench and micro-soldering technicians)

## ✨ The program

![PS5 HDMI Tool main screen](docs/assets/screenshot-en.png)

| Highlight | What it means for you |
|---|---|
| 🔁 **Converts both ways** | Realtek to **Nuvoton** or **Panasonic**, and back to **Realtek** if needed. |
| 🛡️ **Original untouched** | The converted file is saved next to the original. Serial, MAC, model and region stay the same. |
| ✅ **Checks the NOR first** | Checks size, signature and both checksums, and shows the board data to compare with the label. |
| 🎮 **Console type** | Can also change the console type: Disc, Digital or Slim Edition. |
| 💼 **Portable** | No installation: just download and open. It tells you by itself when a new version is out. |
| 🌎 **4 languages** | Portuguese, English, Spanish and Russian: the small flags in the corner switch instantly. |

## ⬇️ Download

### **[Download PS5_HDMI_Tool.exe (latest version)](https://github.com/MeoWDev-MOD/ps5-hdmi-tool/releases/latest/download/PS5_HDMI_Tool.exe)**

- **Portable program:** no installation needed. Just download and open it (Windows 10 or 11, 64-bit).
- Windows may show *"Windows protected your PC"*, because the program has no paid digital signature. Click **More info → Run anyway**.
- Older versions and what changed in each one: [releases page](https://github.com/MeoWDev-MOD/ps5-hdmi-tool/releases).

## 🛠️ How to use

1. **Read the NOR** from the console with your programmer (e.g. a CH341A with its own software) and keep that original file as a backup. Tip: read it twice and compare both files; if they differ, the clip or socket has a bad contact.
2. **Open the `.bin`** in PS5 HDMI Tool. It checks the file (size, signature and both NOR checksums) and shows the board data: current HDMI chip, model, board family, serials and MAC. Check it against the console label.
3. **Pick the new chip:** **Nuvoton**, **Panasonic** or **Realtek** (to go back to the original).
4. The converted file is saved **next to the original**, with the chip in its name (e.g. `PS5 Slim_NUVOTON.bin`). The original file is never changed.
5. **Write the new file** to the NOR with your programmer.

## 📍 Before touching the NOR: points map

Check that every interposer point has continuity, as shown in the schematic. The map has 10 pages, with high-resolution photos and the color code of each signal.

**[📄 Interposer points map (PDF)](https://techmeow.app/ps5-hdmi-tool/pdf/mapa-de-pontos-interposer-en.pdf)**
· [Español](https://techmeow.app/ps5-hdmi-tool/pdf/mapa-de-pontos-interposer-es.pdf)
· [Русский](https://techmeow.app/ps5-hdmi-tool/pdf/mapa-de-pontos-interposer-ru.pdf)

In the program, the **"Points map"** button opens the PDF in the screen language.

## 🛒 Buy the interposer

Outside Brazil, we sell directly. **Minimum order: 50 pieces.**

**[💬 Talk to us on WhatsApp](https://wa.me/5521966547296?text=Hi%21%20I%27d%20like%20to%20buy%20PS5%20HDMI%20interposers%20directly%20from%20you%20%28minimum%2050%20pieces%29.)** — +55 21 96654-7296

## ⚠️ No video after using an old version?

If you converted the NOR with a version older than **1.1.0** and the console gives no video, download the new version and convert again **from the console's original read** (the backup), not from a file made by the old version.

If you installed an old version with the installer: download `PS5_HDMI_Tool.exe` from the link above and use it directly. You can uninstall the old version from Windows.

## 📋 Before you start

- Always keep the original NOR read before writing anything.
- The conversion involves hardware rework and is meant for experienced bench technicians. Use it only on your own board or with the owner's permission, at your own risk.
- The modification voids the console's factory warranty.

## 🛡️ Legal notice

PS5 and PlayStation are trademarks of Sony Interactive Entertainment. Realtek, Nuvoton and Panasonic belong to their respective owners. This project is not affiliated with these companies. Read the [terms of use](https://techmeow.app/ps5-hdmi-tool/en/termos/).

## 🙏 Credits and license

PS5 HDMI Tool is **free (freeware)** and closed source. The program is provided as is, without warranty, under the [terms of use](https://techmeow.app/ps5-hdmi-tool/en/termos/).

Uses the Inter font (SIL Open Font License 1.1) and the Pillow library (MIT-CMU license).

---

**Related searches:** PS5 HDMI repair, PS5 Slim no video, PS5 blue light then white light no picture, replaced HDMI port still no picture, PS5 HDMI chip swap, Realtek RTD2175P out of stock, replace RTD2175P with MN864739, Nuvoton MN864739, Panasonic MN864739, PS5 Slim HDMI interposer, PS5 NOR patch, PS5 NOR conversion, CH341A programmer PS5.

<p align="center"><sub>Made with 💜 by <a href="https://techmeow.app/">Tech MeoW</a> · MeoWDev MOD</sub></p>
