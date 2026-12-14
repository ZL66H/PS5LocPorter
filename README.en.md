<h1 align="center">PS5LocPorter</h1>

<p align="center"><strong>Bring Arabic PC translations to compatible PS4 and PS5 games. Check your fonts before merging.</strong></p>
<p align="center"><a href="#start">Getting started</a> &nbsp; · &nbsp; <a href="#tests">Test results</a> &nbsp; · &nbsp; <a href="#feedback">Feedback</a> &nbsp; · &nbsp; <a href="README.md">العربية</a></p>

> **Experimental version** for 64-bit Windows. Arabic and English interface. [Download the installer from GitHub](https://github.com/ZL66H/PS5LocPorter/releases/download/v1.0.0/PS5LocPorter-Setup.exe) · [Release notes and checksum](https://github.com/ZL66H/PS5LocPorter/releases/tag/v1.0.0)

This is my first software project. I wanted to know if an Arabic translation made for a PC game could work with the same game on PlayStation. I built **PS5LocPorter** to check an existing translation against game files, or to extract text for a new translation.

<a name="start"></a>

## Where do I start?

**Work on a separate copy.** Back up your game and saves. Choose the game file or folder, then pick the option that matches your goal.

| What do you have? | Which option should you use? |
| --- | --- |
| An Arabic PC translation | **Check and merge translation**. Add the translation, review the compatibility report and choose a new output folder. |
| A game you want to translate | **Extract language**. Export supported language files. Some formats also allow an editable JSON copy. |
| Missing letters or disconnected Arabic text | **Text and font settings**. Preview an Arabic sentence and check which characters the font lacks. |
| Files to convert or compress | **Convert only**. Select an available format and a new output location. |

<details>
<summary><strong>How to check a font with an L3 button prompt</strong></summary>

For example, in <code>Play [L3]</code>, translate “Play” into Arabic and keep <code>[L3]</code> unchanged. Check how the letters join in the Windows preview before trying the game.

</details>

<a name="tests"></a>

## What did I test?

The development logs record **589 software tests passing on Windows**. These include 277 release checks and 312 regression tests with no failures or skips. Each game and version still needs its own compatibility check.

| Sample | Verified result on Windows |
| --- | --- |
| Installation and startup | I tested acceptance and refusal in both languages. All 1,180 installed files matched the reference hashes. The app opened in Arabic and English. |
| Northlight language extraction | The tool extracted 5,816 English files and exported readable JSON from the sample. |
| PS4 GNF texture | The conversion result matched the reference file in the tested sample. |
| DREDGE files for PS5 | I tested the title scene only. The tool added 333 Unicode entries to the font, preserved 725 text component bindings and updated the size and CRC in the catalog. |

### What still needs testing?

I haven't verified how Arabic displays in these samples on PS4 or PS5 hardware. **Passing file checks cannot guarantee that a game will launch or display Arabic correctly.** File formats can change between updates. Some encrypted files, font formats and texture layouts are unsupported.

## Frequently asked questions

<details>
<summary><strong>Does the app translate games automatically?</strong></summary>

No. You supply a compatible translation or translate and review the exported text yourself. Successfully extracting text does not guarantee that the format supports importing it again.

</details>

<details>
<summary><strong>Can I install the app on my console?</strong></summary>

The app runs on Windows and processes the game files on your PC. I tested installation on Windows 11 with the Visual C++ runtimes already present. I haven't tested installing them on a clean machine.

</details>

<details>
<summary><strong>Where is the download?</strong></summary>

Open the [release page](https://github.com/ZL66H/PS5LocPorter/releases/tag/v1.0.0) and select **PS5LocPorter-Setup.exe** under **Assets**. Compare the **SHA-256** checksum with the published value before installing. The tested installer has a self-signed ZL6H certificate, which may trigger a Windows warning. Keep Windows protections enabled.

</details>

<a name="feedback"></a>

## Help me improve the app

I’d love to hear what worked and what went wrong. When opening an **Issue**, include the game title and version, platform, option you selected and actual result.

Remove personal information from images and logs. Please don't share game files, keys or saves.

**ZL6H**
