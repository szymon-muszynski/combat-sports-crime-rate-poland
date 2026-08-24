# Sporty walki a przestępczość — Eksploracyjna Analiza Danych (EDA)

Autor: Szymon Muszyński (nr indeksu: 245883)

## 📌 Temat i pytanie badawcze

Projekt stanowi eksploracyjną analizę danych (EDA) badającą zależność pomiędzy popularnością sportów walki w Polsce a liczbą bójek/pobić.

**Pytanie badawcze:** Czy wraz ze zwiększającą się liczbą osób trenujących sporty walki, liczba bójek — a przez to pośrednio współczynnik przestępczości — będzie wzrastać?

> ⚠️ **Uwaga:** Część wykresów w notebooku wykonana jest w bibliotece `plotly` i jest w pełni interaktywna (animacje, hover, legendy do wyłączania). Ani podgląd `.ipynb` na GitHubie, ani eksport do PDF nie renderują tych wizualizacji. Dlatego w tym README zamieszczone są statyczne zrzuty ekranu tych wykresów — do pełnej, interaktywnej wersji zajrzyj do notebooka po uruchomieniu go lokalnie (patrz sekcja [Jak uruchomić](#️-jak-uruchomić)).

## 🗂️ Dane źródłowe

Projekt wykorzystuje dwa zbiory danych:

1. **`przestepstwa_bojka_dane_gov.csv`** — dane o liczbie stwierdzonych przestępstw (bójek/pobić) w Polsce i województwach, lata 1999–2022.
   - Kolumny: `Jednostka` (jednostka administracyjna), `Rok`, `Przestepstwa stwierdzone`
2. **`wszystkie_sporty_1999_2022.csv`** — dane o liczbie osób trenujących poszczególne sporty walki (judo, karate, boks, kick-boxing, zapasy w stylu wolnym, zapasy w stylu klasycznym), z podziałem na Polskę i województwa, lata 1999–2022.
   - Kolumny: `Nazwa` (jednostka administracyjna), `Sport`, `Rok`, `Wartosc` (liczba trenujących, juniorzy + seniorzy)

### Źródła danych
- [dane.gov.pl — przestępstwa bójka i pobicie wg jednostek podziału administracyjnego kraju](https://dane.gov.pl/pl/dataset/3290/resource/50345,przestepstwa-bojka-i-pobicie-wg-jednostek-podziau-administracyjnego-kraju-przestepstwa-stwierdzone-przestepstwa-wykryte-wykrycia/table)
- [BDL GUS — Ćwiczący w sekcjach sportowych wg sportów (sporty walki)](https://bdl.stat.gov.pl/bdl/dane/podgrup/tablica)

## 🛠️ Wykorzystane technologie

- Python
- `pandas` — wczytywanie i przetwarzanie danych
- `matplotlib.pyplot` — wykresy statyczne
- `plotly.express` / `plotly.graph_objects` / `plotly.subplots` — wykresy interaktywne

## 🧹 Przygotowanie danych

- Filtrowanie danych o bójkach do jednostki `Polska`
- Konwersja kolumn `Rok` i `Przestepstwa stwierdzone` na typ `int`
- Uzupełnienie brakujących wartości w kolumnie `Wartosc` (liczba trenujących) zerami
- Łączenie (merge) zbiorów danych o bójkach i trenujących na podstawie wspólnego roku

## 📊 Zawartość analizy (wykresy i wnioski)

### 1. Liczba pobić/bójek na przestrzeni lat 1999–2022
Wykres słupkowy liczby bójek w Polsce w poszczególnych latach.

<div align="center">
  <img width="987" height="591" alt="image" src="https://github.com/user-attachments/assets/a5058270-9f8c-4670-9b24-76b07598e79f" />
</div>

**Wniosek:** Ogólna liczba pobić/bójek w kolejnych latach miała tendencję spadkową — z ok. 12–14 tys. rocznie na przełomie lat 90./2000. do ok. 2,5–3 tys. w latach 2020–2022.

### 2. Zmiana liczby trenujących dane sporty w poszczególnych województwach (1999–2022)
Animowany wykres słupkowy (interaktywny, `plotly`) liczby trenujących poszczególne sporty walki w podziale na województwa, z animacją po latach.

<div align="center">
  <img width="1044" height="440" alt="image" src="https://github.com/user-attachments/assets/e810e21a-8e90-4aa9-9e63-195938666d55" />
</div>

*Zrzut ekranu interaktywnego wykresu (animacja po latach, filtrowanie po legendzie) — pełna wersja dostępna w notebooku.*

**Wniosek:** Dla zdecydowanej większości województw liczba osób trenujących sporty walki systematycznie rosła. Największy odsetek trenujących odnotowano w województwach mazowieckim i śląskim, co jest zgodne z tym, że są to jedne z najludniejszych województw w Polsce.

### 3. Zmiany liczby bójek na tle liczby osób trenujących sporty walki (1999–2022)
Wykres liniowy z dwiema osiami Y — liczba bójek (czerwona) i łączna liczba trenujących sporty walki (niebieska) w czasie.
<div align="center">
  <img width="1039" height="515" alt="image" src="https://github.com/user-attachments/assets/8c328829-994c-4bb0-bb3a-efd7cda50363" />
</div>
**Wniosek:** Liczba bójek w latach 1999–2022 systematycznie malała, podczas gdy liczba osób trenujących sporty walki systematycznie rosła. Odpowiedź na pytanie badawcze: **rosnąca liczba osób trenujących bezpośrednio nie wpływa na wzrost liczby bójek w Polsce.**

### 4. Zależność pomiędzy trenującymi poszczególne sporty a liczbą bójek (1999–2022)
Wykres punktowy (scatter plot) — liczba trenujących dany sport (oddzielnie dla każdej dyscypliny) w zestawieniu z liczbą bójek w danym roku.

<div align="center">
  <img width="1049" height="443" alt="image" src="https://github.com/user-attachments/assets/959dbf2d-6b76-4f09-ac57-83d19bf12875" />
</div>

**Wniosek:** Także w rozbiciu na poszczególne dyscypliny, wzrost liczby trenujących nie idzie w parze ze wzrostem liczby bójek — zależność jest wręcz odwrotna. Największe liczby bójek notowano w okresach, gdy trenujących było relatywnie mało.

### 5. Porównanie rozkładu procentowego trenowanych dyscyplin dla okresów 1999–2010 vs 2010–2022 wraz z liczbą bójek
Zestawienie dwóch wykresów kołowych (udział poszczególnych dyscyplin w każdym z okresów) oraz wykresu słupkowego sumy bójek w tych okresach.

<div align="center">
  <img width="1016" height="379" alt="image" src="https://github.com/user-attachments/assets/4c3524b1-6289-447d-bfe3-78abb147827a" />
</div>

**Wniosek:** Dwie najpopularniejsze dyscypliny pozostały te same w obu okresach, natomiast najbardziej na popularności zyskał kick-boxing. Zaobserwowano też spadek udziału procentowego zapasów (zarówno stylu klasycznego, jak i wolnego). Suma bójek z lat 1999–2010 zdecydowanie przewyższa sumę z lat 2010–2022.

### 6. Rozkład popularności sportów walki dla lat 2000, 2010 i 2020
Wykres radarowy (Scatterpolar) porównujący liczbę trenujących w pięciu kategoriach (kick-boxing, zapasy łącznie, boks, judo, karate) dla trzech wybranych lat.

<div align="center">
  <img width="1017" height="383" alt="image" src="https://github.com/user-attachments/assets/0e810977-1f9a-4169-97d8-7b70306bc533" />
</div>

**Wniosek:** Widoczny jest niewielki spadek zainteresowania zapasami na przestrzeni 20 lat. Przy jednoczesnym dużym wzroście zainteresowania kick-boxingiem, judo i karate, udział procentowy zapasów w ogólnym rozrachunku wyraźnie zmalał.

### 7. Porównanie różnicy w liczbie trenujących zapasy w stylu wolnym i klasycznym z liczbą bójek w 2020 roku
Wykres typu "dumbbell" (hantelkowy) dla poszczególnych województw — liczba trenujących zapasy klasyczne vs. w stylu wolnym, z zaznaczoną linią referencyjną odpowiadającą liczbie bójek w 2020 roku.
<div align="center">
<img width="1011" height="692" alt="image" src="https://github.com/user-attachments/assets/085e198d-2e44-45a9-a523-5483a11ff267" />
</div>

**Wniosek:** W 2020 roku w Polsce chętniej trenowanym stylem zapasów był styl klasyczny. Liczba osób trenujących zapasy (łącznie, bez podziału na style) była ponad dwukrotnie wyższa niż liczba bójek odnotowanych w tym samym roku.

## ✅ Wnioski końcowe

Wbrew początkowej hipotezie, **liczba bójek malała przy jednoczesnym wzroście liczby osób trenujących sporty walki** — odpowiedź na postawione pytanie badawcze jest zatem **przecząca**.

Możliwe wyjaśnienia:
- Zmieniająca się kultura i obyczaje wśród Polaków — rozwiązywanie sporów siłą (np. pod dyskotekami czy w miejscach związanych z imprezowaniem) jest coraz rzadziej pierwszym wyborem.
- Rosnąca świadomość społeczna dotycząca konsekwencji prawnych i społecznych takich działań.
- Możliwy wpływ rosnącej liczby osób trenujących sporty walki, które — dzięki treningowi — lepiej radzą sobie z sytuacjami konfliktowymi bez uciekania się do przemocy.

## 📁 Struktura repozytorium (przykładowa)

```
.
├── README.md
├── przestepstwa_bojka_dane_gov.csv
├── wszystkie_sporty_1999_2022.csv
├── eda_sporty_walki.ipynb
└── images/
    ├── 02_sports_by_voivodeship.png
    ├── 04_scatter_training_vs_crime.png
    ├── 05_pie_charts_periods.png
    └── 06_radar_chart.png
```

> 📸 Aby zrzuty ekranu wyświetlały się poprawnie, utwórz w repozytorium folder `images/` i wgraj do niego 4 pliki PNG z powyższą nazwą — dokładnie w tych ścieżkach, na które wskazują tagi `<img src="...">` w tym README.

## ▶️ Jak uruchomić

```bash
pip install pandas matplotlib plotly
jupyter notebook eda_sporty_walki.ipynb
```
