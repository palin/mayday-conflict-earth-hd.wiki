# Problemy z uruchomieniem i rozwiązania

| Objaw | Rozwiązanie |
| --- | --- |
| „Mayday Critical!” / „Error initializing Mayday CD” przy starcie gry | Gra nie rozpoznała płyty z muzyką (zabezpieczenie oryginalnej gry, nie patcha). Rozwiązanie: zamontuj pełny obraz płyty (np. .cue+.bin, .mds+.mdf) w **DAEMON Tools Lite** – sam plik .iso i montowanie przez Eksplorator Windows nie działają (brak ścieżek audio), obraz musi być zamontowany **przed **uruchomieniem gry, **inne programy do montowania mogą nie działać**, mimo że widzą ścieżki audio.|
| `SETUP.EXE` w ogóle się nie uruchamia albo Windows mówi, że to program 16-bitowy | otvdm nie jest zainstalowany – wróć do kroku 1. |
| „You do not have access to make the required system configuration modifications” | Instalator uruchomiono bez praw administratora – zrób krok 3 w PowerShellu jako administrator. |
| „Interrupt 0D #GP” przy starcie z płyty | Uruchomiono `MDStart.exe` – zamiast niego użyj `SETUP.EXE` (krok 3). |
| Patcher: „nieznana wersja pliku” | To nie jest czysta polska wersja 1.1p albo instalacja była minimalna. Zainstaluj grę ponownie (pełna instalacja) i sprawdź sumy z kroku 4. |
| Patcher: „Brak uprawnień do zapisu w folderze gry” | Gra jest w `Program Files`. Zainstaluj ją w innym folderze albo uruchom patcher jako administrator. |
| Patcher: „Plik jest używany” | Zamknij grę i spróbuj ponownie. |
| Gra: „Direct Draw Init Failed (80004001)” | Brakuje cnc-ddraw – uruchom patcher i kliknij **Zainstaluj patch** albo **Zaktualizuj**. |
| Gra prosi o płytę | Zamontuj obraz albo włóż płytę przed uruchomieniem gry, pod tą samą literą napędu co przy instalacji. Błąd „Error initializing Mayday CD” oznacza obraz bez ścieżek z muzyką (np. .iso albo montowanie przez WinCDEmu). |
| Brak dźwięku | Uruchom grę, otwórz **Mikser głośności** Windows, ustaw Mayday na 100 i wyjdź z gry przez menu. Wystarczy raz. |
| Filmy (intro, odprawy misji) się nie odtwarzają | Brakuje kodeka wideo PVEZ – zamontuj płytę, uruchom patcher i kliknij \*\*Zainstaluj kodek filmów\*\* (sekcja „Filmy w grze i w intro”). |
| Windows ostrzega przed patcherem | Kliknij **Więcej informacji → Uruchom mimo to**. Sumę kontrolną pliku podaje `SHA256.txt` w archiwum. |

Aby usunąć patch, uruchom `MaydayHD_x.y.z.exe` i kliknij **Przywróć oryginał**. cnc-ddraw zostaje, bo bez niego gra na Windows 10/11 nie działa.