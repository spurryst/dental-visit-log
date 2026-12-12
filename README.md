# Dental Visit Log

I built this Windows desktop app for one dentist who needed to find a patient, review earlier visits and record the next treatment in one place. The interface is in Russian because that was the language the dentist used at work.

The app stores records locally in SQLite. It supports Excel import with a review step, an edit history with undo and redo, and backups that can be restored from the app.

**Built with** Python, Tkinter, SQLite, openpyxl and pyzipper.

## A visit from start to finish

All names, dates, contact labels and clinical notes below are fictional. The demo contains 30 patients and 100 visits across 2024–2026, including 12 patient histories.

### 1. Browse the journal

Each row shows a patient’s name, record number, date of birth, contact label and most recent visit. The footer counts patients and visits separately.

![Patient list with 30 records and 100 visits](screenshots/01-patients.png)

### 2. Find a patient

Typing part of a name narrows the list to seven matches. The highlighted row is record 100000. A record number also works as a search term.

![Seven matches for a partial name, with record 100000 selected](screenshots/02-search.png)

### 3. Review previous visits

The patient’s medical history appears above five visits, newest first. Each row pairs a diagnosis with the treatment recorded that day.

![Record 100000 with a medical history and five dated visits](screenshots/03-record.png)

### 4. Edit a visit

The selected visit opens in a compact form. From top to bottom, the fields are visit date, diagnosis and treatment.

![Visit editor for a preventive checkup](screenshots/04-visit.png)

### 5. Check what changed

The change log can be filtered by patient, date or action. The lower panel shows the treatment text added to the selected visit.

![Edit history with the selected treatment change shown in detail](screenshots/05-history.png)

### 6. Export a copy

The export dialog offers a database snapshot, an Excel workbook or both in a ZIP archive. Password protection is optional. The Excel version omits medical histories and unresolved records.

![Export choices and optional password protection](screenshots/06-export.png)

## Availability

This is a portfolio showcase. I can give a live walkthrough of the app’s features using fictional data on request. The source code is private and unavailable for review or distribution.
