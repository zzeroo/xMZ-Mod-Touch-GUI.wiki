Das Quellcode Repository ist mit Autotools konfiguriert und wird mit
Capistrano verwaltet.

## Unit Tests

Die Unit Tests basieren auf [8][GLib's GTest] und sind nach dieser Anleitung:
https://esite.ch/2012/06/writing-tests-for-vala/ und den [9][libgee Beispielen]
aufgebaut.

Die tests werden im tests Verzeichnis erstellt. Außerdem müssen die Tests in
der Datei ./tests/testmain.vala eingetragen werden.

### Einzelne Tests mit gtester aufrufen

    gtester --verbose -p /TestExample tests/tests


## Autotools

    ./autogen.sh [evtl. Parameter für configure, z.B. --prefix=/usr]

## Capistrano

    cap staging deploy

oder

    cap production deploy

## Database

    sqlite3 src/testdb << EOF
    CREATE TABLE sensors (id INT, name TEXT, value DOUBLE);
    INSERT INTO tbl VALUES (1, "Sensor 1", 0);
    INSERT INTO tbl VALUES (2, "Sensor 2", 0);
    EOF


[8]: https://developer.gnome.org/glib/unstable/glib-Testing.html
[9]: http://git.gnome.org/browse/libgee/tree/tests/testcase.vala
[10]: https://git.gnome.org/browse/libgda/tree/samples/vala/
