# SmoothCSV

<p align="center">
  <img src="./assets/logo.png" alt="SmoothCSV" />
</p>

<p align="center">
  The ultimate CSV editor you've been waiting for.
</p>

<p align="center">
  <a href="https://smoothcsv.com">Website</a> •
  <a href="https://smoothcsv.com/docs">Documentation</a> •
  <a href="https://github.com/kohii/smoothcsv3/issues">Bug Reports or Feature Requests</a>
</p>

## Introduction

SmoothCSV is a cross-platform CSV editor built for real work.
Edit your files intuitively, exactly how you want.
Lightning-fast performance, handles messy data, and powerful features like SQL queries.
Just smooth CSV editing that works.

![SmoothCSV Screenshot](./assets/hero.png)

*My aspiration is for this app to eventually be considered the "VS Code of tabular editors."*

## Features

- **Power Grid Editor**: Intuitive and performant editing with spreadsheet-like UI.
- **Row/Column Tools**: Insert, delete, duplicate, move, hide, dedupe.
- **Fill Blanks Down & Blank Down**: Fill gaps from the value above, or collapse repeated values down to their first occurrence.
- **Find & Replace**: Search and replace with regex support.
- **Filtering**: SQL-style filters or a visual condition builder.
- **Sorting**: Single or multi-column sorting by text, number, date, length.
- **Regional Number and Date Formats**: Read numbers with a comma as the decimal separator, and dates in day/month order.
- **Multi-Cell Edit**: Edit multiple cells simultaneously, similar to multi-cursor editing.
- **SQL Console**: Query CSV files with PostgreSQL-style SQL, and change documents with UPDATE, INSERT, and DELETE.
- **CSV Compare**: Compare two CSV files and quickly spot differences.
- **Header Tools**: Detect or set custom headers for structure.
- **Text Transforms**: Instant casing, naming, and full-width/half-width conversions, plus whitespace trimming.
- **Join & Split**: Merge or split cells horizontally/vertically
- **Copy/Paste As**: Export selections as Markdown, HTML, JSON, SQL, LaTeX, etc.
- **Copy with Options**: Tune delimiter, quoting, column names, alignment, indentation, or table name with a live preview, and save the setup as a named preset.
- **Copy as Raw Values**: Copy cell values without CSV quoting or escaping.
- **Excel Import/Export**: Open and save `.xlsx` files.
- **PDF Export**: Export the grid as a print-ready PDF.
- **Customizable File Formats**: Per-file delimiter, quotes, encoding, line endings. Flexible quote rules by header, body, and column.
- **Quote Indicators**: See which cells will be quoted when saved.
- **Render Whitespace**: Mark spaces with a dot so trailing padding, doubled spaces, and full-width spaces are visible.
- **Themes**: Light or dark with system auto-detect.
- **Native Title Bar**: Use the operating system's title bar instead of the custom one.
- **Localization**: English, Japanese, French, Spanish, Italian, Simplified Chinese, Portuguese, Russian, German, Korean, Turkish.
- **CLI**: Launch files and jump to any row/column.
- **Deep Link**: Open files with `smoothcsv://` URLs.
- **Auto-fill**: Drag-fill cells with intelligent pattern detection.
- **Drag to Move or Copy**: Drag the border of a selection to move its values, or hold a modifier to copy them.
- **Cell Value View**: Docked editor akin to Excel’s formula bar.
- **Record View**: Show a single row as a vertical list of fields, making wide tables easier to read and edit.
- **Word Wrap**: Wrap long cell values onto multiple lines instead of clipping them, per tab.
- **Auto-backup**: Automatically backup files before overwriting.
- **Hot Exit**: Quit without save prompts, and get your windows, tabs, and unsaved changes back on the next start.
- **File Format Presets & Rules**: Define custom file formats and rules for automatic application.
- **Quick Filters & Sorting in Column Menu**: Quick access to column-specific actions.
- **Keyboard Shortcuts Customization**: Fully customize keyboard shortcuts to match your workflow.
- **Aggregation**: See summary statistics (Sum, Average, Min, Max, Count, Empty) for selected cells in the status bar, or add aggregate rows to the grid.
- **Command Palette**: Quick access to all features.
- **Read-Only Mode**: Prevent accidental edits to important files.
- **Transpose**: Swap rows and columns instantly.
- **Auto-Refresh**: Automatically reload files when modified externally.
- **Open Hyperlinks**: Open web, email, and phone links in cells directly.

## About This Repository

This repository is used for issue tracking and release management.

## Download

Download the latest version from the [releases](https://github.com/kohii/smoothcsv3/releases) page.  
Report bugs or request features via the [issue tracker](https://github.com/kohii/smoothcsv3/issues).

## Future Plans

- [x] Diff viewer
- [ ] SmoothCSV in Browser
- [ ] Develop an extension system
- [ ] CSV Schema & validation
- [ ] Support additional file formats (like JSON, Avro, Parquet, etc.)
- [ ] Integrate AI assistance

## Support ❤️

If SmoothCSV helps your work, the best way to support continued development is to [buy a license](https://smoothcsv.com/pricing/).

**Also, please:**
- ⭐ Star this repository
- 🐦 Follow me on X for updates:
  - Official updates: [@smoothcsv](https://x.com/smoothcsv)
  - Author (Japanese): [@kohii00](https://x.com/kohii00)
