# Session (Sitzung)
## Sitzung erstellen
Als erstes muss eine Sitzung erstellt werden um mit dem SPH zu kommunizieren. Hierbei wird einmal ein [Crypto](https://github.com/Peasplayer/SPH-API/wiki/API/Crypto)-Modul und ein [Request](https://github.com/Peasplayer/SPH-API/wiki/API/FetchWrapper)-Modul übergeben.
````javascript
import {Session} from "sph-api";
import {DefaultCrypto, DefaultFetchWrapper} from "sph-api-default-implementations";

const session = new Session(new DefaultCrypto(), new DefaultFetchWrapper());
````
## Sitzung authentifizieren
Zugangsdaten werden übergeben um eine Verbindung herzustellen.
````javascript
session.login({schoolId: "1234", username: "Max.Muster", password: "Passwort"});
````