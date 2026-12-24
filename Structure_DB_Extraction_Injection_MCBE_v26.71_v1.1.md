# Structure DB Extraction and Injection Technique for Minecraft Bedrock v26.71

![Minecraft Bedrock](https://img.shields.io/badge/Minecraft-Bedrock%20v26.71-3C8527?style=for-the-badge)
![Document](https://img.shields.io/badge/Guide-Technical%20Documentation-2563EB?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Field%20tested%20%2B%20experimental-orange?style=for-the-badge)

> **Scope:** Extracting Structure Block templates from a Minecraft Bedrock world database, validating the binary structure data, injecting records into another world's database, and packaging the result as `.mcworld`.
>
> **Target platform:** Minecraft Bedrock Edition v26.71 (Google Play / Android).
>
> **Excluded:** Jigsaw template pools, Behavior Pack generation, and automatic structure placement.

---

## Contents

- [1. Project status and test boundaries](#1-project-status-and-test-boundaries)
- [2. Core concepts](#2-core-concepts)
- [3. Requirements and tools](#3-requirements-and-tools)
- [4. Safety rules and backup strategy](#4-safety-rules-and-backup-strategy)
- [5. Workflow overview](#5-workflow-overview)
- [6. Step-by-step procedure](#6-step-by-step-procedure)
  - [Step 1 — Prepare access](#step-1--prepare-access)
  - [Step 2 — Copy and back up both worlds](#step-2--copy-and-back-up-both-worlds)
  - [Step 3 — Inventory the database](#step-3--inventory-the-database)
  - [Step 4 — Extract structure records](#step-4--extract-structure-records)
  - [Step 5 — Validate `.mcstructure` data](#step-5--validate-mcstructure-data)
  - [Step 6 — Prepare the destination database](#step-6--prepare-the-destination-database)
  - [Step 7 — Write the records](#step-7--write-the-records)
  - [Step 8 — Verify the injection](#step-8--verify-the-injection)
  - [Step 9 — Package as `.mcworld`](#step-9--package-as-mcworld)
  - [Step 10 — Test in Minecraft](#step-10--test-in-minecraft)
- [7. LevelDB internals and manual-write cautions](#7-leveldb-internals-and-manual-write-cautions)
- [8. NBT validation details](#8-nbt-validation-details)
- [9. Python implementation plan](#9-python-implementation-plan)
- [10. Troubleshooting](#10-troubleshooting)
- [11. Recovery procedure](#11-recovery-procedure)
- [12. Test record: Floating Village structures](#12-test-record-floating-village-structures)
- [13. Limitations and compatibility matrix](#13-limitations-and-compatibility-matrix)
- [14. Operational checklist](#14-operational-checklist)
- [15. References](#15-references)

---

## 1. Project status and test boundaries

This document combines a workflow that has been tested on a specific Bedrock world with additional safeguards and implementation guidance.

### Confirmed in the project test

The following result was confirmed in Minecraft Bedrock v26.71:

- Eight structure records were injected into a destination world database.
- All eight identifiers were recognized by Structure Block in **Load** mode.
- The corrected `small_house_02` and `small_house_03` records loaded after being re-saved in the original Minecraft world and reinjected.
- The tested database key pattern was `structuretemplate_<namespace>:<name>`.
- The corresponding Structure Block identifier used `<namespace>:<name>`.

### Not yet established as universally compatible

The successful test above does **not** prove that every Bedrock database, Minecraft version, or LevelDB library behaves identically.

The following remain environment-dependent and must be tested separately:

- Writing to every Mojang-modified Bedrock LevelDB database using `amulet-leveldb`.
- Running native Python dependencies on Android/Termux ARM64.
- The exact public API of the installed Amulet package versions.
- Applying the same NBT validation assumptions to structure files from other game versions.
- Directly editing LevelDB log files or SSTables by hand.

**Rule:** report a step as *tested* only when it has been executed successfully in the stated environment. Label untested procedures as *experimental*.

---

## 2. Core concepts

Structure Block templates are not stored as ordinary loose files in a world's folder. In the workflow documented here, their records are stored in the world's LevelDB database under `db/`.

| Term | Meaning |
|---|---|
| `.mcstructure` | Binary Bedrock NBT data describing a structure, including dimensions, palettes, and block indices. |
| LevelDB | Key-value database used by the world. Its files may include `CURRENT`, `MANIFEST-*`, `*.log`, `*.ldb`/table files, `LOCK`, and `LOG`. |
| Structure identifier | Name entered in Structure Block Load mode, such as `village:small_house_02`. |
| Database key | Key used for the tested structure records: `structuretemplate_village:small_house_02`. |
| Value | Raw bytes of the corresponding `.mcstructure` structure data. |
| Source world | World containing the structure templates to extract. |
| Destination world | World receiving the extracted structure records. |

For the tested records, the relationship is:

```text
Structure Block identifier:
village:small_house_02

LevelDB key:
structuretemplate_village:small_house_02

LevelDB value:
raw bytes of the .mcstructure data
```

Do not infer a database key from a filename alone. Confirm the actual key in the source database.

---

## 3. Requirements and tools

### 3.1 Android-side tools

- Minecraft Bedrock Edition v26.71.
- ZArchiver or another archive/file manager capable of handling the world files.
- Shizuku, if required by the Android version and file manager to access `Android/data`.
- Sufficient storage for at least two world backups and the exported `.mcworld`.

The common Android world path is:

```text
Android/data/com.mojang.minecraftpe/files/games/com.mojang/minecraftWorlds/
```

The actual storage location can differ depending on Minecraft storage settings and Android restrictions.

### 3.2 Python-side tools

The following are candidate dependencies for a Python-based workflow:

| Package / module | Intended role | Status in this guide |
|---|---|---|
| `amulet-leveldb` | Read/write LevelDB databases through an Amulet implementation | Candidate; compatibility must be tested |
| `amulet-nbt` | Parse and serialize Bedrock NBT data | Candidate; test the installed version and format |
| `crc32c` | CRC32C calculation when inspecting or implementing log-record handling | Needed only for low-level log work; not normally needed when a database library manages writes |
| Python `zipfile` | Read/write `.mcworld` ZIP archives | Python standard library |
| `hashlib` | SHA-256 checksums | Python standard library |
| `pathlib` | Filesystem paths | Python standard library |
| `json` | Reports and manifests | Python standard library |
| `struct` | Binary field handling in custom low-level tools | Python standard library |

**Important package distinction:** `amulet-leveldb` and `amulet-nbt` are separate dependencies. Installing Amulet-Core or the Amulet Map Editor is not automatically required for this narrow task.

Do not assume that the candidate packages are already installed, expose a particular API, or support Termux ARM64. Confirm the package documentation and test the installed build before using it on a real world.

### 3.3 Recommended environment

For the first reproducible implementation, use a desktop Linux or Windows environment with a supported Python runtime, if available. Android/Termux ARM64 can be evaluated separately.

Why separate the environments?

- Native extensions may not provide Android ARM64 wheels.
- A package may require compilation tools or native libraries.
- A successful installation does not prove compatibility with Mojang's Bedrock database variant.
- Database write support must be tested independently from read support.

---

## 4. Safety rules and backup strategy

> [!CAUTION]
> Never modify a world database while Minecraft is running.

1. Close Minecraft completely before copying or editing a world.
2. Keep an untouched backup of the destination world.
3. Perform all operations on a separate working copy.
4. Do not test experimental database writes on the only copy of a world.
5. Do not manually edit `CURRENT`, `MANIFEST-*`, log files, or table files unless the exact format and recovery implications are understood.
6. If a write or verification step fails, stop. Do not continue packaging a questionable database.
7. Keep the original extracted structure bytes unchanged. Validate them separately; do not rewrite them unless there is a deliberate reason.

Recommended working layout:

```text
project/
├── source_world_original/
├── destination_world_original/
├── destination_world_backup/
├── source_world_working/
├── destination_world_working/
├── extracted_structures/
│   ├── village/
│   └── manifest.json
├── reports/
│   ├── source_inventory.json
│   ├── nbt_validation.json
│   └── injection_verification.json
└── output/
    └── destination_injected.mcworld
```

The folder names are examples. Preserve the actual Minecraft world directory contents when copying or packaging.

---

## 5. Workflow overview

```mermaid
flowchart TD
    A[Close Minecraft] --> B[Copy source and destination worlds]
    B --> C[Create untouched destination backup]
    C --> D[Inventory source LevelDB]
    D --> E[Extract structuretemplate records]
    E --> F[Save raw values as .mcstructure]
    F --> G[Validate NBT and record metadata]
    G --> H[Inventory destination LevelDB]
    H --> I[Insert or replace intended keys]
    I --> J[Reopen DB and verify values]
    J --> K{Verification passed?}
    K -- No --> L[Discard working copy and restore backup]
    K -- Yes --> M[Package world as .mcworld]
    M --> N[Import and test every identifier in Minecraft]
```

The database library should manage normal database writes. Direct log construction is a low-level fallback, not the default route.

---

## 6. Step-by-step procedure

### Step 1 — Prepare access

1. Install a file manager and Shizuku from their official distribution sources, if needed.
2. Start Shizuku and follow its own setup instructions.
3. Grant the file manager the required access.
4. Locate the Minecraft worlds directory.
5. Confirm that the source and destination worlds are the intended worlds.

Do not assume that every Android device uses the same storage mode or folder location.

### Step 2 — Copy and back up both worlds

1. Copy the **source world** to a working folder.
2. Copy the **destination world** to a working folder.
3. Make a second, untouched backup of the destination world.
4. Record the world names and copy dates.
5. Do not edit either original world.

A backup is valid only if it can be opened or restored. Where practical, test the backup by importing a copy into Minecraft before starting database work.

### Step 3 — Inventory the database

Inspect the source world's `db/` directory.

Common files include:

```text
CURRENT
MANIFEST-*
*.log
*.ldb
*.sst
LOCK
LOG
```

The exact set depends on the LevelDB version and database state.

Inventory procedure:

1. Read `CURRENT` to identify the manifest filename.
2. Inspect the active `MANIFEST` using a LevelDB-aware tool.
3. Record table files and log files referenced by the database metadata.
4. Record the database's latest sequence information where the library exposes it.
5. Do not assume the file with the highest numeric suffix is the only relevant file.
6. Do not search raw log files alone and treat every matching byte sequence as a live record.

**Why this matters:** LevelDB is an LSM-tree database. A key can have multiple historical versions, deletions (tombstones), and values distributed across logs and table files. The logical value returned by a database read is more authoritative than a byte-pattern search through individual files.

### Step 4 — Extract structure records

Use a LevelDB-aware reader to iterate over the **logical key-value view** of the source database.

1. Scan keys beginning with:

   ```text
   structuretemplate_
   ```

2. Record for every matching key:
   - Full key.
   - Decoded identifier, if the key format is recognized.
   - Value length in bytes.
   - SHA-256 hash of the raw value.
3. Save the value bytes without changing them.
4. Preserve the original key exactly, including case and punctuation.
5. Do not silently rename identifiers or normalize namespaces.

Example output layout:

```text
extracted_structures/
└── village/
    ├── main_island.mcstructure
    ├── bridge_01.mcstructure
    └── manifest.json
```

Example manifest (illustrative values only):

```json
{
  "source_world": "SourceWorld",
  "game_version_tested": "26.71",
  "structures": [
    {
      "database_key": "structuretemplate_village:main_island",
      "identifier": "village:main_island",
      "file": "village/main_island.mcstructure",
      "value_bytes": 12345,
      "sha256": "REPLACE_WITH_REAL_SHA256"
    }
  ]
}
```

Never use the illustrative byte count or hash as real metadata.

### Step 5 — Validate `.mcstructure` data

Parse the extracted bytes using a Bedrock-compatible little-endian NBT reader.

Record at least:

- `format_version`
- `size` (X, Y, Z)
- `structureName`, if present
- Palette entry count
- `block_indices[0]` length
- `block_indices[1]` length
- Number of invalid palette references
- Raw value byte length
- SHA-256 hash

Calculate the expected block volume:

```text
volume = X × Y × Z
```

For the structure layout tested in this project, compare both block-index arrays against the expected volume:

```text
len(block_indices[0]) == volume
len(block_indices[1]) == volume
```

Also check every non-sentinel block index against the corresponding palette bounds.

**Sentinel handling:** negative index values can have format-specific meaning. Do not treat every negative value as an invalid palette index. Preserve such values and validate them according to the relevant Bedrock structure format.

**Scope warning:** these checks are a practical integrity test for the structure format examined in this project. They should not be presented as a universal specification for every historical or future `.mcstructure` variant.

#### Known failure example

In the Floating Village test, old versions of `small_house_02` and `small_house_03` had:

- Correct-looking identifiers.
- `block_indices[0]` with the expected volume.
- `block_indices[1]` with length zero.

Structure Block did not recognize/load those old values as expected. Re-saving both structures in the original Minecraft world produced complete arrays, and the newly extracted values loaded after reinjection.

**Recommended repair:** if Minecraft can still load the original structure, re-save it with Structure Block in the source world, then extract the new database value. Do not fabricate a missing block-index array by copying the other array unless a format-specific specification proves that transformation is correct.

### Step 6 — Prepare the destination database

1. Work only on `destination_world_working`.
2. Open the destination database with the same LevelDB implementation planned for writing.
3. Check whether each intended key already exists.
4. Decide explicitly whether each operation is:
   - **Insert:** the key is new.
   - **Replace:** the key exists and is intentionally being overwritten.
5. Record the decision in an operation manifest.
6. Keep unrelated destination keys untouched.

Example operation plan:

| Key | Exists in destination? | Operation |
|---|---:|---|
| `structuretemplate_village:main_island` | No | Insert |
| `structuretemplate_village:bridge_01` | Yes | Replace only if explicitly intended |

Do not infer replacement intent merely because a key already exists.

### Step 7 — Write the records

Preferred approach:

1. Open the destination database using a compatible LevelDB writer.
2. For each planned structure, call the library's documented key-value write operation (typically a `Put`-style operation).
3. Use the exact key:

   ```text
   structuretemplate_<namespace>:<name>
   ```

4. Use the original raw `.mcstructure` bytes as the value.
5. Commit/close the database using the library's documented lifecycle.
6. Reopen the database and verify the result before packaging.

Let the LevelDB implementation manage internal details such as:

- Sequence numbers.
- Write batches.
- Log record framing and fragmentation.
- CRC32C checksums.
- Memtable flushes and table-file creation.
- Manifest and metadata updates.

Do not manually copy sequence numbers from another database or previous run.

#### Manual log writing is an advanced fallback

If implementing LevelDB log writing yourself, you must correctly handle the exact LevelDB log format used by the target database, including:

- 32 KiB log block boundaries.
- Physical record headers.
- Fragment types and ordering.
- CRC32C calculation and masking.
- WriteBatch encoding and sequence numbers.
- Database recovery and manifest consistency.

A correct checksum alone does not make a manually appended log safe. A malformed record, incorrect sequence number, or inconsistent database state can make the world unreadable.

**Recommendation:** do not use manual log writing for routine injection when a compatible database library can perform the operation.

### Step 8 — Verify the injection

After writing:

1. Close the writer cleanly.
2. Reopen the destination database with a reader.
3. Read every intended key through the logical database interface.
4. Confirm that each key exists.
5. Compare each returned value's SHA-256 with the source `.mcstructure` hash.
6. Compare the number of successful writes with the operation manifest.
7. Check that unrelated records were not unintentionally modified.
8. Save a verification report.

Example verification report:

```json
{
  "database_reopened": true,
  "planned_operations": 8,
  "keys_found": 8,
  "hash_matches": 8,
  "unexpected_changes": 0,
  "passed": true
}
```

This is a report shape, not a claim that a future run has passed.

If verification fails, stop and discard the working copy. Restore from the untouched backup.

### Step 9 — Package as `.mcworld`

A `.mcworld` file is a ZIP archive of the **contents** of the world directory.

Expected archive layout:

```text
destination_injected.mcworld
├── level.dat
├── levelname.txt
├── world_icon.jpeg
└── db/
    ├── CURRENT
    ├── MANIFEST-*
    ├── *.log
    └── *.ldb
```

The exact world files vary. Preserve all files that belong to the world.

1. Zip the contents of the world folder, not the parent folder itself.
2. Ensure `level.dat` is at the archive root, alongside `db/`.
3. Include all required world files.
4. Use the `.mcworld` extension.
5. Reopen the archive and inspect its paths.
6. Confirm there is no accidental nested directory such as `WorldName/WorldName/level.dat`.

Do not omit database files simply because they appear old. Let the database implementation and Minecraft determine which files are part of the database state.

### Step 10 — Test in Minecraft

1. Import the `.mcworld` into Minecraft.
2. Confirm that the world imports without a corruption warning.
3. Open the imported world.
4. Place a Structure Block.
5. Set its mode to **Load**.
6. Enter the exact identifier, for example:

   ```text
   village:small_house_02
   ```

7. Press **Load** and inspect the preview.
8. Test every injected structure separately.
9. If practical, place each structure in a disposable test area.
10. Record the result for every identifier.

Use these result categories:

- Not recognized.
- Recognized but failed to load.
- Preview successful.
- Placed successfully.

A successful database read is not equivalent to successful in-game loading. The final in-game test remains necessary.

---

## 7. LevelDB internals and manual-write cautions

LevelDB is not a folder of independent key-value files. Its logical database state can span:

- The `CURRENT` pointer.
- A manifest describing database metadata and table files.
- Write-ahead log files.
- Sorted table files (`.ldb` or `.sst`, depending on implementation/version).
- Sequence numbers and internal record types.

### 7.1 Logical reads versus raw-file scanning

Prefer a database iterator or `Get` operation.

Raw scanning can find stale values, deleted records, or fragments that do not represent the current logical database state. A key may have multiple versions, and a tombstone can hide an older value.

### 7.2 Sequence numbers

Sequence numbers order database updates. A write must be consistent with the destination database's current state.

Never reuse a sequence number observed in another world, another database snapshot, or a previous injection run.

### 7.3 Tombstones

A deletion may be represented internally by a tombstone rather than immediate removal of all old bytes. Therefore, finding an old value in a table or log does not prove that the key currently exists.

### 7.4 Logs and checksums

LevelDB log records use block-oriented framing and checksums. When a record spans a block boundary, it may be split into fragments.

A hand-built log writer must match the target implementation exactly. Avoid manual log modification unless it is an intentional low-level research task with independent tests and a recoverable copy.

### 7.5 Mojang/Bedrock compatibility

Minecraft Bedrock uses a LevelDB-based world database with platform-specific integration and modifications. A package that can open a conventional LevelDB database is not automatically proven compatible with every Bedrock database.

Test compatibility in this order:

1. Read-only open of a disposable copy.
2. Enumerate keys.
3. Read a known non-critical record.
4. Write a harmless test key into a disposable copy.
5. Close and reopen the database.
6. Confirm the test key's value.
7. Only then test structure-record injection.
8. Finally import the world into Minecraft.

Do not start with a valuable world.

---

## 8. NBT validation details

### 8.1 Parser requirements

The parser must correctly handle the relevant Bedrock NBT encoding, including little-endian numeric values and the structure's actual tag layout.

Before relying on a parser, test it against:

- A known-good `.mcstructure` extracted from the target game version.
- A second structure with different dimensions and palette size.
- A structure containing air/empty positions or special index values.
- A file that has been re-saved by Minecraft.

### 8.2 What to validate

| Check | Purpose |
|---|---|
| Root/tag parsing | Detect malformed or unsupported NBT |
| `format_version` | Record the structure format version |
| `size` | Obtain X, Y, Z dimensions |
| Expected volume | Calculate X × Y × Z |
| Palette count | Determine available palette entries |
| Both block-index arrays | Detect missing or truncated index data |
| Palette references | Detect out-of-range indices while respecting sentinel values |
| `structureName` | Useful metadata when present; not a replacement for the database key |
| SHA-256 | Detect byte changes between extraction and reinjection |

### 8.3 Validation is not repair

A validator should report problems. It should not silently modify the file.

For example, if `block_indices[1]` is empty, the tool should report the mismatch and stop the file from being marked as validated. It should not automatically duplicate `block_indices[0]`.

---

## 9. Python implementation plan

This section defines the intended architecture without inventing package APIs that have not been verified against a specific installed version.

### 9.1 Separate the work into modules

```text
structure_db_tool/
├── main.py
├── db_backend.py
├── structure_nbt.py
├── extraction.py
├── injection.py
├── verification.py
├── packaging.py
├── reports.py
├── config.json
└── requirements.txt
```

Suggested responsibilities:

| Module | Responsibility |
|---|---|
| `main.py` | CLI entry point and workflow orchestration |
| `db_backend.py` | Adapter around the chosen LevelDB package |
| `structure_nbt.py` | Parse and validate `.mcstructure` NBT |
| `extraction.py` | Find structure keys and export raw values |
| `injection.py` | Insert/replace planned records |
| `verification.py` | Reopen DB, compare values and hashes |
| `packaging.py` | Build and inspect `.mcworld` archive |
| `reports.py` | Write JSON inventory and validation reports |

### 9.2 Database adapter contract

Implement a small adapter around the exact API exposed by the installed LevelDB package.

The adapter should provide operations equivalent to:

```python
class DatabaseAdapter:
    def open_read_only(self, database_path):
        """Open a database without modifying it."""
        raise NotImplementedError

    def open_read_write(self, database_path):
        """Open a working-copy database for modification."""
        raise NotImplementedError

    def iter_items(self):
        """Yield logical (key_bytes, value_bytes) pairs."""
        raise NotImplementedError

    def get(self, key_bytes):
        """Return the current logical value or None."""
        raise NotImplementedError

    def put(self, key_bytes, value_bytes):
        """Write one key/value pair using the package's documented API."""
        raise NotImplementedError

    def close(self):
        """Close/flush resources using the package's documented API."""
        raise NotImplementedError
```

This is an interface contract, **not a drop-in implementation**. Replace each method with the actual API documented by the installed package version. Do not copy method names from this example and assume the package implements them.

### 9.3 Extraction pseudocode

```python
PREFIX = b"structuretemplate_"

for key, value in database.iter_items():
    if key.startswith(PREFIX):
        # Preserve key and value bytes exactly.
        # Decode the key only for a human-readable report.
        # Write value bytes to a .mcstructure file.
        # Calculate byte length and SHA-256.
        pass
```

### 9.4 Validation pseudocode

```python
volume = size_x * size_y * size_z

checks = {
    "block_indices_0_matches_volume": len(block_indices_0) == volume,
    "block_indices_1_matches_volume": len(block_indices_1) == volume,
}

# Validate palette references while handling format-specific sentinel values.
# Report failures; do not silently repair the NBT.
```

### 9.5 Injection pseudocode

```python
for operation in operation_manifest:
    key = operation["database_key"].encode("utf-8")
    value = read_bytes(operation["structure_file"])

    if operation["action"] == "insert":
        # Confirm the key does not already exist.
        # Write through the LevelDB library's documented API.
        pass
    elif operation["action"] == "replace":
        # Confirm replacement was explicitly approved.
        # Write through the LevelDB library's documented API.
        pass
```

### 9.6 Why this guide does not provide a fabricated package-specific script

The exact Python APIs, package versions, build support, and Bedrock compatibility must be verified against the chosen release. An example using guessed constructor names or write methods could appear executable while failing or damaging a database.

The correct next implementation step is to pin exact package versions, test their documented APIs on disposable copies, and then replace the adapter pseudocode with verified code.

### 9.7 Dependency installation notes

Do not treat the following as guaranteed installation commands for every platform. Check the package's current official installation instructions first.

A `requirements.txt` may eventually pin dependencies in this form:

```text
amulet-leveldb==<verified-version>
amulet-nbt==<verified-version>
crc32c==<verified-version>
```

Replace placeholders only after verifying that the selected versions exist and support the target Python/platform combination.

`crc32c` is not required for normal writes if the LevelDB library handles its own log checksums. It is relevant to low-level inspection or custom log tooling.

---

## 10. Troubleshooting

| Symptom | Possible cause | What to check |
|---|---|---|
| Identifier not recognized | Key missing, incorrect key, or database state not read | Query the logical destination DB for the exact key |
| Identifier recognized but load fails | Invalid/unsupported NBT or incomplete structure data | Check NBT parsing, dimensions, indices, and format version |
| Preview appears but structure is wrong | Palette/index mismatch or unexpected structure data | Compare raw bytes and validate palette references |
| World will not import | Archive layout or database integrity problem | Check ZIP root layout and reopen the DB with a LevelDB reader |
| Python package cannot install | Unsupported platform, missing wheel, or native build dependency | Check package support for Python version and OS/architecture |
| Database opens read-only but write fails | Write support or Bedrock compatibility limitation | Test write/reopen on a disposable copy |
| Key appears in raw files but not through DB reader | Stale record, tombstone, or obsolete log/table data | Trust the logical database view, not raw byte search |
| Structure fails after injection | Wrong key/value pairing, invalid NBT, or write problem | Compare source and destination hashes and inspect NBT |
| Only one structure fails | Structure-specific data anomaly | Validate that structure independently |

When in doubt, return to the untouched backup. Do not repair a damaged database by hand without a clear, tested reason.

---

## 11. Recovery procedure

If the database fails to reopen, the world fails to import, or verification reports unexpected changes:

1. Stop all further writes.
2. Do not open the original world in Minecraft.
3. Preserve a copy of the failed working directory for diagnosis.
4. Record the tool version, package versions, operation manifest, and error output.
5. Discard the failed working copy from the production path.
6. Restore the destination from the untouched backup.
7. Repeat only after identifying the cause.
8. Test the revised process on another disposable copy before using it on the intended world.

Do not attempt to repair `CURRENT`, `MANIFEST-*`, log files, or SSTables by deleting or renaming them at random. Such actions can make recovery harder or permanently lose database state.

---

## 12. Test record: Floating Village structures

The following identifiers were successfully tested in Structure Block **Load** mode in the project's Bedrock v26.71 test world.

| # | Database key suffix / structure name | Structure Block identifier | Result |
|---:|---|---|---|
| 1 | `main_island` | `village:main_island` | Loaded |
| 2 | `bridge_01` | `village:bridge_01` | Loaded |
| 3 | `small_island_01` | `village:small_island_01` | Loaded |
| 4 | `small_house_01` | `village:small_house_01` | Loaded |
| 5 | `small_house_02` | `village:small_house_02` | Loaded after re-save and reinjection |
| 6 | `small_house_03` | `village:small_house_03` | Loaded after re-save and reinjection |
| 7 | `decorated_island_01` | `village:decorated_island_01` | Loaded |
| 8 | `decorated_island_02` | `village:decorated_island_02` | Loaded |

### House 02 and House 03 investigation

The older extracted values for House 02 and House 03 were not recognized/loaded as expected, while other structures worked.

The comparison found:

- `block_indices[0]` matched the expected volume.
- `block_indices[1]` had length zero in the old values.
- The identifiers and internal `structureName` were not the cause identified by the comparison.
- Both structures were re-saved in the original Minecraft world.
- The new database values had both block-index arrays populated to the expected volume.
- After reinjection, the user confirmed that all eight structures loaded.

This case demonstrates why validation must inspect the NBT value, not only the LevelDB key.

### Database key pattern confirmed in this project

```text
structuretemplate_village:<structure_name>
```

The corresponding Structure Block identifier was:

```text
village:<structure_name>
```

This is a confirmed result for the tested project database. Inspect the actual database when working with another world or game version.

---

## 13. Limitations and compatibility matrix

| Component / operation | Status |
|---|---|
| Structure record key pattern in the tested Floating Village database | Confirmed |
| Eight listed structure identifiers in Bedrock v26.71 Load mode | Confirmed |
| Re-saving malformed House 02/03 values in Minecraft | Confirmed successful |
| Raw structure value preservation using byte copy | Required workflow |
| `amulet-leveldb` read compatibility with a particular Bedrock DB | Must be tested |
| `amulet-leveldb` write compatibility with a particular Bedrock DB | Must be tested |
| `amulet-nbt` parsing of the exact structure format/version | Must be tested |
| Native package installation on Termux Android ARM64 | Not established |
| Manual log writing as a general-purpose workflow | Experimental; not recommended |
| Compatibility with versions other than v26.71 | Must be tested separately |

This document is not a guarantee that all Bedrock versions share identical database behavior.

---

## 14. Operational checklist

### Before extraction

- [ ] Minecraft is fully closed.
- [ ] Source and destination worlds are identified.
- [ ] Original worlds are backed up.
- [ ] Work is performed on copies.
- [ ] Source database inventory is recorded.

### During extraction and validation

- [ ] Structure keys are obtained from the logical database view.
- [ ] Original key bytes are preserved.
- [ ] Raw structure values are exported without modification.
- [ ] SHA-256 hashes are recorded.
- [ ] NBT parser supports the relevant Bedrock encoding.
- [ ] Dimensions and expected volume are recorded.
- [ ] Both block-index arrays are checked.
- [ ] Palette references are checked with sentinel handling.
- [ ] Invalid structures are reported, not silently repaired.

### During injection

- [ ] Destination database is opened from a working copy.
- [ ] Insert versus replace is explicitly decided.
- [ ] The exact source key and value are used.
- [ ] The database library manages internal write metadata.
- [ ] The database is closed cleanly.

### After injection

- [ ] Destination database reopens successfully.
- [ ] Every intended key is found.
- [ ] Every value hash matches its source.
- [ ] No unexpected changes are detected.
- [ ] `.mcworld` archive layout is checked.
- [ ] The imported world opens in Minecraft.
- [ ] Every structure is tested in Structure Block Load mode.
- [ ] Results are recorded individually.

---

## 15. References

Use official documentation and repository sources for the exact package version being installed. Package APIs and platform support can change.

- [Amulet organization on GitHub](https://github.com/Amulet-Team)
- [Amulet-LevelDB repository](https://github.com/Amulet-Team/Amulet-LevelDB)
- [Amulet-NBT repository](https://github.com/Amulet-Team/Amulet-NBT)
- [LevelDB repository and documentation](https://github.com/google/leveldb)
- [Python `zipfile` documentation](https://docs.python.org/3/library/zipfile.html)
- [Python `hashlib` documentation](https://docs.python.org/3/library/hashlib.html)
- [Python `pathlib` documentation](https://docs.python.org/3/library/pathlib.html)

> Repository availability, package names, installation instructions, and supported platforms should be checked at the time of implementation. A repository link alone is not proof of Bedrock v26.71 or Android ARM64 compatibility.

---

## Changelog

### v1.1 — Documentation revision

- Added explicit distinction between project-tested results and experimental procedures.
- Expanded LevelDB inventory and logical-read guidance.
- Added notes on tombstones, sequence numbers, SSTables, and log fragmentation.
- Expanded NBT validation and sentinel-value cautions.
- Added recovery procedure.
- Added Python project architecture and database adapter contract.
- Added extraction, validation, and injection pseudocode.
- Avoided unverified package-specific API calls and fabricated installation versions.
- Added compatibility matrix, operational checklist, and reference links.
- Preserved the original 10-step workflow and the eight-structure Floating Village test record.
