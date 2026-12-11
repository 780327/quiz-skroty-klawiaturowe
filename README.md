# Quiz skróty klawiaturowe

Strona do nauki skrótów klawiaturowych: systemu Windows, programów Word i Excel
oraz czytnika ekranu NVDA. Jest dla każdego, kto chce szybciej pracować z klawiaturą.
Całą stronę da się obsłużyć samą klawiaturą i z czytnikiem ekranu NVDA,
więc dobrze sprawdzi się także u osób niewidomych.

Projekt powstaje na potrzeby serii na kanale YouTube „Janusz Parzyszek cyfrowo”.

## Co jest na stronie

Strona ma dwie zakładki.

### Lekcja

- Wybierasz kategorię skrótów i układ klawiatury NVDA: Komputer albo Laptop.
- Każdy skrót ma opis prostym językiem, przygotowany z myślą o osobach początkujących.
- Każdy skrót jest nagłówkiem, więc w NVDA przechodzisz między nimi klawiszem H.

### Quiz

- 10 pytań, każde z 3 odpowiedziami.
- Pytania zaczynają się od łatwych, a z każdym kolejnym są trudniejsze.
- Dwa rodzaje pytań: „Co robi ten skrót?” i „Który skrót robi tę czynność?”.
- Przy każdej grze kolejność pytań i odpowiedzi jest losowana od nowa.
- Po odpowiedzi słychać dźwięk i pojawia się komunikat, który NVDA czyta sam.
- Na końcu jest wynik, na przykład „8 z 10”.

Kategorie skrótów: NVDA ogólne, NVDA w przeglądarce, NVDA w Wordzie, NVDA w Excelu oraz Windows.

## Jak uruchomić

Nie trzeba nic instalować.

1. Pobierz projekt: zielony przycisk **Code**, a potem **Download ZIP**.
2. Rozpakuj plik ZIP.
3. Otwórz plik `index.html` w przeglądarce, na przykład w Chrome albo Firefox.

Strona działa bez internetu i bez serwera.

## Obsługa klawiaturą i z NVDA

- Zakładki przełączasz strzałkami w lewo i w prawo. W NVDA najpierw naciśnij NVDA+Spacja,
  żeby włączyć tryb formularza.
- Odpowiedzi w quizie to zwykłe przyciski. Gdy fokus jest na pytaniu albo na odpowiedziach,
  możesz też nacisnąć klawisz 1, 2 lub 3 (w NVDA w trybie formularza).
- Po przejściu do nowego pytania fokus trafia na jego treść, więc NVDA od razu ją czyta.
- Dźwięki można wyciszyć przyciskiem „Wycisz dźwięki”. Każda informacja z dźwięku
  jest też podana tekstem.

## Skąd pochodzą skróty

Każdy skrót pochodzi z oficjalnych źródeł:

- [Podręcznik użytkownika NVDA](https://download.nvaccess.org/documentation/userGuide.html) (NV Access),
- [Skróty klawiaturowe w systemie Windows](https://support.microsoft.com/en-us/windows/keyboard-shortcuts-in-windows-dcc61a57-8ff0-cffe-9796-cb9706c75eec) (Microsoft),
- dokumentacja Microsoft dotycząca skrótów w programach Word i Excel.

Ostatni przegląd (grudzień 2026): skróty NVDA sprawdzone z podręcznikiem NVDA 2026.3.2,
a skróty Windows ze stroną Microsoft o skrótach w Windows 11.

Jeśli znajdziesz błąd w skrócie, zgłoś go w zakładce **Issues**.

## Budowa projektu

Projekt jest napisany w czystym HTML, CSS i JavaScript, bez frameworków i bez bibliotek.

```
index.html          – szkielet strony, dwie zakładki
css/style.css       – wygląd (ciemny motyw, duży kontrast)
js/zakladki.js      – przełączanie zakładek
js/dane.js          – wczytywanie i filtrowanie skrótów
js/losowanie.js     – losowanie pytań i odpowiedzi w quizie
js/lekcja.js        – zakładka Lekcja
js/quiz.js          – zakładka Quiz
js/dzwieki.js       – dźwięki (Web Audio API) i wyciszanie
dane/skroty.js      – wszystkie skróty w jednym miejscu
testy/testy.js      – testy losowania
```

### Jak dodać skrót

Skróty są w pliku `dane/skroty.js`. Każdy skrót to jeden wpis, na przykład:

```json
{
  "id": "przegl-lista-elementow",
  "kategoria": "NVDA – przeglądarka",
  "uklad": "oba",
  "skrot": "NVDA+F7",
  "skrot_laptop": null,
  "akcja": "Otwiera listę elementów",
  "wyjasnienie": "Opis prostym językiem: kiedy i po co używać tego skrótu.",
  "poziom": 2,
  "do_sprawdzenia": false
}
```

- `uklad`: `"desktop"` (na stronie: Komputer), `"laptop"` albo `"oba"`.
- `skrot_laptop`: inny skrót dla układu laptopowego NVDA albo `null`.
- `poziom`: trudność w quizie: `1` łatwy, `2` średni, `3` trudny.
- `do_sprawdzenia`: `true`, jeśli skrót nie jest jeszcze potwierdzony w źródłach.
  Takie wpisy nie pojawiają się ani w lekcji, ani w quizie.

### Testy

Testy losowania uruchomisz w terminalu (potrzebny jest Node.js):

```
node testy/testy.js
```
