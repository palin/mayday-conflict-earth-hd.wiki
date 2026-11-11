# Mayday HD – instalacja od zera (Windows 10/11)

Ten poradnik prowadzi od zera do zainstalowanego najnowszego patcha Mayday HD na Windows 10 lub 11. Całość zajmuje około 20 minut.

## Czego potrzebujesz

- **Oryginalną polską wersję gry (1.1p)**: płytę CD albo pełny obraz płyty (MDF+MDS lub CUE+BIN). Inne wersje językowe nie są obsługiwane. Plik .iso nie wystarczy: płyta ma 7 ścieżek z muzyką, których ISO nie zawiera, a bez nich gra kończy się błędem „Error initializing Mayday CD”. Kompletny obraz polskiej wersji ma około 830 MB.
- **Windows 10 lub 11, 64-bitowy**, oraz konto z prawami administratora.
- **Program do montowania obrazów**, jeśli instalujesz z obrazu, najlepiej DAEMON Tools Lite (wersja darmowa). Nie używaj WinCDEmu ani wbudowanego w Windows montowania – nie udostępniają grze ścieżek z muzyką.
- **otvdm (winevdm)**: darmowy program, który pozwala uruchamiać 16-bitowe programy instalacyjne z lat 90. Szczegóły w kroku 1.
- **Patcher Mayday HD**: najnowszy plik `MaydayHD_x.y.z.zip` (wybierz najnowszą wersję) z [Releases](https://github.com/palin/mayday-conflict-earth-hd/releases).

Gra po instalacji nadal sprawdza płytę, więc obraz (albo płyta) musi być zamontowany przy każdym uruchomieniu gry.

## Krok 1: zainstaluj otvdm

Instalator gry jest 16-bitowy, a 64-bitowy Windows 10/11 nie uruchamia takich programów. otvdm to usuwa: po instalacji 16-bitowe programy otwierają się zwyczajnie.

1. Wejdź na stronę [otvdm (winevdm) – wydania](https://github.com/otya128/winevdm/releases) i pobierz plik ZIP najnowszej wersji stabilnej (`otvdm-v….zip`).
2. Rozpakuj go do stałego folderu, np. `C:\otvdm`. Nie usuwaj tego folderu po instalacji – otvdm działa z niego.
3. Kliknij prawym przyciskiem plik `install.inf` i wybierz **Zainstaluj** (albo uruchom skrót `install`). Potwierdź pytanie o uprawnienia administratora.

otvdm odinstalujesz, uruchamiając `uninstall.reg` z tego samego folderu. Jeśli po dużej aktualizacji Windows programy 16-bitowe znowu przestaną działać, powtórz punkt 3.

## Krok 2: włóż płytę albo zamontuj obraz

- **Płyta CD:** włóż ją do napędu. Jeśli Windows sam otworzy menu płyty (autostart), zamknij je – nie używamy go.
- **Obraz MDF+MDS lub CUE+BIN:** otwórz w programie do obrazów (np. DAEMON Tools Lite) plik `.mds` albo `.cue` – nie `.mdf`/`.bin`. Pliki z pary muszą leżeć w tym samym folderze.

Otwórz **Mój komputer** i zapisz literę nowego napędu z grą, np. `F:`. Będzie potrzebna w kroku 3. Instalator zapisuje tę literę w pliku install.ini gry, więc później obraz trzeba montować zawsze pod tą samą literą.

Nie uruchamiaj `MDStart.exe` z płyty. Ten program startowy na Windows 10/11 kończy się błędem „Interrupt 0D #GP” i nie jest potrzebny.

## Krok 3: zainstaluj grę z PowerShella jako administrator

Instalator musi działać z prawami administratora. Uruchomiony zwyczajnie z Eksploratora kończy się komunikatem „You do not have access to make the required system configuration modifications”.

1. Kliknij prawym przyciskiem **Start** i wybierz **Terminal (Administrator)** albo **Windows PowerShell (Administrator)**. Potwierdź pytanie o uprawnienia.
2. Wpisz poniższe polecenia, zamieniając `F:` na literę napędu z kroku 2:

a) najpierw zmień katalog roboczy na napęd cd: 
   ```powershell
   Set-Location F:\
   ```
b) następnie uruchom program instalacyjny
   ```powershell
   .\SETUP.EXE
   ```

3. W instalatorze wybierz **instalację maksymalną (pełną)**, nie minimalną. Przy minimalnej część danych zostaje na płycie, a patcher potrzebuje kompletnej gry na dysku.
4. Jako folder docelowy wybierz miejsce **poza** `C:\Program Files`, np. `C:\Gry\Mayday`. W „Program Files” Windows blokuje zapis do plików gry i patcher by ich nie zmienił.
5. Gdy instalator zaproponuje **Power!Video**, kliknij **Anuluj**. To stary kodek wideo, który nie jest potrzebny.
6. Gdy zaproponuje **DirectX 5 (DirectX Setup)**, również kliknij **Anuluj**. Windows 10/11 ma nowszy DirectX, a stary instalator mógłby tylko narobić problemów.
7. Dokończ instalację. Nie uruchamiaj jeszcze gry – bez patcha (cnc-ddraw) na Windows 10/11 i tak by nie wystartowała.

Folderem gry jest folder, w którym leży plik `Mayday.exe`.

## Krok 4: sprawdź pliki gry (opcjonalnie)

