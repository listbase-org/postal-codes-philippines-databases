# Philippines ZIP Codes Database (Mga ZIP Code ng Pilipinas)

Philippine ZIP codes database. 1,977 ZIP codes with locations. Kumpletong listahan ng ZIP code sa Pilipinas.

## What is this?

This repository provides a **ready-to-use database** of philippines zip codes database (mga zip code ng pilipinas) with **1,977 records**. Available as SQLite database and SQL dumps — ideal for developers, data analysts, and fintech applications.

## Downloads

| Format | Description | Link |
|---|---|---|
| **SQLite** | Single database file, ready to query | [Releases](../../releases) |
| **SQL** | SQL dump, import into MySQL/PostgreSQL/etc. | [Releases](../../releases) |
| **Excel / CSV / PDF** | Formatted spreadsheets | [listbase.org](https://listbase.org/tl/reference/) |

## Database Schema

```sql
CREATE TABLE zip_codes (
  zip_code TEXT NOT NULL,
  lokasyon TEXT,
  is_multi_lokasyon BOOLEAN
);
CREATE INDEX idx_zip_codes_zip_code ON zip_codes (zip_code);
CREATE INDEX idx_zip_codes_lokasyon ON zip_codes (lokasyon);
```

## Stats

- **1,977** records
- **1** datasets
- Updated: **2026-08-01**

## Preview

| zip_code | lokasyon | is_multi_lokasyon |
| --- | --- | --- |
| 0400 | Int&#39;l Correspondence School |  |
| 0401 | Asian Development Bank |  |
| 0410 | Radio Bible Class |  |
| 0420 | Bible Church on the Air |  |
| 0550 | Feblas Col. of Bible |  |
| 0560 | Far Eastern Broadcasting |  |
| 1000 | Manila CPO - Ermita |  |
| 1001 | Quiapo |  |
| 1002 | Intramuros |  |
| 1003 | Sta. Cruz South |  |
| 1004 | Malate |  |
| 1005 | San Miguel |  |
| 1006 | Binondo |  |
| 1007 | Paco |  |
| 1008 | Sampaloc East |  |
| ... | ... | ... |

*Showing 15 of 1,977 records*

## Release Files

| File | Records | Description |
|---|---|---|
| `postal-codes-philippines.db` | 1,977 | SQLite database (all data) |
| `postal-codes-philippines.sql` | 1-1,977 | SQL dump |


## Usage

### SQLite
```bash
sqlite3 postal-codes-philippines.db "SELECT zip_code, lokasyon FROM zip_codes WHERE lokasyon LIKE '%Manila%' ORDER BY zip_code;"
```

### Import SQL (MySQL)
```bash
mysql -u root -p your_database < postal-codes-philippines.sql
```

### Import SQL (PostgreSQL)
```bash
psql -U postgres -d your_database -f postal-codes-philippines.sql
```

## Use Cases

- **E-commerce delivery** — Validate ZIP codes for shipping in the Philippines
- **Address forms** — Autocomplete location from ZIP code
- **Logistics** — Map delivery zones by ZIP code area
- **Data validation** — Verify Philippine addresses
- **GIS &amp; mapping** — Group locations by ZIP code region

## FAQ

### Ilan ang ZIP code sa Pilipinas?
Ang database na ito ay naglalaman ng 1,977 ZIP codes na sumasaklaw sa buong Pilipinas.

### How are Philippine ZIP codes structured?
Philippine ZIP codes are 4-digit numbers. Metro Manila uses 1000-1899, Luzon uses 2000-4999, Visayas uses 5000-6999, and Mindanao uses 7000-9999.

### How often is this data updated?
The database is updated monthly. Check the [Releases](../../releases) page for the latest version.

### How do I search by location?
```sql
SELECT zip_code, lokasyon FROM zip_codes WHERE lokasyon LIKE '%Cebu%';
```

### How do I find locations for a specific ZIP code?
```sql
SELECT * FROM zip_codes WHERE zip_code = '6000';
```



## Browse Online

Explore and download individual datasets at **[listbase.org](https://listbase.org/tl/reference/)**.

## License

[MIT](LICENSE) — Free to use for any purpose.

## Source

Philippine Postal Corporation (PHLPost)

---

Made with data from [ListBase.org](https://listbase.org/tl/reference/) — Free Reference Tables & Lists
