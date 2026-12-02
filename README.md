# Windows image build examples

> **Maintenance status:** Historical examples. Retained for reference and no longer actively maintained.

[Office365ProPlusRDS.xml](Office365ProPlusRDS.xml) is a historical Office Deployment Tool configuration for installing 64-bit Microsoft 365 Apps on a shared Remote Desktop Services image.

| Area | Configured behaviour |
| --- | --- |
| Office and languages | Installs `O365ProPlusRetail`, matches the OS and previous MSI languages and excludes Access, Groove, Lync, OneDrive, Teams and Publisher. |
| Activation | Enables Shared Computer Licensing and disables automatic activation and device-based licensing. |
| Install source | Uses `C:\Apps\Office` as its source path, with CDN fallback configured. |
| Updates | Disables Office updates in this configuration. Plan how you will service Office on the finished image. |
| Installer impact | Runs without UI, can migrate Office architecture, forces Office applications to close and requests removal of existing MSI-based Office. |

Before reuse, review the legacy `Broad` channel value, product, language and app choices, source path, and Shared Computer Licensing entitlement. Test on a disposable image VM. With the current Office Deployment Tool extracted, keep the XML alongside `setup.exe` and pass it to the tool using its `/configure` option.
