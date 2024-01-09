Do projektu wykorzystaliśmy Trackmania Reinforcement Learning (TMRL) - wrapper Gymnasium od OpenAI do uczenia ze wzmocnieniem w Trackmania. TMRL oferuje zaawansowane klasy abstrakcji, ułatwiające personalizację i skalowanie naszego projektu. Projekt zawierał gotowe modele, pluginy i algorytmy, które posłużyły nam za punkt odniesienia. Skupiliśmy się na dwóch modelach: pierwszym, opartym na danych numerycznych, analizującym odległości pojazdu od krawędzi toru, oraz drugim, wykorzystującym kolejkę FIFO klatek z gry, metodę często stosowaną w badaniach nad uczeniem ze wzmocnieniem. Napotkaliśmy jednak wyzwania związane z replay bufferem przechowującym obrazy, które wydłużały proces uczenia ze względu na zróżnicowany teren gry oraz ciągłą zmianę pojazdu względem kamery w grze z trzeciej osoby (zawiera najwięcej informacji o mapie). W odpowiedzi zastosowaliśmy podejście polegające na próbkowaniu danych w odstępach około 10 jednostek dystansu, dostarczając modelowi informacji o dystansie próbek w osi X i Y od krawędzi i środka toru względem pojazdu, co znacząco poprawiło proces uczenia. Model otrzymuje również dane o:
- prędkości
- przyspieszeniu
- zrywie (pochodnej przyspieszenia)
- własnych danych wejściowych
- kąty pochylenia i odchylenia pojazdu (pitch and yaw)
- współczynniku tarcia przednich opon
- biegu samochodu 
- kącie nachylenia przednich kół

