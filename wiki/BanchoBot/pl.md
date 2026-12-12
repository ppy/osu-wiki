---
tags:
  - bancho
  - server bot
  - commands
  - announcements
  - bot serwera
  - komendy
  - ogłoszenia
---

# BanchoBot

::: alert-note
**Zobacz także:** [Bancho (strona ujednoznaczniająca)](/wiki/Disambiguation/Bancho).
:::

![Karta użytkownika BanchoBota](img/BanchoBot.jpg "Karta użytkownika BanchoBota")

**BanchoBot** (czasem nazywany też *Bancho*) jest botem stworzonym dla osu!, który pomaga użytkownikom czatu poprzez wyświetlanie określonych informacji i komunikatów związanych z grą, takich jak łączna ilość zagrań czy powtórek. Został on stworzony przez użytkownika ::{ flag=NZ }:: [Echo](https://osu.ppy.sh/users/431) i jest hostem [Bancho IRC](/wiki/Community/Internet_Relay_Chat) (Internet Relay Chat).

BanchoBot posiada także swój własny [profil osu!](https://osu.ppy.sh/users/3) oraz [konto na Twitterze](https://twitter.com/banchoboat).

## Komendy

::: alert-note
Listę komend klienta gry możesz sprawdzić w artykule dotyczącym [czatu](/wiki/Client/Interface/Chat_console#komendy)
:::

BanchoBot może odpowiadać na napisane przez użytkowników komendy za pomocą specjalnych wiadomości. Wszystkie komendy BanchoBota składają się z komend poprzedzonych znakiem `!` (wielkość liter nie ma znaczenia). Mogą zostać użyte zarówno na publicznych kanałach, jak i w rozmowie prywatnej z BanchoBotem.

Jeżeli zwykły użytkownik użyje komendy BanchoBota na kanale publicznym, inni użytkownicy jej nie zobaczą, a odpowiedź zostanie wyświetlona w prywatnej wiadomości od BanchoBota. Możesz także użyć komendy klienta gry `/bb`, aby automatycznie otworzyć zakładkę rozmowy prywatnej z BanchoBotem i natychmiastowo wysłać w niej wybraną komendę.

Poniżej można znaleźć listę wszystkich komend BanchoBota:

- [Help](#help)
- [Roll](#roll)
- [Stats](#stats)
- [Where](#where)
- [FAQ](#faq)
- [Report](#report)

### Help

```
!help
```

`!help` wyświetla listę wszystkich dostępnych komend BanchoBota. Przykład użycia komendy:

```
13:00 pippi: !help
13:00 BanchoBot: Standard Commands (!COMMAND or /msg BanchoBot COMMAND):
13:00 BanchoBot: WHERE <user>
13:00 BanchoBot: STATS <user>
13:00 BanchoBot: FAQ <item>|list
13:00 BanchoBot: REPORT <reason> - call for an admin
13:00 BanchoBot: REQUEST [list] - shows a random recent mod request
13:00 BanchoBot: ROLL <number> - roll a dice and get random result from 1 to number(default 100)
```

::: alert-notice
Komenda `!request` nie jest już obsługiwana przez BanchoBota.
:::

### Roll

```
!roll <atrybut>/<liczba>
```

`!roll` wybiera losową liczbę z zakresu od 1 do wybranej liczby. W przypadku, gdy nie wybrano liczby lub podano atrybut, zostanie wylosowana liczba z zakresu od 1 do 100. Przykłady użycia komendy:

```
13:00 pippi: !roll 1000
13:00 BanchoBot: pippi rolls 109 point(s)
```

```
13:01 pippi: !roll szansa na przegraną
13:01 BanchoBot: pippi rolls 75 point(s)
```

### Stats

```
!stats <użytkownik>
```

`!stats` wyświetla statystyki wybranego użytkownika i jego obecny status. Przedstawione statystyki zależą od [trybu gry](/wiki/Game_mode), w którym ostatnio grał, jednak BanchoBot nie poda informacji, z jakiego trybu pochodzą statystyki. Jeżeli użytkownik nie zagrał jeszcze żadnej beatmapy, BanchoBot wyświetli `User not found`, mimo że takie konto istnieje. Przykład użycia komendy:

```
13:01 pippi: !stats peppy
13:01 BanchoBot: Stats for peppy:
13:01 BanchoBot: Score: 427,514,691 (#94718)
13:01 BanchoBot: Plays: 7348 (lv66)
13:01 BanchoBot: Accuracy: 87.13%
```

Komenda `!stats` może wyświetlić jeden z siedmiu statusów użytkownika: Editing, Idle, Lobby, Modding, Multiplayer, Multiplayer oraz Playing. Przykład użycia komendy, gdy jest możliwe wyświetlenie statusu:

```
13:01 pippi: !stats peppy
13:01 BanchoBot: Stats for peppy is Playing:
13:01 BanchoBot: Score: 427,514,691 (#94718)
13:01 BanchoBot: Plays: 7348 (lv66)
13:01 BanchoBot: Accuracy: 87.13%
```

### Where

```
!where <użytkownik>
```

`!where` wyświetla obecną lokalizację wybranego użytkownika. Domyślnie zostanie wyświetlony jedynie kraj, jednak jeśli aktywował on opcję `Pokazuj innym nazwę twojego miasta`, wyświetlona zostanie również nazwa miasta. Przykład użycia komendy:

```
13:02 pippi: !where Ephemeral
13:02 BanchoBot: Ephemeral is in Australia
```

### FAQ

```
!faq <hasło>
```

```
!faq list
```

`!faq` wyświetla wiadomość przypisaną do hasła. Użycie atrybutu `list` spowoduje wyświetlenie listy wszystkich dostępnych haseł. BanchoBot domyślnie odpowie wiadomością w języku angielskim, jednak jest możliwe również otrzymania odpowiedzi w wybranym języku poprzedzając hasło [dwuliterowym kodem](/wiki/Article_styling_criteria/Formatting#locales) wybranego języka. Przykłady użycia komendy:

```
13:03 pippi: !faq peppy
13:03 BanchoBot: peppy is the lead developer and indeed, the creator of osu! and handles most of the project himself.
```

```
13:04 pippi: !faq ru:lines
13:04 BanchoBot: Умещайте свои мысли в меньшее количество строк, чтобы не получить сайленс.
```

### Report

::: alert-note
Więcej informacji o tym, jakie zachowanie powinno się zgłaszać, znajdziesz [w tym artykule](/wiki/Reporting_bad_behaviour).
:::

```
!report <użytkownik> <powód>
```

`!report` wysyła zgłoszenie do [moderatorów globalnych](/wiki/People/Global_Moderation_Team) odnośnie nieodpowiedniego zachowania danego użytkownika. Jeśli w jego nazwie znajdują się spacje, zamień je na znaki podkreślenia (np. `bardzo fajna nazwa` zostałaby zapisana jako `bardzo_fajna_nazwa`). Aby zgłosić moderatora, skontaktuj się z [zespołem wsparcia do spraw związanych z kontami](/wiki/People/Account_support_team#support@ppy.sh). Przykład zgłaszania zwykłego użytkownika za pomocą BanchoBota:

```
13:10 pippi: !report flyte spamming in #japanese
13:10 BanchoBot: Chat moderators have been alerted. Thanks for your help.
```

## Ciekawostki

- Na profilu BanchoBota w miejscu daty dołączenia jest wyświetlany napis „Od samego początku”
  - Oficjalna data dołączenia BanchoBota to 27 sierpnia 2007 22:09:14 UTC-5
