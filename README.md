# Projekt zaliczeniowy – Automatyka i Robotyka

Wiktoria Bednarek

**Kierunek studiów:** Automatyka i Sterowanie Robotów

**Data:** 01.12.2026

## 1. Opis projektu

Repozytorium zawiera rozwiązania zadań laboratoryjnych, zadań optymalizacyjnych dotyczących obwodów elektrycznych oraz ćwiczeń z zakresu uczenia maszynowego, przygotowanych w ramach zaliczenia przedmiotu.

Celem projektu było praktyczne wykorzystanie języka Python do modelowania matematycznego, analizy danych, rozwiązywania problemów optymalizacyjnych oraz tworzenia modeli Machine Learning.

Rozwiązania zostały przygotowane w formie notebooków Jupyter, zawierających kod źródłowy, komentarze, wyniki obliczeń, wykresy oraz szczegółowe wnioski.

## 2. Autorstwo i podział pracy

### Zadania zespołowe – laboratoria LAB 0–6

Autorzy:

- Wiktoria Bednarek 
- Krystian Andrzejczak
  
Zadania laboratoryjne zostały opracowane w ramach współpracy dwuosobowego zespołu.

### Zadania indywidualne

Autorka: **Wiktoria Bednarek**

Zakres części indywidualnej:

- Challenge 1 – maksymalizacja prądu w obwodzie elektrycznym.
- Challenge 2 – minimalizacja mocy rozpraszanej w układzie mostkowym.
- Kurs Kaggle – Intro to Machine Learning.
- Udział w konkursie Kaggle Housing Prices Competition for Kaggle Learn Users.
- Analiza porównawcza modeli uczenia maszynowego.
- Przygotowanie dokumentacji projektu i repozytorium GitHub.

## 3. Struktura repozytorium

| Folder | Zawartość | Forma pracy |
|---|---|---|
| [Laboratoria](./Laboratoria) | Rozwiązania LAB 0–6 | Zespołowa |
| [Challenge](./Challenge) | Dwa zadania optymalizacyjne | Indywidualna |
| [Kaggle_kurs](./Kaggle_kurs) | Ćwiczenia kursowe, certyfikat i analiza konkursowa | Indywidualna |

## 4. Zadania laboratoryjne

Część laboratoryjna obejmuje siedem notebooków:

- LAB 0
- LAB 1
- LAB 2
- LAB 3
- LAB 4
- LAB 5
- LAB 6

Notebooki zawierają rozwiązania zadań, komentarze do kodu, analizę otrzymanych wyników oraz wnioski dotyczące poznanych metod i ich praktycznych zastosowań.

**Materiały źródłowe:**

https://github.com/AdoHaha/automation_robotics_lab

## 5. Zadania Challenge

### Challenge 1 – Maksymalizacja prądu

Celem zadania było wyznaczenie maksymalnego prądu przepływającego przez obwód elektryczny przy zachowaniu dopuszczalnych ograniczeń prądowych poszczególnych rezystorów.

Problem rozwiązano za pomocą programowania liniowego i biblioteki PuLP.

**Najważniejsze wyniki:**

- Maksymalny prąd całkowity: 3,6 A.
- Napięcie całkowite: około 42,74 V.
- Element ograniczający maksymalny prąd: R5.

Przeprowadzono dodatkowe eksperymenty dotyczące wpływu zmian rezystancji i ograniczeń prądowych na rozwiązanie optymalne.

**Źródło zadania:**

https://www.youtube.com/watch?v=buPWuzar384

### Challenge 2 – Minimalizacja mocy rozpraszanej

Celem zadania było wyznaczenie wartości rezystancji układu mostkowego, dla których całkowita moc rozpraszana jest minimalna.

| Rezystor | Optymalna rezystancja |
|---|---:|
| R1 | 2 kΩ |
| R2 | 10 kΩ |
| R3 | 2 kΩ |
| R4 | 7 kΩ |
| R5 | 1 kΩ |

| Parametr | Wynik |
|---|---:|
| Moc nominalna | 78 mW |
| Minimalna moc | 52 mW |
| Redukcja mocy | 33,33% |

Poprawność rozwiązania zweryfikowano na podstawie praw Kirchhoffa, prawa Ohma, bilansu mocy oraz niezależnego rozwiązania analitycznego.

