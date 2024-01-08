Wykorzystaliśmy Trackmania Reinforcement Learning (TMRL) - wrapper Gymnasium od OpenAI do uczenia ze wzmocnieniem w Trackmania. TMRL oferuje zaawansowane klasy abstrakcji, ułatwiające personalizację i skalowanie naszego projektu. Projekt zawierał gotowe modele, pluginy i algorytmy, które posłużyły nam za punkt odniesienia. Skupiliśmy się na dwóch modelach: pierwszym, opartym na danych numerycznych, analizującym odległości pojazdu od krawędzi toru, oraz drugim, wykorzystującym kolejkę FIFO klatek z gry, metodę często stosowaną w badaniach nad uczeniem ze wzmocnieniem. Napotkaliśmy jednak wyzwania związane z replay bufferem przechowującym obrazy, które wydłużały proces uczenia ze względu na zróżnicowany teren gry oraz ciągłą zmianę pojazdu względem kamery w grze z trzeciej osoby (zawiera najwięcej informacji o mapie). W odpowiedzi zastosowaliśmy podejście polegające na próbkowaniu danych w odstępach około 10 jednostek dystansu, dostarczając modelowi informacji o dystansie próbek w osi X i Y od krawędzi i środka toru względem pojazdu, co znacząco poprawiło proces uczenia. Model otrzymuje również dane o:
- prędkości
- przyspieszeniu
- zrywie (pochodnej przyspieszenia)
- własnych danych wejściowych
- kąty pochylenia i odchylenia pojazdu
- współczynniku tarcia przednich opon
- biegu samochodu 
- kącie nachylenia przednich kół
![Yaw_Axis_Corrected](https://github.com/Pheoxis/AITrackmania/assets/30904370/45f8262e-9596-446c-92e4-130da9c8f242)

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

Aby zwiększyć wydajność naszego modelu, wprowadziliśmy następujące udoskonalenia:

1. **PER (Prioritized Experience Replay):**
Ta technika stosuje losowanie ważone oparte na znormalizowanych sumach nagród z poszczególnych epizodów. Pozwala to modelowi koncentrować się na najbardziej wartościowych doświadczeniach, przyspieszając i efektywizując proces uczenia. [Oryginalny artykuł na temat PER](https://arxiv.org/abs/1511.05952).

2. **TQC (Truncated Quantile Critics):**
W TQC krytycy generują rozkład normalny możliwych akcji dla danych obserwacji. W tej metodzie około 8% akcji z najwyższymi wartościami jest odcinanych, co ma na celu zapewnienie stabilniejszego uczenia poprzez redukcję wpływu wartości odstających. Zamiast wykorzystywania standardowej średniej arytmetycznej (jak to jest w przypadku SAC), TQC stosuje średnią Hubera, co jeszcze bardziej stabilizuje proces uczenia. [Oryginalny artykuł na temat TQC](https://arxiv.org/pdf/2005.04269.pdf).

3. **R2D2 (Recurrent Experience Replay in Distributed Reinforcement Learning):**
R2D2 łączy rekurencyjne przetwarzanie danych z rozproszonym uczeniem i techniką powtarzania doświadczeń. Dodatkowo algorytm wprowadza różne strategie stabilizacji i optymalizacji. R2D2 efektywnie radzi sobie z trudnymi problemami wymagającymi zarówno krótko-, jak i długoterminowej analizy danych, wykorzystując m.in. LSTM i jego pochodne. Algorytm polega na batchowaniu wybranego epizodu (selekcjonowanego przez PER) i sekwencyjnym przetwarzaniu go przez model. Aby zwiększyć stabilność uczenia, batche częściowo się pokrywają (stopień pokrycia jest hiperparametrem). [Oryginalny artykuł na temat R2D2](https://dx.doi.org/10.1109/tasc.2022.3158634).

Te trzy techniki znacząco przyczyniły się do poprawy wydajności naszego modelu w środowisku Trackmania, umożliwiając skuteczniejsze i bardziej stabilne uczenie się na podstawie doświadczeń w różnorodnych scenariuszach gry.