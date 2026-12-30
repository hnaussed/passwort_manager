---
theme: neversink
title: Passwortmanager
author: Holger Nausséd
neversink_slug: 'DI.DAY: „Passwortmanager“'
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

# Basics

---

# Passwörter und Hashes

* Dient zum Nachweiß der eigenen Identität
* Passwörter sind geteilte Geheimnisse
* Passwörter werden gehashed gespeichert

<!--
Es gibt mehrere Möglichkeiten die eigene Identität nachzuweisen
* Nachweis der Kenntnis einer Information: Er weiß etwas, zum Beispiel ein Passwort
* Verwendung eines Besitztums: Email, Passkey, Handy
* Gegenwart des Benutzers selbst: Fingerabdruck
Alle Varianten haben Vor- und nachteile
-->

---

# Wie sollte ein Passwort aussehen?

Empfehlungen können widersprechen sich

* Nicht erratbares Passwort
* Zeichenlänge - Die Empfehlungen variieren
* Kein Standartpasswort für alle Services
* Länge wichtiger als Komlexität: Wichtig auch beim Eintippen
* Regelmässiger Passwortwechsel wird nicht empfohlern
* Ist sollte nicht auf einer Liste bekannter Passwörter stehen

<!--
BSI: Bundesamt für Informationstechnik, NIST ist die US amerikanische Variante
Empfehlungen: NIST vs BSI bei Verwendung von Zahlen und Sonderzeichen
Erratbar kann bedeuten: Geburtsdaten, Fussballverein, eigener Name

Zeichenlnage: Nist empfiehlt 15 Zeichen, BSI macht es davon Abhängig ob ein BruteForce Angriff möglich ist
-->

---

Neue Sterne am Sicherheitshimmmel

# 2FA
Zwei festgelegte Authentisierungsmittel unterschiedlicher Kategorie werden abgefragt
* Besitz
* Wissen 
* Eigenschaft

# Passkey


# TOTP

Hacker könnnen aber auch diese umgehen

<!--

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
Benutzt einen Passwortmanager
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