![motion_yaw_pitch_roll](https://github.com/Pheoxis/AITrackmania/assets/30904370/53148c71-030e-4f65-9a07-cf07d822ca14)

---
Jak wcześniej wspomnieliśmy pracę rozpoczęliśmy od uczenia modelu na bazie zdjęć, ponieważ myśleliśmy jak jest to powszechnie wiadome, że przetrzymują więcej informacji. Co za tym idzie więcej danych do uczenia modelu. Jednakże okazało się to być błędna koncepcja przy naszej pracy.
Lecz tworząc nasze modele na podstawie zdjęć korzystaliśmy z takich technik jak:<br />
* IMPALA 
* EfficientNet

Algorytm IMPALA (Importance Weighted Actor-Learner Architectures) to innowacyjny model uczenia ze wzmocnieniem, który wykorzystuje architekturę z wieloma aktorami i uczniami. Główne cechy i działanie algorytmu IMPALA to:

1. **Skalowalność:**
   IMPALA wykorzystuje równoległe środowiska do uczenia wielu aktorów i uczniów. Każdy aktor zbiera dane z różnych części środowiska, a następnie uczniowie korzystają z tych danych do aktualizacji modelu. Dzięki temu osiąga się skalowalność, umożliwiając skuteczne uczenie na dużych zbiorach danych.

2. **Uczenie Asynchroniczne:**
   Algorytm IMPALA wykorzystuje asynchroniczne uczenie, co oznacza, że procesy zbierania danych i aktualizacji modelu nie są zsynchronizowane. Pozwala to na ciągłe zbieranie danych z różnych części środowiska, jednocześnie aktualizując modele uczniów.

3. **Uczenie Wagi Istotności:**
   IMPALA stosuje wagę istotności, czyli ważone próbkowanie doświadczeń, co oznacza, że niektóre doświadczenia są bardziej istotne niż inne podczas procesu uczenia. Pozwala to na bardziej efektywne wykorzystanie zbieranych danych.

4. **Efektywne Uczenie w Środowiskach Rozproszonych:**
   Dzięki architekturze równoległej i asynchronicznej, IMPALA świetnie sprawdza się w środowiskach rozproszonych, umożliwiając wydajne uczenie na wielu procesorach lub maszynach.

Natomiast EfficientNet to rodzina modeli sieci neuronowych opracowanych przez Google, która wykorzystuje efektywne metody skalowania sieci neuronowych. Główne cechy i działanie EfficientNet to:

1. **Metoda Skalowania:**
   EfficientNet wykorzystuje metody skalowania, w których uwzględnia się rozmiar sieci w każdej warstwie (szerokość, wysokość, głębokość) i odpowiednio je skaluje. To podejście pozwala na zbudowanie bardziej wydajnych i dokładnych modeli, minimalizując jednocześnie liczbę parametrów.

2. **Compound Scaling:**
   Model EfficientNet wykorzystuje tzw. "compound scaling", czyli jednoczesne skalowanie głębokości, szerokości i rozdzielczości. Dzięki temu model jest bardziej elastyczny i efektywniejszy w porównaniu do tradycyjnych metod skalowania sieci.

3. **Dokładność przy Oszczędności Parametrów:**
   Efektywne skalowanie pozwala na uzyskanie modeli o wysokiej dokładności, nawet przy ograniczonej liczbie parametrów. To sprawia, że EfficientNet jest atrakcyjny w zastosowaniach, gdzie ograniczone są zasoby obliczeniowe.

4. **Stosowanie w Transfer Learningu:**
   Model EfficientNet jest często stosowany w transfer learningu, czyli wykorzystywany do uczenia na nowych zbiorach danych poprzez wstępne uczenie na dużych zbiorach danych (np. ImageNet). Dzięki swojej elastyczności i wydajności, model ten jest użyteczny w wielu dziedzinach przetwarzania obrazów.
---
Na początku korzystaliśmy z algorytmu SAC, czyli Soft Actor-Critic ([Oryginalny artykuł na temat SAC](https://arxiv.org/abs/1801.01290)), to zaawansowany algorytm uczenia ze wzmocnieniem, który stosuje podejście oparte na funkcjach aktora i krytyka. Jest on szczególnie znany ze swojej skuteczności w rozwiązywaniu złożonych problemów sterowania i decyzji w środowiskach ciągłych. Oto główne cechy i działanie algorytmu SAC:

1. **SAC wykorzystuje dwie główne sieci neuronowe:**
   * Actor Network: Sieć aktora generuje akcję na podstawie obserwowanego stanu. W SAC, akcje są wybierane na podstawie probabilistycznej polityki, co 
   oznacza, że dla danego stanu sieć proponuje rozkład prawdopodobieństwa różnych akcji.
   * Critic Network: Sieć krytyka ocenia jakość akcji podjętych przez aktora, wykorzystując funkcję wartości. W SAC, funkcja wartości jest wykorzystywana 
   do oceny oczekiwanych nagród przy danym stanie i akcji.

2. **Maximizing Entropy:** 
Unikalnym aspektem SAC jest jego nacisk na maksymalizację entropii, czyli różnorodności akcji. To oznacza, że algorytm nie tylko dąży do maksymalizacji nagrody, ale również do utrzymywania wysokiej entropii polityki. Dzięki temu algorytm jest bardziej odporny na nadmierne dopasowanie (overfitting) i lepiej radzi sobie z eksploracją środowiska.

3. **Uczenie Off-Policy:**
SAC jest algorytmem off-policy, co oznacza, że może uczyć się z doświadczeń zgromadzonych w przeszłości, niezależnie od obecnie stosowanej polityki. Wykorzystuje to w mechanizmie podobnym do "experience replay", gdzie doświadczenia są przechowywane w pamięci i ponownie wykorzystywane do uczenia.

4. **Ciągłe Środowiska Akcji:**
SAC jest szczególnie dobrze przystosowany do środowisk z ciągłym przestrzeniami akcji, co sprawia, że jest idealny do zastosowań takich jak robotyka czy kontrola autonomicznych pojazdów.

5. **Stabilność i Efektywność:**
Dzięki kombinacji maksymalizacji entropii i efektywnego wykorzystania doświadczeń, SAC jest uważany za jeden z bardziej stabilnych i efektywnych algorytmów uczenia ze wzmocnieniem, szczególnie w złożonych środowiskach.

---

Aby zwiększyć wydajność naszego modelu, wprowadziliśmy następujące udoskonalenia:

1. **PER (Prioritized Experience Replay):**
Ta technika stosuje losowanie ważone oparte na znormalizowanych sumach nagród z poszczególnych epizodów. Pozwala to modelowi koncentrować się na najbardziej wartościowych doświadczeniach, przyspieszając i efektywizując proces uczenia. [Oryginalny artykuł na temat PER](https://arxiv.org/abs/1511.05952).

2. **TQC (Truncated Quantile Critics):**
W TQC krytycy generują rozkład normalny możliwych akcji dla danych obserwacji. W tej metodzie około 8% akcji z najwyższymi wartościami jest odcinanych, co ma na celu zapewnienie stabilniejszego uczenia poprzez redukcję wpływu wartości odstających. Zamiast wykorzystywania standardowej średniej arytmetycznej (jak to jest w przypadku SAC), TQC stosuje średnią Hubera, co jeszcze bardziej stabilizuje proces uczenia. [Oryginalny artykuł na temat TQC](https://arxiv.org/pdf/2005.04269.pdf).

3. **R2D2 (Recurrent Experience Replay in Distributed Reinforcement Learning):**
R2D2 łączy rekurencyjne przetwarzanie danych z rozproszonym uczeniem i techniką powtarzania doświadczeń. Dodatkowo algorytm wprowadza różne strategie stabilizacji i optymalizacji. R2D2 efektywnie radzi sobie z trudnymi problemami wymagającymi zarówno krótko-, jak i długoterminowej analizy danych, wykorzystując m.in. LSTM i jego pochodne. Algorytm polega na batchowaniu wybranego epizodu (selekcjonowanego przez PER) i sekwencyjnym przetwarzaniu go przez model. Aby zwiększyć stabilność uczenia, batche częściowo się pokrywają (stopień pokrycia jest hiperparametrem). [Oryginalny artykuł na temat R2D2](https://dx.doi.org/10.1109/tasc.2022.3158634).

Te trzy techniki znacząco przyczyniły się do poprawy wydajności naszego modelu w środowisku Trackmania, umożliwiając skuteczniejsze i bardziej stabilne uczenie się na podstawie doświadczeń w różnorodnych scenariuszach gry.

---

# Funkcja nagród
## Zaawansowane Techniki Nagrywania Punktów Kontrolnych i System Nagród w Trackmania 2020

W projekcie uczenia ze wzmocnieniem w grze Trackmania 2020, kluczowym elementem jest precyzyjne nagrywanie i przetwarzanie punktów kontrolnych na torze wyścigowym. Te punkty kontrolne nie tylko kierują agentem, ale także stanowią podstawę dla systemu nagród i kar. W tym artykule przyjrzymy się bliżej zaawansowanym technikom nagrywania punktów kontrolnych oraz systemowi nagród i kar.

### Interpolacja Sześcienna dla Punktów Kontrolnych

Interpolacja sześcienna jest wykorzystywana do generowania dodatkowych punktów kontrolnych w miejscach, gdzie jest to najbardziej potrzebne - na zakrętach. Dzięki temu agent otrzymuje więcej informacji o torze w tych kluczowych miejscach, co jest szczególnie ważne, ponieważ na zakrętach pojazd porusza się wolniej i wymaga precyzyjniejszego sterowania. 

1. **Więcej Punktów na Zakrętach**: Na prostych odcinkach toru punkty kontrolne są rozmieszczone rzadziej, natomiast na zakrętach ich gęstość jest zwiększana. Dzięki temu agent lepiej "rozumie" tor i może efektywniej się po nim poruszać.

2. **Gładka Trajektoria**: Interpolacja sześcienna zapewnia płynność trajektorii, co jest kluczowe dla efektywnego i realistycznego modelowania ruchu pojazdu.

### Wygładzanie Gaussowskie

Wygładzanie Gaussowskie jest stosowane do usunięcia błędów ludzkich i innych anomalii z danych trajektorii. Pozwala to na stworzenie bardziej spójnej i realistycznej ścieżki, którą agent może śledzić.

1. **Redukcja Szumów**: Przez zastosowanie filtru Gaussa, nieregularności i niewielkie błędy w danych są wygładzane, co prowadzi do bardziej płynnej i przewidywalnej trajektorii.

2. **Lepsza Generalizacja**: Dzięki wygładzeniu, agent jest w stanie lepiej generalizować i adaptować się do różnych warunków na torze.

### System Nagród

System nagród w Trackmania 2020 jest złożony i wielowymiarowy, motywując agenta do osiągania coraz lepszych wyników.

1. **Nagrody za Punkt Kontrolny**: Agent otrzymuje nagrodę za każdy przejechany punkt kontrolny. To zachęca do szybkiego i skutecznego poruszania się po torze.

2. **Nagrody za Całą Trasę**: Dodatkowe nagrody są przyznawane za ukończenie całego okrążenia, co motywuje agenta do dążenia do końca wyścigu.

![image](https://github.com/Pheoxis/AITrackmania/assets/30904370/e9d8c055-2f2a-49a5-b08d-4d39902f10ff)

### System Kar

System kar jest równie ważny, co system nagród, ponieważ pomaga w korygowaniu niepożądanych zachowań agenta.

1. **Kara Ciągła**: Możliwa jest implementacja ciągłej kary, na przykład za utrzymanie niskiej prędkości lub nieefektywne manewry.

2. **Kara za Oddalenie od Trajektorii**: Agent jest karany, gdy oddala się zbytnio od najbliższego nagranego punktu trajektorii. To zmusza go do trzymania się wyznaczonej ścieżki i unikania wypadków.

### Podsumowanie

Zaawansowane techniki nagrywania punktów kontrolnych, takie jak interpolacja sześcienna i wygładzanie gaussowskie, odgrywają kluczową rolę w tworzeniu efektywnego środowiska uczenia dla agenta w Trackmania 2020. Połączone z dobrze zaprojektowanym systemem nagród i kar, te techniki pozwalają na stworzenie zaawansowanego modelu uczenia ze wzmocnieniem, który efektywnie symuluje realistyczne wyścigi samochodowe.

Funkcja nagród w przedstawionym kodzie dla modelu w Trackmania 2020 jest złożona i opiera się na kilku kluczowych elementach:

1. **Obliczanie Nagrody na Podstawie Postępu na Torze:**
   - Nagroda jest obliczana na podstawie różnicy indeksów między aktualną a poprzednią pozycją na torze, przeliczanych na procentowy postęp. Jest to podstawowy sposób na ocenę, jak dobrze pojazd radzi sobie na torze.

2. **Kary za Wypadki i Stałe Penalizacje:**
   - Jeśli pojazd ulegnie wypadkowi (crashed), od nagrody odejmowana jest kara (`crash_penalty`). Istnieje również stała kara (`constant_penalty`), która jest odejmowana od nagrody w każdym kroku.

3. **Bonusy za Szybkość:**
   - Model zawiera mechanizm nagradzania za utrzymanie wysokiej prędkości. Jeśli prędkość przekracza określone progi, do nagrody dodawany jest bonus prędkości (`speed_bonus`).

4. **Kary za Odległość od Trajektorii:**
   - Jeśli pojazd znajduje się zbyt daleko od trajektorii, nagroda jest redukowana do zera. Jest to mechanizm zapobiegający odchodzeniu pojazdu od zaplanowanej ścieżki.

5. **Bonusy za Osiągnięcia:**
   - Dodatkowe nagrody są przyznawane za osiągnięcie nowego okrążenia (`next_lap`), przejechanie przez punkt kontrolny (`next_cp`) oraz zbliżenie się do końca toru (`near_finish`).

6. **Warunki Zakończenia Epizodu:**
   - Epizod jest zakończony, jeśli przez określoną liczbę kroków (`nb_zero_rew_before_failure`) nie zostanie przyznana żadna nagroda, lub jeśli minimalna liczba kroków przed niepowodzeniem (`min_nb_steps_before_failure`) nie zostanie osiągnięta.

7. **Adaptacyjne Dostosowywanie Parametrów:**
   - Funkcja nagród zawiera mechanizmy adaptacyjne, takie jak zmiana minimalnej liczby kroków przed niepowodzeniem na podstawie średniej ruchomej nagród z poprzednich epizodów.

8. **Rejestrowanie i Analiza Wyników:**
   - Używając narzędzia `wandb`, funkcja nagród rejestruje i analizuje wyniki, co pozwala na dogłębne zrozumienie i optymalizację procesu uczenia.

---

**Potencjalne Ulepszenia Projektu Uczenia ze Wzmocnieniem w Trackmania**

Chociaż nasz projekt osiągnął znaczące wyniki, istnieje wiele obszarów, w których można go dalej rozwijać i ulepszać. Oto kilka potencjalnych kierunków na przyszłe ulepszenia:

1. **Zastosowanie Technik Transferu Uczenia:**
   - Rozważenie wykorzystania technik transferu uczenia może znacznie przyspieszyć proces uczenia się nowych torów lub zadań w Trackmania. Przenoszenie wiedzy z jednego toru na inny lub z jednego modelu pojazdu na inny może zwiększyć efektywność uczenia i zmniejszyć potrzebną ilość danych do treningu.

2. **Ulepszenie Eksploracji za Pomocą Sztucznej Ciekawości:**
   - Implementacja mechanizmów sztucznej ciekawości, takich jak intrinsic motivation, może poprawić eksplorację modelu, szczególnie w środowiskach, gdzie nagrody są rzadkie lub trudne do osiągnięcia. To może pomóc modelowi lepiej radzić sobie w bardziej złożonych scenariuszach Trackmania.

3. **Wykorzystanie Technik Uczenia Współbieżnego:**
   - Zastosowanie technik uczenia współbieżnego, takich jak rozproszone uczenie ze wzmocnieniem, może znacznie przyspieszyć proces uczenia poprzez równoczesne przetwarzanie i analizę danych z wielu instancji środowiska.

4. **Optymalizacja Architektury Sieci Neuronowych:**
   - Eksperymentowanie z różnymi architekturami sieci neuronowych, w tym głębszymi sieciami konwolucyjnymi dla przetwarzania obrazów i bardziej złożonymi sieciami rekurencyjnymi dla przetwarzania sekwencji czasowych, może przynieść lepsze wyniki w modelowaniu złożonych dynamik Trackmania.

5. **Zastosowanie Uczenia Wzmocnionego Multi-Agentowego:**
   - Rozważenie multi-agentowego podejścia do uczenia ze wzmocnieniem, gdzie różne modele uczą się współzawodniczyć lub współpracować na torze, może prowadzić do bardziej zaawansowanych strategii i lepszego zrozumienia interakcji między pojazdami.

6. **Integracja z Zaawansowanymi Technikami Symulacji:**
   - Integracja modelu z bardziej zaawansowanymi technikami symulacji, które mogą lepiej odwzorowywać rzeczywiste warunki jazdy i fizykę pojazdów, może pomóc w lepszym generalizowaniu nauczonych umiejętności do rzeczywistych zastosowań.

7. **Automatyzacja Procesu Dostosowywania Hiperparametrów:**
   - Zastosowanie technik automatyzacji, takich jak optymalizacja bayesowska, do dostosowywania hiperparametrów modelu może prowadzić do lepszej wydajności i stabilności uczenia bez konieczności ręcznego dostrajania.

8. **Rozwój Interaktywnych Narzędzi Wizualizacyjnych:**
   - Tworzenie interaktywnych narzędzi wizualizacyjnych, które pozwalają na obserwację i analizę zachowania modelu w czasie rzeczywistym, może pomóc w lepszym zrozumieniu procesu uczenia i identyfikacji obszarów do dalszych ulepszeń.

9. **Implementacja DreameraV3:**

Te potencjalne ulepszenia mogą znacznie zwiększyć skuteczność i wszechstronność naszego projektu uczenia ze wzmocnieniem w Trackmania, otwierając nowe możliwości dla przyszłych badań i zastosowań.

---

# TO DO: 
- [ ] Poprawić sekcję "Potencjalne Ulepszenia Projektu Uczenia ze Wzmocnieniem w Trackmania".
- [ ] Wytrenować dobry model i go nagrać