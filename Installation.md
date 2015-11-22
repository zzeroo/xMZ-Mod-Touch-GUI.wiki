
## Installation

### Abhängikeiten

Zunächst müssen die nötigen Tools, Programme und Bibliotheken installiert werden.

    apt-get install -qq -y git autoconf build-essential valac libgtk-3-dev libgee-0.8-dev

### aus den Quellen übersetzen

Nun kann der Quellcode aus dem Git Repository ausgecheckt werden.

    git clone https://github.com/zzeroo/xMZ-Mod-Touch-GUI.git


Anschließend kann das Programm mit dem bekannten Dreisatz erstellt und installiert werden.

    ./autogen.sh [--prefix=/home/your_username/.local]
    make
    make install

Diese drei Befehle erstellen die folgenden Dateien.

aclocal.m4
autom4te.cache
config.log
config.status
configure
depcomp
xmz-mod-touch-gui
xmz-mod-touch-gui.c
xmz-mod-touch-gui.desktop
xmz_mod_touch_gui-xmz-mod-touch-gui.o
xmz_mod_touch_gui_vala.stamp
install-sh
missing
Makefile.in
Makefile

Der Befehl `make` linkt alle Bibliothken.

`make install`, installiert die Anwendung in /home/your_username/.local/bin und
installiert die xmz_mod_touch_gui_vala.desktop Datei nach
`/home/your_username/.local/share/applications`

### Deinstallation

Für die Deinstallation bitte diesen Befehl verwenden:

    make uninstall

### Packing

Es kann auch ein tarball erstellt weden, verwende dazu diesen Befehl:

    make distcheck
