# Projekt końcowy ZUM 2026/2027

To repozytorium rozwijasz przez cały semestr. Górna część tego pliku mówi, jak pracować. Dolna część to dokumentacja Twojego projektu, którą uzupełniasz w kolejnych zadaniach.

## Jak pracować z tym repozytorium

### Co robisz

Przeprowadzasz jeden wiarygodny eksperyment nadzorowanej klasyfikacji jednolabelowej. Każdy przykład ma dokładnie jedną klasę docelową. Pracujesz na tekście, obrazie, audio albo danych multimodalnych. Projekt jest indywidualny.

Projekt ma trzy poziomy:
1. **Poziom A. Punkt odniesienia.** Prosty, sensowny baseline.
2. **Poziom B. Podejście pretrained.** Co najmniej jedno podejście pretrained. Dobrym pierwszym krokiem jest zamrożony encoder i prosty klasyfikator. Fine tuning nie jest obowiązkowy.
3. **Poziom C. Jedno uzasadnione rozszerzenie.** Odpowiada na to samo pytanie projektu i nie zmienia zmiennej docelowej ani problemu klasyfikacyjnego.

Pełne zasady są w pliku [PROJECT_RULES.md](PROJECT_RULES.md). Przeczytaj je przed zgłoszeniem tematu.

### Od czego zacząć

1. Utwórz własne repozytorium z tego szablonu: wybierz „Use this template”, a następnie „Create a new repository”.
2. Nazwij repozytorium `ZUM_2026_ImięNazwisko`.
3. Repozytorium może być publiczne albo prywatne. Jeśli jest prywatne, dodaj konto prowadzącej wskazane na platformie kursu. Jeśli Twoje dane zawierają informacje osobowe albo wrażliwe, przeczytaj najpierw zasadę o prywatności w [zasadach projektu](PROJECT_RULES.md).
4. Przeczytaj [instrukcję zgłoszenia tematu](assignments/00_topic_submission.md) i zgłoś temat.

### Kolejność i terminy

Wszystkie terminy przypadają w niedzielę o godzinie 23:59. Wszystko oddajesz na platformie kursu.

| Etap | Instrukcja | Termin | Punkty | Co oddajesz |
|---|---|---|---|---|
| Zgłoszenie tematu | [00_topic_submission.md](assignments/00_topic_submission.md) | 18 października 2026 | 0, obowiązkowe | wypełniony szablon zgłoszenia |
| Zadanie 1 | [01_data_and_protocol.md](assignments/01_data_and_protocol.md) | 8 listopada 2026 | 15 | link do repozytorium i tag `task-1` |
| Akceptacja artykułu spoza listy | [scientific_paper_review.md](assignments/scientific_paper_review.md) | 22 listopada 2026 | 0, obowiązkowe dla źródeł spoza listy | pełny opis bibliograficzny oraz DOI albo oficjalny link |
| Zadanie 2 | [02_baseline.md](assignments/02_baseline.md) | 29 listopada 2026 | 15 | link i tag `task-2` |
| Artykuł naukowy | [scientific_paper_review.md](assignments/scientific_paper_review.md) | 6 grudnia 2026 | 10, poza projektem | plik PDF albo Markdown |
| Zadanie 3 | [03_pretrained.md](assignments/03_pretrained.md) | 20 grudnia 2026 | 20 | link i tag `task-3` |
| Zadanie 4 | [04_extension.md](assignments/04_extension.md) | 17 stycznia 2027 | 20 | link i tag `task-4` |
| Zadanie 5 | [05_final_evaluation.md](assignments/05_final_evaluation.md) | 31 stycznia 2027 | 30 | link oraz tagi `final-freeze` i `task-5` |

Projekt jest wart 100 punktów. Artykuł jest osobnym zadaniem za 10 punktów.

### Final test w skrócie

