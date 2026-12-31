---
theme: neversink
title: Passwörter und Passwortmanager
author: Holger Nausséd
neversink_slug: 'DI.DAY: „Passwörter und Passwortmanager“'
---

# Passwörter und Passwortmanager



Jedes Passwort ist unsicher

---
layout: section
---

# Motivation

Passwörter spielen in unserem digitalen Leben eine wichtige Rolle

<!--
* Ich hatte früher ein Standartpasswort. Und plötzlich hatte ich von meinem Hoster eine Mail bekommen, auf meinem Account würden komische Sachen passieren. Mein Passwort wurde geleakt und jemand hatte es genutzt, um sich auf meinem Server einzuloggen und ihn als SPAM Mail Versender zu benutzen
* Meine Frau hatte Post von Ikea und einer französischen Supermarktkette, dass es ein Leak gab: E-Mail und Passwort-Hashes wurden abgegriffen
* Ich hatte auch Post bekommen, von mydealz, die benutzen den selben globalen Dienstleister wie Ikea. 

Auch mit einem sicheren Passwort sollte man sich nicht zu sicher fühlen

Und das hat folgen, wie man mit ihnen umgehen sollte.
-->

---
layout: section
---

# Grundlagen
---

# Passwörter

* Dient zum Nachweiß der eigenen Identität
* Passwörter sind einen geteilte Geheimnisse

# Hashes
* Passwörter werden gehashed gespeichert
* Hash: Fingerabdruck des Passwortes

<!--
Dient dazu die eigene Identität nachzuweisen

Es gibt mehrere Möglichkeiten die eigene Identität nachzuweisen

* Nachweis der Kenntnis einer Information:Zum Beispiel ein Passwort. Pin
* Verwendung eines Besitztums: EmailAdresse, Passkey, Telefonnummer
* Gegenwart des Benutzers selbst: Fingerabdruck
Alle Varianten haben Vor- und nachteile

Hashen: Dienstleister speichern normalerweise nur eine Art Fingerabdruck des Passwortes
-->

---

# Wie sollte ein Passwort aussehen?

Empfehlungen haben sich im Laufe der Zeit immer wieder geändert.

* Passwort darf nicht erratbar sein - Geburtsdaten, Fussballverein, eigener Name
* Zeichenlänge - Die Empfehlungen variieren, aber "je länger desto besser"
* Länge wichtiger als Komlexität: Wichtig auch beim Eintippen
* Kein Standartpasswort für alle Services
* Regelmässiger Passwortwechsel wird nicht mehr empfohlern
* Passwörter sollte nicht auf einer Liste bekannter Passwörter stehen

<!--
Änderungen: Neue Bedrohungslage oder man hat dazugelernt

Empfehlungen: NIST vs BSI bei Verwendung von Zahlen und Sonderzeichen

Erratbar kann bedeuten: Geburtsdaten, Fussballverein, eigener Name

BSI: Bundesamt für Informationstechnik, NIST ist die US amerikanische Variante

Zeichenlnage: Nist empfiehlt 15 Zeichen, BSI macht es davon Abhängig ob ein BruteForce Angriff möglich ist
-->
---

# Alternative zu Passwörtern: Passphrases

Scrambler-Copy-Confused-Handclap-Clavicle

<!--
* Alternative zu Passwörtern
* Einprägsamer
* Länger
* Nicht erratbar "Wann werden die Lilien wieder in der ersten Liga spielen"
-->

---

# Neue Sterne am Sicherheitshimmel

## 2FA
Zwei festgelegte Authentisierungsmittel unterschiedlicher Kategorie werden abgefragt

## Passkey
Elektronischer Schlüssel

## TOTP: Time-based one-time password
Wird gerne als zweiter Faktor benutzt


<!--
Die Kategrieren haben wir eben kennengelernt: Besitzt, Wissen, Nutzer selber. Zum Besipiel Passwort und BestätigungsEmails

Falls Passwort geklaut wurde, fehlen dem Dieb eventuell das zweite Authentisierungsmittel

2FA wird ausgehebelt, wenn alle Methoden mit dem Handy verknüpft sind: TOTP, Email, Passkey

Passkey: Beim Passwort kennen zwei das Geheimnis und man muss es eintippen, bei Passkey liegt der Schlüssel elektronisch gesichert auf dem Handy oder im Passwortmanager. Wir kriegen ihn nie zu sehen, auch das Authentifizieren passiert automatisch,

TOTP: Einwegpasswörter, man tauscht vorher aus, wie diese erzeugt werden
-->

---
layout: section
---

# Passwortmanager
Welche gibt es? Und welchen Nehme ich?

---

# Der Einstieg
Das Passwort-Manager des Ökosystems: Google, Microsoft oder Apple Passwort Manger


<!--
Die meisten Ökosysteme bringen einen Passwort-Manager mit.

Ein Wechsel ist aber möglich, dadurch dass andere Anbieter Import-Funktionen anbieten. Passkeys und TOTP sind aber bei der Migration schwierig. Und immerhin hat man schon mal seine Passwörter zentral gespeichert.

Kein Zero-Knowledge 

Kompromiss aus Sicherheit und Komfort

-->

---

# Wenn Offline wichtig ist: Die KeePass Familie


---

# Selber hosten
 Vaultwarden oder Bitwarden

 <!--
 Opensource Diskussion beachten: 

 Man sollte wissen was man tut

 -->

---

# Passwort-Manager as a Service
* Bitwarden
* Proton Pass
* uva

<!--
Alle haben Stärken und Schwächen

Siehe Beschreibung weiter oben

Sind bequem und laut BSI auch sicher

Teile weise auch OpenSource, wobei die dahinterstehen Firmen eventuell eine andere Vorstellung von Opensource haben als der CCC

-->



---
layout: top-title
color: purple
---

:: title ::

# Fazit

:: content ::
Die Benutzung von Passwortmanager haben Vor- und Nachteile.

Ich denke die Vorteile werden in den meisten Fällen überwiegen. 
<!--


-->

---

# Quellen und Links

---
layout: two-cols-title
---

:: left ::
# Die Folien findet ihr hier

<QRCode value="https://github.com/hnaussed/passwort_manager" :size="200" render-as="svg" />

::right::
# Fragen?