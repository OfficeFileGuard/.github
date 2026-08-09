# OfficeFileGuard

**Open-source, privacy-first protection against accidental disclosure of Microsoft Office documents.**

OfficeFileGuard adds a simple safety layer to Microsoft Office and Outlook: documents can be explicitly marked as **reserved**, helping prevent confidential files from being accidentally sent to recipients outside the sender's organization.

The project is designed to work locally, without collecting documents, email content, telemetry, or personal data.

---

## How It Works

OfficeFileGuard uses a simple concept: an Office document can be marked as **reserved** (see [demo](https://www.officefileguard.com/#how-it-works)).

When a reserved document is attached to an outgoing Outlook message, OfficeFileGuard checks whether the message includes recipients outside the sender's organization.

If an external recipient is detected, the user is asked to explicitly confirm the operation before the message is sent.

The reserved status is stored directly inside the Office document using an Open XML custom document property. No proprietary document format is introduced, and the document remains fully compatible with Microsoft Office.

---

## Components

OfficeFileGuard currently consists of two complementary components.

### OfficeFileOutlook_WIN

**Windows desktop component — main and production component**

Provides the core OfficeFileGuard functionality on Windows, including:

* Windows Explorer integration
* Context menu for marking Office documents as reserved
* Office document inspection and management
* Classic Microsoft Outlook integration
* Protection against accidentally sending reserved documents to external recipients

Repository:

**[OfficeFileOutlook_WIN](https://github.com/OfficeFileGuard/OfficeFileOutlook_WIN)**

This is the **main OfficeFileGuard component** and the primary production implementation.

---

### OWA_Addin

**Outlook add-in for New Outlook and Outlook on the web — experimental**

An Office.js-based Outlook add-in bringing OfficeFileGuard protection to:

* New Outlook for Windows
* Outlook on the web (OWA)

The add-in provides protection when composing and sending messages in the modern Outlook environment.

Repository:

**[OWA_Addin](https://github.com/OfficeFileGuard/OWA_Addin)**

> **Experimental:** OWA_Addin is currently under active development and should be considered experimental. Its behavior and capabilities may change as development progresses.

---

## Privacy First

Privacy is a fundamental design principle of OfficeFileGuard.

* **No documents are uploaded to external servers.**
* **No email content is sent to external servers.**
* **No document metadata is collected for tracking purposes.**
* **No telemetry or user tracking is performed.**
* **No personal or organizational data is collected by OfficeFileGuard.**
* **No proprietary cloud service is required.**

The application is designed to perform its protection logic locally within the user's environment.

For the modern Outlook add-in, OfficeFileGuard operates within the Microsoft Outlook / Microsoft 365 environment as required by the Office.js platform. The add-in does not use a BlueCrocodile backend to collect or process users' documents or email content.

---

## Project History

OfficeFileGuard was originally developed as proprietary software.

Starting with version **1.0.0**, the project is released as open source under the **Apache License 2.0**.

Although the GitHub repositories are relatively new, OfficeFileGuard is an established project that has been actively developed and publicly distributed prior to its open-source release.

Previous versions have been made available to end users through **WinGet** and the official OfficeFileGuard website.

---

## Supported Office Documents

OfficeFileGuard currently supports Microsoft Office Open XML documents:

* Microsoft Word — `.docx`
* Microsoft Excel — `.xlsx`
* Microsoft PowerPoint — `.pptx`

Legacy binary Office formats such as `.doc`, `.xls`, and `.ppt` are not supported.

---

## Security

OfficeFileGuard is designed to reduce the risk of **accidental information disclosure**.

It is not intended to replace enterprise security solutions such as:

* Data Loss Prevention (DLP)
* Microsoft Information Protection
* Enterprise document classification systems
* Other organizational security controls

OfficeFileGuard should be considered an additional safety layer rather than a complete information-security solution.

For security-related reports, please see the `SECURITY.md` documentation in the relevant repository.

---

## Open Source

OfficeFileGuard is released under the **Apache License 2.0**.

The source code is available through the repositories listed above.

The project welcomes contributions, bug reports, feature requests, and pull requests.

---

## Contributing

Contributions are welcome.

If you would like to contribute, please start with the `CONTRIBUTING.md` documentation in the main Windows repository.

For changes to the experimental Outlook add-in, please refer to the documentation provided in the `OWA_Addin` repository.

---

## Learn More

**Official website:**
https://officefileguard.com

**GitHub Organization:**
https://github.com/OfficeFileGuard

**Main Windows component:**
https://github.com/OfficeFileGuard/OfficeFileOutlook_WIN

**Experimental Outlook add-in:**
https://github.com/OfficeFileGuard/OWA_Addin

---

## License

OfficeFileGuard is licensed under the **Apache License 2.0**.

See the `LICENSE` file in the respective repository for the full license text.