1. Final test wydzielasz w Zadaniu 1 i od razu go zamrażasz.
2. Do końca Zadania 4 nie uruchamiasz na nim żadnego modelu. Wszystkie porównania i wybór systemu robisz na validation.
3. W Zadaniu 5 wybierasz dokładnie jeden finalny system, zapisujesz go w `final_system.md` i tworzysz tag `final-freeze`.
4. Nie trenujesz systemu ponownie na `train + validation` ani na żadnym większym zbiorze.
5. Dopiero potem uruchamiasz final test, jeden raz, tylko dla tego systemu. Wynik testu nie może zmienić systemu.

Szczegóły są w [zasadach projektu](PROJECT_RULES.md), w części „Zasady final test”.

### Tagi Git

Każde oddanie wskazuje commit oznaczony tagiem. Oceniamy stan repozytorium z tego commita.

```bash
git add .
git commit -m "Zadanie 1: protokół i podział danych"
git tag -a task-1 -m "Zadanie 1"
git push origin main
git push origin task-1
```

Polecenie `git ls-remote --tags origin` pokazuje, czy tag jest już na GitHub. Tag możesz też utworzyć na stronie GitHub w zakładce Releases. Nie przesuwaj i nie usuwaj tagów po oddaniu.

### Gdzie co zapisujesz

| Miejsce | Co tam trafia |
|---|---|
| `README.md`, część dolna | dokumentacja projektu |
| `notebooks/` | notebooki kolejnych etapów |
| `src/` | kod wspólny dla notebooków (opcjonalnie) |
| `splits/` | identyfikatory przykładów train, validation i final test ([opis formatu](splits/README.md)) |
| `results/` | metryki i predykcje na validation, dziennik eksperymentów, wynik final test (dopiero po `final-freeze`); [opis układu](results/README.md) |
| `final_system.md` | zapis finalnego systemu (Zadanie 5); [szablon](templates/final_system_template.md) |
| `data/sample/` | mała próbka danych, jeśli licencja i zasady prywatności na to pozwalają |
| `templates/` | szablony do skopiowania |

### Czego nie wrzucasz

* pełnych zbiorów danych;
* dużych wag modeli i checkpointów (przechowujesz je poza repozytorium i opisujesz, gdzie są);
* danych, próbek ani identyfikatorów umożliwiających identyfikację osób;
* haseł, tokenów i kluczy API;
* plików tymczasowych środowiska.

Plik `.gitignore` blokuje typowe przypadki, ale to Ty odpowiadasz za zawartość repozytorium.

### Jak oceniamy

Liczy się poprawność metodologiczna, uzasadnienie decyzji i jakość analizy. Wysokość wyniku nie jest sama w sobie kryterium. Projekt z niższym F1, wykonany poprawnie i dobrze przeanalizowany, może dostać więcej punktów niż projekt z bardzo wysokim wynikiem uzyskanym przy wycieku danych. Kryteria każdego zadania są w jego instrukcji, a rubryka ogólna w [zasadach projektu](PROJECT_RULES.md).

---

# Dokumentacja projektu

Uzupełniaj sekcje w zadaniach podanych w nawiasach. Zastępuj teksty w nawiasach kwadratowych.

## Informacje ogólne

* Tytuł: Klasyfikacja chorób siatkówki oka na podstawie zdjęć dna oka z uwzględnieniem pacjenta jako jednostki generalizacji
* Autor: Patryk Korycki
* Modalność: Obraz
* Problem klasyfikacji: Nadzorowana klasyfikacja jednolabelowa, 4 klasy docelowe

## Problem i pytanie eksperymentalne (Zadanie 1)

Projekt rozwiązuje problem automatycznej diagnozy stanu oka na podstawie pojedynczego zdjęcia dna oka. Głównym wyzwaniem jest zbudowanie systemu, który będzie poprawnie generalizował na nowych, niewidzianych wcześniej pacjentach, a nie zapamiętywał specyficzne cechy ujęte na zdjęciach konkretnych osób.

