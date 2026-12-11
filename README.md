# LCNC-Cyclo – installer for testers

[Deutsch weiter unten](#deutsch)

This repo only contains the install script. LCNC-Cyclo itself is in a private repo, and every
tester gets their own read access to it.

Requirement: Debian 13 (Trixie), native or under WSL2 on Windows. The script builds LinuxCNC with
LCNC-Cyclo in its own folder (`~/lcnc-cyclo`). An existing LinuxCNC installation is left alone, but
don't run both at the same time.

The script talks German if your system language is German, otherwise English.

## Install

Get the script and make it executable:

    cd ~
    wget https://raw.githubusercontent.com/Slayer1000/lcnc-cyclo-tester/main/lcnc-cyclo-tester.sh
    chmod +x lcnc-cyclo-tester.sh

Run it (as a normal user, not as root):

    ./lcnc-cyclo-tester.sh

On the first run the script creates an access key and prints a line starting with `ssh-ed25519`.
Under WSL it's already in the Windows clipboard.

**To get access:** [open an issue with the "Request tester access" form](https://github.com/Slayer1000/lcnc-cyclo-tester/issues/new?template=tester-access.yml)
and paste that line. It's only the public part of the key, so it's safe to post. You'll get a
reply in the issue once access is unlocked.

Then press Enter in the script, or simply run it again later. As soon as the repo is reachable,
the script pulls everything, installs the packages it needs and builds LinuxCNC with LCNC-Cyclo.
The first time this takes 10 to 30 minutes depending on the computer.

Other target folder:

    CYCLO_DIR=~/test/lcnc-cyclo ./lcnc-cyclo-tester.sh

Only check whether access works:

    ./lcnc-cyclo-tester.sh --check

## Start

    cyclo-mock         GUI without LinuxCNC, quickest test
    cyclo-MikronSIM    simulation of a Mikron VCE 1000 (XYZ with B swivel head)
    cyclo-4achs        4-axis simulation
    cyclo-5achs        5-axis simulation

Update:

    cyclo-update

## Remove

    rm -rf ~/lcnc-cyclo
    rm -f ~/.local/bin/cyclo-* && sudo rm -f /usr/local/bin/cyclo-*

The access key is in `~/.ssh/lcnc_cyclo_ed25519` and can be deleted as well.

## Notes

- If port 22 is blocked in your network, the script switches to port 443 by itself.
- Only run your own machine configs as a copy with `cyclo-start <ini>`, because LCNC-Cyclo writes
  to the INI.
- Bugs and feedback: please use the bug button at the top of LCNC-Cyclo. It sends a screenshot,
  the logs and your description straight to me. Anything else can go into an issue here.

---

## Deutsch

Dieses Repo enthält nur das Installationsskript. LCNC-Cyclo selbst liegt in einem privaten Repo,
für das jeder Tester einen eigenen Lesezugang bekommt.

Voraussetzung: Debian 13 (Trixie), nativ oder unter WSL2 auf Windows. Das Skript baut LinuxCNC
mit LCNC-Cyclo in einem eigenen Ordner (`~/lcnc-cyclo`). Ein schon installiertes LinuxCNC bleibt
unberührt, beide sollten aber nicht gleichzeitig laufen.

Das Skript spricht Deutsch, wenn die Systemsprache Deutsch ist, sonst Englisch.

### Installation

Skript holen und ausführbar machen:

    cd ~
    wget https://raw.githubusercontent.com/Slayer1000/lcnc-cyclo-tester/main/lcnc-cyclo-tester.sh
    chmod +x lcnc-cyclo-tester.sh

Starten (als normaler Benutzer, nicht als root):

    ./lcnc-cyclo-tester.sh

Beim ersten Start erzeugt das Skript einen Zugangsschlüssel und zeigt eine Zeile an, die mit
`ssh-ed25519` beginnt. Unter WSL liegt sie schon in der Windows-Zwischenablage.

**Zugang anfragen:** [Issue mit dem Formular „Request tester access“ öffnen](https://github.com/Slayer1000/lcnc-cyclo-tester/issues/new?template=tester-access.yml)
und die Zeile einfügen. Das ist nur der öffentliche Teil des Schlüssels, den kann man ruhig
posten. Sobald der Zugang freigeschaltet ist, gibt es im Issue eine Antwort.

Danach im Skript Enter drücken oder es später einfach noch einmal starten. Sobald das Repo
erreichbar ist, holt das Skript alles, installiert die nötigen Pakete und baut LinuxCNC mit
LCNC-Cyclo. Das dauert beim ersten Mal je nach Rechner 10 bis 30 Minuten.

Anderer Zielordner:

    CYCLO_DIR=~/test/lcnc-cyclo ./lcnc-cyclo-tester.sh

Nur prüfen, ob der Zugang klappt:

    ./lcnc-cyclo-tester.sh --check

### Starten

    cyclo-mock         Oberfläche ohne LinuxCNC, schnellster Test
    cyclo-MikronSIM    Simulation einer Mikron VCE 1000 (XYZ mit B-Schwenkkopf)
    cyclo-4achs        Simulation 4 Achsen
    cyclo-5achs        Simulation 5 Achsen

Aktualisieren:

    cyclo-update

### Entfernen

    rm -rf ~/lcnc-cyclo
    rm -f ~/.local/bin/cyclo-* && sudo rm -f /usr/local/bin/cyclo-*

Der Zugangsschlüssel liegt in `~/.ssh/lcnc_cyclo_ed25519` und kann ebenfalls gelöscht werden.

### Hinweise

- Ist im eigenen Netz Port 22 gesperrt, weicht das Skript selbst auf Port 443 aus.
- Eigene Maschinenkonfigurationen nur als Kopie mit `cyclo-start <ini>` starten, weil LCNC-Cyclo
  in die INI schreibt.
- Fehler und Rückmeldungen bitte über den Käfer-Knopf oben in LCNC-Cyclo schicken. Der schickt
  Screenshot, Logs und deine Beschreibung direkt an mich. Alles andere gern als Issue hier.
