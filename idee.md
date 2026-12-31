Vortrag für etwa 45 Minuten
Das Publikum besteht aus interessierten Laien und Mitgliedern des CCC
Der Vortrag wird im Rahmen des DiDays gehalten: https://di.day/de
slidev und neversink

# Motivation
* Ich hatte früher ein Standardpasswort (20 Jahre). Und plötzlich hatte ich von meinem Hoster eine Mail, auf meinem Account würden komische Sachen passieren. Mein Passwort wurde geleakt und jemand hatte es genutzt, um sich per SSH auf meinen Server einzuloggen.
* Meine Frau hatte Post von Ikea und einer französischen Supermarktkette, dass es ein Leak gab: E-Mail und Passwort-Hashes wurden abgegriffen
* Ich auch: Ich bin bei mydealz, die waren beim selben Dienstleister wie Ikea: Das ist so ein Trend, dass Dienstleister angegriffen werden.
Wenn das kein Grund ist, sich mit dem Thema Passwörter intensiver auseinanderzusetzen

# Passwörter, Passkeys, Hardware-Keys, 2FA
* Allgemeines zu Passwörtern, Hashes (ganz kurz, der Begriff kommt aber oft in den Medien vor)
* Vielleicht etwas zu Leaks und was das für mich bedeutet? Eigentlich ist jedes Passwort unsicher und man sollte sich darauf vorbereiten
* Wie sollte ein Passwort aussehen?
* Ein Passwort ist nicht genug? Hinweis auf 2FA bei Banken
 erklären (für Laien)
Es gibt Alternativen zu Passwörtern, aber ohne sie kommt man immer noch nicht aus.
Da sie komplex sein müssen, bietet es sich an, Passwortmanager zu benutzen

# Passwortmanager
Passwörter sind immer unsicher und Angreifer benutzen immer mehr Tricks wo ein komplexes Passwort allein nicht hilft.
Das bedeutet: Passkey, 2FA, aber selbst da gibt es Fälle. wo dieser Schutz ausgehebelt 
Das bedeutet auch man sollte damit rechnen, daß ein Passwort geleaket wird

* Erklären, warum man sie braucht und was sie können
    * Komplexe und eindeutige Passwörter kann man sich nicht merken
    * Füllen Passwörter und Passkeys auf Webseiten und in Apps aus
    * Passwortgenerator
    * Leak-Detektor
    * Zusatzdienste: SSH-Keys, E-Mail-Aliase, geräteübergreifender Zugriff, TOTP
    * Recovery, Familien-Sharing und digitalen Nachlass erklären
    * Können aber auch andere sensible Daten speichern, wie Bankdaten oder persönliche Informationen
        * Verweis auf den Vortrag in ../digitale_unabhaengigkeit_in_der_familie
    * Klären: Kann ein Passwortmanager-Anbieter gehackt werden: Ja, aber bei ihm liegen die meisten Daten verschlüsselt vor
    * Ist es 100 % sicher? Nein, wie bei Banken: Jemand kann versuchen, das Handy und den Computer zu übernehmen, der Aufwand ist nur groß
    

* Varianten mit Vor- und Nachteilen vorstellen, mit Präsentation von KeePass, Proton Pass
    * Offline-Manager wie KeePass
    * Passwortmanager bei Browsern
    * Online-Passwortmanager, Auswahl:
        Proton Pass,
        Bitwarden (Vaultwarden),
        1Password,
        Google Passwortmanager

# Welchen Passwortmanager soll ich nehmen?
Es kommt drauf an:
* Niedrigschwelliger Einstieg: Google Passwortmanager. 
Er bietet Unterstützung für Webseiten, Apps und Passkeys. Man ist im Google-Universum, das sollte man wissen und diese Entscheidung bewusst fällen. Ein Wechsel ist aber möglich, dadurch dass andere Anbieter Import-Funktionen anbieten. Passkeys und TOTP sind aber bei der Migration schwierig. Und immerhin hat man schon mal seine Passwörter zentral gespeichert.
    * Passphrase setzen: Ohne sie könnte Google laut BSI theoretisch auf die Daten zugreifen (siehe heise-Artikel zum BSI-Test in quellen.md)
* Wenn Offline wichtig ist: KeePassXC
    * Lokales KeePass-Datenbankfile
    * Es gibt ein Browser-Add-on
    * Synchronisation zwischen Geräten ist aber schwieriger
* Selbst hosten: via Vaultwarden oder Bitwarden: Erwähne Open-Source-Diskussion und was sie für den Endnutzer bedeutet. Erwähne aber auch, dass man da wissen sollte, was man tut
* Online: Es ist sehr bequem, siehe auch weiter oben: Proton Pass, Bitwarden (Vaultwarden) und 1Password, alle haben individuelle Stärken und Schwächen
* Alle Passwörter sind nur durch ein MasterPasswort gesicher: Das ist ein Nachteil

# Wie fange ich an?
* Erste Schritte
 * Manager auswählen (s. o.)
 * Langes, einmaliges Masterpasswort setzen
 * Zugang für den Notfall sicher ablegen
 * E-Mail-Konto zuerst umstellen, dann Bank und Shops
 * Den Rest beim nächsten Login ändern 




# Fazit
Standardpasswort ist out, auch so was wie Standardpasswort + Postfix, gerade in Zeiten von KI
Man sollte einen Passwortmanager benutzen 
Die Vorteile überwiegen einfach, vor allem bei der aktuellen Bedrohungslage



# Quellen

# Link zum GitHub-Repo