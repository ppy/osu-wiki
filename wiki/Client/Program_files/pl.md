---
no_native_review: true
---

# Pliki osu!

::: alert-note
**Zobacz także**: [Formaty plików osu!](/wiki/Client/File_formats)
:::

![Zawartość folderu instalacyjnego osu! w systemach Windows oraz macOS](img/file_structure.jpg "Zawartość folderu instalacyjnego osu! w systemach Windows oraz macOS")

**Pliki osu!** to zbiór plików, których osu! używa do uruchamiania gry oraz śledzenia różnych działań użytkownika. Pliki te są automatycznie tworzone podczas instalacji i są niezbędne do prawidłowego funkcjonowania gry.

## Lokalizacja

Wszystkie pliki osu! znajdują się w folderze instalacyjnym gry, który domyślnie znajduje się w poniższych lokalizacjach:

| Windows | macOS |
| :-- | :-- |
| `C:\Users\<Nazwa użytkownika>\AppData\Local\osu!` | `/Applications/osu!.app/Contents/Resources/drive_c/osu!` |

## Pliki

::: alert-caution
**Uwaga**
Upewnij się, że wykonałeś kopię zapasową poniższych plików przez ich ręcznym edytowaniem. Jeśli nie będziesz ostrożny, może to doprowadzić do zepsucia gry.
:::

### .cfg (pliki konfiguracyjne)

Pliki konfiguracyjne przechowują ustawienia gry. W przeciwieństwie do innych plików gry są czytelne dla człowieka oraz można je otworzyć i edytować za pomocą programu do edycji tekstu.

| Nazwa pliku | Funkcja |
| --: | :-- |
| `osu!.cfg` | Przechowuje informacje dotyczące dokumentacji osu! oraz obecnej [wersji gry](/wiki/Client/Release_stream) (*nigdy nie powinien być ręcznie modyfikowany, chyba że jest to absolutnie konieczne*) |
| `osu!.<systemowa nazwa użytkownika>.cfg` | Przechowuje [opcje gry](/wiki/Client/Options) oraz inne ustawienia. Zobacz także: [Plik konfiguracyjny użytkownika](/wiki/Client/Program_files/User_configuration_file) |
| `tournament.cfg` | Przechowuje dane dotyczące [osu!tourney](/wiki/osu!_tournament_client/osu!tourney) oraz [klienta turniejowego osu!](/wiki/osu!_tournament_client) |

### .db (pliki baz danych)

Pliki baz danych zawierają informacje potrzebne do prawidłowego funkcjonowania gry, takie jak zapisane wyniki oraz zapisane w pamięci podręcznej [beatmapy](/wiki/Beatmap).

| Nazwa pliku | Funkcja |
| --: | :-- |
| `collection.db` | Przechowuje lokalnie stworzone kolekcje beatmap |
| `osu!.db` | Przechowuje bazę danych beatmap gry |
| `presence.db` | Przechowuje listę graczy połączonych z czatem w formie pamięci podręcznej |
| `scores.db` | Przechowuje zaimportowane oraz lokalnie osiągnięte wyniki |

### .dll (rozszerzenie aplikacji)

