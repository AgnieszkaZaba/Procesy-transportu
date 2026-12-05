# Zajęcia projektowe: Modelowanie Procesów Transportu w Środowisku

zajęcia w semestrze zimowym 26/27
poniedziałki

- 8:00 - 10:15 --- gr. 2; s. 30b, D10 
- 12:15 - 14:30 --- gr. 1; s. 206, D10

konsultacje: środy 13:15-14:15 (proszę o wcześniejszą informację)

---

## Wymagania (szczegółowa punktacja poniżej)
Projekt ma być ciekawy i nie musi być bardzo skomplikowany.
Projekt jest rozszerzeniem jednego z zagadnień omawiany w trakcie semestru na zajęciach laboratoryjny. 
Projekty są realizowane indywidualnie, 
 możliwa jest współpraca nad kodem, który jest wspólny dla kilku zagadnień 
 (proszę ustalać szczegóły z prowadzącą).

### Wymagania merytoryczne (10 pkt)
1. Projekt omawia realne zjawisko występujące w środowisku: pytanie badawcze.
2. Należy wykorzystać rzeczywiste dane: pomiarowe, wymagania dotyczące np. stężeń, dane z publikacji dot. zjawiska.
3. Model testujemy pod kątem: poprawności wyników, stabilności, zbieżności.

### Wymagania techniczne (5 pkt)
1. Kod projektu dostępny jest przez platformę **GitHub**.
2. Raport `pdf` lub `html` jest generowany automatycznie przez **GitHub Action**
   (przykładowy workflow dostępny jest w tym repozytorium: .github/workflows/render.yml)
3. Jednostki fizyczne są użyte np. przez pakiet `pint`, przeprowadzona jest analiza wymiarowości.
4. Stałe fizyczne przechowywane są w jednym katalogu (np. `from collections import namedtuple`).

### Prezentacja projektu (5 pkt)
1. Projekt zaprezentowany na ostatnich zajęciach w formie prezentacji.

## Szczegółowa punktacja
Punktacja jest jedna dla raportu i prezentacji końcowej.
Projekty są indywidualne i realizowane samodzielnie.
Studenci znają i rozumieją projekt, potrafią odpowiedzieć 
na pytania dotyczące implementacji, sposobu i przebiegu realizacji projektu.

| wymaganie                                                                                                       | punktacja (razem 20) | uwagi                                                                                 |
|-----------------------------------------------------------------------------------------------------------------|----------------------|---------------------------------------------------------------------------------------|
| 💡 **merytoryczne**                                                                                             | razem: 8             |                                                                                       |
| Postawienie pytania badawczego                                                                                  | 1                    |                                                                                       |
| Dane pomiarowe                                                                                                  | 1                    | odpowiedni dobór danych, cytowanie                                                    |
| Odpowiedź na pytanie badawcze - analiza wyników                                                                 | 4                    | zwięzała odpowiedź oparta o wyniki, podjęte kroki do znalezienia odpowiedzi           |
| Analiza stabilności modelu (długość optymalnego kroku czasowego dla zadanej siatki przestrzennej)               | 1                    | pokazanie wyników dla min. dwóch różnych kroków czasowych                             |
| Analiza zbieżności modelu (błąd rozwiązania numerycznego w zależności od gęstości siatki przestrzennej)         | 1                    | analiza błędów dla siatki rzadkiej i gęstej                                           |
|                                                                                                                 |                      |                                                                                       |
| 🛠️ **techniczne**                                                                                              | razem: 5             |                                                                                       |
| ![GitHub](https://img.shields.io/badge/github-black?logo=github)  raport pdf generowany automatycznie na GitHub | 1                    | wyniki odtwarzalne z pliku `.ipynb`, `.py`                                            |
| jednostki fizyczne użyte w kodzie                                                                               | 2                    | np. przy użyciu `pint`                                                                |
| grafika wektorowa, poprawnie opisane osie na wykresach                                                          | 1                    | razem z jednostkami i podpisem pod wykresem                                           |
| max 3 strony razem z kodem i wykresami                                                                          | 1                    | UWAGA! przekroczenie liczby stron może skutkować nieprzyjęciem projektu               |
|                                                                                                                 |                      |                                                                                       |
| 💬 **prezentacja**                                                                                              | razem: 7             |                                                                                       |
| 10-13 minut prezentacji projektu                                                                                | 3                    | opis zagadnienia, postawione pytanie, prezentacja wyników                             |
| 5 minut pytania do projektu                                                                                     | 3                    | aktywność studentów (słuchaczy), umiejętność odpowiedzi na pytania dotyczące projektu |
| wizualna ocena prezentacji (pdf/html)                                                                           | 1                    | czytelność prezentowanych treści, czytelność wykresów, spójność prezentacji           |


---

## Plan spotkań

- ~~**23.11.2026 (1h)**~~ 
  - Prowadząca: przedstawienie wymagań dotyczących projektów
  - S: zapoznanie się z propozycją tematów 
  - S: przygotowanie repozytorium na GitHubie, udostępnienie `@AgnieszkaZaba`
- ~~**30.11.2026**~~
  - S: Krótka prezentacja tematu (3 min, jeden slajd, generowany z notebooka przez Quarto)
    - Jakie pytanie badawcze?
    - Jakie dane będą potrzebne, z czego możemy skorzystać? 
    - Jakie metody będą wykorzystane?
  - S: Praca nad projektem, konfiguracja workflow z generowaniem raportu

Najbliższe zajęcia: 
- **07.12.2026**
  - S: Prezentacje postępów (5 min): 
    - co wyszło? 
    - czym chcę się pochwalić?
    - co jest jeszcze wyzwaniem? 
  - S: Praca nad projektami
  - Prowadząca: metody analizy metod numerycznych - przypomnienie
- **14.12.2026** 
  - S: Oddanie projektów, prezentacja wyników (10-13 min + 5 min)
  - P&S: dyskusja.
    
---

## Przykładowe tematy:

1. Modelowanie znacznika w rzece:
   - Kocinka (dopasowanie krzywej do danych),
   - rozszerzenie zagadnienia o dodanie losowości dla dyfuzji z różnych rozkładów,
   - rozważenie zagadnienia w dwóch wymiarach, uwzględniając zmienne koryto rzeki, meandry (wpływające na przepływ),
   - dodanie zależności od nasłonecznienia dla znaczników biologicznych.

2. Transport w powietrzu:
   - modelowanie zanieczyszczenia z komina uwzględniając prędkość wiatru

3. Transport ciepła w glebie:
   - modelowanie ciepła dla innych planet i porównanie: Mars, Wenus - znalezienie nasłonecznienia, specyfikacji gleby itp,
   - modelowanie ciepła na Ziemi uwzględniając atmosferę, zmienne warunki dobowe itp. (porównanie z danymi),
   - modelowanie w dwóch wymiarach (istotne np. przy pompach ciepła),
   - wpływ wilgotności gleby na przewodność cieplną,
   - wpływ rodzaju gruntu (piasek, glina, gleba organiczna). 

4. Transport wody w glebie 
   - modelowanie transportu wody z określaniem wieku wody (średniego czasu przebywania), 
   - intensywność opadów a transport wodny,
