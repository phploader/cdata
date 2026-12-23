# TODO

- Bei der naechsten Umsetzung das interne Hashing von `crc32b` auf `xxh3` umstellen. Dafuer die PHP-Mindestversion in `composer.json` auf `^8.1` anheben und eine Datenbankmigration erstellen, die vorhandene Pfad- und Cache-Hashes auf das neue Format ueberfuehrt. Alle Erzeugungs- und Vergleichsstellen muessen dasselbe Hashformat verwenden.
