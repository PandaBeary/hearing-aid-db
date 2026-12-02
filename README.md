# Hearing Aid Database (working prototype)

A simple program for hearing clinics. Your schedule, patient files, hearing tests, quotes, payment plans and the paperwork from the hearing aid manufacturers, all in one place. With more upcoming features to allow faster and efficient work flow!

This is a free demo. Try it, then [tell me what you think](https://github.com/PandaBeary/hearing-aid-db/issues/new/choose).

> **Please note: all prices in this demo are made up. They are NOT real prices**, and don't match any clinic or hearing aid manufacturer.

| | |
|---|---|
| **Try it in your browser** | [Open the demo](https://pandabeary.github.io/hearing-aid-db/app.html) (Chrome or Edge, nothing to install) |
| **Windows program** | [Download for Windows](https://github.com/PandaBeary/hearing-aid-db/releases/latest/download/Hearing-Aid-Database-Demo-Setup.zip) (Windows 10 or 11, 64-bit). It's version 1.9.3, the same as the browser version, and it updates itself. |
| **Tutorial** | [How to use it, step by step](https://pandabeary.github.io/hearing-aid-db/tutorial.html) |
| **Project page** | [pandabeary.github.io/hearing-aid-db](https://pandabeary.github.io/hearing-aid-db/) |

![The week calendar with this week's visits](docs/img/schedule.webp)

## What makes it different

Most clinic software helps you book visits and keep patient files. This one also reads the paperwork from most of the manufacturers, and helps patients understand their hearing and their choices.

- **Reads the manufacturers' invoices:** drop in an invoice, credit or repair PDF. It finds the patient, hearing aids, serial numbers and warranty dates.
- **Checks every statement:** each monthly statement is compared with last month's. A line that shows up twice is flagged.
- **Reads new price lists:** it finds each model's new price and shows what changed. Nothing changes until you press Apply.
- **Finds the best match:** in the hearing consult, a few questions about the patient's day rank the newest hearing aids from 7 manufacturers.
- **Shows your real costs:** prices come from your own price list, after ADP, with a payment plan example.
- **Spots demo hearing aids:** in records from Noah, a serial number used by 3 or more people is marked as a clinic demo.

| Task | The usual way | With this program |
|---|---|---|
| Invoices | Typed in, or filed on paper | Read from the PDF for you |
| Monthly statements | Checked by hand, line by line | Compared with last month for you |
| New price lists | Prices retyped one at a time | Read from the PDF, then you approve |
| Choosing hearing aids | Paper forms or one manufacturer's guide | Questions that rank 7 manufacturers |
| Costs during the consult | Looked up on a separate sheet | Your own prices, after ADP, on screen |

We don't know of any other program, free or paid, that reads the hearing aid manufacturers' invoices for you. Know of one? [Tell me](https://github.com/PandaBeary/hearing-aid-db/issues/new/choose).

## What it does

- **Schedule:** day, week and list views. Shows your Blueprint OMS calendar too.
- **Patient files:** details, visits, hearing tests, notes, payment plans and hearing aids on one page.
- **Hearing tests:** click the chart or type the numbers, then print a clean copy.
- **Hearing consult:** a big-screen, step-by-step talk that explains the results in plain words.
- **Prices and quotes:** a price list with each hearing aid's specs, a price guide for patients, and side-by-side quotes.
- **Orders:** step-by-step orders for every manufacturer. The patient's details fill in, and the program writes the order sheet and the email for you.
- **Payment plans:** the schedule fills in by itself, and late payments stand out.
- **Paperwork:** drop in invoices, credits, repairs, statements and rebates as PDFs.
- **Phone view and email reminders:** in the Windows program.

## Install it on Windows

1. Download [Hearing-Aid-Database-Demo-Setup.zip](https://github.com/PandaBeary/hearing-aid-db/releases/latest/download/Hearing-Aid-Database-Demo-Setup.zip). If your browser says the file isn't commonly downloaded, choose **Keep**.
2. Open the zip file and double-click **Hearing-Aid-Database-Demo-Setup**.
3. If a blue box says **Windows protected your PC**, press **More info**, then **Run anyway**.
4. Press **Next** and **Install**. A shortcut appears on your desktop.

**Have an older version?** Install the new one the same way. Your records stay safe.

**Updates:** from version 1.9.3 on, the program checks this website when it opens. If there's a newer version, it asks if you want to update. You can also pick **File > Check for updates**. It only downloads the new screens. Your records never leave your computer.

**Why does Windows warn me?** Windows warns about programs that aren't signed with a paid certificate. This one isn't signed yet, so Windows shows "Unknown publisher". The publisher is PandaBeary.

## Your records stay with you

- There's no account and no cloud. Records stay on the computer you use.
- The sample patients are made up.
- This demo is for trying it out. Please use made-up patients, not real ones.

## What's coming next

Plans can change, and your feedback helps decide what comes first.

1. **Fills in other forms for you.** Forms from funding programs, insurers and others fill in from the patient's file. If something comes out wrong, you can fix it right on the form before you print or send it.
2. **Admin and staff roles.** An admin picks which tabs each person sees. For example, the front desk could see the schedule and patients, but not accounting.
3. **Order hearing aids straight from the program.** Orders by email are already in the demo, written up for you. Next is ordering straight from the program, but only if a manufacturer approves it or partners with it. Their order papers and invoices would then be saved to the patient's file automatically, when the manufacturer makes them available. It will auto-detect the appropriate manufacturer forms if needed.
4. **Invoice and payment tracking.** Make invoices and receipts for patients, and keep track of their payments. See at a glance what's been paid and what's still owing.
5. **Third-Party.** Tutorial/assistance of how different third-party works with steps, prices, and interval of dates for allowed payments; with forms and auto-fill available.

No hearing aid manufacturer has approved or partnered with the program yet. Something else you'd like to see? [Suggest an idea](https://github.com/PandaBeary/hearing-aid-db/issues/new/choose).

## Feedback

Something confusing, broken, or missing? [Give feedback or suggest an idea](https://github.com/PandaBeary/hearing-aid-db/issues/new/choose). The forms need a free GitHub account. Please don't put real patient details in them.

## Terms and Misc Info

- **Free to try, all rights kept.** Please don't copy, change, share or sell it, or put it on another website. Share a link to this page instead. The browser version only runs from this project's official page.
- **As is.** It's a demo, so it may have mistakes, and it comes with no promises.
- **Not medical advice.** It helps with paperwork and explanations. It doesn't replace your training or judgement. Check every result before you use it.
- **Not connected to any company.** It isn't made by, approved by or connected to any hearing aid manufacturer, Blueprint OMS, or HIMSA (Noah). Brand names belong to their owners and only say what the program works with.
- **Privacy.** No account, no tracking, no ads. Your records stay on your computer.

## License

Copyright 2026 PandaBeary. All rights reserved. You're welcome to download the demo, use it to try it out, and give feedback. Please don't copy, change, share or sell it without asking. See [LICENSE](LICENSE) for the full terms, and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the open-source parts it uses.
