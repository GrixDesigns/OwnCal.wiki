# OwnCal Privacy Policy

Effective date: 19Oct2026

OwnCal ("the app") is a calorie-logging application. This policy describes how the app handles your data. The short version: **the app collects no data, has no account system, contains no ads or analytics, and stores everything locally on your device.**

## Data we collect
Data we collect: None. OwnCal does not collect data for GrixDesigns or operate any OwnCal server. Optional features may transmit limited data directly to third-party or self-hosted services you configure.

## Data stored on your device
The app stores your entries (food name, calories, timestamp, and optional product/serving details) and your settings (daily goal, display preferences, Health Connect toggle, and, if you configure AI Vision, your AI endpoint URL, model name, and API key) in a local database on your device. This data:

- Is under your control and is only accessible on your device.
- Can be exported at any time via Settings → Export CSV.
- May be included in standard Android device backups if you have those enabled (you can control this in your device settings).
- Is deleted when you uninstall the app.

## Network communications (all user-initiated)
The app makes no network requests unless you actively use a feature. When you do, the following information is sent:

1. **Barcode scanning and food search (Open Food Facts).** When you scan a product barcode or search for a food, the barcode number or your search term is sent over HTTPS to the Open Food Facts public API (world.openfoodfacts.org or world.openfoodfacts.net). Product data is provided by Open Food Facts under the Open Database License (ODbL). Open Food Facts' own privacy policy governs their handling of that request.
2. **AI photo analysis (your endpoint only).** If and only if you configure an AI endpoint in Settings, a photo you take, any optional context text you enter (e.g. “breakfast burrito, large portion”), and your API key, if provided, are sent to the endpoint URL you entered. This data is not sent to us or to any service other than the endpoint you configured. If you point the endpoint at a server on your own local network, the photo travels over that connection (unencrypted HTTP is only used for user-configured local addresses; all standard providers use HTTPS).
3. **Health Connect (opt-in).** If you enable Health Connect sync in Settings, the calorie amount of each entry is written to the Health Connect store on your device, which is a system feature of your phone. We do not access Health Connect data.

## Permissions
- **Camera** — used only when you actively scan a barcode or take a photo for AI analysis.
- **Internet** — used only for the user-initiated requests described above.
- **Health Connect (write nutrition)** — used only if you grant it and enable sync in Settings.

## Children
The app is not directed at children under 13, and we do not knowingly collect any information from children. (The app collects no information at all.)

## Data you share with others
You may export your data to a CSV file or import a CSV file you obtain elsewhere. You are responsible for how you handle exported files.

## Changes to this policy
If we make material changes to this policy, we will update the effective date above and the policy in the Play Store listing.

## Contact
Questions about this policy: madebymike5@gmail.com
