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
* Ich hatte früher ein Standardpasswort. Und plötzlich hatte ich von meinem Hoster eine Mail bekommen, auf meinem Account würden komische Sachen passieren. Mein Passwort wurde geleakt und jemand hatte es genutzt, um sich auf meinem Server einzuloggen und ihn als Spam-Mail-Versender zu benutzen
* Meine Frau hatte Post von Ikea und einer französischen Supermarktkette, dass es ein Leak gab: E-Mail und Passwort-Hashes wurden abgegriffen
* Ich hatte auch Post bekommen, von mydealz, die benutzen denselben globalen Dienstleister wie Ikea. 

Dass Angreifer Accountdaten, die sie erbeutet haben, auch bei anderen lukrativen Diensten durchprobieren ist kein Gerücht.
Aber auch mit einem sicheren Passwort sollte man sich nicht zu sicher fühlen

Und das hat Folgen, wie man mit Passwörtern umgehen sollte.
-->

---
layout: section
---

# Grundlagen
---
layout: two-cols-title
---

::left::
# Passwörter

* Dient zum Nachweis der eigenen Identität
* Passwörter sind geteilte Geheimnisse

::right::
# Hashes
* Passwörter werden gehasht gespeichert
* Hash: Fingerabdruck des Passwortes




<StickyNote color="amber-light" textAlign="left" width="180px" title="Prüfungsrelevant">
Hashen von Passwörtern ist langsam

Hashing ist nicht umkehrbar
</StickyNote>

<!--
Dient dazu, die eigene Identität nachzuweisen

Es gibt mehrere Möglichkeiten, die eigene Identität nachzuweisen

* Nachweis der Kenntnis einer Information: Zum Beispiel ein Passwort, PIN
* Verwendung eines Besitztums: E-Mail-Adresse, Passkey, Telefonnummer
* Gegenwart des Benutzers selbst: Fingerabdruck
Alle Varianten haben Vor- und Nachteile

Hashen: 
* Dienstleister speichern normalerweise nur eine Art Fingerabdruck des Passwortes
* Und der Fingerabdruck sollte pro Dienstleister unterschiedlich sein
* Bei den ersten zwei Punkten kann man sich aber nicht sicher sein
* Nicht alle Hash-Algorithmen sind langsam, bei denen von Passwörtern ist es aber wichtig, um Brute-Force-Angriffe zu erschweren
-->

---

# Wie sollte ein Passwort aussehen?



* Ein Passwort darf nicht erratbar sein - Geburtsdaten, Fußballverein, eigener Name
* Zeichenlänge - Die Empfehlungen variieren, aber "je länger desto besser"
* Länge wichtiger als Komplexität: Wichtig auch beim Eintippen
* Kein Standardpasswort für alle Services
* Regelmäßiger Passwortwechsel wird nicht mehr empfohlen
* Passwörter sollten nicht auf einer Liste bekannter Passwörter stehen

<Admonition title="Info" color="teal-light" width="500px">
Die Anforderungen an Passwörter haben sich im Laufe der Zeit immer wieder geändert
</Admonition>

<!--
Änderungen: Neue Bedrohungslage oder man hat dazugelernt,
Es kann also sein, dass alte Regeln obsolet sind

Empfehlungen: NIST vs BSI bei Verwendung von Zahlen und Sonderzeichen

Erratbar kann bedeuten: Geburtsdaten, Fußballverein, eigener Name

BSI: Bundesamt für Sicherheit in der Informationstechnik, NIST ist die US-amerikanische Variante

Zeichenlänge: NIST empfiehlt 15 Zeichen, BSI macht es davon abhängig, ob ein Brute-Force-Angriff möglich ist
-->

---
layout: top-title
---

::title::

# Alternative zu Passwörtern: Passphrases

::content::

<Admonition title="" color="teal-light" width="500px">

Scrambler-Copy-Confused-Handclap-Clavicle

</Admonition>

* Alternative zu Passwörtern
* Einprägsamer
* Länger
* Darf nicht erratbar sein: "Wann werden die Lilien wieder in der ersten Liga spielen"



---
layout: top-title
---

::title::
# Neue Sterne am Sicherheitshimmel

::content::

## 2FA
Zwei festgelegte Authentisierungsmittel unterschiedlicher Kategorie werden abgefragt

## Passkey
Elektronischer Schlüssel

