# Bike Shop Invoices

An iPhone app (React + Vite, wrapped with Capacitor) for bicycle repair shops. It covers the shop's
paper repair order: customer and 2nd authorized contact, bikes and serial #, received/promised times,
service performed, parts (qty, part no., condition N/U/R/RC, warranty), labor (flat/hourly), other
charges, tax, estimate choice, retain/destroy parts, guarantee and authorization.

No signup is required. New users start with blank shop and payment details, no saved orders,
and zero tax rates. The welcome guide links to optional shop setup in **Settings**, or users can
start an invoice immediately. Existing saved shop details and invoices are preserved on upgrade.
Settings save automatically; tap **Save** on Edit or Send to add or update an invoice in Orders.
Choose a payment method before marking an invoice paid. Amounts are in USD.

Invoices, draft recovery, shop details, and preferences use local storage on the device; there
is no app account, backend, or automatic cloud sync. Messages, reports, and backups leave the app
only through user-initiated sharing/export. Apple Intelligence questions use the on-device model.
Export invoice backups before changing phones or removing the app: those backups include saved
invoices only, not draft recovery, shop settings, or custom pick lists.

**Send** texts the invoice to the customer's phone through Messages, with the total, the shop's Zelle
contact and a payment link (set on the **Settings** tab; `{amount}` and `{invoice}` in the link are filled in).

**Face ID protection is optional and off by default**, including when upgrading from the old PIN.
Enable **Require Face ID for Income** on the **Settings** tab in the installed iPhone app. Turning it
on or off requires a fresh Face ID match; there is no app PIN or device-passcode fallback. When enabled,
Income and the owner income-tax rate lock when you leave their tab or background the app. Set up Face ID
in iPhone Settings first and allow Bike Invoices to use it. On lockout, unlock the iPhone itself with its
passcode before trying Face ID again. Browsers and devices without Face ID cannot enable protection;
if it was already enabled, they keep Income locked. With protection off, Income opens directly.
**Settings** also contains shop/payment details, custom pick lists, and invoice backup export/import.
This is a screen privacy lock, not storage encryption: orders and exported backups contain financial data.
Mark it paid by Zelle, link, cash or card when the money arrives. Everything is stored on the phone.

**Income → Export & share** creates tax-year CSV and PDF sales reports. Select the calendar year,
then share to an available iPhone app (Mail, Messages, Files, etc.); browsers download when file sharing
is unavailable. Reports include annual/monthly totals and paid-invoice detail in USD, counted by local
payment date, using payment snapshots when available. Customer names, contact details and repair notes
are omitted. Sales tax is separate from net sales. These are cash-basis sales summaries for CPA review,
not tax returns or direct TurboTax imports: expenses, deductions and unrecorded refunds are not tracked.
Export is blocked when stored invoices are unreadable, to avoid reporting incomplete totals.

```sh
npm ci
npm run dev      # browser version; open the Network URL on a phone on the same Wi-Fi
npm run build    # type-check + production build into dist/
npm test         # vitest: totals, message text, storage, and UI flows
npm run ios      # rebuild, sync into ios/, open Xcode (Run onto the connected iPhone)
```

## Release 1.0.0

Requires iOS 15.4 or later: invoice writes need Web Locks. Apple Intelligence additionally
requires a supported device with iOS 26 or later and Apple Intelligence enabled.
Use Node 22.12+ (or a newer supported LTS) for the build tools. Native version is 1.0.0, build 1;
choose a higher build number if App Store Connect already contains build 1.

Invoice backup export uses the native share sheet on iOS and a download or file share in browsers.
Malformed recovery drafts are validated before rendering. Their original bytes are retained under
`bike-draft-unreadable` in local storage; this recovery copy is not included in invoice backups.
Invalid payment dates and overflowing totals block saving/import and tax exports, preserving original data.

Before App Store submission, configure the intended Apple Developer team, provision this bundle ID,
and create or select its App Store Connect record. Supply a public privacy-policy URL and support URL,
add the privacy-policy link in Settings, complete privacy/age-rating/export-compliance declarations,
and provide iPhone and iPad screenshots. No URLs or legal declarations are invented by this repo.
A successful local build alone is not an App Store validation or upload.

Production dependencies have no reported npm audit vulnerabilities after the release updates.
The remaining moderate advisory is in the Capacitor CLI → xcode → uuid build-tool dependency chain;
no forced downgrade or untested transitive major-version override is applied.
