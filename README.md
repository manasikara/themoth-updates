# TheMoth Gumroad update manifest

`releases.json` contains public metadata for the Windows (`win32`) and macOS (`darwin`) Gumroad editions. No installers, credentials, customer data or download URLs belong here. The app provides its own link to the Gumroad Library. App Store updates remain separate.

Update only the platform confirmed available to buyers on Gumroad. Use a stable three-part version, an increasing integer build and concise customer-facing notes. A null entry means no release is announced. Keep the whole JSON below 4096 bytes.

The app compares version first and build second. A matching installation stays silent. The installed build's What's new card uses local text independent of these online notes. Local builds alone never advance this manifest.
