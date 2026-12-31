---
theme: neversink
title: Passwortmanager
author: Holger Nausséd
neversink_slug: 'DI.DAY: „Passwörter und Passwortmanager“'
---

# Passwortmanager



Jedes Passwort ist unsicher

---
layout: section
---

# Motivation

Passwörter spielen in unserem digitalen Leben eine wichtige Rolle

<!--
* Ich hatte früher ein Standartpasswort. Und plötzlich hatte ich von meinem Hoster eine Mail, auf meinem Account würden komische Sachen passieren. Mein Passwort wurde geleakt und jemand hatte es genutzt, um sich auf meinem Server einzuloggen und ihn als SPAM Mail Versender zu benutzen
* Meine Frau hatte Post von Ikea und einer französischen Supermarktkette, dass es ein Leak gab: E-Mail und Passwort-Hashes wurden abgegriffen
* Ich hatte auch Post bekommen, von mydealz, die benutzen den selben globalen Dienstleister wie Ikea. 

-->


---
layout: section
---

# Grundlagem
---

# Passwörter und Hashes

* Dient zum Nachweiß der eigenen Identität
* Passwörter sind geteilte Geheimnisse
* Passwörter werden gehashed gespeichert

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

Empfehlungen können widersprechen und haben sich im Laufe der Zeit geändert

* Passwort darf nicht erratbar sein 
* Zeichenlänge - Die Empfehlungen variieren, je länger desto besser
* Kein Standartpasswort für alle Services
* Länge wichtiger als Komlexität: Wichtig auch beim Eintippen
* Regelmässiger Passwortwechsel wird nicht mehr empfohlern
* Passwörtersollte nicht auf einer Liste bekannter Passwörter stehen


<!--

Empfehlungen: NIST vs BSI bei Verwendung von Zahlen und Sonderzeichen
Erratbar kann bedeuten: Geburtsdaten, Fussballverein, eigener Name

BSI: Bundesamt für Informationstechnik, NIST ist die US amerikanische Variante
Zeichenlnage: Nist empfiehlt 15 Zeichen, BSI macht es davon Abhängig ob ein BruteForce Angriff möglich ist
-->
---

# Alternative zu Passwörtern: Passphrases

Scrambler1-Copy8-Confused1-Handclap1-Clavicle4

<--
Alternative zu Passwörtern
Einprägsamer
Länger
Nicht erratbar "Wann werden die Lilien wieder in der ersten Liga spielen"
-->

---

Neue Sterne am Sicherheitshimmmel

# 2FA
Zwei festgelegte Authentisierungsmittel unterschiedlicher Kategorie werden abgefragt


# Passkey
Elektronischer Schlüssel

# TOTP: Time-based one-time password
Wird gerne als zweiter Faktor benutzt


<!--
Die Kategrieren haben wir eben kennengelernt: Besitzt, Wissen, Nutzer selber. Zum Besipiel Passwort und BestätigungsEmails

Passkey: Beim Passwort kennen zwei das Geheimniss und muss es eintippen, bei Passkey liegt der Schlüssel elektronisch gesichert auf dem Handy oder im Passwortmanager. Wir kriegen ihn nie zu sehen, auch das Authentifizieren passiert automatisch,

TOTP: Einwegpasswörter, man tauscht vorher aus, wie diese erzeugt werden
-->

---
layout: section
---

# Passwortmanager


---
layout: section
---

# Welchen Passwortmanager soll ich nehmen?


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