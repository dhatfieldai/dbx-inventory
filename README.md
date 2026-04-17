
# Dropbox Inventory & Archive Utility

## Overview

This project is a Python-based tool for Dropbox file inventory and staged archiving. It is designed for organizations that need to:

- Recursively list and inventory Dropbox files and folders
- Export file metadata (paths, IDs, sizes, modified dates) to CSV
- Copy selected files to a designated archive location in Dropbox or local storage
- Generate logs and manifests for auditing

## Features

- **Dropbox inventory:** Recursively enumerate files/folders and export to CSV
- **Flexible filtering:** Identify files by date or other criteria (e.g., server_modified)
- **Archive copy:** Copy files to a target archive folder, preserving structure
- **Logging & manifest:** Output logs and manifests for traceability
- **Dry-run support:** Preview actions before making changes
- **No destructive actions:** Does not delete or move originals by default

## Example Usage

1. **Install dependencies:**
   `make install` or `pipenv install --dev`
2. **Configure environment:**
   Set required environment variables (`WORKSPACE`, `DROPBOX_APP_KEY`, `DROPBOX_FOLDER`, `NAS_FOLDER`, etc.)
3. **Run inventory:**
   `python -m dropboxmanager.cli inventory`
4. **Dry run:**
   `python -m dropboxmanager.cli archive --dry-run`
5. **Copy mode:**
   `python -m dropboxmanager.cli archive`
6. **Review logs and manifests:**
   Check output CSVs and logs for audit and verification.

See the [docs/](docs/) folder for API notes, sample CSVs, and metadata templates.

## Why Use This Project?

- Proven Dropbox API integration
- Safe, auditable, and repeatable archiving
- Well-documented and maintainable Python code

This project can be adapted to fit a variety of Dropbox inventory/archive workflows, including those similar to the client’s requirements.


