
# Application Security Wiki — README

This page explains how to use the wiki files.

If you are using **GitHub Wiki**, create or replace the files listed below with the content provided.

---

## Files included

| File | Purpose |
|---|---|
| `Home.md` | Main wiki landing page |
| `README.md` | This setup page |
| `_sidebar.md` | Wiki sidebar navigation |
| `_header.md` | Wiki header text |
| `_footer.md` | Wiki footer text |
| `Application-Security.md` | High-level application security overview |
| `SDLC-and-DevSecOps.md` | SDLC, DevOps, and DevSecOps explanation |
| `Secure-Coding-Practices.md` | Secure coding practices, OWASP, trusted libraries, SBOM |
| `Vulnerability-Testing.md` | SAST and DAST vulnerability testing |
| `AI-Chatbot-Code-Risks.md` | AI/chatbot coding risks and controls |
| `References.md` | External resources and further reading |

---

## GitHub Wiki notes

GitHub Wiki typically uses:

- `Home.md` for the landing page
- `sidebar.md`, `header.md`, and `footer.md` for wiki navigation elements

Because this package uses the requested underscore filenames:

- `_sidebar.md`
- `_header.md`
- `_footer.md`

If GitHub does not recognize them, copy their contents into:

- `sidebar.md`
- `header.md`
- `footer.md`

The internal links will remain valid.

---

## How to install this wiki

1. Open your repository’s GitHub Wiki.
2. Create a page named `Home` and paste the contents of `Home.md`.
3. Create the other pages using the filenames shown above.
4. Copy the contents of `_sidebar.md`, `_header.md`, and `_footer.md` into the wiki’s sidebar, header, and footer editors.
5. If GitHub requires non-underscore filenames, rename or copy those files to `sidebar.md`, `header.md`, and `footer.md`.

---

## Navigation pages

- [Home](Home.md)
- [Application Security](Application-Security.md)
- [SDLC & DevSecOps](SDLC-and-DevSecOps.md)
- [Secure Coding Practices](Secure-Coding-Practices.md)
- [Vulnerability Testing](Vulnerability-Testing.md)
- [AI & Chatbot Code Risks](AI-Chatbot-Code-Risks.md)
- [References](References.md)
