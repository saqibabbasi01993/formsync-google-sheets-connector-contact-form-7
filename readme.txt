=== FormSync - Google Sheets Connector for Contact Form 7 ===
Contributors: skfreelancers, saqibabbasi
Tags: contact form 7, google sheets, spreadsheet, cf7, integration
Requires at least: 6.2
Tested up to: 7.2
Requires PHP: 7.4
Requires Plugins: contact-form-7
Stable tag: 1.2.2.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Save Contact Form 7 entries to Google Sheets automatically. Pick a sheet for each form and choose which field goes in which column.

== Description ==

Someone fills in your contact form. A moment later, their answers are in your Google Sheet as a new row. That is what FormSync does.

You no longer have to copy entries out of emails, and your team can work from a sheet they already know. Each form can have its own spreadsheet, so contact messages, quote requests and job applications stay apart.

= Watch the setup video =

This video takes less than five minutes and shows the whole setup, from the Google account to the first entry in your sheet.

https://www.youtube.com/watch?v=_lBr9Qohrec

= What you can do with it =

* **Give every form its own sheet.** You will find a new "Google Sheets" tab when you edit a form in Contact Form 7. Pick the spreadsheet and the worksheet from a list, or paste a link.
* **Let it sort out the columns, or do it yourself.** FormSync looks at the first row of your sheet and matches it with your form fields. If a column is missing, it adds it for you. You can also type your own column names, change their order, and leave out fields you do not need.
* **Put the newest entry on top.** Add new rows at the bottom, or right under your header row. If you keep title or note rows at the top of the sheet, they stay where they are.
* **Add extra details.** Date and time are included by default. You can also add the page address, the visitor's IP address, the logged-in user and more. These extras stay off until you tick them.
* **Handle uploaded files.** Save only the file name, or add a link to a copy of the file.
* **See what went wrong.** If an entry could not be sent, the Error Logs screen tells you why in plain words.

= What happens if Google is not available? =

Your form keeps working. Visitors still see the normal "thank you" message and Contact Form 7 still sends its email. FormSync writes the problem to the Error Logs. It does not send that entry again later, so use the email to add the row by hand.

= How to connect your Google Sheet =

You do this once, and it takes about ten minutes. If you would rather watch than read, the video above shows the same steps. FormSync signs in with a "service account". Think of it as a helper with its own email address: it can only open the sheets you share with it. It belongs to your own Google account, so your entries go straight from your website to your sheet and never pass through us.

**Part 1: Create the helper account in Google**

