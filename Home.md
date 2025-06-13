![SocialBanner](https://github.com/user-attachments/assets/ca667a8a-068a-4045-b40b-5143cf29b10f)

# IVYSTUDY Wiki

Welcome to **IVYSTUDY**, a dynamic, interactive, and fully free study platform built to provide open access to high-quality IB-aligned lessons and resources.  
This documentation outlines how the system works and how data is structured and accessed.

> _"Security protects your users. Transparency helps them trust and understand you. Never sacrifice the former for the latter—but maximize the latter within the safety bounds of the former."_

---

## 🔗  Quick Links

| #  | Hyperlink                                                      | Description                                         |
|----|----------------------------------------------------------------|-----------------------------------------------------|
| 1  | [Search](https://www.ivystudy.org)                             | Main study resource and lesson search interface     |
| 2  | [Statistics](https://www.ivystudy.org/info)                    | Analytics and usage statistics for the platform     |
| 3  | [Page Backups & HTML](https://github.com/NagusameCS/Backups/) | Repository containing backups of rendered content   |

---

## 📦  How IVYSTUDY Loads Content

IVYSTUDY uses GitHub as a data backend. All lesson content and structure metadata is stored as raw files in a GitHub repository.

Rather than using GitHub's API (which has rate limits and complexity), the platform uses basic `fetch` calls to retrieve data directly from `raw.githubusercontent.com`.

### Flow Overview:

```mermaid
flowchart TD
    A[IVYStudy.org Frontend] -->|Fetch via raw.githubusercontent.com| B[Main JSON Index File]
    B --> C[Parse JSON: lesson tags, structure, metadata]
    C --> D[Determine which lesson files to load]
    D -->|Fetch each file| E[Access Raw Lesson Content on GitHub]
    E --> F[Render content dynamically on the site]
    A -.-> G[Note: GitHub raw protocol used instead of GitHub API]
```

---

## Why This Approach?

- **Simplicity:** No need for a backend server or API authentication.
- **Transparency:** All data is publicly viewable and version-controlled on GitHub.
- **Scalability:** JSON and lesson files can be added or updated without changing frontend code.
- **Limitations:** Raw GitHub fetches are primitive (no directory listings, metadata, etc.), so a master JSON file is used to describe the site structure.

---