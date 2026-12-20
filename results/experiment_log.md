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

## Wpis: Zamrożony ConvNeXt-Tiny (ImageNet-1k) + regresja logistyczna
 
* Data: 2026-12-20
* Zadanie: 3
* Poziom (A, B albo C): B
* Cel albo hipoteza: Sprawdzić, czy reprezentacja z modelu pretrained na ImageNet-1k poprawia F1-macro względem baseline z cechami ręcznymi na tym samym validation.
* Reprezentacja i preprocessing: Obraz 224×224 (resize bez przycinania, bicubic), normalizacja ImageNet z konfiguracji modelu. Wektor 768 cech z convnext_tiny.fb_in1k (timm, num_classes=0). Przed regresją logistyczną standaryzacja cech dopasowana wyłącznie na train.
* Model i hiperparametry: LogisticRegression(class_weight="balanced", max_iter=3000), C = 0,01 (siatka: 0,0005; 0,002; 0,01; 0,05; 0,2).
* Co jest zamrożone, a co trenowane: Zamrożony cały enkoder (27,8 M parametrów, tryb eval, requires_grad=False). Trenowana tylko regresja logistyczna (3076 parametrów) na train (3363 zdjęć, 1961 pacjentów).
* Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train): Walidacja krzyżowa w obrębie train, StratifiedGroupKFold (5 foldów, grupy = pacjenci), kryterium F1-macro. CV F1-macro dla wybranego C: 0,590. Validation nie użyto do wyboru.
* Seed: 42
* Wynik na validation (metryka główna i pomocnicze): F1-macro 0,634 (95% CI 0,578–0,681), balanced accuracy 0,708, accuracy 0,638, AUROC 0,850. Różnica F1-macro względem baseline: +0,242 (95% CI +0,171 do +0,309). F1 per klasa: normal 0,67, diabetes 0,58, cataract 0,80, glaucoma 0,49 (baseline: 0,75; 0,27; 0,56; 0,00).
* Koszt (czas, sprzęt, pamięć): cechy 212 s (52,5 ms/zdjęcie), LR z siatką C 6,5 s; AMD Ryzen 7 5700X, 16 GB RAM, bez GPU (CPU); macierz cech 12,4 MB, proces ok. 750 MB RAM.
* Pliki z wynikami w `results/`: results/validation/lr_convnext_frozen_predictions.csv, results/validation/task3_metrics.json, results/validation/confusion_matrix_convnext_lr.png, results/validation/error_comparison_convnext.png, results/validation/baseline_vs_convnext_comparison.csv
* Commit: task-3
* Wnioski: Zamrożony ConvNeXt-Tiny z regresją logistyczną wyraźnie poprawia wynik względem baseline na klasach chorych: F1 jaskry z 0,00 do 0,49, retinopatii z 0,27 do 0,58 i zaćmy z 0,56 do 0,80, a balanced accuracy rośnie z 0,39 do 0,71. Kosztem jest klasa normal (F1 0,75 → 0,67; 31% zdjęć normal mylonych z retinopatią), częściowo przez wagi klas. Różnica F1-macro względem baseline (+0,242, 95% CI +0,171 do +0,309) jest wiarygodna, bo przedział wyklucza 0. Jaskra ma w validation tylko 27 zdjęć (17 pacjentów), więc jej wynik jest niestabilny.
 
## Wpis: Zamrożony ConvNeXt-Tiny + Random Forest (kontrola)
 
* Data: 2026-12-20
* Zadanie: 3
* Poziom (A, B albo C): B
* Cel albo hipoteza: Odseparować efekt reprezentacji od efektu klasyfikatora: ten sam Random Forest co w baseline, ale na cechach ConvNeXt.
* Reprezentacja i preprocessing: Jak w poprzednim wpisie (768 cech ConvNeXt-Tiny, bez standaryzacji, bo Random Forest jej nie potrzebuje).
* Model i hiperparametry: RandomForestClassifier(n_estimators=300, class_weight="balanced", random_state=42), identyczne jak w baseline.
* Co jest zamrożone, a co trenowane: Enkoder zamrożony, trenowany tylko Random Forest na train.
* Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train): Brak strojenia, parametry z góry, takie same jak w baseline.
* Seed: 42
* Wynik na validation (metryka główna i pomocnicze): F1-macro 0,459 (95% CI 0,422–0,492), balanced accuracy 0,474, accuracy 0,662, AUROC 0,831. Różnica F1-macro względem baseline: +0,066 (95% CI +0,013 do +0,120). F1 per klasa: normal 0,77, diabetes 0,24, cataract 0,83, glaucoma 0,00.
* Koszt (czas, sprzęt, pamięć): trening RF 1,9 s; cechy z cache (patrz poprzedni wpis); AMD Ryzen 7 5700X, 16 GB RAM, bez GPU.
* Pliki z wynikami w `results/`: results/validation/rf_convnext_frozen_predictions.csv, results/validation/task3_metrics.json
* Commit: task-3
* Wnioski: Przy tym samym klasyfikatorze reprezentacja ConvNeXt poprawia zaćmę (F1 0,56 → 0,83) i lekko klasę normal (0,75 → 0,77), ale Random Forest nadal nie rozpoznaje jaskry (F1 0,00) i słabo retinopatię (0,24). Duża część zysku regresji logistycznej wynika więc z klasyfikatora liniowego na standaryzowanych cechach, a nie wyłącznie z samej reprezentacji. ΔF1-macro względem baseline wynosi +0,066 (95% CI +0,013 do +0,120), czyli poprawa jest niewielka, ale istotna. AUROC 0,831 wobec 0,750 pokazuje, że cechy niosą więcej informacji, niż las wykorzystuje przy decyzji argmax, zwłaszcza dla klas rzadkich.