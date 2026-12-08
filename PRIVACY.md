# D3M-iCabbi privacy policy

D3M-iCabbi is a browser extension for fleet dispatchers. It displays attribute labels and configured Info box fields in iCabbi Dispatch, and opens Samsara at selected dispatch timestamps.

## What the extension uses

- The extension stores the selected company ID and a cached copy of the fleet configuration in local Chrome extension storage. These settings stay in that Chrome profile until the browser removes them or you remove the extension.
- It reads only the iCabbi Dispatch page information needed to display the overlay and identify the correct booking and vehicle for a clicked timestamp. For a booking lookup, it uses your signed-in iCabbi session and sends the relevant booking number or time window to your iCabbi portal. Booking details read during the lookup are used in the browser and are not saved by the extension.
- It downloads fleet settings from the public D3M-iCabbi settings repository on GitHub. Requests identify the configuration file being requested and contain no iCabbi booking details.
- When you open Samsara from a timestamp, the destination URL includes the mapped Samsara vehicle ID and selected timestamp. To select nearby footage, the extension uses your signed-in Samsara session to read timeline timestamps and move between trips for the same vehicle. It compares timestamps in the browser and selects a timeline item in Samsara. The extension does not read login credentials, download footage, or send Samsara timeline data to the developer. Samsara applies its own access controls and privacy practices.

D3M-iCabbi does not run advertising or analytics. It does not send booking details to a D3M-iCabbi server or sell user data. iCabbi, Samsara, GitHub, and Chrome handle their own services under their own policies.

For questions, contact the extension publisher through its Chrome Web Store listing.
