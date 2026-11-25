# Dziennik eksperymentów

Skopiuj ten plik do `results/experiment_log.md`. Dopisuj jeden wpis na każdy eksperyment, którego wynik raportujesz. W Zadaniach 2 do 4 wpisy dotyczą wyłącznie validation.

## Wpis: [krótka nazwa eksperymentu]

* Data:
* Zadanie:
* Poziom (A, B albo C):
* Cel albo hipoteza:
* Reprezentacja i preprocessing:
* Model i hiperparametry:
* Co jest zamrożone, a co trenowane:
* Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train):
* Seed:
* Wynik na validation (metryka główna i pomocnicze):
* Koszt (czas, sprzęt, pamięć):
* Pliki z wynikami w `results/`:
* Commit:
* Wnioski:

## Wpis: Trivial baseline (DummyClassifier)

* Data: 2026-11-25
* Zadanie: 2
* Poziom (A, B albo C): A
* Cel albo hipoteza: Ustalić dolną granicę wyniku, którą musi przekroczyć każdy sensowny model. Sprawdzić, jak bardzo accuracy jest mylące przy niezbalansowanych klasach.
* Reprezentacja i preprocessing: Brak (DummyClassifier ignoruje cechy; dla spójności dostaje te same 72 cechy co baseline).
* Model i hiperparametry: DummyClassifier(strategy="most_frequent") oraz DummyClassifier(strategy="stratified", random_state=42).
* Co jest zamrożone, a co trenowane: Nic nie jest zamrożone. Obie wersje dopasowane wyłącznie na train (3363 zdjęć, 1961 pacjentów).
* Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train): Nie dotyczy, brak hiperparametrów do wyboru.
* Seed: 42
* Wynik na validation (metryka główna i pomocnicze): most_frequent: F1-macro 0,186 (95% CI 0,177–0,195), balanced accuracy 0,250, accuracy 0,594, AUROC 0,500. stratified: F1-macro 0,252 (95% CI 0,225–0,277), balanced accuracy 0,251, accuracy 0,478, AUROC 0,507. (validation: 672 zdjęcia, 392 pacjentów)
* Koszt (czas, sprzęt, pamięć): < 1 s, AMD Ryzen 7 5700X 8-Core, 16GB RAM, bez użycia GPU.
* Pliki z wynikami w `results/`: results/validation/trivial_most_frequent_predictions.csv, results/validation/trivial_stratified_predictions.csv, results/validation/task2_metrics.json
* Commit: task-2
* Wnioski: Model większościowy przewiduje zawsze klasę normal (60% danych), więc ma accuracy 0,594, ale F1-macro tylko 0,186. Pokazuje to, że accuracy nie nadaje się jako metryka główna. Punkt odniesienia dla F1-macro to 0,19 (większościowy) i 0,25 (losowy stratyfikowany).


## Wpis: Baseline cechy ręczne (RGB/HSV + GLCM) + Random Forest

* Data: 2026-11-25
* Zadanie: 2
* Poziom (A, B albo C): A
* Cel albo hipoteza: Sprawdzić, jak daleko można zajść klasycznym podejściem na cechach koloru i tekstury, z podziałem po pacjentach, bez wycieku. Wynik jest punktem odniesienia dla podejścia pretrained w Zadaniu 3.
* Reprezentacja i preprocessing: Obraz skalowany do 224×224. 72 cechy liczone na pikselach siatkówki (maska: jasność > 10): średnia i odchylenie kanałów RGB oraz HSV, histogramy RGB (16 przedziałów na kanał), cechy tekstury GLCM (contrast, dissimilarity, homogeneity, energy, correlation, ASM; odległości 1 i 3; 32 poziomy szarości; średnia po 4 kierunkach). Preprocessing deterministyczny, niczego nie uczy się z danych.
* Model i hiperparametry: Pipeline z RandomForestClassifier(n_estimators=300, class_weight="balanced", random_state=42), pozostałe parametry domyślne.
* Co jest zamrożone, a co trenowane: Nic nie jest zamrożone. Cały Random Forest trenowany od zera wyłącznie na train (3363 zdjęć, 1961 pacjentów).
* Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train): Nie dobierano. Przyjęto wartości z góry (bez strojenia), żeby punkt odniesienia nie był zawyżony przez dopasowanie do validation.
* Seed: 42 (podział, Random Forest, bootstrap przedziału ufności).
* Wynik na validation (metryka główna i pomocnicze): F1-macro 0,393 (95% CI 0,344–0,438), balanced accuracy 0,385, accuracy 0,629, AUROC macro (OvR) 0,750. F1 per klasa: normal 0,75, cataract 0,56, diabetes 0,27, glaucoma 0,00.
* Koszt (czas, sprzęt, pamięć): trening 0,72 s; AMD Ryzen 7 5700X 8-Core, 16GB RAM, bez użycia GPU.
* Pliki z wynikami w `results/`: results/validation/rf_handcrafted_predictions.csv, results/validation/task2_metrics.json, results/validation/confusion_matrix_rf.png, results/validation/error_examples_rf.png
* Commit: task-2
* Wnioski: Baseline wyraźnie przewyższa trivial baseline w F1-macro (0,393 wobec 0,186 i 0,252), a przedziały ufności się nie nakładają. Najlepiej rozpoznaje normal i zaćmę (globalne zmiany jasności i rozmycia). Jaskra jest w ogóle nierozpoznana (F1 = 0), a retinopatia ma recall tylko 0,17. Zależą one od lokalnych, subtelnych zmian, których cechy globalne nie opisują. W validation jaskra ma tylko 27 zdjęć (17 pacjentów), więc ocena tej klasy jest mało stabilna.