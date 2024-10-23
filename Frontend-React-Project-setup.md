## Frontend React app setup

### Erstellen der Ordnerstruktur. 
Projektordner
* backend
* frontend

wechseln in den Frontend Ordner `cd frontend` und danach die Vite React App erstellen`npm create vite@latest notes-app`.
App starten.

### Weitere Ordner anlegen
* components
* pages
* utils

In den erstellten Ordner **_pages_** die jeweiligen **_Ordner_** für die Unterseiten und die **_.jsx Datei_** anlegen. Bsp: _Home.jsx_

Alle CSS Eigenschaften aus **_index.css_** und **_App.css_** löschen.

## Tailwind und CSS setup
Tailwind Installation Guide **Vite** auf der Webseite folgen.

Über Google Font die Schriftart per @import einbinden
## react-router-dom installation & setup
mit `npm install react-router-dom` installieren und in der App.jsx den Browser Dom importieren: `import {BrowserRouter as Router, Routes, Route } from "react-router-dom"`;

