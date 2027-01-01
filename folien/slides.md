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

Dass Angreifer Accountdaten, die sie erbeutet haben, auch bei anderen lukrativen Diensten durchprobieren, ist kein Gerücht.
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

* Dienen zum Nachweis der eigenen Identität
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
* Eigentlich könnte man noch viel mehr erzählen: aber jetzt versteht man, wenn bei einem Leak "E-Mails und gehashte Passwörter" gestohlen wurden
-->

---

# Wie sollte ein Passwort aussehen?



* Ein Passwort darf nicht erratbar sein - Geburtsdaten, Fußballverein, eigener Name
* Zeichenlänge - Die Empfehlungen variieren, aber "je länger, desto besser"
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

Empfehlungen: NIST vs. BSI bei Verwendung von Zahlen und Sonderzeichen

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
* Darf nicht erratbar sein: "Hinter_eines_Baumes_Rinde" ist keine gute Passphrase



---
layout: top-title
---

::title::
# Neue Sterne am Sicherheitshimmel

::content::

## 2FA
Zwei festgelegte Authentisierungsmittel unterschiedlicher Kategorie werden abgefragt

## Passkey
* Elektronischer Schlüssel, der besonders gesichert gespeichert wird
* *Wichtig:* Der Schlüssel weiß, für welchen Dienst er da ist
* Benutzung erfolgt fast automatisch

## TOTP: Time-based one-time password
* Einmalpasswort
* Wird gerne als zweiter Faktor benutzt


<!--
Die Kategorien haben wir eben kennengelernt: Besitz, Wissen, Nutzer selber. Zum Beispiel Passwort und Bestätigungs-E-Mails
Bei Banken Pflicht

Falls das Passwort geklaut wurde, fehlt dem Dieb eventuell das zweite Authentisierungsmittel

2FA wird ausgehebelt, wenn alle Methoden mit dem Handy verknüpft sind: TOTP, E-Mail, Passkey

Passkey: Beim Passwort kennen zwei das Geheimnis und man muss es eintippen 

Bei Passkey liegt der Schlüssel elektronisch gesichert auf dem Handy oder im Passwortmanager. Wir kriegen ihn nie zu sehen, auch das Authentifizieren passiert automatisch. Hier wird auf jeden Fall ein Manager gebraucht, der die Schlüssel verwaltet

Der Schlüssel weiß, für welchen Dienst er da ist: Das erschwert Phishing!

fast automatisch: Man muss auf einen Knopf drücken, aber kein Passwort eintippen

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

Ein Wechsel ist aber möglich, dadurch dass andere Anbieter Import-Funktionen anbieten. Ob Passkeys und TOTP migriert werden können, ist schwierig. Und immerhin hat man schon mal seine Passwörter zentral gespeichert.

Zero-Knowledge: Anbieter kann selber nicht auf deine Daten zugreifen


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
* Sehr viele Features: Passkey, Passwortgenerator, Passwort-Checker u. v. m.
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

# Demo: KeePassXC

<!--
Folgendes zeigen:

* Passwortgenerator
* Passwort-Checker
* Eintrag einfügen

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
* Nicht nur für Passwörter nutzbar

::left::
Bitwarden
* Server zum Selbsthosten
* Amerikanische Firma
* Wahlweise europäischer Serverstandort 
::right::
Proton Pass
* Teil eines Ökosystems
* Etwas datensparsamer
* Europäischer Firmen- und Serverstandort
* Usability ist verbesserungswürdig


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
* Audits: Man vergewissert sich selber, dass ein Passwortmanager sicher ist, und verifiziert Fehler.
* Fork und Weiterführung: Wenn ein Projekt sich in eine Richtung entwickelt, die unvorteilhaft für einen ist, kann man das Projekt kopieren und mit Gleichgesinnten weiterführen: Das kommt oft vor, z. B. OpenBao und oft geht es bei einem Fork ruppig zu
* Das geht aber nur bei einer geeigneten Open-Source-Lizenz
* Die Lizenz beschreibt, was man mit dem Sourcecode machen darf und da gibt es sehr viele Varianten.
* Die Lizenz kann man nutzen, um den Sourcecode zu veröffentlichen, so dass sich andere von der Sicherheit des eigenen Produkts überzeugen können, und gleichzeitig die Möglichkeit von Forks stark einzuschränken: Diese Möglichkeit nutzt Bitwarden für einige Firmenfunktionen


