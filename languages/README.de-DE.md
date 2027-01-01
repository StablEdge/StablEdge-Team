# StablEdge Team-Edition

<p>
  <a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <b>Deutsch</b> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

StablEdge Team-Edition ist ein KI-Desktop-Assistent für Teams und Unternehmen, dessen Quellcode verfügbar ist (Source-available). Mitarbeitende lassen den Agent auf ihrem eigenen Computer Code schreiben, Dokumente bearbeiten und nach Informationen suchen; was jemand anderes übernehmen soll, lässt sich direkt an Kollegen delegieren. Administratoren verwalten im Web Mitglieder, Modelle, Berechtigungen, Kontingente und Updates.

**Server**: x86_64 Linux, Docker Engine 24 oder neuer, Docker Compose 2.18 oder neuer und root-Zugriff. Die Ports 80 und 443 müssen frei sein. Melde dich auf dem Server an und führe im Terminal aus:

```
curl -fsSL https://www.stabledge.cn/team/install.sh | sudo bash
```

Wenn du diese Adresse nicht öffnen kannst, verwende dasselbe Skript von GitHub:

```
curl -fsSL https://github.com/StablEdge/StablEdge-Team/releases/latest/download/install.sh | sudo bash
```

[Installation auf deinem eigenen Server](#installation-auf-deinem-eigenen-server) · [Anforderungen an das Selbsthosting](#anforderungen-an-das-selbsthosting)

- **Mitarbeitende nutzen die Desktop-App**: unterstützt Windows, macOS und Linux; Anmeldung mit dem Firmenkonto, und die Modelle richtet das Unternehmen zentral ein, ohne dass jemand selbst einen API Key beantragen muss.
- **Administratoren nutzen das Web**: wer welche Modelle nutzen darf, wie viel pro Monat verbraucht wird und wer welche Daten sehen darf, wird in einer Oberfläche verwaltet.
- **Läuft auf deinem eigenen Server**: Konten, Gesprächsaufzeichnungen und die gemeinsame Wissensdatenbank liegen auf deinem Server, und die Modelle kommen vom Anbieter deiner Wahl oder aus deinem internen Netzwerk.

[Teamfunktionen](#teamfunktionen) · [Admin-Konsole](#admin-konsole) · [Desktop-Agent](#desktop-agent) · [Installation auf deinem eigenen Server](#installation-auf-deinem-eigenen-server) · [Wo selbst gehostete Daten gespeichert und wohin sie gesendet werden](#wo-selbst-gehostete-daten-gespeichert-und-wohin-sie-gesendet-werden)

Das Folgende beschreibt die Funktionen der selbst gehosteten Version 0.4.6.3.

## Teamfunktionen

### Aufgaben delegieren und im Board abnehmen

- **An Agent delegieren**: neue Aufgabe anlegen und eine Unterhaltung zur Ausführung wählen. Wenn sie fertig ist, nimmst du ab; du kannst auch vorher einen anderen Agent um eine Prüfung bitten.
- **An Kollegen delegieren**: wähle einen Kollegen als Verantwortlichen aus; er nimmt an oder lehnt ab, meldet unterwegs den Fortschritt und gibt die Aufgabe nach Erledigung zurück. Du nimmst sie ab oder schickst sie zurück, und du kannst nachfassen oder abbrechen.
- **Board**: Spalten nach Status, sodass du auf einen Blick siehst, was läuft, was feststeckt, was auf deine Antwort und was auf deine Abnahme wartet; du kannst auch zur Listenansicht wechseln. „Von mir vergeben“ wird separat aufgeführt.
- **Delegierte Aufgaben haben eine Berechtigungsobergrenze**: Bei Aufgaben, die Kollegen dir schicken, darf der Agent höchstens Code auf dem lokalen Rechner ändern; Commits oder Pushes brauchen jedes Mal deine Freigabe. Ob er Befehle ausführen und aufs Internet zugreifen darf, ist standardmäßig nicht erlaubt; für Kollegen, denen du vertraust, kannst du es einzeln freigeben.
- **Externe Aufgaben anbinden**: Aufgaben von GitHub oder Feishu können empfangen werden. Eigene Aufgaben werden standardmäßig nicht an externe Plattformen synchronisiert.

<p align="center"><img src="../docs/images/team-board-en.png" alt="Aufgaben-Board" width="880" /></p>

### Mit Kollegen zusammenarbeiten

- **Unterhaltung weiterleiten**: Inhalte aus dem Gespräch mit dem Agent an Kollegen weiterleiten, mit Nachricht und Anhängen. Der Empfänger kann antworten oder den Eintrag zu seinen eigenen To-dos hinzufügen.
- **Den Agent eines Kollegen um Hilfe bitten**: erst nach seiner Zustimmung macht sein Agent sich an die Arbeit; die Antwort entsteht zuerst als Entwurf, und er selbst klickt auf Senden.
- **Nachrichtenzentrale**: Nachrichten von Kollegen, Gruppenchats, To-dos, Benachrichtigungen und Ankündigungen an einem Ort.

<p align="center"><img src="../docs/images/team-share-en.png" alt="Unterhaltung an Kollegen weiterleiten" width="880" /></p>

<p align="center"><img src="../docs/images/team-messages-en.png" alt="Nachrichtenzentrale" width="880" /></p>

### Gemeinsame Wissensdatenbank

- Drei Arten: Unternehmen, Abteilung und persönlich; Ordner lassen sich unternehmensweit öffentlich oder privat einstellen.
- Hochladen und Ansehen gehen sowohl in der Desktop-App als auch im Web. Im Web kannst du außerdem suchen, Favoriten setzen und neue Dokumente anlegen sowie eigene Dokumente bearbeiten und löschen; von anderen erstellte Dokumente sind nur lesbar.
- Der Agent kann in dem Bereich nachschlagen, für den du berechtigt bist, und zitiert in Antworten die Originalstelle.

### Unternehmensfähigkeiten

Gute Vorgehensweisen werden als Fähigkeiten festgehalten und für die eigene Abteilung oder das ganze Unternehmen veröffentlicht. Administratoren können sie aktivieren, deaktivieren und den sichtbaren Bereich anpassen.

### KI-Mitarbeiter (Vorschauversion)

- **Rollen erstellen**: für jeden KI-Mitarbeiter die Zuständigkeiten beschreiben, Modell und nutzbare Tools wählen und Materialien anhängen. Eine Rolle hat ihr eigenes Gedächtnis und eigene Erfahrungen.
- **Teams bilden**: eine Leitungsperson und einige Mitglieder wählen. Vorlagen gibt es für Teams wie Entwicklung, Produktdesign und Grafikdesign.
- **Im Büro arbeiten**: Aufgaben an das Team übergeben; die Leitung zerlegt Aufgaben, verteilt sie und nimmt ab, Fortschritt und Ergebnisse der Mitglieder erscheinen im Gruppenchat und auf dem Aufgaben-Board. Für jede Gesprächsrunde lässt sich ein Token-Limit festlegen.

## Admin-Konsole

<p align="center"><img src="../docs/images/web-overview-en.png" alt="Überblick über die Admin-Konsole" width="880" /></p>

| Was du verwalten willst | Was du tun kannst |
|---|---|
| Mitglieder | Mitglieder hinzufügen, einladen und deaktivieren, Rolle, Position und Personalnummer festlegen |
| Abteilungen | Mehrstufige Abteilungen; jede Person hat eine Hauptabteilung und kann zusätzlich weiteren Abteilungen angehören; für jede Abteilung lässt sich eine Leitung festlegen |
| Rollen und Berechtigungen | Drei Rollen: Verantwortlicher der Organisation, Abteilungsleitung, Mitglied; über Berechtigungsrichtlinien wird für Personen oder Abteilungen erlaubt oder verweigert, eine Verweigerung hat Vorrang; du kannst eine Vorschau sehen, welche Berechtigungen eine Person am Ende hat |
| Modelle | Anbieter und Key hinzufügen, Modelle auswählen und testen; Standardmodell, Modell für Sub-Agents und das Ersatzmodell bei Fehlern festlegen |
| Modellautorisierung | Festlegen, welche Modelle Abteilungen oder Mitglieder nutzen dürfen |
| Kontingente | Monatskontingent für die Abteilung und monatliches Kontingent für Mitglieder festlegen; standardmäßig wird bei 80 % erinnert; Mitarbeitende können mehr Kontingent beantragen, die übergeordnete Stelle genehmigt es |
| Nutzung | Aufrufe, Token und Kosten nach Mitglied, Modell und Datum ansehen; nach Abteilung filtern und als CSV exportieren |
| Team-To-dos | To-dos der Mitglieder nach Herkunft, Abteilung und Status ansehen |
| Gesprächs-Audit | Gesprächsinhalte sind standardmäßig nicht sichtbar, der Verantwortliche der Organisation entscheidet, ob sie freigeschaltet werden; danach wird jede Ansicht protokolliert |
| Inhaltskonformität | Keywords festlegen, KI-Dialoge und Nachrichten unter Kollegen prüfen und Treffer bearbeiten |
| Aktions-Audit | Sehen, wer wann was geändert hat; Aufzeichnungen von Agent-Aktionen an externen Systemen liegen separat und können aufbewahrt werden |
| Firmenbranding | Eigenen Agent-Namen, Logo und Anmeldeseite einsetzen und als Desktop-Thema exportieren |

Kontingente werden in Geld berechnet. Hat ein Mitglied ein Kontingent, kann es keine Modelle nutzen, für die noch kein Preis hinterlegt ist; trage die Preise also zuerst ein.

| | |
|---|---|
| <img src="../docs/images/web-members-en.png" alt="Mitglieder" /> **Mitglieder** | <img src="../docs/images/web-departments-en.png" alt="Organisationsstruktur" /> **Organisationsstruktur** |
| <img src="../docs/images/web-installers-en.png" alt="Desktop-Installationsprogramme" /> **Desktop-Installationsprogramme** | <img src="../docs/images/web-branding-en.png" alt="Agent-Branding" /> **Agent-Branding** |

### Desktop-App veröffentlichen und aktualisieren

- **Von deinem Server verteilen**: Administratoren beziehen im Web die Installationsprogramme für Windows, macOS und Linux; nach der Veröffentlichung laden Mitarbeitende sie von der Downloadseite des Unternehmens. Die Installationsprogramme können Firmen-Thema und Serveradresse enthalten.
- **Benachrichtigung über neue Versionen**: der Server prüft einmal am Tag auf neue Versionen und benachrichtigt die Administratoren, wenn es eine gibt. Wann veröffentlicht wird, entscheiden die Administratoren.
- **In-App-Updates**: nach der Veröffentlichung mit „Veröffentlichen und benachrichtigen“ sehen Mitarbeitende ein Popup, klicken einmal und die App aktualisiert sich und startet neu.
- **Erzwungenes Update**: bei wichtigen Versionen lässt sich „Erzwungenes Update“ ankreuzen; Mitarbeitende können es nicht aufschieben. Schlägt die Installation fehl, können sie vorübergehend weiterarbeiten, und der Hinweis erscheint später erneut.

## Desktop-Agent

<p align="center"><img src="../docs/images/hero-en.png" alt="Hauptfenster der Desktop-App" width="880" /></p>

**Code schreiben wie mit einem Engineering-Team.**
Der Agent versteht das ganze Repository, bevor er loslegt: Code ändern, Builds und Tests laufen lassen, Fehler lesen und weiter reparieren. Eingebaute Code-Editor und Terminal; Git-Commits, Branches und Konfliktlösung sind möglich; jede Unterhaltung kann ihr eigenes worktree öffnen, ohne deine eigenen Änderungen anzufassen. Wenn GitHub Actions oder GitLab CI fehlschlagen, liest er die Fehlerprotokolle, behebt das Problem und startet neu. Er kann auch per SSH auf entfernten Servern arbeiten.

**Und nicht nur Code.**
Dateien, Browser sowie Word-, Excel- und PowerPoint-Dateien lassen sich direkt bearbeiten. Jede Änderung wird pro Unterhaltung aufgezeichnet und kann vollständig oder teilweise rückgängig gemacht werden. Bei riskanten Aktionen fragt er vorher um deine Bestätigung.

**Ein Agent mit einer ganzen Mannschaft von Sub-Agents.**
Große Aufgaben lassen sich auf parallele Sub-Agents aufteilen: Recherche-Sub-Agents lesen nur und schreiben Berichte, ausführende Sub-Agents ändern Code in ihren jeweils eigenen git-Branches, ohne sich gegenseitig zu überschreiben, und nach der Prüfung wird zurück in deinen Arbeitsbereich gemergt.

**Er erweitert sich selbst.**
Unterstützt werden Skill, Plugins, MCP-Server und Themes. Der Agent kann dir ein neues Plugin oder einen neuen Skill schreiben. Codeänderungen werden erst nach deiner Bestätigung geladen, und du kannst jederzeit auf die vorherige Version zurückgehen.

**Merkt sich, was du brauchst, und erledigt es zur richtigen Zeit.**
Das Langzeitgedächtnis merkt sich deine Vorlieben und Projektabsprachen, Unterhaltungen lassen sich im Volltext durchsuchen. Aufgaben können zeitgesteuert automatisch laufen, und mit Automatisierungs-Knoten lassen sich feste Abläufe bauen. Geplante Aufgaben laufen auf deinem eigenen Computer und werden nicht ausgeführt, wenn er ausgeschaltet oder im Ruhezustand ist.

**Auch außerhalb deines Schreibtischs.**
Über Feishu, DingTalk, WeCom, WeChat, QQ, Telegram, Slack und Discord Aufgaben an den Agent auf deinem Computer schicken und Ergebnisse empfangen; für jedes Konto lassen sich Berechtigungen separat setzen.

Die Oberfläche unterstützt 15 Sprachen, mehrere Fenster sowie ein helles und ein dunkles Thema.

## Zwei Nutzungsarten

- **Unseren Dienst nutzen**: Sobald dein Unternehmen freigeschaltet ist, melden sich Mitglieder einfach an, und es gibt keine Server zu warten. Wir verbinden die Modelle und das Unternehmen rechnet an einer Stelle ab, sodass niemand selbst einen Anbieter suchen oder einen API Key beantragen muss.
- **Selbst hosten**: Installiere das Backend auf deinem eigenen Server und binde APIs von Modellanbietern oder Modelle in deinem internen Netzwerk an. Mitarbeitende laden die Desktop-App von deinem Server herunter, und Administratoren entscheiden, wann Updates veröffentlicht werden. Siehe [Installation auf deinem eigenen Server](#installation-auf-deinem-eigenen-server).

## Installation auf deinem eigenen Server

1. Bereite einen Linux-Server mit installiertem [Docker](https://docs.docker.com/engine/install/) vor. Wenn ein Server in Festlandchina die Docker-Website nicht erreichen kann, führe zuerst den Befehl aus Schritt 2 aus: Er gibt aus, wie du Docker über einen Spiegel in China installierst. Führe den Befehl nach der Installation von Docker noch einmal aus.

2. Melde dich auf dem Server an und führe im Terminal aus:

   ```
   curl -fsSL https://www.stabledge.cn/team/install.sh | sudo bash
   ```

   Wenn du diese Adresse nicht öffnen kannst, verwende dasselbe Skript von GitHub:

   ```
   curl -fsSL https://github.com/StablEdge/StablEdge-Team/releases/latest/download/install.sh | sudo bash
   ```

   Standardmäßig wird die LAN-IP des Servers zur Adresse, die Mitarbeitende nutzen; vergib dem Server also zuerst eine feste IP.

   Wenn eine VPN- oder Proxy-App auf dem Computer eines Mitarbeitenden die Firmenadresse blockiert, trage die Adresse oder Server-IP in die Liste der direkten Verbindungen (Bypass) der App ein.

3. Drücke nach Abschluss wie angezeigt die Eingabetaste, öffne den auf dem Bildschirm angezeigten Link im Browser und richte das Administratorkonto ein.

Führe nach der Installation einmal `sudo stabledge backup-keys` aus und kopiere die Sicherung auf einen anderen Rechner. Wenn die Schlüssel verloren gehen, lassen sich verschlüsselte Daten nie wieder öffnen.

Wenn du einen Domainnamen, einen anderen Port oder ein internes Modell nutzen möchtest, füge die Optionen am Ende des Befehls hinzu:

| Ziel | Option |
|---|---|
| Domainnamen nutzen, Port 80 aus dem Internet erreichbar | `… \| sudo bash -s -- --domain se.example.com` |
| Domainnamen nutzen, der nur im internen Netzwerk funktioniert | `… \| sudo bash -s -- --domain se.example.com --tls-mode internal` |
| Einen anderen Port als 443 nutzen | `… \| sudo bash -s -- --https-port 9443` |
| Ein internes Modell anbinden | `… \| sudo bash -s -- --model-origin http://<host>:<port>` |

Für Bildverständnis wird standardmäßig automatisch das erste Modell gewählt, das Bilder unterstützt. Wenn du ein bestimmtes festlegen willst, setze in `/opt/stabledge/.env` den Wert von `SE_DAB_DEFAULT_VISION_MODEL` auf die Modell-ID und führe dann `sudo sh -c 'cd /opt/stabledge && docker compose up -d dab'` aus. Trage nur ein Modell mit Bildunterstützung ein: Trägst du ein reines Textmodell ein, werden Bilder trotzdem an es gesendet.

### Mitarbeitende startklar machen

1. Füge im Web einen Modellanbieter hinzu und wähle die Modelle aus.
2. Öffne **Systemaktualisierungen → Desktop-Installationsprogramme**, hole die Installationsprogramme für die Plattformen, die Mitarbeitende brauchen, und veröffentliche sie. Ohne Veröffentlichung können Mitarbeitende sie nicht herunterladen.
   - Wenn „Die Downloadquelle ist nicht erreichbar“ angezeigt wird oder der Download sehr langsam ist, wähle im Popup „Offizieller China-Spiegel“ aus und klicke dann auf „Abrufen“.
3. Füge Mitglieder hinzu und schicke ihnen die Adresse und die Anmeldeart.
4. Mitarbeitende melden sich im Web an, laden die Desktop-App herunter und melden sich mit dem Verbindungscode aus dem Web an.

## Anforderungen an das Selbsthosting

| | Minimum | Empfohlen (etwa 20 Personen) |
|---|---|---|
| CPU | 4 Kerne | 4 Kerne |
| Arbeitsspeicher | 8 GB | 16 GB |
| Festplatte | 100 GB | 200 GB SSD |

Das sind Schätzwerte. Wir haben keine Lasttests mit 20 Personen durchgeführt, die gleichzeitig arbeiten.

- **Server**: x86_64 Linux, Docker Engine 24 oder neuer, Docker Compose 2.18 oder neuer und root-Zugriff. Die Ports 80 und 443 müssen frei sein.
- **Getestet auf**: Ubuntu 24.04.
- **Computer der Mitarbeitenden**: Windows (x64), macOS (Apple Silicon, Intel), Linux (x64, deb, rpm).

## Einschränkungen beim Selbsthosting

- Die Installation erfordert eine Internetverbindung. Eine Offline-Installation wird noch nicht unterstützt.
- Jede Bereitstellung unterstützt bis zu 50 aktivierte Mitglieder.
- Es gibt keine geplanten Backups. Bitte richte eigene ein.
- Die Wissensdatenbank lässt sich nur nach Stichworten durchsuchen, noch nicht nach Bedeutung. Die „Cloud-Wissensdatenbank“ in der Desktop-App hat kein Suchfeld; hochgeladene Dateien findest du über die Ordnerstruktur oder du lässt den Agent nach Dateinamen suchen; im Web findest du sie über den Text in der Datei.
- Die Desktop-App unterstützt noch keine Spracheingabe.
- Mitglieder können noch nicht aus Feishu, DingTalk, WeCom oder anderen Verzeichnissen importiert werden. Klicke in Schritt 3 der Ersteinrichtung auf „Später importieren“.
- StablEdge Model Plan ist der Modelldienst, den wir anbieten: Das ganze Unternehmen kann ihn nutzen, wie einen anderen Modellanbieter, den du anbindest. In dieser Version ist er noch nicht freigeschaltet; im Web ist derzeit kein Einstieg sichtbar. Das ändert nichts daran, dass du jetzt andere Modellanbieter anbinden kannst.
- Automatische öffentliche Zertifikate für echte Domainnamen und Upgrades, die von einer öffentlichen Adresse heruntergeladen werden, wurden noch nicht getestet.
- Wenn der ursprüngliche Rechner nie auf diese Version aktualisiert wurde, erscheinen Aufgaben, die in der alten Version an Kollegen delegiert wurden, nach der Anmeldung auf einem neuen Rechner nicht wieder unter „Von mir vergeben“, sondern nur als normale Aufgaben; auch das Protokoll der Delegierung und der Grund der Rückgabe werden nicht wiederhergestellt.

## Wo selbst gehostete Daten gespeichert und wohin sie gesendet werden

- Gespräche werden an die von dir konfigurierten Modellanbieter gesendet.
- Die Gesprächsaufzeichnungen der Mitglieder (Nachrichten, Denkprozess des Modells, Tool-Aufrufe und -Ergebnisse, Bildvorschaubilder) werden auf deinem eigenen Server gespeichert. Sie laufen derzeit nicht automatisch ab, das Speichern lässt sich nicht abschalten, und die Inhalte sind nicht separat verschlüsselt.
- Administratoren sehen in der Konsole standardmäßig keine Gesprächstitel und -inhalte; der Verantwortliche der Organisation muss sie freischalten. Danach wird jede Ansicht der Inhalte protokolliert. Bei aktivierter Stichwortprüfung sehen Administratoren weiterhin die gefundenen Wörter.
- Inhalte, die Mitarbeitende an Kollegen weiterleiten, können der Verantwortliche der Organisation, die Abteilungsleitung der betreffenden Abteilung und vom Verantwortlichen der Organisation bevollmächtigte Personen einsehen – unabhängig vom oben genannten Schalter – und auch hier wird jede Ansicht protokolliert.
- Wenn Mitarbeitende den Agent externe Systeme bedienen lassen, wird der gesamte Gesprächsverlauf standardmäßig zusätzlich als separate, verschlüsselte Kopie gespeichert. Der Verantwortliche der Organisation und von ihm bevollmächtigte Personen können ihn unabhängig vom oben genannten Schalter einsehen, und jede Ansicht wird protokolliert.
- Derzeit gibt es keine Möglichkeit, die Gesprächsaufzeichnungen eines einzelnen Mitglieds zu löschen.
- Das Modell-Gateway hinterlässt einen Teil der Eingaben und Modellantworten in der Datenbank und den Logs auf deinem Server. Dieser Teil in der Datenbank wird derzeit nicht automatisch gelöscht. Beschränke den Zugriff auf Datenbank, Logs und Backups.
- Die Desktop-App auf jedem Computer sendet StablEdge höchstens einmal pro Tag erfolgreich eine anonyme Nutzungsstatistik. Sie enthält keine Konten, Gespräche oder Dateien und lässt sich nicht abschalten. Der Server sendet keine solchen Statistiken. Was gesendet wird, steht in [Anonyme Nutzungsstatistiken](https://www.stabledge.com/en/docs/self-hosted/statistics/).
- Der Server prüft standardmäßig einmal täglich automatisch auf neue Versionen. Er liest dabei nur zwei signierte Versionslisten – eine für die Server-Suite und eine für die Desktop-Installer – und lädt oder installiert nichts automatisch. Er greift zuerst auf GitHub zu und verwendet `images.stabledge.cn`, wenn er eine Liste dort nicht lesen kann. Die Anfragen enthalten keine Konten, Gespräche oder Bereitstellungsdetails, aber die Gegenseite kann die öffentliche IP-Adresse dieses Servers sehen.
- Wenn du die automatische Prüfung abschalten möchtest, setze `SE_UPDATE_CHECK` in `/opt/stabledge/.env` auf `false` und führe dann `sudo sh -c 'cd /opt/stabledge && docker compose up -d updater'` aus, um den updater-Container neu zu erstellen; erst danach wird die Änderung wirksam. Nach dem Abschalten kannst du auch in der Admin-Konsole nicht mehr manuell nach Server-Updates suchen.

## Code

Dieses Repository enthält derzeit Installationsanweisungen und Lizenzhinweise. Die Quellcode-Repositorys sind noch nicht öffentlich. Die Installationsimages enthalten den Quellcode des Backends. Dessen Nutzung unterliegt der [Lizenzübersicht](../LICENSE-SUMMARY.txt).

## Lizenz

StablEdge Team-Edition verwendet die StablEdge Source-available-Lizenz. Sie ist kostenlos nutzbar, wenn du beide Bedingungen erfüllst:

- Höchstens 50 aktive Konten, also Konten, die sich in den letzten 30 Tagen angemeldet oder ein Modell genutzt haben.
- Ein Jahresumsatz von höchstens 2 Millionen US-Dollar.

Sie ist nur für die interne Nutzung in deinem eigenen Unternehmen bestimmt. Jedes Unternehmen darf kostenlos nur eine Produktionsumgebung betreiben; zusätzlich ist eine Testumgebung erlaubt.

Die vollständigen Bedingungen werden später veröffentlicht. Bis dahin gilt die [Lizenzübersicht](../LICENSE-SUMMARY.txt).

Drittanbieterkomponenten und ihre Lizenzen sind in [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) und [THIRD_PARTY_LICENSES](../THIRD_PARTY_LICENSES/) aufgeführt.

## Kontakt

- **Freischaltung oder Fragen**: Sende eine E-Mail an [support@stabledge.com](mailto:support@stabledge.com).
- **Probleme beim Selbsthosting**: Führe zuerst auf dem Server `sudo stabledge status` aus und sende die Ausgabe und den Zeitpunkt des Problems an dieselbe Adresse. **Sende keine `.env`- oder Schlüsseldateien.**

---

© 2026 杭州外脑知能科技有限公司
