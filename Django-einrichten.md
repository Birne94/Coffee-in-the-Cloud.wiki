# Setup

* Installation von Python
* Installation von PIP
* Installation von Django (```pip install django```)

## Server einrichten

```
cd server
startserver
```

Dies erzeugt die Datenbank und startet den Server. Das Fenster kann zunächst wieder geschlossen werden.

```
create-admin
```

Dies erzeugt einen Admin-Account, mit dem Django verwaltet werden kann.

```
startserver
```

Der Server kann jetzt gestartet werden und ist unter [localhost:8000](http://localhost:8000/) zu finden. Die Seite selber wird einen 404-Fehler geben, momentan ist da nur die API und das Admin-Interface drauf:

* [API](http://localhost:8000/api/)
* [Admin-Interface](http://localhost:8000/admin/) (Zugangsdaten sind die, die bei create-admin eingegeben wurden)

Im Admin-Interface kann dann ein neuer CoffeeUser hinzugefügt werden. In der aktuellen Version des Clients wird der User mit der ID 1 beim Klick auf *Sign In* automatisch angemeldet.