## TOTP: Time-based one-time password
* Einmalpasswort
* Wird gerne als zweiter Faktor benutzt


<!--
Die Kategorien haben wir eben kennengelernt: Besitz, Wissen, Nutzer selber. Zum Beispiel Passwort und Bestätigungs-E-Mails
Bei Banken Pflicht

Falls Passwort geklaut wurde, fehlt dem Dieb eventuell das zweite Authentisierungsmittel

2FA wird ausgehebelt, wenn alle Methoden mit dem Handy verknüpft sind: TOTP, E-Mail, Passkey

Passkey: Beim Passwort kennen zwei das Geheimnis und man muss es eintippen 

Bei Passkey liegt der Schlüssel elektronisch gesichert auf dem Handy oder im Passwortmanager. Wir kriegen ihn nie zu sehen, auch das Authentifizieren passiert automatisch.

TOTP: Einmalpasswörter, man tauscht vorher aus, wie diese erzeugt werden
-->

---
layout: section
---

# Passwortmanager
Welche gibt es? Und welchen nehme ich?


---
layout: two-cols-title
---

::title::
# Der Einstieg
Der Passwortmanager des Ökosystems: Google, Microsoft oder Apple


::left::
## Pro
* Leichter Einstieg
* Gute bis sehr gute Integration
* Viele wichtige Features enthalten

::right::

## Contra
* Oft Teil eines großen Ökosystems
* Nicht immer Zero Knowledge
* BSI fand bei Google Schwächen
* Kein Open Source
* Funktionen fehlen

::default::
# Kompromiss zwischen Sicherheit und Komfort

<!--
Features: Passwort-Checker, Passwortgenerator

Die meisten Ökosysteme bringen einen Passwortmanager mit.

Ein Wechsel ist aber möglich, dadurch dass andere Anbieter Import-Funktionen anbieten. Ob Passkeys und TOTP migriert werden können ist schwierig. Und immerhin hat man schon mal seine Passwörter zentral gespeichert.

Zero-Knowledge: 


Kompromiss aus Sicherheit und Komfort

-->

---
layout: two-cols-title
---

::title::
# Wenn Offline wichtig ist: Die KeePass-Familie


::left::
# Pro
* Plugin-System
* Viele Betriebssysteme werden unterstützt
* Browser-Plugin
* Autofill unter Android durch KeePassDX
* Sehr flexibel nutzbar
* Sehr viele Features: Passkey, TOTP, Passwortgenerator, Flags, SSH-Agent u. v. m.
* Open Source
::right::
# Contra
* Keine native Mehrgeräteunterstützung
* Einarbeitung nötig


<!--
Familie: Es gibt diverse Forks oder Varianten, neben KeePass sind vor allem KeePassXC und KeePassDX für Android bekannt
Es gibt ein paar Nischen, wo dieses Programm wahrscheinlich erste Wahl ist
-->
---

 Demo: KeePassXC

<!--
Passwortgenerator
Passwort-Checker
Eintrag einfügen

-->
---
layout: two-cols-title
---
::title::

# Passwortmanager as a Service
* Open Source
* Annähernd Feature-Gleichstand
* Beide nutzen Freemium-Modelle
* Beide bieten Notfallzugriff und Family-Sharing an

::left::
Bitwarden
* Server zum Selbsthosten
::right::
Proton Pass
* Teil eines Ökosystems
* Etwas datensparsamer
* Europäischer Firmen- und Serverstandort

::default::
* Beide Lösungen haben ihre Vor- und Nachteile

<!--
Alle haben Stärken und Schwächen

Siehe Beschreibung weiter oben

Sind bequem 

Leider wurden sie nicht vom BSI getestet

Teilweise auch Open Source, wobei die dahinterstehenden Firmen eventuell eine andere Vorstellung von Open Source haben als der CCC

-->

---

# Selber hosten
 Bitwarden bietet die Möglichkeit, den Server selber zu hosten
 * Es wird eine Installations-ID benötigt
 * Ohne Lizenz werden Premium-Funktionen nicht freigeschaltet 
 

## Alternative: Vaultwarden


<!--
Man sollte wissen, was man tut
Oder Spaß am Basteln haben
Vaultwarden:
Man kann den Bitwarden-Client benutzen
Zugriff auf Premium-Funktionen
 -->

---

# Exkurs: Open Source

Manchmal sind Details wichtig