Pliki `.dll` ([dynamic-link library](https://pl.wikipedia.org/wiki/DLL)) to komponenty oraz zależności osu!. Wszystkie wymienione tutaj pliki, poza tymi związanymi z osu!, pochodzą z innych źródeł i zostały zintegrowane z frameworkiem gry.

| Nazwa pliku | Funkcja |
| --: | :-- |
| `avcodec-51.dll` | Pozwala grze na enkodowanie/dekodowanie plików wideo i audio. |
| `avformat-52.dll` | Pozwala grze odczytywać różne formaty wideo i audio |
| `avutil-49.dll` | Zapewnia podstawowe narzędzia służące procesowaniu plików multimedialnych |
| `bass.dll` | Pozwala grze odtwarzać dźwięk |
| `bass_fx.dll` | Wtyczka do `bass.dll`, która pozwala grze wykonywać działania związane z przetwarzaniem sygnałów, takie jak kwantyzacja [tempa](/wiki/Music_theory/Tempo) czy odtwarzanie wstecz |
| `d3dcompiler_47.dll` | Umożliwia procesowanie kodu shadera gry przez kartę graficzną gracza |
| `libEGL.dll` | Umożliwia natywne renderowanie okna gry w różnych systemach operacyjnych |
| `libEGLESv2.dll` | Wspomaga grę w procesowaniu renderowania grafik 3D przy użyciu akceleracji sprzętowej |
| `Microsoft.Ink.dll` | Współdzielony moduł, który osu! wykorzystuje do wykonywania niektórych zadań systemowych równolegle z innymi aplikacjami |
| `OpenTK.dll` | Umożliwia grze korzystanie z różnych funkcji [OpenGL](https://pl.wikipedia.org/wiki/OpenGL) takich jak obsługa wejścia klawiatury i myszki |
| `osu!auth.dll` | Zajmuje się autoryzacją gracza po stronie klienta |
| `osu!gameplay.dll` | Różne moduły powiązane z elementami rozgrywki |
| `osu!seasonal.dll` | Przechowuje informacje dotyczące sezonowych teł |
| `osu!ui.dll` | Różne moduły powiązane z wyświetlaniem interfejsu |
| `pthreadgc2.dll` | Umożliwia grze korzystanie z [wielowątkowości](https://pl.wikipedia.org/wiki/Wielowątkowość) |

### .exe (pliki aplikacji)

Pliki aplikacji to główne komponenty gry. Pliki te można bezpiecznie uruchomić, o ile zostały pobrane z oficjalnej [strony osu!](https://osu.ppy.sh/home/download).

| Nazwa pliku | Funkcja |
| --: | :-- |
| `osu!.exe` | Uruchamia osu! |
| `osume.exe` | Pozwala graczowi ręcznie zaktualizować oraz naprawić pliki gry (*wycofano na rzecz aktualizatora wbudowanego w `osu!.exe`*) |

## Foldery

### Chat

Folder `Chat` przechowuje logi czatu. Pojawia się tylko wtedy, gdy gracz włączy w opcjach `Automatycznie zapisuj prywatne wiadomości` lub po użyciu przynajmniej raz na [czacie](/wiki/Client/Interface/Chat_console) komendy `/savelog`.

Nazwy plików zawierających logi czatu mają format `{Nazwa_kanału}-{RRRRMMDD}-{GGMMSS}`. Są przechowywane w formie zwykłego pliku tekstowego (`.txt`), który można otworzyć za pomocą dowolnego edytora tekstu. Przykładowo, log czatu o nazwie `#multiplayer-20121115-040845.txt` wskazuje, że przechowuje wiadomości z kanału `#multiplayer` oraz że został zapisany 15 listopada 2012 roku o godzinie 04:08:45 czasu lokalnego. Logi wiadomości prywatnych również są przechowywane w formie pliku tekstowego. Ich pliki mają format `{nazwa_użytkownika}`. Przykładowo, prywatne wiadomości pomiędzy graczem oraz ::{ flag=AU }:: [peppy](https://osu.ppy.sh/users/2) byłyby przechowywane w pliku `peppy.txt`.

### Downloads

Folder `Downloads` przechowuje pliki beatmap pobieranych za pomocą [osu!direct](/wiki/osu!supporter#osu!direct) (wymaga aktywnego statusu [donatora osu!](/wiki/osu!supporter)). Po ukończeniu pobierania pliki te są przenoszone do folderu `Songs`.

### Exports

Folder `Exports` przechowuje beatmapy oraz skórki wyeskportowane z klienta gry. Pojawia się tylko wtedy, gdy gracz przynajmniej raz użyje znajdującej się w [wyborze skórki](/wiki/Client/Options#skórka.1) opcji `Eksportuj jako .osk` lub znajdującej się w [edytorze](/wiki/Client/Beatmap_editor/Menu#file) opcji `Eksportuj archiwum`.

### Localisation

Folder `Localisation` przechowuje pobrane tłumaczenia gry. Pojawia się tylko wtedy, gdy gracz przynajmniej raz zmieni w opcjach język gry.

### Logs

Folder Logs przechowuje [logi](/wiki/Help_centre#log-files) osu!, wykorzystywane głównie podczas [rozwiązywania problemów z grą](https://github.com/ppy/osu/discussions/15188). Folder ten pojawi się tylko wtedy, gdy gracz przynajmniej raz uruchomi [wersję gry](/wiki/Client/Release_stream) `Cutting Edge (Experimental)`.

### Replays

::: alert-notice
**Uwaga**
Niektóre starsze powtórki mogą być odtwarzane mniej płynnie, gdyż zostały zapisane przy użyciu niższej częstotliwości próbkowania.
:::

Folder `Replays` przechowuje pliki lokalnych [powtórek](/wiki/Gameplay/Replay), zawierające informacje na temat wyniku oraz ruchów kursora i kliknięć gracza podczas rozgrywki. Powtórkę można zapisać naciskając klawisz `F2` na ekranie wyniku lub klikając prawym przyciskiem myszy dowolny wynik na lokalnym rankingu, a następnie wybierając opcję `2. Export replay`. Powtórek nie można zaimportować, jeśli w folderze gry nie znajduje się powiązana z nią beatmapa.

Nazwy plików z powtórkami mają format `{Lokalna nazwa gracza} - {Artysta} - {Tytuł} {[Poziom trudności]} {(RRRR-MM-DD)} {Tryb gry}`. Przykładowo, powtórka `dummytest1 - Loituma - Ievan Polkka [SPINNER-MADNESS] (2013-08-12) OsuMania.osr` wskazuje, że zawarty w niej wynik został ustanowiony na beatmapie [Loituma - Ievan Polkka](https://osu.ppy.sh/beatmapsets/36323) dnia 12 sierpnia 2013 roku w trybie gry [osu!mania](/wiki/Game_mode/osu!mania).

### Screenshots

Folder `Screenshots` przechowuje zrzuty ekranu wykonane za pomocą powiązanego klawisza (domyślnie `F12`).

Nazwy plików zrzutów ekranu mają format `screenshot###`, gdzie „###” to licznik wykonanych zrzutów ekranu. Domyślnie zrzuty ekranu będą zapisywane w formacie `.jpg`, jednak w opcjach można ustawić zapisywanie w formacie `.png`.

### Skins

::: alert-note
**Zobacz także:** [Tworzenie skórek](/wiki/Skinning)
:::

Folder `Skins` zawiera stworzone przez użytkowników [skórki](/wiki/Skin), które mogą być używane w celu zmiany wyglądu [interfejsu](/wiki/Client/Interface) oraz elementów rozgrywki. Gracze mogą pobierać skórki jako pliki `.osk` z [forum poświęconego skórkom](https://osu.ppy.sh/community/forums/15) lub z innych stron. Aby zainstalować skórkę, należy podwójnie kliknąć pobrany plik lub przeciągnąć go do okna gry.

Wbudowana skórka o nazwie *Default* nie posiada swojego własnego folderu oraz nie można jej usunąć.

### Songs

Folder `Songs` przechowuje beatmapy gracza, których minimalna zawartość składa się z plików `.osu` ([poziomy trudności](/wiki/Beatmap/Difficulty)), `.mp3`/`.ogg` (audio) oraz `.jpg`/`.png`/`.gif` ([obraz tła](/wiki/Beatmap/Background)). Niektóre beatmapy mogą zawierać również pliki `.wav`/`.ogg` ([hitsoundy](/wiki/Beatmapping/Hitsound)), `.osb` ([storyboard](/wiki/Storyboard)) oraz `.mp4`/`.flv` (wideo), a także dodatkowe podfoldery dla grafik wykorzystywanych w storyboardzie czy elementów skórki.

Domyślnie nazwy folderów z beatmapami mają format`{BeatmapSetID} {Artysta} - {Tytuł utworu}`. Przykładowo, folder beatmapy o nazwie `57950 SOUND HOLIC - Drive My Life` wskazuje, że zawiera pliki beatmapy [SOUND HOLIC - Drive My Life](https://osu.ppy.sh/beatmapsets/57950). Foldery niektórych bardzo starych beatmapy (oraz nieopublikowanych beatmap) niekoniecznie będą nazwane w ten sam sposób.