Oft sind nicht alle Komponenten als Open Source freigegeben: Bitwarden: Client und Server, Proton Pass nur Client
Da der Client aber die Ver- und Entschlüsselung macht, ist das trotzdem sehr hilfreich

-->
---

# Demo: Proton Pass

<!--
Erwähnen: Ich selber nutze Proton

Folgendes zeigen:
* Baumstruktur zeigen
* Eintrag einfügen
* Passwortgenerator
* URL-Eintrag zeigen
* Passwort-Checker
-->

---

# Anmerkungen

* Die eigenen Passwörter sind nur durch ein Masterpasswort und 2FA geschützt
* Backupmöglichkeiten und Recovery prüfen und nutzen
* Kein hundertprozentiger Schutz: Social Engineering oder Trojaner umgehen das Passwortproblem

<!--
Die eigenen Passwörter sind nur durch ein Masterpasswort und 2FA geschützt: Da sollte man sorgfältig sein

Passwort sichern
Wiederherstellungsmöglichkeiten prüfen
Die Backupmöglichkeiten sollte man prüfen und nutzen
Die Regeln gelten natürlich auch für andere Dienste, wie E-Mail und Bankkonten

Auch wenn die Verschlüsselung der Passwortmanager sicher ist: Das wissen auch Hacker, die versuchen, das Problem zu umgehen
Bei Proton: Da sind gut gemachte Phishing-Mails im Umlauf: Quelle https://proton.me/de/blog/can-phishing-attacks-fool-you

Wenn diese Hürde genommen ist, hat ein Hacker Zugriff auf alle Passwörter

Manche Angriffe nutzen Passwortmanager aus: deswegen tragen Passwortmanager Login-Daten nicht vollautomatisch ein
-->

---

# Wie fange ich an?

 * Manager auswählen und ausprobieren (s. o.)
 * Langes, einmaliges Masterpasswort setzen und 2FA nutzen
 * Zugang für den Notfall sicher ablegen
 * Backupmöglichkeiten prüfen und ausprobieren
 * E-Mail-Konto zuerst umstellen, dann Banken, Versicherungen und Shops
 * Dabei aufräumen
 * Den Rest beim nächsten Login ändern 

<!--
Vorher: Was will man eigentlich? Was ist einem wichtig?
Eventuell auch wechseln oder monatlich ein Abo abschließen
User suchen die perfekte Lösung, die es nicht gibt
Eventuell macht es Sinn, auch mehrere Manager zu nutzen? Hybridlösungen bieten sich da an, KeePass und Bitwarden zum Beispiel

Aufräumen: Die Erben aufräumen

-->

---
layout: top-title
color: purple
---

:: title ::

# Fazit

:: content ::
Die Benutzung von Passwortmanagern hat Vor- und Nachteile.

* Bedeutet Aufwand und eventuell Kosten
* Kein hundertprozentiger Schutz
* Alle Passwörter sind an einer Stelle und lassen sich bequem verwalten
* Lange und sichere Passwörter für jeden Dienst ohne Passwortmanager nicht möglich

Vorteile überwiegen
<!--

Trotz aller Nachteile: die Vorteile überwiegen so stark

-->
---

# Bonusfolie: Mein Passwort- und Passwortmanager-Weg

* Standardpasswort-Phase bis zur Übernahme meines Servers
* Passwörter nach einem Schema: MeinPasswort2Dienstname3-
* KeePass Classic
* Zeit von https://haveibeenpwned.com/, Wechsel auf KeePassXC und Google Passwortmanager
* Wechsel auf Passkey und Google Authenticator
* YubiKey-Hardware-Stick (kurz)
* Proton Pass und KeePassXC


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