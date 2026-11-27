# TheMoth Gumroad update manifest

`releases.json` is public metadata for the Windows VST3 update notice. It contains no installers, license keys, customer data, or download URLs. The plugin opens the buyer's Gumroad Library through its own fixed link.

`releases.win32` stays `null` until a newer Windows installer is available to buyers. After uploading and saving that installer on Gumroad, verify buyer access, then set this entry to a stable version and nonnegative build number, for example:

```json
{ "version": "1.0.5", "build": 10 }
```

The plugin shows a notice when the manifest version is newer than the installed version, or when the versions match and the manifest build is higher. Update this entry only for the Windows Gumroad channel. Local builds and Mac/App Store releases do not advance it.
