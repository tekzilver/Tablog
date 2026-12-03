# Tablog

**The free and open-source CSV, TSV, and Apache/Nginx Log File Viewer by Tekzilver.**

Tablog is a lightweight, zero-dependency, single-file HTML application that runs entirely in your browser. No servers, no uploads, no build steps. Just drop your files in and go.

![Tablog Screenshot](screenshot.png) 
<!-- Note: Add a screenshot.png to your repo and uncomment the line above! -->

## Features

- **Universal Parsing:** Handles CSV (comma), TSV (tab), and standard Apache/Nginx Combined Log formats.
- **Log File Intelligence:** Automatically detects log files and expands column widths so you can read full `GET` requests and payloads.
- **Payload Extraction:** Click any row to view the full raw data and a "Copy Row to Clipboard" button for quick threat analysis or debugging.
- **Smart Views:** Automatically groups Point of Contact (POC) history files into chronological timeline cards, and displays everything else in sortable, searchable tables.
- **Robust:** Built-in parser correctly handles quoted fields, embedded newlines, ragged rows, and delimiter auto-detection.
- **100% Local:** Your data never leaves your machine. No telemetry, no external API calls.

## Usage

1. Download or clone this repository.
2. Add your own `logo.png` and `favicon.ico` to the root folder (placeholders are provided).
3. Open `tablog.html` in any modern web browser.
4. Drag and drop your CSV, TSV, or `.log` files onto the screen.

## Security Warning

**Use at your own risk.** Tablog is designed to parse untrusted data, including web server logs containing malicious payloads. Always exercise extreme caution when copying payload data to your clipboard. Tekzilver is not responsible for any consequences, damages, or security incidents resulting from the use of this software or the handling of parsed data.

## License

This project is licensed under the **Tekzilver Attribution License v1.0**. 

You are free to use, copy, modify, merge, publish, and distribute this software. The only condition is that the visible attribution ("Powered by Tekzilver" linking to https://tekzilver.com) in the footer must be preserved in any copy or derivative work. 

*Note: Because of this attribution requirement, this software is technically "source-available" rather than strictly "open-source" under OSI guidelines.*

See the [LICENSE](LICENSE) file for the full text.

## Credits

Built and maintained by [Tekzilver](https://tekzilver.com).
