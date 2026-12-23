# digital-forensics-data-carving

Digital forensics Lab 5 (Data Carving) practical investigation in Kali Linux (Oracle VirtualBox), covering integrity verification, FAT16 partition and deleted-entry analysis, manual JPEG inspection, null-evidence documentation, Scalpel 1.60 carving, SHA-256 verification, and formal reporting.

- **Author:** Joseph Agyapong (`c11.acis2617354`)
- **Repository:** `josephagya122/digital-forensics-data-carving`
- **Tooling:** `fdisk`, The Sleuth Kit (`fls`), `hashdeep`, `sha256sum`, `7z`, Scalpel 1.60

## Highlights at a Glance
- **Image Integrity:** `120M.7z` (`36M`) and extracted `usb_fat_carving.001` (`124,780,544` bytes) verified (MD5 `ba4a1d0ba49f4a6667b00a3b3e85e604`, SHA-1 `bcc2d49fd49c9521ecb1739f6542c6bf327375ef`).
- **FAT16 Metadata:** Partition at sector `128`; `fls` recovered deleted (`*`) names including `J_ub_law.jpg`, `J_ub_night.jpg`, `readme.docx`, `pd_Forensic_Report_Template.pdf`, and `Z_file.zip`.
- **Carving Output:** **297** files carved in 6s (`272` ZIP, `17` JPG, `6` DOC, `2` PDF; `0` GIF/BMP), with all **25** non-ZIP artifacts SHA-256 hashed in `evidence_logs/task6_carved_sha256.txt`.
- **Null-Evidence Record:** Task 3 (`File_carving.docx`) formally logged as missing/unavailable in `evidence_logs/task3_binwalk.txt` rather than substituted.

## Key Turnarounds & Pivots
- **Rule-indexed folders:** Fixed `0`-byte `task6_carved_sha256.txt` after discovering Scalpel outputs under `jpg-2-0/`, `jpg-3-0/`, `doc-6-0/`, `doc-7-0/`, `pdf-8-0/`, `pdf-9-0/`, and `zip-10-0/`.
- **Pipe truncation fix:** Caught `SIGPIPE` (`signal 13`) from `| head -n 20` and regenerated `task6_carved_sha256.txt` to all **25** lines.
- **Chain-of-custody hygiene:** Kept `originals/` untouched, removed stray `~` workspace artifacts, archived `audit.txt` as `evidence_logs/task6_scalpel_audit.txt`, and renamed the repo from `fat16-forensic-carving-lab5`.

## Repository Structure
digital-forensics-data-carving/
├── Evidence.txt files/
├── Screenshots/
├── evidence_logs/
├── Lab 5 REPORT Data Carving — Practical Forensic...
└── README.md
