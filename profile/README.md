<div align="center">
  <img src="./logo.jpg" alt="Finanzamt Simulator Logo" width="120" />
  <h1>Finanzamt Simulator</h1>
  <p>
    <strong>Österreichische Lohn- &amp; Gehaltsverrechnung (Rechtsstand 2026, Schwerpunkt Wien)</strong><br/>
    Abschlussprojekt im Programmierfach · <strong>5BHWII (TGM Wien, Schuljahr 2026/27)</strong>
  </p>
</div>

---

## Projektübersicht

**`Lohnverrechnung_TGM`** ist eine modulare Web- und Desktop-Anwendung zur historisierten österreichischen Lohn- und Gehaltsverrechnung nach Rechtsstand **2026 (Wien)**.

- **Architektur:** Vertikal modularisiertes **MVC** über 4 unabhängige Fachmodule (`R1`–`R4`)
- **Backend:** Python 3.12 · FastAPI · Pydantic v2 · SQLAlchemy 2 · PostgreSQL 16+ (Alembic) · `decimal.Decimal`
- **Frontend:** React 19 · TypeScript · Vite · `shadcn/ui` + Tailwind CSS v4 · **Tauri v2** (Web & Desktop)
- **Deployment:** Docker Compose (`db` + `backend` + `web`) & automatische GitHub-Actions-Releases

---

## Team & Rollenverteilung

| Rolle | Zuständigkeit | Verantwortungsbereich |
| :--- | :--- | :--- |
| **R1** *(Projektleitung & Merge Master)* | Markus Kattner | Personalstammdaten, Pendlerrechner-API, Auth/RBAC & Integration |
| **R2** | Tristan Kaufmann | Dienstverträge, Berechnungsparameter (`rule_sets`) & Historisierung |
| **R3** | David Houman | Lohnverrechnung (OOP/GoF-Engine, 7 Referenzfälle, Snapshots) |
| **R4** | Sofia Wippel | Mitarbeiterportal, Monats-PDF, Jahresübersicht & betriebl. Auswertung |

---

<div align="center">
  <sub>TGM Wien · 5BHWII · Schuljahr 2026/27</sub>
</div>
