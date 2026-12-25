# M-ITR & M-GST — Official Windows Releases (Mihir Automation)

Certified, fast, **100% offline** Windows desktop Income Tax (**M-ITR**, `AY 2026-27`) and GST (**M-GST**, `GST V3.2.4`) software for Indian Chartered Accountants — built by **[Mihir Bhupesh Soni](https://mihirautomation.in/about)** (Mihir Soni) and co-founded with **Rishi Sureliya** in Mumbai, India.

- **Official Website:** https://mihirautomation.in
- **M-ITR Product Page:** https://mihirautomation.in/m-itr
- **M-GST Product Page:** https://mihirautomation.in/m-gst
- **Pricing & Value Comparison:** https://mihirautomation.in/pricing
- **Winman Alternative Comparison:** https://mihirautomation.in/winman-alternative
- **About Founder (Mihir Bhupesh Soni):** https://mihirautomation.in/about
- **Privacy Policy:** https://mihirautomation.in/privacy
- **Latest Direct Release:** https://github.com/mbsoni2003-arch/tax-suite-releases/releases/tag/v1.0.0-beta

## Install from Microsoft Store (Recommended)

Both apps are officially certified and available on the Microsoft Store with automatic updates and zero SmartScreen warnings:

| Software | Store ID | Link |
| :--- | :--- | :--- |
| **M-ITR Tax Suite** (`AY 2026-27`, ITR-1 to ITR-7) | `9P6NV3K6D456` | [Get M-ITR from Microsoft Store](https://apps.microsoft.com/detail/9P6NV3K6D456) |
| **M-GST** (`GST V3.2.4`, GSTR-1 to 9C) | `9P9661SVFJ1X` | [Get M-GST from Microsoft Store](https://apps.microsoft.com/detail/9P9661SVFJ1X) |

## Why CA Offices Switch to M-ITR & M-GST

- **100% offline & local-first:** Client `.mtax` files, GST SQLite workspaces, PANs, and GSTINs stay strictly on your Windows PC.
- **Affordable value vs legacy suites:** Designed to deliver **40–60% lower annual cost** than typical ₹15,740–₹24,300/yr + GST legacy desktop bundles, with QuickFill PAN sync, direct broker PDF import, portal downloaders, and BYOK AI included. See [pricing](https://mihirautomation.in/pricing) and [Winman alternative comparison](https://mihirautomation.in/winman-alternative).
- **Verified schemas:** `500/500` AY 2026-27 ITD JSON schema checks and `600/600` GST V3.2.4 JSON checks passing.
- **Read-safe licensing:** Permanent read-only access to client records even after a trial or license expires.
- **14-day free evaluation trial:** Test both apps immediately with no account sign-up.

## Purchase & Licensing

To purchase an offline Ed25519 license (Solo CA, Firm Multi-Seat, or Unified Suite) or request a Founder Pilot quote:
- **Email:** **m.b.soni2003@gmail.com**
- **WhatsApp / Call:** **+91 70215 41031**
- **Website:** https://mihirautomation.in/downloads

## Direct Downloads (`v1.0.0-beta`)

| Software | Size | Download | SHA-256 |
| :--- | :--- | :--- | :--- |
| **M-ITR** (`0.1.0`) | `134.07 MiB` | [ITR.Tax.Suite_0.1.0_x64-setup.exe](https://github.com/mbsoni2003-arch/tax-suite-releases/releases/download/v1.0.0-beta/ITR.Tax.Suite_0.1.0_x64-setup.exe) | `D1459B6BF91A1C52A20D51EBC7CB56DD830A9FD15E35152FBFA2C03F0B106CC0` |
| **M-GST** (`4.0.0`) | `252.57 MiB` | [M-GST_4.0.0_x64-setup.exe](https://github.com/mbsoni2003-arch/tax-suite-releases/releases/download/v1.0.0-beta/M-GST_4.0.0_x64-setup.exe) | `B324AEC026F523CF56FFB0E38F534749F10BD61841E820847A443570497FF09E` |

Verify locally in PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 "<downloaded-file>.exe"
```

---

*Note: This repository hosts official release installers only. Application source code is proprietary. Winman is a registered trademark of its respective owner; M-ITR and M-GST are independent software applications by Mihir Automation.*