Patcher sam sprawdza pliki i odrzuca inne wersje, więc ten krok można pominąć. Przydaje się, gdy coś nie działa albo instalujesz z obrazu z nieznanego źródła.

W PowerShellu (wystarczy zwykły, bez administratora) przejdź do folderu gry i policz sumy kontrolne:

```powershell
Set-Location "C:\Gry\Mayday"
Get-FileHash .\Mayday.exe, .\mayday.art, .\Intro.exe | Format-Table Hash, Path
```

| Plik | Rozmiar | SHA256 |
| --- | --- | --- |
| Mayday.exe | 684 032 bajty | `9F9AB3F11A25BB2241537E984E1E487EB8E97282DBEB20F6AB0D137F359EBFB4` |
| mayday.art | 23 185 090 bajtów | `08016DE9343D6FD0971FF6D9ECE4904D33BF7D26E1FE6502A7EDD6B0D347C613` |
| Intro.exe | 312 191 bajtów | zaczyna się od `3C3A1FC3` |

Jeśli suma `Mayday.exe` lub `mayday.art` się nie zgadza, to nie jest czysta polska wersja 1.1p i patcher jej nie przyjmie.

## Krok 5: zainstaluj Mayday HD

1. Rozpakuj `MaydayHD_x.y.z.zip` i skopiuj `MaydayHD_x.y.z.exe` do folderu gry (obok `Mayday.exe`). Wtedy patcher sam znajdzie grę.
2. Uruchom `MaydayHD_x.y.z.exe`. Windows pokaże niebieskie okno „system Windows ochronił ten komputer”, bo plik pochodzi z internetu i nie ma podpisu cyfrowego. Kliknij **Więcej informacji**, a potem **Uruchom mimo to**.
3. Sprawdź, czy w polu **Folder gry** jest folder z `Mayday.exe`. Jeśli nie, kliknij **Wybierz…** i wskaż go.
4. Status powinien brzmieć: **„✓ Polska wersja 1.1p – oryginalne pliki. Patch nie jest zainstalowany.”**
5. Intro jest domyślnie wyłączone. Jeśli chcesz je oglądać przy każdym starcie, zaznacz **Odtwarzaj intro przy starcie** – patcher ustawi wtedy dla `Intro.exe` tryb 256 kolorów.
6. Kliknij **Zainstaluj patch** (płyta musi być zamontowana). Gdy Windows zapyta o uprawnienia administratora dla instalacji kodeka filmów, kliknij Tak, a potem poczekaj na komunikat „Mayday HD x.y.z został zainstalowany”.

Patcher instaluje wszystkie poprawki naraz oraz cnc-ddraw, bez którego gra na Windows 10/11 nie startuje. Oryginalne pliki zapisuje w folderze `MaydayHD_backup`, a **Przywróć oryginał** w każdej chwili je przywraca.

Ustawienie intro można zmienić później: uruchom patcher ponownie, zmień pole wyboru i kliknij **Zapisz ustawienie intro**.

## Krok 6: pierwsze uruchomienie gry

1. Upewnij się, że płyta jest w napędzie albo obraz jest zamontowany.
2. Uruchom `Mayday.exe` z folderu gry (albo skrót z menu Start).
3. Gra powinna wystartować w 1920×1080. Rozdzielczość zmienisz w opcjach gry: pozycja „1024×768” oznacza teraz 1920×1080.
4. Gra rysuje obraz z częstotliwością monitora, np. 144 Hz. Jeśli w systemie monitor jest ustawiony na 60 Hz, zmień to w **Ustawienia → System → Ekran → Zaawansowane ustawienia wyświetlania**.
5. Ustawienia wyświetlania (okno lub pełny ekran, wygładzanie, synchronizacja pionowa) zmienisz programem **cnc-ddraw config** w folderze gry.

Nie uruchamiaj gry jako administrator i nie włączaj dla `Mayday.exe` trybu zgodności – nie jest potrzebny.

## Filmy w grze i w intro (kodek PVEZ)

Filmy w intro i w odprawach misji są zapisane starym kodekiem Power!Video (PVEZ), którego Windows 10/11 nie ma. **Patcher instaluje go automatycznie z płyty gry** podczas kroku 5 – nic nie trzeba kopiować ręcznie.

- Obraz płyty (albo płyta) musi być zamontowany, gdy klikasz **Zainstaluj patch**. Patcher bierze kodek z pliku `PV_WIN\SETUP_PV.EXE` na płycie.
- Windows zapyta wtedy jeden raz o zgodę administratora (kodek trafia do `C:\Windows\SysWOW64` i do rejestru). Kliknij **Tak**.
- Jeśli płyta nie była zamontowana albo odmówiłeś zgody, zamontuj ją i uruchom patcher ponownie – przycisk będzie się nazywać **Zainstaluj kodek filmów**.
- Instalator Power!Video z płyty (`SETUP_PV.EXE`) nie działa na Windows 10/11 – nie uruchamiaj go.

## Rozwiązywanie problemów

| Objaw | Rozwiązanie |
| --- | --- |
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

## Źródła

- [otvdm (winevdm) – instrukcja instalacji](https://raw.githubusercontent.com/otya128/winevdm/master/README.md)
- [otvdm – pobieranie](https://github.com/otya128/winevdm/releases)
- [cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw) (dołączony do patchera, licencja MIT)
