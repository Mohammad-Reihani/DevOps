# Offline Celestial Altium Library (SQLite Edition)

Local, zero-server setup for the official Celestial Altium Library using a SQLite mirror (`mhaghighi/altium_celes_lib`) and the official symbols/footprints (`issus/altium-library`).

## Architecture
* **Symbols, Footprints & 3D Models:** Cloned locally from [`issus/altium-library`](https://github.com/issus/altium-library).
* **Part Database:** Single local `.sqlite3` file from [`mhaghighi/altium_celes_lib` Releases](https://github.com/mhaghighi/altium_celes_lib/releases) (no background SQL server or Docker required).
* **Bridge:** 64-bit SQLite3 ODBC Driver + `altium_library_local.DbLib`.

---

## Initial Setup

### 1. Install the 64-bit SQLite ODBC Driver
1. Download `sqliteodbc_w64.exe` (standard build, not `_dl` or `_msvcr100`) from [ch-werner.de/sqliteodbc](http://www.ch-werner.de/sqliteodbc/).
2. Run as Administrator with default options.
3. Verify in Windows **ODBC Data Sources (64-bit)** → **Drivers** tab that **SQLite3 ODBC Driver** is listed. *(No DSN setup is needed.)*

### 2. Get the Library Files
1. Clone the official Celestial repo:
   ```bash
   git clone https://github.com/issus/altium-library.git
   ```
2. From [`mhaghighi/altium_celes_lib`](https://github.com/mhaghighi/altium_celes_lib):
   * Download `altium_library_local.DbLib` from the repo.
   * Download the latest `celestial.sqlite3` from the **Releases** tab (`Celestial Database Latest Mirror`).

### 3. Folder Structure
Place `altium_library_local.DbLib` inside the **root** of `altium-library\` so Altium resolves the database's relative `Symbols\` and `Footprints\` paths automatically (`git pull` ignores untracked files, so this won't cause conflicts). `celestial.sqlite3` can live anywhere.

```text
Celestial/
├── celestial.sqlite3
└── altium-library/                 <-- cloned from issus/altium-library
    ├── altium_library_local.DbLib  <-- must be here
    ├── Symbols/
    ├── Footprints/
    └── ...
```

### 4. Configure `altium_library_local.DbLib`
1. Open `altium_library_local.DbLib` in Altium Designer.
2. Under **Source of Connection**, select **Use Connection String** and set the absolute path to your `.sqlite3` file:
   ```text
   Provider=MSDASQL.1;Persist Security Info=False;Extended Properties="Driver={SQLite3 ODBC Driver};Database=C:\path\to\Celestial\celestial.sqlite3;"
   ```
3. Click **Connect** and confirm the component tables populate on the left.
4. Leave **Field Settings** (`Single key lookup` → `Part Number`) and **Default Actions** at their defaults.
5. Press **Ctrl+S** to save.

### 5. Install Globally in Altium Designer
1. Open the **Components** panel → top-right menu (**☰**) → **File-based Libraries Preferences**.
2. Go to the **Installed** tab → **Install...** → **Install from file...** → select `altium-library\altium_library_local.DbLib`.
3. Click **Close** and verify a component's symbol and footprint previews load in the **Details** pane.

---

## Updating the Library
Close Altium Designer first so `celestial.sqlite3` isn't locked, then:
1. **Update symbols/footprints:** Run `git pull` inside `altium-library\`.
2. **Update part catalog:** Download the latest `celestial.sqlite3` from [`mhaghighi/altium_celes_lib` Releases](https://github.com/mhaghighi/altium_celes_lib/releases) and overwrite your existing file.
3. *(Leave `altium_library_local.DbLib` untouched unless table schemas change.)*

---

## Troubleshooting
* **Connection Failed:** Check for typos, duplicated filenames, or a missing trailing `;"` in the `Database=` connection string.
* **"Symbol is not present" / "Footprint is not present":** `altium_library_local.DbLib` is not in the root of `altium-library\` alongside the `Symbols` and `Footprints` folders.