<!--
Hinter vielen Passwortmanagern stecken Firmen: Trotzdem veröffentlichen sie den Sourcecode:
Was bringt uns das:
* Audits: Man vergewissert sich selber, dass ein Passwortmanager sicher ist und verifiziert Fehler.
* Fork und Weiterführung: Wenn ein Projekt sich in eine Richtung entwickelt, die unvorteilhaft für einen ist, kann man das Projekt kopieren und mit Gleichgesinnten weiterführen: Das kommt oft vor, z. B. OpenBao und oft geht es bei einem Fork ruppig zu
* Das geht aber nur bei einer geeigneten Open-Source-Lizenz
* Die Lizenz beschreibt, was man mit dem Sourcecode machen darf und da gibt es sehr viele Varianten.
* Die Lizenz kann man nutzen, um den Sourcecode zu veröffentlichen, so dass sich andere von der Sicherheit des eigenen Produkts überzeugen können, und gleichzeitig die Möglichkeit von Forks stark einzuschränken: Diese Möglichkeit nutzt Bitwarden für einige Firmenfunktionen


Oft sind nicht alle Komponenten als Open Source freigegeben: Bitwarden: Client und Server, Proton Pass nur Client
Da der Client aber die Ver- und Entschlüsselung macht, ist das trotzdem sehr hilfreich

-->
---

# Demo Proton Pass

---

# Anmerkungen 



<!--
Die eigenen Passwörter sind nur durch ein Masterpasswort und 2FA geschützt: Da sollte man sorgfältig sein und es sichern und die Wiederherstellungsmöglichkeiten prüfen
Die Backupmöglichkeiten sollte man prüfen und nutzen

Auch wenn die Verschlüsselung der Passwortmanager sicher ist: Sie schützt nicht vor Angriffen wie: Social Engineering oder Trojanern, die den Rechner übernehmen
Wenn diese Hürde genommen ist, hat ein Hacker Zugriff auf alle Passwörter

-->

---

# Wie fange ich an?

 * Manager auswählen (s. o.)
 * Langes, einmaliges Masterpasswort setzen und 2FA nutzen
 * Zugang für den Notfall sicher ablegen
 * Backupmöglichkeiten prüfen und ausprobieren
 * E-Mail-Konto zuerst umstellen, dann Banken, Versicherungen und Shops
 * Den Rest beim nächsten Login ändern 

<!--
Eventuell macht es Sinn auch mehrere Manager zu nutzen? KeePass und Bitwarden zum Beispiel

-->

---
layout: top-title
color: purple
---

:: title ::

# Fazit

:: content ::
Die Benutzung von Passwortmanagern hat Vor- und Nachteile.

Ich denke, die Vorteile werden in den meisten Fällen überwiegen. 
<!--


-->

---
layout: two-cols-title
---

::title::
# Quellen und Links

::left::
## Passwortmanager
* [Proton Pass](https://proton.me/de/pass)
* [Bitwarden](https://bitwarden.com/de-de/)
* [Vaultwarden](https://github.com/dani-garcia/vaultwarden)
* [KeePassXC](https://keepassxc.org/)
* [KeePassDX (Android)](https://github.com/Kunzisoft/KeePassDX)

::right::
## Zum Nachlesen
* [BSI: Untersuchung von Passwortmanagern](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Publikationen/DVS-Berichte/passwortmanager.pdf?__blob=publicationFile&v=4)
* [heise: BSI prüft Passwort-Manager](https://www.heise.de/news/BSI-prueft-Passwort-Manager-Einige-ermoeglichen-theoretisch-Herstellerzugriff-11108570.html)
* [heise: Fünf Open-Source-Passwortmanager im Vergleich](https://www.heise.de/ratgeber/Fuenf-Open-Source-Passwortmanager-im-Vergleich-11172914.html?seite=all) (Paywall)
* [heise: Als Anfänger mit KeePassXC arbeiten](https://www.heise.de/ratgeber/Passwortmanager-auch-ohne-Cloud-Als-Anfaenger-mit-KeePassXC-arbeiten-11529151.html)
* [Bitwarden und Open-Source-Lizenzen](https://opsily.com/blog/is-bitwarden-open-source)

---
layout: two-cols-title
---

:: left ::
# Die Folien findet ihr hier

<QRCode value="https://github.com/hnaussed/passwort_manager" :size="200" render-as="svg" />

::right::
# Fragen?