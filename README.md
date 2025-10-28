# .snagx deep technical analysis

This repository documents the Snagit `.snagx` file format and includes tools to inspect, extract, and search contents.

## TL;DR
- `.snagx` = Snagit (2022+) file format, cross-platform (Windows & macOS). It’s a ZIP-style container that stores the image/thumbnail plus JSON metadata and additional capture data.
- You can rename `.snagx` to `.zip` and extract the files to inspect them manually.
- On macOS, Finder/Quick Look will preview `.snagx` files; `qlmanage` is useful to debug / generate thumbnail images.{index=7}

---

## Goals of this repo
1. Document what `.snagx` is and how it’s structured.
2. Show how macOS Quick Look displays the capture and how to debug that behavior.
3. Enumerate and extract metadata fields found in `.snagx`.
4. Provide tools and examples for processing/searching `.snagx` (including ripping text/JSON for full-text search — e.g., using ripgrep / ripgrep-all).

---

## File format overview (what’s inside a .snagx)
A `.snagx` is a container. Common items observed in extracted examples and tooling:
- `thumbnail.png` — small preview image.
- `{GUID}.json` — capture metadata, including timestamps, system info, and possibly annotation/layer info.
- `{GUID}.snagt` — additional capture/annotation data (binary or structured).
- `index.json` — listing all the pages for a captures
- `metadata.json` — higher-level file metadata (library tags, capture date, etc).
- One or more `.png` files for flattened images or component images.

(Exact file names and presence vary by Snagit version and capture type).

---

## What metadata is captured
TechSmith documents that SNAGX preserves capture metadata such as the original capture date and the operating system used for capture — this is commonly found in the JSON metadata inside the archive. Example metadata fields you will typically see in the JSON objects:

- `AppName`: The name of the application from which the capture was taken (e.g., "Google Chrome").
- `AppVersion`: The version of the application at the time of the capture.
- `CalloutText`: Text associated with annotations or callouts in the capture (if any).
- `CaptureDate`: The date and time when the capture was created.
- `CaptureType`: The type of capture (e.g., full screen, region, window, etc.).
- `LanguageCode`: The language/locale setting of the system or application (e.g., "en-US").
- `OcrText`: Text extracted from the image using Optical Character Recognition (OCR), if applicable.
- `OperatingSystemVersion`: The version of the operating system on which the capture was taken (e.g., "macOS 26.0.1").
- `SitchingWarning`: A boolean flag indicating whether there was a warning related to stitching multiple captures together.
- `Version`: The version of the `.snagx` file format or metadata schema.
- `WebURL`: The URL of the webpage (if applicable) that was captured.
- `WindowName`: The name of the window or application window that was captured.

Example:

```
{
  "AppName" : "Google Chrome",
  "AppVersion" : "141.0.7390.109 (7390.109)",
  "CalloutText" : "",
  "CaptureDate" : "2025-10-27 14:46:27",
  "CaptureType" : "",
  "LanguageCode" : "en-US",
  "OcrText" : "",
  "OperatingSystemVersion" : "macOS 26.0.1",
  "SitchingWarning" : false,
  "Version" : "1.0",
  "WebURL" : "https:\/\/github.com\/copilot\/c\/e65a7ceb-4316-4214-842c-7e697ccc57ee",
  "WindowName" : "New chat · GitHub Copilot"
}
```

---

## Quick examples / commands

### 1) Quick manual inspection
Rename to zip and list:
```bash
cp my_capture.snagx my_capture.zip
unzip -l my_capture.zip
```