# Day 17 – Unwrap the Evidence

**Event:** TryHackMe Advent of Cyber 2026  
**Focus:** Digital Forensics (DFIR)  
**Status:** Completed

## Overview

I investigated an unreadable evidence file in a Linux lab. The objective was to identify its original format, restore the damaged header, extract metadata, and recover concealed information. The investigation combined byte-level inspection, metadata analysis, geolocation, and archive recovery.

## Tools

| Tool | Purpose |
| --- | --- |
| `file` | File type identification and repair validation |
| `xxd` | Hexadecimal inspection of the binary header |
| `hexedit` | Restoration of damaged signature bytes |
| `exiftool` | Timestamp and GPS metadata extraction |
| `strings` | Discovery of readable text within binary data |
| `binwalk` | Detection of embedded signatures and archives |
| `unzip` | Extraction of the password-protected archive |
| `cat` | Inspection of the recovered text file |

## 1. File identification and recovery

I began by inspecting the evidence rather than relying on its filename:

```bash
cd ~/Desktop
file grid_dump
xxd grid_dump | head -2
```

The initial identification failed to recognize a specific format. Hexadecimal inspection revealed that the first bytes had been overwritten, while readable image-format markers remained intact. I used these markers to infer the original format.

```bash
hexedit grid_dump
file grid_dump
```

After restoring the appropriate signature, I confirmed that the file could be identified as a JPEG image and opened it successfully. The recovered image measured 1200 × 924 pixels and contained EXIF metadata.

<details>
<summary>Evidence: file identification and recovery</summary>

![File identification and validation](screenshots/01-file-identification.png)

![Header restoration](screenshots/02-header-restoration.png)

![Recovered image](screenshots/03-recovered-image.png)

</details>

## 2. Metadata analysis and geolocation

I extracted the metadata of the recovered image and selected the fields relevant to the investigation:

```bash
exiftool grid_dump
exiftool -DateTimeOriginal -GPSPosition grid_dump
exiftool -c "%.6f" -GPSPosition grid_dump
```

The image contained an original timestamp and embedded GPS coordinates. I converted the coordinates into decimal degrees and plotted them using an online map to identify the associated location.

The timestamp and location are omitted because they are challenge findings. EXIF data can be modified and should not be treated as independently verified proof of where or when an image was captured.

<details>
<summary>Evidence: EXIF inspection and targeted extraction</summary>

![EXIF metadata inspection](screenshots/04-exif-metadata.png)

![Targeted metadata extraction](screenshots/05-metadata-extraction.png)

</details>

## 3. Concealed data discovery and archive recovery

I searched the file for readable strings and embedded file signatures:

```bash
strings grid_dump
binwalk grid_dump
```

The string output revealed references to a concealed text file and a plaintext archive password. The Binwalk scan identified an embedded ZIP archive. I then extracted it using the discovered password, entering it interactively:

```bash
unzip grid_dump
cat orders.txt
```

The extraction utility reported extra bytes before the archive, consistent with the surrounding image data, and successfully extracted the protected text file. The recovered note contained a simulated command-and-control (C2) server address and operational instructions. I treated its server address as a potential indicator of compromise within the lab scenario, not as verified real-world threat intelligence.

<details>
<summary>Evidence: concealed text, extraction and recovered note</summary>

![Readable strings with password redacted](screenshots/06-hidden-data.png)

![Successful protected archive extraction](screenshots/07-archive-extraction.png)

![Recovered note with challenge findings redacted](screenshots/08-recovered-intelligence.png)

</details>

## Results

- Restored an unreadable evidence file and validated the recovered image.
- Extracted its original timestamp and GPS metadata and performed geolocation.
- Detected and extracted an embedded, password-protected archive.
- Recovered a text file and identified a potential C2 indicator within the simulated scenario.

## Lessons learned

- File extensions are not a reliable way to identify binary formats; file signatures and internal structure provide stronger evidence.
- A damaged header does not necessarily mean the underlying payload is lost.
- Metadata and concealed text may provide valuable investigative leads but require corroboration.
- Signature scanning can reveal embedded content that ordinary file viewers do not expose.
- In a real forensic case, I would preserve the original evidence, compute its SHA-256 hash, and perform repairs on a verified working copy. This training exercise involved directly editing the provided lab file; no acquisition hash was recorded.

## Scope and evidence handling

This work was performed in an authorized TryHackMe training environment. Screenshots are cropped or visibly redacted to withhold challenge-specific values. The location map and raw evidence files are not included. No screenshot of the Binwalk output was captured in the supplied materials; its use is documented based on the investigation notes, and the archive extraction is shown in the screenshots. The methodology still contains hints about the lab's solution.