Dodatkowo przeanalizowano wpływ dopuszczalnych odchyleń prądowych na minimalną moc układu.

**Źródło zadania:**

https://www.youtube.com/watch?v=yZuVfekIXJ0

## 6. Kurs Kaggle – Intro to Machine Learning

W ramach części indywidualnej ukończyłam kurs Intro to Machine Learning dostępny na platformie Kaggle.

### Zakres kursu

1. How Models Work – podstawy działania modeli.
2. Basic Data Exploration – podstawowa analiza danych.
3. Your First Machine Learning Model – pierwszy model uczenia maszynowego.
4. Model Validation – walidacja modeli.
5. Underfitting and Overfitting – niedouczenie i przeuczenie.
6. Random Forests – lasy losowe.
7. Machine Learning Competitions – udział w konkursie.

Notebooki zawierają rozwiązania ćwiczeń, komentarze w języku polskim, dodatkowe eksperymenty, wykresy oraz interpretacje wyników.

Ukończenie kursu zostało potwierdzone certyfikatem znajdującym się w folderze Kaggle_kurs.

**Źródło kursu:**

https://www.kaggle.com/learn/intro-to-machine-learning

## 7. Udział w konkursie Kaggle

W ramach praktycznego wykorzystania wiedzy zdobytej podczas kursu wzięłam udział w konkursie Housing Prices Competition for Kaggle Learn Users.

Celem przeprowadzonego eksperymentu było sprawdzenie wpływu doboru cech wejściowych na skuteczność modelu Random Forest przewidującego ceny nieruchomości.

Przygotowałam dwa warianty modelu:

- Model podstawowy wykorzystujący 7 cech.
- Model rozszerzony wykorzystujący 15 cech.

### Wyniki konkursowe

| Model | Liczba cech | Public Score |
|---|---:|---:|
| Random Forest – model podstawowy | 7 | 21217.91640 |
| Random Forest – model rozszerzony | 15 | 17880.38522 |

Rozszerzenie zestawu cech pozwoliło zmniejszyć wartość błędu konkursowego o **15,73%**.

Oba zgłoszenia zostały poprawnie przyjęte i ocenione przez platformę Kaggle w dniu 01.12.2026.

Notebook konkursowy zawiera:

- Przygotowanie danych.
- Trenowanie i walidację modeli.
- Porównanie błędów predykcji.
- Analizę ważności cech.
- Wykresy rzeczywistych i przewidywanych cen.
- Generowanie zgłoszeń konkursowych.
- Interpretację wyników konkursowych.
- Omówienie ograniczeń modeli.
- Szczegółowe wnioski końcowe.

**Adres konkursu:**

https://www.kaggle.com/competitions/home-data-for-ml-course

## 8. Wykorzystane technologie i biblioteki

- Python
- Jupyter Notebook
- Google Colab
- Kaggle
- NumPy
- Pandas
- Matplotlib
- SciPy
- PuLP
- Scikit-learn
- IPyWidgets
- GitHub

## 9. Uruchamianie notebooków

Notebooki laboratoryjne oraz zadania Challenge można otworzyć w środowisku Jupyter Notebook lub Google Colab.

W przypadku brakujących bibliotek należy wykonać odpowiednie komórki instalacyjne lub zainstalować wymagane pakiety.

Notebooki kursu Kaggle najlepiej uruchamiać bezpośrednio na platformie Kaggle, ponieważ korzystają ze zbiorów danych oraz mechanizmów automatycznego sprawdzania ćwiczeń dostępnych na tej platformie.

## 10. Podsumowanie

Realizacja projektu pozwoliła połączyć wiedzę z zakresu programowania, matematyki, optymalizacji oraz uczenia maszynowego.

Przeprowadzone eksperymenty pokazały znaczenie właściwego formułowania problemów matematycznych, doboru parametrów, weryfikacji wyników oraz analizy ograniczeń stosowanych modeli.

Poznane metody mogą znaleźć zastosowanie w automatyce i robotyce, szczególnie w optymalizacji układów elektrycznych, diagnostyce maszyn, analizie danych pomiarowych, kontroli jakości oraz prognozowaniu parametrów procesów technologicznych.

Projekt obejmuje zarówno część laboratoryjną realizowaną zespołowo, jak i zadania indywidualne pozwalające na praktyczne wykorzystanie zdobytej wiedzy.
