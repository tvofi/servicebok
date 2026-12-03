# Servicebok

**An experimental, unofficial, offline service planner and logbook for Volvo cars (model year 2010 onwards).**

> [!WARNING]
> **Experimental software, made with AI. All information may be incorrect.**
> Do not trust anything Servicebok shows without verifying it independently with official sources: your vehicle's service booklet or owner's manual, the manufacturer, or an authorised workshop.
> Servicebok is **not affiliated with, endorsed or sponsored by Volvo Cars or AB Volvo**.
> It is provided **as is, without any warranty**, and **any use is entirely at your own risk**.
> Read the full [DISCLAIMER](DISCLAIMER.md) before use.

## What it does

- Add the cars you own. Choose model, model year, engine, gearbox and drive for any Volvo from 2010 onwards.
- See which maintenance jobs are estimated to be overdue, due soon or OK, by mileage (km) and time.
- Log the service you have done, with date, mileage, workshop, cost and notes.
- Optionally assume that earlier service was done on schedule, so a used car does not start with everything overdue.
- A "severe use" switch shortens intervals for towing, short trips or a cold climate.
- Jobs are marked **SCHEDULE** (based on published manufacturer schedules) or **EXTRA** (commonly suggested by independent specialists, for example automatic gearbox oil changes).

Every interval shown is an **AI-compiled estimate** from publicly available sources. Each job lists the source it is based on. See [SOURCES.md](SOURCES.md).

## Using it offline

Servicebok is a single file, `index.html`. It has no installer, no account and no server.

1. Download `index.html`: on GitHub, open the file and choose **Download raw file**, or download the repository as a ZIP.
2. Open it in a modern browser (Firefox, Chrome, Edge or Safari).
3. Read and accept the disclaimer, then add your car.

The page makes **no network connections at all**. A Content Security Policy built into the file blocks them.

## Backups: your responsibility

Your data is stored only in the browser's local storage on the device where you opened the file. Browsers can delete it, for example when you clear site data, browse privately, run low on storage, or after an update. Moving or renaming the file may also make the browser treat it as a different page with empty storage.

Open **Backup & data** (the sliders icon) to:

- **Download backup file**: saves a `.json` file.
- **Share backup…**: on phones and tablets, sends the file to Files, a cloud drive, email and so on.
- **Copy backup text**: copies the backup so you can paste it into a note or a file.
- **Show backup text**: lets you select and save the text by hand if downloading is blocked.
- **Restore** from a file or from pasted text. Restoring replaces everything in that browser.

The app reminds you when you have never exported a backup, or when your last backup is more than 30 days old and you have made changes since. **Never commit your backup files to a public repository.** They contain your mileage and service history.

## Privacy

Servicebok collects nothing. It has no analytics, cookies, tracking, accounts or third-party services, and the authors never receive any data. See [PRIVACY.md](PRIVACY.md).

## Trademarks and affiliation

Servicebok is an independent hobby project. "Volvo" and Volvo model names (V40, V60, XC90 and others) are trademarks of their respective owners, including Volvo Trademark Holding AB. They are used here only to say which vehicles the software is intended to be used with. No logos, brand imagery or official documents are included, and no affiliation with or endorsement by any Volvo company is claimed or implied.

## Made with AI

The code, the maintenance data, the notes and these documents were created with the help of an AI system. They have not been reviewed by Volvo, by a mechanic or by a lawyer. Expect errors.

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See also [NOTICE](NOTICE). The Disclaimer of Warranty (section 7) and Limitation of Liability (section 8) of the license apply together with [DISCLAIMER.md](DISCLAIMER.md).

Servicebok is free and non-commercial. It accepts no payments, donations or sponsorship, and shows no advertising.

## Contributing

Corrections with better public sources are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. In particular, never paste text or tables from copyrighted service manuals.
