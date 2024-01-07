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

Aby zwiększyć wydajność naszego modelu, wprowadziliśmy następujące udoskonalenia:

1. PER (Prioritized Experience Replay): Ta technika stosuje losowanie ważone oparte na znormalizowanych sumach nagród z poszczególnych epizodów. Pozwala to modelowi koncentrować się na najbardziej wartościowych doświadczeniach, przyspieszając i efektywizując proces uczenia.

2. TQC (Truncated Quantile Critics): W TQC krytycy generują rozkład normalny możliwych akcji dla danych obserwacji. W tej metodzie około 8% akcji z najwyższymi wartościami jest odcinanych, co ma na celu zapewnienie stabilniejszego uczenia poprzez redukcję wpływu wartości odstających. Zamiast wykorzystywania standardowej średniej arytmetycznej (jak to jest w przypadku SAC), TQC stosuje średnią Hubera, co jeszcze bardziej stabilizuje proces uczenia.

3. R2D2 (Recurrent Experience Replay in Distributed Reinforcement Learning): R2D2 łączy rekurencyjne przetwarzanie danych z rozproszonym uczeniem i techniką powtarzania doświadczeń. Dodatkowo algorytm wprowadza różne strategie stabilizacji i optymalizacji. R2D2 efektywnie radzi sobie z trudnymi problemami wymagającymi zarówno krótko-, jak i długoterminowej analizy danych, wykorzystując m.in. LSTM i jego pochodne. Algorytm polega na batchowaniu wybranego epizodu (selekcjonowanego przez PER) i sekwencyjnym przetwarzaniu go przez model. Aby zwiększyć stabilność uczenia, batche częściowo się pokrywają (stopień pokrycia jest hiperparametrem).

Te trzy techniki znacząco przyczyniły się do poprawy wydajności naszego modelu w środowisku Trackmania, umożliwiając skuteczniejsze i bardziej stabilne uczenie się na podstawie doświadczeń w różnorodnych scenariuszach gry.