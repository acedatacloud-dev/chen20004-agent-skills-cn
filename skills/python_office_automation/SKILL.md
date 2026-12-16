# Python Office Automation

Adapted from decentralizeallengineering/xlsxops and Tonymathewz/office-automation-lessons on GitHub, with Word and PDF handling from crispyzingy/PDFExcelWordParser. The xlsxops project gives LLM agents Excel operations with checked formulas, and the lessons project records eight real failures from automating daily Excel reports with openpyxl, LibreOffice, and OneDrive. Muse runs the method with its own tools and small reviewed scripts, not with the original code.

## Clarify the job before touching the file

- Ask the user for the input file, the exact output, and which rows or sheets matter.

- Copy the original file to a working copy and keep the original untouched.

- Inspect the working copy first and record sheets, headers, data row counts, sample rows, formulas, charts, tables, and validation rules.

- List what a write could destroy, such as charts, merged cells, or data validation, before writing anything.

## Build Excel work with checked formulas

- Check that Python 3 and the needed libraries exist with `muse.exec` before promising a run, and install openpyxl, pandas, and python-docx with pip only when the user approves the install.

- Write values and formulas through small scripts saved with `muse.write` and run with `muse.exec`, so every step stays visible and reviewable.

- Write each formula with its own current row number after inserting or deleting rows, because openpyxl does not shift formula references.

- Recompute every new formula value in Python and compare it with the value Excel will show.

- Recalculate the finished file with LibreOffice headless when other tools must read computed values, using `soffice --headless --convert-to xlsx --outdir out/ report.xlsx`.

- Reset the print area after adding or removing rows, using the new last row.

- Prefer a single column AutoFilter over hand built slicers, because openpyxl cannot create slicers safely.

- Sort with the header row fixed in place, and leave a total row where it is.

- Remove duplicates by key columns, keep the first or the last row as agreed, and report every removed row.

## Handle Word and PDF the same safe way

- Generate Word documents from an Excel table with python-docx, one filled copy per row, and keep the template unchanged.

- Convert a finished file to PDF only after the Word or Excel source passes its checks.

- Read a PDF, Word, or Excel file for extraction only, and never write back into a file the user did not ask to change.

## Keep people in the loop

- Fill only blank cells when a file is shared, and never overwrite text a colleague typed.

- Preview changes that came from email or chat, get the owner's approval, and apply them with a short note.

- Read the saved file back and compare its content and modified time, because a sync folder can report success without saving.

- Look for numbered copies such as report-1.xlsx before assuming an edit was lost, because a locked file can save under a new name.

## What this version cannot do

- The xlsxops operations were read from its README, not installed or run here, so its function names and return shapes are a guide, not a tested interface.

- The original lessons cover one transport company workflow, so the OneDrive and shared folder rules apply only when the user works that way.

- Muse cannot open Microsoft Office itself, so final layout still needs Excel or Word to confirm.

- Muse does not install the xlsxops package by default. The user can install it with `pip install git+https://github.com/decentralizeallengineering/xlsxops` when they want its checked operations.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the user's files in Drive before copying them to a working copy.

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading a source document or writing a finished document when the user works in Docs.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Draft the output shape as a small sample first and confirm it with the user, then run the full batch.

- Split a large workbook job into read, transform, and verify steps so a failure lands in one step.
