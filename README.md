# WikiFint LeadRadar Pro: Google Maps lead extractor for Windows

[![Website](https://img.shields.io/badge/Website-leadradar.pro-2563eb?style=flat-square)](https://leadradar.pro)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-2563eb?style=flat-square)](https://leadradar.pro/download)
[![Price](https://img.shields.io/badge/Price-%2449%20once-10b981?style=flat-square)](https://buy.wikifint.com/l/wikifint-leadradar)

LeadRadar Pro is a Windows desktop app for building local business lead lists from Google Maps. You type a business type and a city, for example "dentist" and "Manchester". The app opens Google Maps on your own PC, collects the businesses it lists and saves them to a CSV file.

This repository holds the product page and images. The app itself is commercial and closed source; download it from [leadradar.pro/download](https://leadradar.pro/download).

![LeadRadar Pro v3 (illustration with example businesses)](assets/leadradar-v3.jpg)
*Illustration. The businesses and phone numbers shown are examples, not real records.*

---

## What you get for each business

| Column | What it contains |
| :--- | :--- |
| `Company`, `Category` | Business name and Google Maps category |
| `Phone`, `Website` | As listed on Google Maps |
| `Email` | A public email address found on the business's own website, if there is one |
| `Address`, `City`, `State`, `Postcode`, `Country` | From the Google Maps address. Some service-area businesses (plumbers, for example) hide their street address; then the city and state come from your search and the postcode stays empty |
| `Rating`, `Reviews` | Star rating and number of reviews |
| `Cid`, `MapsUrl` | Google's place ID and a link to the business on Google Maps, useful for removing duplicates |
| `Keyword`, `Location` | The search that found it |

**About emails:** LeadRadar checks each business's website for a public email address. In our December 2026 test of 100 leads in the UK, US, Canada, Australia and India, about 4 in 10 businesses had one. Businesses without a website, or without an email on it, will have an empty `Email` column.

**Accuracy check:** in the same test we opened each lead on Google Maps and compared the name and phone number: 99 of 100 matched (the one difference was a business that shows two different phone numbers on Google).

## How it works

1. Download and install the app from [leadradar.pro/download](https://leadradar.pro/download) (Windows 10 or 11).
2. Open LeadRadar Pro. It opens in your web browser on your own PC.
3. Pick a country, enter a business type and one or more cities, and press Start.
4. Leads appear as they are found. Export them to CSV for Excel, Google Sheets or your outreach tool.

The first 20 leads are free on each PC, without a card or sign-up. You can also see sample data from our database in your browser at [leadradar.pro/demo](https://leadradar.pro/demo).

## Good to know before you buy

- **Windows only for now.** There is no Mac or Linux version yet.
- **Your PC has to stay on** while LeadRadar collects leads. It is not a cloud service.
- **No Google API key and no monthly fee.** It uses Google Maps in a browser on your PC (Microsoft Edge or Google Chrome).
- **Speed depends on Google and your connection.** In our tests, 20 leads took between about 10 seconds and 1 minute, including the website email check.
- **Windows SmartScreen warning:** the installer is not code-signed yet, so Windows may show "Windows protected your PC". Click "More info", then "Run anyway". Step-by-step pictures are on the [download page](https://leadradar.pro/download).
- **Tested countries:** UK, USA, Canada, Australia and India. Other countries work on Google Maps too, but we have not checked their address formats as closely.
- **Use the data responsibly.** When you contact businesses, follow the anti-spam and privacy rules that apply to you (for example CAN-SPAM, GDPR or PECR).

## Price and license

- **$49 once** for a lifetime license. One license works on **2 Windows PCs**.
- No subscription, no credits.
- **Refund:** full refund within 7 days of purchase if you have extracted fewer than 1,000 leads. Details: [leadradar.pro/refund](https://leadradar.pro/refund).
- Buy: [buy.wikifint.com/l/wikifint-leadradar](https://buy.wikifint.com/l/wikifint-leadradar). After purchase, paste the license key from your receipt into the app under "Enter License" (app version 3.0.2 or later), or open [leadradar.pro/redeem](https://leadradar.pro/redeem) to swap it for a `RADAR-PRO-...` key.
- AppSumo codes are also redeemed at [leadradar.pro/redeem](https://leadradar.pro/redeem).

## Privacy

Your searches and leads stay on your PC. The app contacts our server only to activate your license and to check it once a day; that check sends the license key, a machine ID, the app version and the number of leads extracted on that PC (used for the refund rule). Full policy: [leadradar.pro/privacy](https://leadradar.pro/privacy).

## Support

- Email: [support@wikifint.com](mailto:support@wikifint.com)
- Website: [leadradar.pro](https://leadradar.pro)

---

LeadRadar Pro is made by WikiFint Technologies Ltd., Kolkata, India. Google Maps is a trademark of Google LLC; LeadRadar is not affiliated with or endorsed by Google.
