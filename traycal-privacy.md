# Weekpip — Privacy Policy

_Last updated: November 18, 2026_

Weekpip ("the app") is a Windows app that shows the current week number in the notification area of the taskbar and opens a month calendar with week numbers, public holidays and an agenda read from calendar links (ICS) or .ics files that you add.

**What we collect:** nothing. The app does not collect, store on our servers, transmit or sell personal information. It has no account system, no analytics and no advertising.

**Calendar links and files:** you can add calendar links (ICS) exported from your calendar service, or .ics files on your PC. The app only reads them; it never changes, uploads or shares your calendars.
- A calendar link usually contains a private key. The app stores each link encrypted with Windows data protection for your Windows account (it cannot be read by other users or on another PC) and shows only the domain name on screen.
- Calendar files are read where they are; the app keeps only their location in its settings so it can read them again when they change.

**Network:** the only connections the app makes are to the calendar links you add, to download the calendar (read-only, over https only). It sends a normal web request with the app's name in the User-Agent header and, when it already has a copy, the validators the server gave last time (ETag / Last-Modified) so an unchanged calendar is not downloaded again. No cookies, user names or passwords are sent, and redirects to non-https addresses are refused. Like any web request, the calendar server can see your IP address and when the calendar was fetched; how it handles that is described by your calendar service. If you add no calendar link, the app makes no network connection at all. Week numbers, holidays and lunar dates are computed on your PC.

Purchases of the optional "Pro" upgrade are handled entirely by the Microsoft Store under Microsoft's privacy statement (https://privacy.microsoft.com/privacystatement); we never see your payment details.

**Local data:** the app stores the following in your Windows user profile (AppData), only on this PC: its settings (including the encrypted calendar links, the calendar names and colors you choose, and which reminders were already shown), a copy of each calendar downloaded from a link (encrypted for your Windows account) so the agenda also works offline, and a small diagnostic log. Uninstalling the app removes all of it. The log never contains calendar links, file names, event titles or other calendar content: only HTTP status codes, sizes, event counts, durations and error types.

**Reminders (Pro):** reminders are shown by the app itself on your PC; nothing is sent to any notification service.

**Location:** the app does not use your location. Your country for public holidays is suggested from your Windows region settings and can be changed at any time.

**Children:** the app does not knowingly collect information from anyone, including children.

**Changes:** if this policy changes, the updated version will be published at this address with a new date.

**Contact:** luzartstudio.apps.support@gmail.com
