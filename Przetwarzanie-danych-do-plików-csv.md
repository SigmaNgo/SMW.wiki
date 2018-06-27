1. Po sklonowaniu repo przejdź do folderu ```/rawData/```.
1. Zmień wszystkie pliki .doc do .docx (z niestotnego powodu pliki .doc nie są dobrze obsługiwane przez użyty poniżej skrypt; procedura zmiany .doc do .docx musi się odbyć za pomocą narzędzia spoza niniejszego repo).
1. Wykonaj komendę ```python transformAllFiles.py ../transformedData/```.
1. Skrypt transformuje wszystkie napotkane pliki .docx i .odt do plików .csv.

Specyfikacja czym jest plik csv znajduje się [tutaj](https://tools.ietf.org/html/rfc4180) i [tutaj](https://en.wikipedia.org/wiki/Comma-separated_values).