Pytanie eksperymentalne:
Czy zastosowanie transfer learningu pozwoli osiągnąć istotnie wyższą sprawność w porównaniu do modelu odniesienia opartego na ręcznie projektowanych cechach kolorystyczno-teksturowych i klasyfikatorze Random Forest, przy rygorystycznym zachowaniu rozłączności pacjentów w każdym ze zbiorów podziału?

## Dane i licencja (Zadanie 1)

Źródło i link: Ocular Disease Intelligent Recognition (ODIR-5K) w wersji z platformy Kaggle: https://www.kaggle.com/datasets/andrewmvd/ocular-disease-recognition-odir5k<br>

Licenja: Dane pochodzą z konkursu ODIR-2019 (https://odir2019.grand-challenge.org/dataset/), ale nie są dostępne już na stronie do pobrania. Jako źródło uznaję kopię tych danych z figshare (https://figshare.com/articles/dataset/ODIR-5K_dataset/32157930?file=64213794) na licencji CC BY 4.0 podanej przez autora wpisu Ijad (https://figshare.com/authors/Ijad/23832012)<br>

Sposób pobrania: Ze względu na rozmiar obrazów medycznych oraz wymogi prywatności, surowe pliki nie są przechowywane w repozytorium GitHub. Pobierane są za pomocą Kaggle API bezpośrednio do środowiska roboczego przed uruchomieniem skryptów.<br>

Liczba przykładów: Po usunięciu etykiet wielokrotnych i odrzuceniu innych patologii w zbiorze pozostaje 4688 zdjęć pochodzących od 2745 unikalnych pacjentów.<br>

Lista klas i sposób oznaczenia etykiet: Etykiety przypisano na podstawie słów kluczowych diagnozy przypisanych do każdego z oczu (Left-Diagnostic Keywords / Right-Diagnostic Keywords). Odrzucono obrazy posiadające więcej niż jedną diagnozę docelową.
- normal (brak patologii) – 2818 zdjęć
- diabetes (retinopatia cukrzycowa) – 1389 zdjęć
- cataract (zaćma) – 263 zdjęcia
- glaucoma (jaskra) – 218 zdjęć
<br>
Znane ograniczenia: Zbiór jest silnie niezbalansowany, z dużą nadreprezentacją klasy normal. Znaczna część oryginalnego zbioru została odrzucona ze względu na występowanie innych patologii lub współistnienie wielu chorób na jednym zdjęciu, co było konieczne do sformułowania problemu jako klasyfikacji jednolabelowej.

## Protokół (Zadanie 1)

* Jednostka generalizacji: pacjent (Patient ID). Oboje oczu jednego pacjenta zawsze trafiają do tego samego zbioru. Pacjenci mający identyczne zdjęcie (ten sam MD5) są scaleni w jedną grupę.
* Podział: grupowy i stratyfikowany (StratifiedGroupKFold, scikit-learn), wykonany dwukrotnie: n_splits=7 odcina test (ok. 14%), potem n_splits=6 na reszcie odcina validation (ok. 14%), reszta to train (ok. 72%). Grupowy, bo model ma generalizować na nowych pacjentów, a zdjęcia jednego pacjenta nie mogą być jednocześnie w treningu i teście. Stratyfikowany, bo klasy są niezbalansowane.
* Metryka główna i pomocnicze: Główna to F1-macro, bo klasy są nierówne, a każda choroba jest tak samo ważna (accuracy premiowałaby klasę dominującą). Pomocnicze: precision, recall i F1 per klasa, balanced accuracy, macierz pomyłek.
* Seed: 42
* Final test: zamrożony w commicie z tagiem `task-1`, identyfikatory w `splits/`. Jeśli podział był później poprawiany, podaj commit poprawionej wersji i opisz zmianę w dzienniku zmian.

| Zbiór | Liczba przykładów | Liczba niezależnych jednostek |
|---|---|---|
| train |3363 zdjęć |1961 pacjentów |
| validation | 672 zdjęć| 392 pacjentów|
| final test | 653 zdjęć|392 pacjentów |

## Wyniki (Zadania 2 do 5)

Wyniki na validation:
 
| Podejście                      | Zadanie | Metryka główna | Metryki pomocnicze                                              | Czas i sprzęt                                                   | Uwagi                                                                                                                                                             |
|--------------------------------|---------|----------------|-----------------------------------------------------------------|-----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Trivial (most_frequent)        | 2       | 0.186275       | 0.25 (Balanced acc.), 0.59375 (Accuracy), 0.5 (AUROC)           | <1s                                                             | Zawsze przewiduje klasę normal. Accuracy 0,594 zawyżone przez dominującą klasę, F1-macro 0,186                                                                    |
| Trivial (stratified)           | 2       | 0.251553       | 0.251105 (Balanced acc.), 0.477679 (Accuracy), 0.507222 (AUROC) | <1s                                                             |                                                                                                                                                                   |
| Baseline (RGB/HSV + GLCM + RF) | 2       | 0.392931       | 0.38522 (Balanced acc.), 0.629464 (Accuracy), 0.750317 (AUROC)  | 0.72 s                                                          |   72 cechy ręczne, bez strojenia, class_weight="balanced", seed 42. Najlepiej rozpoznaje normal (F1 0,75) i zaćmę (0,56). Jaskra F1 = 0, retinopatia recall 0,17. |
| ConvNeXt-Tiny zamrożony + regresja logistyczna | 3 | 0.634 (95% CI 0.578 - 0.681) | 0.708 (Balanced acc.), 0.638 (Accuracy), 0.850 (AUROC) | cechy 212 s, LR z siatką C 6,5 s; Ryzen 7 5700X, 16 GB RAM, CPU | Główny model Zadania 3, C = 0,01 (CV po pacjentach na train). Δ F1-macro względem baseline: +0.242 (95% CI +0.171 do +0.309). F1 per klasa: cataract 0,80, diabetes 0,58, glaucoma 0,49, normal 0,67. Wzrost na klasach chorych kosztem klasy normal (F1 0,75 → 0,67). |
| ConvNeXt-Tiny zamrożony + Random Forest (kontrola) | 3 | 0.459 (95% CI 0.422 - 0.492) | 0.474 (Balanced acc.), 0.662 (Accuracy), 0.831 (AUROC) | RF 1,9 s (cechy z cache); CPU                                   | Te same parametry RF co w baseline. Δ F1-macro względem baseline: +0.066 (95% CI +0.013 do +0.120). F1 per klasa: cataract 0,83, diabetes 0,24, glaucoma 0,00, normal 0,77. Najwyższa accuracy, ale jaskry nie rozpoznaje. |
| Rozszerzenie                   | 4       |                |                                                                 |                                                                 |                                                                                                                                                                   |
 
Wynik na final test, wyłącznie dla finalnego systemu i dopiero po utworzeniu tagu `final-freeze`:
 
| System | Metryka główna | Metryki pomocnicze |
|---|---|---|
| [nazwa z `final_system.md`] | | |
 
### Model pretrained (Zadanie 3)
 
Model: `convnext_tiny.fb_in1k` (biblioteka timm; oryginał ConvNeXt, Liu i in., CVPR 2022, arXiv 2201.03545). Źródła: model card https://huggingface.co/timm/convnext_tiny.fb_in1k oraz publikacja.
 
* **Cel pretrainingu:** nadzorowana klasyfikacja obrazów (ImageNet-1k). Szczegółów receptury treningu (funkcja straty, augmentacje, liczba epok) model card nie podaje.
* **Dane pretrainingowe:** ImageNet-1k, czyli zdjęcia obiektów i scen naturalnych (1000 klas), bez obrazów medycznych. Model card nie podaje liczby obrazów.
* **Architektura:** ConvNeXt-Tiny, sieć czysto konwolucyjna, 28,6 M parametrów wg model card (użyty enkoder bez warstwy klasyfikującej ImageNet ma 27,8 M), 4,5 GMACs, cztery etapy, ostatnia mapa cech 768×7×7 dla wejścia 224×224.
* **Reprezentacja:** wektor 768 cech z `timm.create_model(..., num_classes=0)` (model bez warstwy klasyfikującej ImageNet). Model card nie opisuje rodzaju poolingu. Na podstawie `print(model.head)`: głowa wykonuje globalne uśrednianie (average pooling) mapy 768×7×7, potem LayerNorm po kanałach, a warstwa `fc` jest zastąpiona identycznością. Wektor cech to więc uśredniona po przestrzeni i znormalizowana reprezentacja o 768 wymiarach.
* **Zamrożone i trenowane:** cały enkoder (27,8 M parametrów) jest zamrożony (`requires_grad=False`, tryb eval). Trenowany jest tylko klasyfikator na train: regresja logistyczna (3076 parametrów, C dobrane walidacją krzyżową po pacjentach w obrębie train) oraz kontrolnie ten sam Random Forest co w baseline.
* **Licencja wag:** Apache-2.0 (model card). Warunki użycia samego zbioru ImageNet są osobne i model card ich nie opisuje.
* **Limit wejścia:** brak twardego limitu (sieć konwolucyjna). Model card podaje rozmiar treningowy 224×224 i testowy 288×288. Używam 224×224 (resize bez przycinania, jak w baseline).
* **Znane ograniczenie:** niedopasowanie domeny (zdjęcia naturalne vs dno oka) oraz brak dostrojenia enkodera.
 
**Uczciwość porównania z baseline:** ten sam podział, te same 672 zdjęcia validation (392 pacjentów), ta sama metryka główna (F1-macro) i te same próbki bootstrap po pacjentach. Jedyny dobierany hiperparametr (C) wybrano walidacją krzyżową po pacjentach na train, nigdy na validation. Baseline nie był strojony, dlatego dodano kontrolę (Random Forest na cechach ConvNeXt). Różnice: baseline liczy statystyki na pikselach siatkówki (maska tła), a ConvNeXt dostaje cały obraz.
 
**Różnica względem baseline (sparowany bootstrap po pacjentach):** ΔF1-macro dla regresji logistycznej = +0,242 (95% CI +0,171 do +0,309), więc przedział wyklucza 0. Dla Random Forest na cechach ConvNeXt ΔF1-macro = +0,066 (95% CI +0,013 do +0,120), czyli poprawa jest istotna, ale niewielka. F1-macro: baseline 0,393 (0,344–0,438), LR 0,634 (0,578–0,681), RF na cechach ConvNeXt 0,459 (0,422–0,492).
 
**Gdzie pretrained pomaga, a gdzie nie:** Na 672 zdjęciach oba podejścia trafiają w 277 przypadkach, tylko pretrained w 152, tylko baseline w 146, a oba się mylą w 97. Pretrained pomaga niemal wyłącznie na klasach chorych: wygrywa z baseline na 141 zdjęciach chorych (zaćma 21, retinopatia 102, jaskra 18), a baseline wygrywa prawie wyłącznie na klasie normal (141 z 146 przypadków). Recall chorych klas wyraźnie rośnie (balanced accuracy 0,71 wobec 0,39), ale kosztem zdrowych oczu: 31% zdjęć normal jest mylonych z retinopatią i 7% z jaskrą, a precision jaskry to tylko 0,38. Wynika to częściowo z `class_weight="balanced"`, które przesuwa decyzje w stronę klas rzadkich. Retinopatia nadal jest trudna: 64 z 201 zdjęć jest błędnie klasyfikowanych przez oba podejścia. Kontrola z Random Forest pokazuje, że sama zmiana reprezentacji (przy tym samym klasyfikatorze) daje poprawę F1-macro z 0,393 do 0,459, ale tylko dzięki zaćmie i klasie normal: jaskry i retinopatii las nie rozpoznaje (F1 0,00 i 0,24), mimo że jego AUROC (0,831) jest wyraźnie wyższy niż baseline (0,750). Cechy ConvNeXt niosą więc informację o rzadkich klasach, ale regresja logistyczna wykorzystuje ją znacznie lepiej niż las. Duża część zysku regresji logistycznej wynika więc z klasyfikatora liniowego na standaryzowanych cechach, a nie wyłącznie z reprezentacji. Przykłady: 2220_right (zaćma), 4460_right (retinopatia) i 1392_right (jaskra) baseline uznał za normal, a ConvNeXt trafił z pewnością co najmniej 0,99. W drugą stronę 3037_right (normal → zaćma, pewność 0,98) i 4048_right (retinopatia → normal, 0,77).
 
**Koszt:** wyliczenie cech ConvNeXt na CPU: 212 s (52,5 ms na zdjęcie), jednorazowo dla train i validation. Trening klasyfikatora: LR z siatką C 6,5 s, RF 1,9 s. Użyty enkoder ma 27,8 M parametrów (plik wag z model card: ok. 114 MB) i jest zamrożony. Macierz cech zajmuje 12,4 MB, a proces w szczycie ok. 750 MB RAM. Sprzęt: AMD Ryzen 7 5700X (16 wątków), 16 GB RAM, bez GPU.

## Finalny system (Zadanie 5)

Pełny zapis jest w `final_system.md`. [Krótkie uzasadnienie wyboru na podstawie validation.]

## Reprodukcja

[Wersja Pythona, instalacja środowiska, pobranie danych, kolejność uruchamiania notebooków albo skryptów, sprzęt, przybliżony czas.]
* Python 3.10, środowisko wirtualne (`venv`). Instalacja: `pip install -r requirements.txt`.
* Dane: pobierane przy uruchomieniu przez `kagglehub` (Kaggle API), dane nie są w repozytorium. Wymagane konto Kaggle i token.
* Seed: 42 (podział, Random Forest, bootstrap, walidacja krzyżowa).
* Sprzęt: AMD Ryzen 7 5700X (8 rdzeni), 16 GB RAM, bez GPU. Przybliżony czas: cechy ConvNeXt ok. 212 s, trening klasyfikatorów kilka sekund.
* Cechy są zapisywane w `cache/` (poza repozytorium), więc kolejne uruchomienia są szybkie.

## Ograniczenia
* Etykiety wynikają z mapowania słów kluczowych diagnozy na dane oko, więc mogą zawierać błędy. Zbiór jest zawężony do 4 klas, a zdjęcia z innymi chorobami i wieloma diagnozami zostały odrzucone, więc model nie nadaje się do użycia klinicznego.
* Klasy jaskry i zaćmy są małe (w validation 27 i 45 zdjęć, 17 i 30 pacjentów), więc wyniki tych klas są mało stabilne. Różnice rzędu kilku punktów F1 nie są potwierdzone.
* Zdjęcia pochodzą z różnych kamer i mają różne rozdzielczości, więc model może uczyć się cech aparatu zamiast choroby. Zbiór pochodzi z jednej populacji.
* Nie sprawdzano zdjęć bardzo podobnych (tylko identyczne, po MD5), więc ryzyko wycieku przez prawie-duplikaty jest resztkowe.
* Zadanie 3 używa zamrożonego enkodera bez dostrojenia, więc wynik jest dolną oceną podejścia pretrained. Obrazy skalowane do 224×224 tracą drobne szczegóły.
* Wyniki z jednego podziału i jednego ziarna, bez powtórzeń. Final test nie był użyty.

[Ograniczenia danych, protokołu i wyników. Czego wynik nie dowodzi.]

## Dziennik zmian

| Data | Zadanie | Co zmieniono i dlaczego |
|---|---|---|
| | | |

## Licencja projektu

[Na przykład MIT. Dane używane zgodnie z licencją opisaną w sekcji „Dane i licencja”.]