1. **Create a project.** Open [this Google Cloud page](https://console.cloud.google.com/projectcreate) and sign in with your Google account. Type a project name, for example "My website", and click Create. Wait a moment, then check that the name of your new project is shown at the top of the page. If you see another name, click it and choose your project.
2. **Turn on two services.** Open the [Google Sheets API](https://console.cloud.google.com/apis/library/sheets.googleapis.com) page and click Enable. Then open the [Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com) page and click Enable there too. Sheets lets FormSync add rows. Drive is only used to show you a list of your sheets.
3. **Create the service account.** In the Google Cloud menu, go to IAM & Admin > [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) and click Create service account. Type a name, for example "formsync", and click Done. You can skip the optional steps about roles.
4. **Download the key.** Click the email address of your new service account and open the Keys tab. Click Add key, then Create new key. Choose JSON and click Create. A small file is saved to your computer. You can only download it once, so keep it safe and treat it like a password.

**Part 2: Connect your website**

1. In WordPress, go to FormSync > Google Connection.
2. Choose the JSON file and click Upload and connect.
3. The screen now shows the email address of your service account. Copy it.

**Part 3: Share your sheet**

1. Open your Google Sheet and click Share.
2. Paste the email address, choose Editor, and share it. This is the step people forget most often. Without it, FormSync cannot see your sheet.

**Part 4: Connect your form**

1. Go to Contact > Contact Forms, edit your form, and open the Google Sheets tab.
2. Tick "Enable Google Sheets Integration", then pick your spreadsheet and worksheet.
3. Click Save Settings and send a test entry from your website.

Open your sheet and you will see your test entry as a new row.

**Trademarks**

FormSync is an independent plugin. It is not affiliated with, endorsed by or sponsored by Google LLC or the Contact Form 7 project. Google Sheets and Google Drive are trademarks of Google LLC. Contact Form 7 is developed by Takayuki Miyoshi. These names are used only to describe what the plugin works with.

**What the logs contain**

The logs only say which form and sheet had a problem, what kind of problem it was, and the names of the fields. What your visitors typed, their files and your Google key are never written to the logs.

== External services ==

This plugin connects to Google APIs to send form submissions to Google Sheets. It only contacts Google when an administrator configures or tests a connection in wp-admin, and when a visitor submits a Contact Form 7 form that has a Google Sheets integration enabled. Front-end pages never contact Google.

* **Google OAuth 2.0 token service** (`https://oauth2.googleapis.com/token`): used to obtain a short-lived access token. It receives a request signed with your service account's private key (the key itself is never sent) and the requested permissions (Google Sheets and read-only Drive metadata).
* **Google Sheets API** (`https://sheets.googleapis.com`): used to read spreadsheet and worksheet details, read the header row, create missing headers and append rows. When a form is submitted, the values of the fields and metadata you mapped for that form are sent to the spreadsheet you selected.
* **Google Drive API** (`https://www.googleapis.com`): used only to list the spreadsheets shared with the service account (names and IDs) so you can pick one from a dropdown.

These services are provided by Google LLC: [Google Terms of Service](https://policies.google.com/terms), [Google Privacy Policy](https://policies.google.com/privacy), [Google APIs Terms of Service](https://developers.google.com/terms).

== Privacy ==

Form entries are sent to the Google spreadsheet you choose. Please mention in your privacy policy that you store them in Google Sheets.

Extra details such as the IP address, browser or logged-in user are only sent if you tick them for a form.

When a file field uses a link option, a copy of each uploaded file is stored in `wp-content/uploads/skfss-uploads/` inside a folder with a random, unguessable name, and anyone with the link can open it. For private documents, choose "File name only".

To avoid duplicate rows, the plugin remembers for 90 days that an entry was sent. It stores a code that cannot be turned back into the entry, never the answers themselves.

== Installation ==

1. Make sure Contact Form 7 is installed and active.
2. In WordPress, go to Plugins > Add Plugin, search for "FormSync", then install and activate it. You can also upload the ZIP file there.
3. Go to FormSync > Google Connection and follow the steps on the screen. The same steps are explained under "How to connect your Google Sheet" in the description.
4. Share your sheet with the email address shown on that screen, and give it Editor access.
5. Edit a contact form, open its Google Sheets tab, tick the box to enable it, pick your sheet and save.
6. Send a test entry and check your sheet.

== Frequently Asked Questions ==

= My spreadsheet is not in the list. What should I do? =

FormSync can only see sheets that you have shared with your service account. Open the sheet in Google, click Share, and add the email address shown under FormSync > Google Connection as an Editor. Then go back to your form and click Refresh. You can also paste the link to your sheet instead of using the list.

= Google does not let me create a key. Why? =

Your organization is blocking it. Google does this by default for organizations created since May 2024, and some companies and schools switch it on themselves. Ask the person who manages your Google account to allow service account keys for your project. If you do not need a work account for this, create the project with a personal Google account instead.

= Do I have to pay Google? =

No. For normal website forms you can use the Google Sheets API and the Google Drive API free of charge.

= What happens if Google is down when someone sends a form? =

The visitor still sees the normal success message. You will find the problem under FormSync > Error Logs, on the Integrations screen and in the form's Google Sheets tab. FormSync waits 15 seconds at most, so a slow connection to Google never keeps your visitor waiting longer than that. Developers can change this time with the `skfss_submission_time_budget` filter.

= Why do some cells start with an apostrophe? =

It is there for safety. If someone types something that starts with =, +, - or @, a spreadsheet could treat it as a formula. The apostrophe makes sure it stays plain text. Normal phone numbers such as +44 20 7946 0000 are left as they are.

= Will FormSync change the columns I already have? =

No. Your existing headers stay as they are. If "Automatically create missing headers" is on, FormSync only adds new columns to the right.

= Can I have the newest entry at the top? =

Yes. In the form's Google Sheets tab, go to Row order and choose "Insert below the header row (newest first)". Each new entry goes right under your header row and the older ones move down.

If you have title or note rows under the header, set "Rows to keep at the top". For example, 3 means that rows 1 to 3 stay in place and new entries go into row 4. You can also choose "Same as the sheet's frozen rows".

One tip: older rows move down each time, so a formula that points to one fixed cell, such as =B2, will move with it. For totals, use the whole column, such as B2:B.

= What happens when I duplicate or import a form? =

The copy starts without a sheet, so two forms never write to the same place by accident. Open the Google Sheets tab of the new form to connect it.

= I used "Sheets Sync for Contact Form 7" or "Form2Sheet" before. Do I have to start again? =

No. FormSync is the new name of the same plugin and uses the same settings. Deactivate the old one, then activate FormSync. If both are active, FormSync waits and shows a message on the Plugins screen. Before you delete the old plugin, make sure "Delete plugin data when plugin is uninstalled" is not ticked.

= Will I lose my data if I delete the plugin? =

No, unless you tick "Delete plugin data when plugin is uninstalled" under FormSync > Settings. Your contact forms and your Google Sheets are never deleted.

== Screenshots ==

1. The Google Sheets tab in a contact form. Turn it on and pick your sheet.
2. Field mapping: choose which field goes in which column.
3. Row order and file options for each form.
4. The Google Connection screen with step by step instructions.
5. Connected to Google, with a successful connection test.
6. The dashboard shows your connection, connected forms and recent problems.
7. All your connected forms in one list.
8. The Error Logs tell you what went wrong and when.
9. Settings for new forms, logs and clean-up.

== Changelog ==

= 1.2.2.1 (December 26, 2026) =
* Tested with WordPress 7.2.
* Fix: after columns were moved in the sheet, submissions could go to the wrong columns for up to 5 minutes. The header row is now read for every submission.
* Fix: automatic matching could give a column to the wrong field (for example "your-name" to "First Name" when the form also has "first-name"). Exact matches now come first, and fields no longer share a column with checked metadata such as Submission Date.
* Fix: with automatic headers off, the first submission to an empty sheet was written to row 1, and later submissions failed. Row 1 now stays free for your headers.
* Fix: submissions could fail for some minutes after a worksheet tab was renamed.
* Fix: the Integrations screen could stop with a critical error when a connected form no longer existed.
* Privacy fix: no file copy is made any more for file fields that are not sent, for repeated submissions, or while Google is not connected.
* Fix: in "File name and link" mode, a link could appear next to the wrong file name when one of several files could not be copied.
* The tables on the Integrations and Error Logs screens now scroll on phones instead of widening the page.
* The options on the Settings screen are listed one per line again.
* Clearer texts in some messages and lists, and an easier setup guide with a video in the readme.

= 1.2.2 =
* Renamed to "FormSync - Google Sheets Connector for Contact Form 7". Settings, connections and integrations from the earlier "Sheets Sync for Contact Form 7" and "Form2Sheet" builds are kept.
* Admin notices now appear only on the plugin's screens and Contact Form 7 screens.

= 1.2.1 =
* Fix: with "Add to the bottom", a new submission could be placed in row 1 or at the top of the sheet when the header row was empty, rows were hidden or moved, or the sheet had blank rows. Rows are now always added after the last row that contains data.

= 1.2.0 =
* New: "Rows to keep at the top" for newest-first mode. Keep title or note rows under the header in place, or follow the sheet's frozen rows.
* Existing forms keep only the header row at the top, as before.

= 1.1.0 =
* New: optional "newest first" row order. Submissions can be inserted directly below the header row so the latest entry is always on top. Available per form, with a site-wide default for newly configured forms.
* Existing forms keep adding rows to the bottom until you change the setting.

= 1.0.0 =
* Initial release.

== Upgrade Notice ==

= 1.2.2.1 =
Tested with WordPress 7.2. Fixes wrong columns after moving sheet columns, failed submissions without headers or after renaming a tab, and a crash on the Integrations screen.

= 1.2.2 =
New name: FormSync. Settings, connections and integrations from earlier builds are kept.

= 1.2.1 =
Fixes "Add to the bottom" sometimes placing a submission at the top of the sheet. Recommended for all users.

= 1.2.0 =
Newest-first mode can now keep extra title rows or the sheet's frozen rows at the top. Existing forms are not changed.

= 1.1.0 =
Adds an optional "newest first" row order. Existing forms are not changed.

= 1.0.0 =
Initial release.
