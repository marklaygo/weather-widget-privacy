# Privacy Policy — Weather Widget

Last updated: 30 November 2026

## What the app does

Weather Widget is an Android home-screen widget plus a small companion app. It shows the time, current weather, a short forecast, your next alarm, and your next calendar event. Weather comes from Open-Meteo.

There are no accounts, no sign-up, no ads, no analytics, and no tracking. The app does not read your device's GPS or location sensors. You choose a place by typing a city, place name, or street address.

## Data used

**The place you choose.** When you type a place, the app asks your device's built-in geocoding service to turn that text into coordinates. If that returns nothing, it asks Open-Meteo's geocoding service instead. You pick a result, and the app saves its name and coordinates on your device. Those coordinates are used to fetch the weather. The app does not ask for permission to use your device location and never reads it.

**Weather requests.** Fetching the forecast sends only the coordinates of the chosen place, the units you picked, and the timezone request. It does not send your name, email, account, device identifier, or the text you typed.

**Calendar (optional).** If you grant calendar access, and a Weather Widget is on your home screen, the app reads your next event to show it on the widget: the event title, start and end time, and whether it is an all-day event. It looks from 31 days back to 7 days ahead, skips cancelled events and declined invitations, and leaves the event on your device. Calendar access is never requested unless you tap the button in Settings, and everything works without it.

**Alarm.** The widget shows the time of your next alarm. Reading it needs no permission.

**Settings.** Units, refresh interval, display options, and the chosen place are stored on your device.

## What is shared and with whom

- **Open-Meteo** receives the coordinates of your chosen place and your unit choice to return a forecast. Open-Meteo is a public weather API and needs no account.
- **Open-Meteo's geocoding service** receives the text you typed, plus your device language, only when your device's own geocoder found nothing.
- **Your device's geocoding service** receives the text you typed for the first lookup. This is provided by Android and your device maker; the app does not control which company operates it, and on many phones it sends the text to that company's servers.

Nothing is shared with anyone else. No analytics, advertising, crash-reporting, social, or data-broker services are used. Data is not sold.

## Storage and deletion

Your chosen place, settings, the cached forecast, the next alarm time, and the next calendar event are stored in the app's private storage on your device. The widget draws from that cache.

This data is excluded from Android cloud backup and from device-to-device transfer.

The app has no server that keeps your data. Each weather or place lookup is a one-off request; the developer does not receive or retain anything.

To delete the data: choose a different place in Settings, remove the widget, or go to Android Settings → Apps → Weather Widget → Storage and tap Clear storage. Uninstalling the app deletes everything. There is no in-app export or erase button because there is nothing stored anywhere else.

## Third parties

Weather data and place lookup use **Open-Meteo**, subject to its terms: <https://open-meteo.com/en/terms>. The app sends Open-Meteo only the coordinates of the place you chose (or the text you searched), not who you are.

Your device's own geocoding provider is a separate service controlled by Android and your device maker, not by this app.

## Children

The app is not directed at children and is not designed to appeal to them. It collects no data from anyone, children included, because it has no accounts and sends no personal identifiers.

## Changes

If this policy changes, the new version will be posted on this page with a new date. Significant changes will be noted here.

## Contact

Questions about this policy: **admin@sn127.com**
