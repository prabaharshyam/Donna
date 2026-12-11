# CV Tweak Autofill (Chrome extension)

Fills job application forms on Greenhouse, Lever and Ashby with the contact details from
the resume a person made on cvtweak.in. It only fills empty fields and never submits.

How it works:

1. `sync.js` runs on cvtweak.in. It reads the active resume from the browser's local storage
   and saves name, email, phone, location, links, current title and company in the extension's
   own storage (`chrome.storage.local`). Nothing leaves the computer.
2. On a job form, the person clicks the extension icon, then **Fill this application**.
   `popup.js` injects `fillForm`, which matches fields by their label, name and autocomplete
   attributes, fills the empty ones, and outlines them in blue for 4 seconds.

## Try it locally (2 minutes)

1. Open `chrome://extensions` in Chrome and switch on **Developer mode** (top right).
2. Click **Load unpacked** and choose this `extension` folder.
3. Open https://cvtweak.in/resume-builder once (with a resume filled in).
4. Open any Greenhouse, Lever or Ashby application form, click the extension icon, then **Fill this application**.

## Publish to the Chrome Web Store

1. Sign in at https://chrome.google.com/webstore/devconsole with the company Google account.
   Pay the one-time US$5 registration fee and verify the contact email.
2. Click **New item** and upload `cvtweak-autofill-1.0.0.zip`.
3. **Store listing** tab:
   - Name: `CV Tweak Autofill`
   - Summary: `Fill job applications on Greenhouse, Lever and Ashby with your CV Tweak resume. You check and submit.`
   - Description: use the text below.
   - Category: `Tools` (or `Workflow & Planning`). Language: English.
   - Icon: `icons/icon128.png`. Add at least one 1280×800 screenshot of the popup over a job form.
   - Homepage URL: `https://cvtweak.in/jobs`. Support URL: `https://cvtweak.in/contact`.
4. **Privacy** tab:
   - Single purpose: `Fills job application forms with the user's own resume details from CV Tweak.`
   - Permission reasons:
     - `storage`: keeps the user's contact details on their computer so the popup can fill forms.
     - `activeTab` and `scripting`: when the user clicks Fill, types their details into the form on the page they have open.
     - Host permissions (greenhouse.io, lever.co, ashbyhq.com): fills application forms that companies embed from these job boards on their own careers pages.
     - Content script on cvtweak.in: reads the resume the user saved there.
   - Remote code: **No**.
   - Data usage: tick **Personally identifiable information** (name, email, phone, address), then tick all three
     confirmations (not sold, not used for unrelated purposes, not used for credit decisions).
   - Privacy policy URL: `https://cvtweak.in/privacy`.
5. **Distribution**: Public, all regions. Click **Submit for review**. Review usually takes 1–7 days.

### Listing description

> Applying to many jobs means typing the same details again and again. CV Tweak Autofill fills
> them for you.
>
> 1. Make or open your resume on cvtweak.in (free).
> 2. Open a job application on Greenhouse, Lever or Ashby.
> 3. Click the extension, then "Fill this application".
>
> Your name, email, phone, location, LinkedIn, GitHub and website are filled into the empty
> fields. Nothing you already typed is changed. You check every field, attach your resume and
> press submit yourself. The extension never applies for you.
>
> Private by design: your details stay on your computer. The extension sends nothing to CV Tweak
> or anyone else.

## Releasing an update

Bump `version` in `manifest.json`, zip the folder contents again (manifest at the zip's top level),
and upload the zip under **Package** in the developer console.
