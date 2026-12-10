# OpenAudit — Professional Universal Audit & Management Toolkit

A free, browser-based toolkit for practical audits, quality reviews, safety inspections, risk registers, corrective actions and continuous improvement across industries.

## Included features
- **Expanded template library:** 20+ templates across operations, quality, safety, environment, supply chain, logistics, procurement, HR, healthcare/food, customer service, construction/projects, IT/cybersecurity, finance and governance.
- Search and category filtering.
- Automatic checklist scoring for rating-scale and Yes/No audits. N/A responses are excluded from the denominator.
- Evidence and remarks for each checklist item.
- Findings and corrective actions with owner, due date and status.
- Audit history with saved scores.
- Consolidated action tracker.
- Risk register with likelihood × impact scoring.
- Audit planner for upcoming reviews.
- Custom checklist builder.
- Expanded resource directory with standards bodies, regulators, professional institutes and learning links.
- CSV export for individual audits; JSON export and restore for backups.
- Print / Save as PDF through the browser.
- Responsive professional layout and accessible form controls.
- All app code and banner artwork are embedded in `index.html`; no separate assets folder or external font dependency is required.

## GitHub Pages deployment
1. Upload `index.html`, `README.md`, `DESCRIPTION.md` and `LICENSE` to the repository root.
2. In GitHub, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Wait for the Pages deployment and open the URL shown in the Pages settings.

## Data and privacy
Data is saved in local storage in the current browser on the current device. It is not synchronised to a server. Clearing browser site data can erase records. Use **Backup / Restore** regularly and store backups securely. Avoid entering personal, patient, employee or commercially confidential information unless the device and handling process have been approved by your organisation.

## Important limitation
OpenAudit templates are general guidance, not legal advice, certification tools or evidence that an organisation complies with any law or standard. Adapt templates to applicable local legislation, regulator guidance, industry standards, contractual obligations, organisational procedures and site-specific risk assessments. Obtain competent specialist review where required.

## Customising templates
The template data is in the `T` array near the top of the script in `index.html`. Each checklist has an `id`, category (`c`), name (`n`), description (`d`), scoring/form type (`k`) and sections (`s`) or fields (`f`).

## Credits
Created by Venkateswara Rao Banday. OpenAudit is an independent project and is not affiliated with or endorsed by ISO, OSHA, HSE, ILO, Toastmasters or any regulator.


## GitHub Pages deployment
Upload the complete folder contents to the repository root, including `assets/openaudit-banner.png`. Keep the `assets` folder beside `index.html`; the hero banner is loaded from this relative path. Then enable GitHub Pages from the repository Settings → Pages.
