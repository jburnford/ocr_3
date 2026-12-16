# ocr_3: raw OCR text

Machine-read text (Chandra 2) of 78 volumes of *Lloyd's Register of Shipping*, 1830–1900, read from scans on the Internet Archive (most from Lloyd's Register Foundation, Heritage & Education Centre).

78 volumes, 72,469 scan pages. This is raw OCR, uncorrected, as the model produced it. It is a data
repository: research projects cite and display passages from these files (see *Citing a passage*), and
[ocr_1](https://github.com/jburnford/ocr_1) holds the sources of Global Ghost Acres.

## Layout

| Path | What |
|---|---|
| `manifest/volumes.tsv` | One row per volume: identifier, title, date, the scan it was read from (`source_url`), pages, OCR settings and dates, licence, and the path of its text |
| `manifest/pieces.tsv` | Volumes read in pieces: each piece and the scan page it starts on |
| `text/<volume_id>/<volume_id>.md` | The whole volume as one Markdown file. Tables are HTML `<table>` elements |
| `text/<volume_id>/<volume_id>_metadata.json` | Chandra's page metadata (page size, token counts), `page_num` = scan page |
| `scripts/build_ocr_release.py` | Builds this tree from the OCR output folders |

**Page markers.** Where a volume has them, a line of the form `12------…` opens scan page 12 (pages count from 0, in
the order of the PDF; page 0 has no marker). Printed page numbers appear in the running heads where the OCR kept them.

## Citing a passage

Cite the printed work by volume and page as usual, and point to the OCR text at a fixed commit, so that line numbers
never move:

    https://raw.githubusercontent.com/jburnford/ocr_3/<commit>/text/<volume_id>/<volume_id>.md

with the scan page (from the page marker) and the line range. A research site can fetch that file and show the
passage with line anchors. The files are not edited in place: corrections, if any, come as new commits.

## Sources

Internet Archive. `source_url` in the manifest links each scan. The project that parses these volumes into ship records is `lloyds_ships/` in [spark-drive-archive](https://github.com/jburnford/spark-drive-archive).

## Notes

The volumes were read in 100-page pieces and joined here; page markers are renumbered to scan pages. Known faults: on some blank pages Chandra invented placeholder tables (names such as John Smith, '123 Main St'); in 1890s sailing-ship volumes it often dropped the ditto dash; in 1877–1885 the official-number column can shift by a row. The 1895 Steamers volume is not included: its scan is CC BY-NC-ND. `hecros1834` is no longer listed on the Internet Archive.

## OCR

Chandra 2 (`datalab-to/chandra-ocr-2`) served by vLLM on Alliance Canada and university GPU clusters. Settings and
dates per volume are in `ocr_config` and `ocr_dates`. Known limits of the model: rows of large tables can slip;
image descriptions written by the model appear as image alt text (the images are not included); blank pages may be
empty or, rarely, filled with invented text.

## Licences

- **CC BY-SA 4.0** (76 volumes): the scans these were read from are licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) by their publisher on the Internet Archive, so the OCR text carries the same licence. Credit the scan's contributor (see `source_url`).
- **CC0 1.0** (2 volumes): the OCR text is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The printed works are out of copyright and were read from open scans.

Each volume's licence is in `manifest/volumes.tsv`, column `licence`.

## Contact

Jim Clifford, HGIS Lab, University of Saskatchewan.
