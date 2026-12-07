[Repozytorium semestralne na GitHubie](https://github.com/Roseru/metody-sztucznej-inteligencji)

# Laboratorium 2. Plan rozpoznawania spamu

Aplikacja Codex · model GPT-6.2 Astra · poziom rozumowania High

## Cel i dane

Lokalny prototyp ma przyjąć temat i treść jednej wiadomości, a następnie zwrócić etykietę `spam` lub `ham` (prawidłowa poczta). Praca odbywa się na kopii danych z korpusu Apache SpamAssassin, poza rzeczywistą skrzynką. Każdy wiersz CSV opisuje jedną wiadomość. Pole `text` zawiera jej temat i treść, `label` podaje znaną kategorię, a `message_id` pozwala później powiązać przewidywanie z właściwym wierszem.

| Zbiór | Prawidłowa poczta | Spam | Przeznaczenie |
|---|---:|---:|---|
| `train.csv` | 120 | 60 | Dopasowanie reprezentacji i uczenie Bayesa |
| `validation.csv` | 40 | 20 | Ocena przewidywań po zakończeniu uczenia |

W obu zbiorach wszystkie trzy pola są wypełnione. Identyfikatory są unikalne, a teksty różnią się również po ujednoliceniu wielkości liter i odstępów. Na tej podstawie można zachować wszystkie 240 wierszy i oryginalny podział.

## Reprezentacja i wybór modelu

Wybrany wariant obejmuje jeden wielomianowy naiwny klasyfikator Bayesa. Dostaje pełny temat i treść wiadomości w postaci zliczeń pojedynczych słów. Po sprowadzeniu liter do małych każdy wyraz ze słownika zajmuje stałą pozycję w wektorze. Przykładowy temat „Low Price Smokes” dodaje po jednym wystąpieniu słowom `low`, `price` i `smokes`. Zliczenia zachowują częstość słów, a pomijają kolejność i interpunkcję.

Podczas uczenia Bayes oszacuje, jak często poszczególne słowa występują w każdej klasie. Przy przewidywaniu połączy informacje o słowach wiadomości i częstości klas. W zbiorze treningowym słowo `free` wystąpiło 147 razy w spamie i 21 razy w prawidłowej poczcie. Po uwzględnieniu różnej łącznej długości tekstów daje to odpowiednio około 6,7 i 0,8 wystąpienia na tysiąc słów zapisanych literami angielskiego alfabetu. Taką wskazówkę można prześledzić w danych. Jej obecność w obu klasach pokazuje również ryzyko reguły, która oznaczałaby każdy e-mail zawierający `free` jako spam.

Alternatywą jest regresja logistyczna. Może przyjąć te same zliczenia i uczyć się wspólnie wag słów pod kątem odróżniania klas. Powodem wyboru Bayesa do pierwszej wersji jest prosty związek między częstością słów w obu klasach a decyzją modelu. Jego ograniczeniem jest założenie niezależności słów w obrębie klasy. Słowa tworzące jeden typowy zwrot mogą przez to zostać potraktowane jako kilka osobnych przesłanek.

## Od uczenia do oceny

1. Z tekstów 180 wiadomości treningowych utworzyć słownik i ustalić kolejność słów. Każdą wiadomość przekształcić w wektor zliczeń. Dane walidacyjne pozostają poza tym krokiem, aby słownik powstał wyłącznie z informacji dostępnych podczas uczenia.
2. Na wektorach treningowych i znanych etykietach dopasować Bayesa. Zapisać razem reguły przekształcania tekstu, uporządkowany słownik i parametry modelu. Jeśli podczas uczenia piąta pozycja oznaczała słowo `free`, przy ocenie musi nadal oznaczać `free`. Gdyby po zmianie słownika pod tę pozycję trafiły dwa wystąpienia `meeting`, model potraktowałby je jak dwa wystąpienia `free`. Zwykła wiadomość o spotkaniu mogłaby wówczas trafić do spamu.
3. Dla każdej z 60 wiadomości walidacyjnych zastosować zapisany słownik, pomijając nieznane słowa. Na podstawie zliczeń wyznaczyć klasę i zapisać ją z identyfikatorem. Tak samo prototyp sklasyfikowałby nowy mail bez znanej etykiety.
4. Dopiero po uzyskaniu przewidywań porównać je po identyfikatorach z etykietami walidacyjnymi. Policzyć poprawne rozpoznania obu klas, przeoczony spam i fałszywe alarmy.

## Planowana ocena i możliwe korekty

**Czułość dla spamu** to liczba wykrytych spamów podzielona przez 20. Pozostałe z tych 20 wiadomości to przeoczenia. **Odsetek fałszywych alarmów** to liczba prawidłowych wiadomości oznaczonych jako spam podzielona przez 40. Obok obu odsetków warto podać liczby pomyłek. Reguła stale zwracająca `ham` uzyskałaby 40 poprawnych odpowiedzi na 60 i przeoczyłaby cały spam. Jest to punkt odniesienia wynikający z liczebności klas. Ocena na 60 wiadomościach walidacyjnych pozostaje przyszłym krokiem.

Przy tej samej liczbie poprawnych odpowiedzi w swojej skrzynce wolę filtr, który przepuści jeden spam. Mogę zauważyć go i usunąć. Ważnej wiadomości błędnie przeniesionej do spamu mogę w ogóle nie zauważyć.

Brak identycznych tekstów nie wyklucza podobnych wiadomości po obu stronach podziału. Treningowy rekord `0ed19e04c69885eb` i walidacyjny `eec728149e9886d7` mają zbliżone tematy i wspólny fragment treści. Przed interpretacją wyniku warto sprawdzić, ile wiadomości walidacyjnych ma taki odpowiednik, i osobno obejrzeć pomyłki dla obu grup. Jeśli wynik zależałby głównie od rozpoznawania znanych szablonów, do sprawdzenia uogólniania potrzebny byłby dodatkowy zbiór z innymi szablonami. Oryginalny podział pozostaje punktem odniesienia.

## Próba pomocnicza i decyzja o wygaszeniu eksperymentu wielojęzycznego

Ze 180 wiadomości treningowych wydzielono 135 do uczenia i 45 do porównania wariantów. Pierwotny Bayes poprawnie sklasyfikował 44 z 45 wiadomości (97,8%): wykrył 14 z 15 spamów i poprawnie przepuścił wszystkie 30 prawidłowych maili. Regresja logistyczna dała te same odpowiedzi. Jedynym przeoczeniem był serbski spam `4eaf78b47fbd9e66`, w którym słownik Bayesa obejmował 74 z 556 wystąpień słów.

Aby sprawdzić, czy pomogłoby rozpoznanie języka, każde słowo maila oddawało głos na każdy słownik, w którym występowało. Zwycięski język kierował pełny tekst do osobnego Bayesa. Serbską gałąź wytrenowano na tłumaczeniach 90 prawidłowych maili i 45 spamów z części uczącej. Na tych samych 45 oryginalnych wiadomościach język rozpoznano poprawnie za każdym razem. W serbskim mailu model obejmował już 336 z 556 wystąpień słów, lecz nadal przeoczył ten spam. Trafność całego układu pozostała na poziomie 44/45.

Eksperyment wielojęzyczny został wygaszony. Dodatkowy etap nie poprawił wyniku tej próby, a tłumaczenia i jeden autentyczny serbski mail do oceny dają za mało podstaw do wyboru osobnego klasyfikatora. Do planu wraca jeden Bayes. Powrót do wariantu wielojęzycznego wymagałby autentycznych, oznaczonych maili obu klas do nauki i osobnego zbioru do oceny.

Korpus pochodzi z archiwów z 2003 roku, a proporcje klas dobrano na potrzeby zajęć. Przy rozszerzeniu celu na współczesną pocztę potrzebna byłaby osobna ocena na aktualnych, oznaczonych wiadomościach.

W publicznej kopii zapisu sesji zanonimizowano dane identyfikujące, adresy i lokalne ścieżki oraz ukryto prywatne metadane aplikacji. Zachowano kolejność zdarzeń, pytania, odpowiedzi, wywołania narzędzi i ich wyniki.
