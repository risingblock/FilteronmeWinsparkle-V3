Updates for Filteronme Windows V3
https://github.com/risingblock/FilteronmeWinsparkle-V3/releases/latest/download/Filteronme.msi

## download/latest.json (new downloads only)

The Filteronme Setup stub (`FilteronmeWindows-V3 stub/`) reads `download/latest.json` to find the newest MSI for new downloads.

It is separate from `appcast.xml`, which installed apps read for auto-update. Editing `download/latest.json` never updates installed apps.

Regenerate it for each release with `FilteronmeWindows-V3 stub/make-download-manifest.ps1`, after the MSI release asset is public.

To roll back new downloads, point it at an older release.
