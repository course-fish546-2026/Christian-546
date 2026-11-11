# data/

- `raw/` holds raw inputs and is **not committed** (see `.gitignore`). Record each raw file here: source, date obtained, and checksum.
- `processed/` holds small derived tables that are safe to commit.

## Raw data record

|NA0106.1fq - NA0202.1.fq | PhD Dissertation by Bryan Briones Ortiz | Downloaded 10/12/26 | Checksum = add130a4a4ae81fe91a53991329ed6e9 |


Generate checksums with `md5sum data/raw/* > data/raw-checksums.txt` and commit that file.
