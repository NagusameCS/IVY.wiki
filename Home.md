![SocialBanner](https://github.com/user-attachments/assets/ca667a8a-068a-4045-b40b-5143cf29b10f)
# 

Welcome to **IVYSTUDY**, a dynamic and interactive study platform designed to provide free access to lessons and study materials. This documentation explains the structure and functionality of IVYSTUDY.

"Security protects your users. Transparency helps them trust and understand you. Never sacrifice the former for the latter—but maximize the latter within the safety bounds of the former."

---
## Navigation Links

| #  | Hyperlink                     | Description                                                                 |
|----|-----------------------------|-----------------------------------------------------------------------------|
| 1  | [Search](www.ivystudy.org)       | The main resource page/search feature         |
| 2  | [Statistics](www.ivystudy.org/info)       | The statistics page         |
| 3  | [Page Backups and HTML](https://github.com/NagusameCS/Backups/tree/main)       | The Repo were the HTML for the page will be stored and backed up         |

## Basic Explination

```mermaid
flowchart TD
    A[IVYStudy.org Frontend] -->|Fetches via raw.githubusercontent.com| B[Main JSON Index File]
    B --> C[Parse JSON with lesson tags and structure]
    C --> D[Determine required lesson paths]
    D -->|Fetch specific files| E[Access Raw Lesson Files from GitHub]
    E --> F[Dynamically Render Content on Site]
    A -.-> G[Note: Raw protocol used instead of GitHub API]
```



