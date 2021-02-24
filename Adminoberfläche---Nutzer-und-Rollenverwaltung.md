
# Keycloak

<p align="justify">
KomMonitor nutzt die Open Source Software Keycloak zwecks Nutzer- und Rollenmanagement. Nutzer und Rollen sowie deren Zuordnung kann direkt über die Administrations-Oberfläche der folgenden Keycloak Instanz erfolgen: <a href=https://keycloak.fbg-hsbo.de/auth/>"https://keycloak.fbg-hsbo.de/auth/"</a>. In der Rollenverwaltung können die Rollen zu denen die Nutzer zugeordnet werden, angelegt werden. Hierbei ist ausschließlich der Name dieser Rolle notwendig. 
</p>

## Anbdindung von Keycloak / Konfiguration
<p align="justify">
Über die Adminoberfläche können die relevanten Parameter zur Anbindung an die Keycloak-Instanz gesetzt werden. Dies speichert die Konfiguration im Config Storage Service von KomMonitor, von dem die Daten beim Start der Anwendung geladen werden. Setzen Sie die Werte daher sorgfältig. 
Standardmäßig kann unter "https://keycloak.<i>NamederInstanz</i>.de/auth/" die Administrationsoberfläche von Keycloak erreicht werden. Dort können Rollen angelegt werden und weitere detaillierte Einstellungen, bspw. zur erstmaligen Regestrierung der Nutzer oder aber auch Sicherheitseinstellungen festgelegt werden.
</p>

## Widget-Konfiguration

<p align="justify">
In den Einstellungen der Adminoberfläche können ebenfalls Beschränkungen zu einzelnen Funktionen für bestimmte Rollen der Weboberfläche gesetzt werden. Folgender Codeblock soll dazu als Beispiel dienen:
</p>

```javascript
[
    {
        "id": "indicatorConfig",
        "roles": []
    },
    {
        "id": "poi",
        "roles": []
    },
    {
        "id": "dataImport",
        "roles": [
            "administrator"
        ]
    },
    {
        "id": "filter",
        "roles": []
    },
    {
        "id": "measureOfValueClassification",
        "roles": []
    },
    {
        "id": "balance",
        "roles": []
    },
    {
        "id": "diagrams",
        "roles": []
    },
    {
        "id": "radarDiagram",
        "roles": []
    },
    {
        "id": "regressionDiagram",
        "roles": []
    },
    {
        "id": "reachability",
        "roles": []
    },
    {
        "id": "processing",
        "roles": [
            "administrator"
        ]
    }
]
```

<p align="justify">
Anhand dieses Beispiels ist zu sehen, dass die Funktionen "dataimport" sowie "processing" nur der Rolle der Administratoren zur Verfügung stehen. Alle anderen Funktionen verfügen über keine Beschränkung
</p>