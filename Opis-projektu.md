Wykorzystaliśmy Trackmania Reinforcement Learning (TMRL) - wrapper Gymnasium od OpenAI do uczenia ze wzmocnieniem w TrackMania. TMRL oferuje zaawansowane klasy abstrakcji, ułatwiające personalizację i skalowanie naszego projektu. Projekt zawierał gotowe modele, pluginy i algorytmy, które posłużyły nam za punkt odniesienia. Skupiliśmy się na dwóch modelach: pierwszym, opartym na danych numerycznych, analizującym odległości pojazdu od krawędzi toru, oraz drugim, wykorzystującym kolejkę FIFO klatek z gry, metodę często stosowaną w badaniach nad uczeniem ze wzmocnieniem. Napotkaliśmy jednak wyzwania związane z replay bufferem przechowującym obrazy, które wydłużały proces uczenia ze względu na zróżnicowany teren gry. W odpowiedzi, zastosowaliśmy podejście polegające na próbkowaniu danych w odstępach około 10 jednostek dystansu, dostarczając modelowi informacji o dystansie próbek w osi X i Y od krawędzi i środka toru względem pojazdu, co znacząco poprawiło proces uczenia. Model otrzymuje również dane o:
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

1. PER (Prioritized Experience Replay): W tej technice zastosowaliśmy losowanie ważone oparte na znormalizowanych sumach nagród z poszczególnych epizodów. Taki system pozwala modelowi skoncentrować się na tych doświadczeniach, które oferują najwięcej wartości edukacyjnej, przyczyniając się do efektywniejszego i szybszego uczenia się.

2. TQC (Truncated Quantile Critics): W tej metodzie, krytycy generują rozkład normalny potencjalnych akcji dla danych obserwacji. Dodatkowo, około 8% (liczba ta, podobnie jak liczba próbek, jest hiperparametrem) akcji z najwyższymi wartościami jest usuwane. Zamiast wykorzystywać średnią arytmetyczną, TQC wykorzystuje średnią Hubera, by jeszcze bardziej ustabilizować uczenie. Taki sposób postępowania ma na celu zapewnienie stabilniejszego uczenia, redukując wpływ wartości odstających, czyli ekstremalnych przypadków.

3. R2D2 (Recurrent Experience Replay in Distributed Reinforcement Learning): To zaawansowane podejście łączy rekurencyjne przetwarzanie danych z rozproszonym uczeniem, wykorzystując technikę powtarzania doświadczeń. Wprowadza również różne strategie stabilizacji i optymalizacji. Celem R2D2 jest efektywne radzenie sobie z złożonymi problemami, które wymagają analizy danych zarówno w krótkim, jak i długim horyzoncie czasowym. Innymi słowy pozwala na efektywne wykorzystywanie LSTMów i jego pochodnych. R2D2 polega na batchowaniu wybranego epizodu (algorytmem PER) i sekwencyjnym "wrzucaniu" go do modelu. By bardziej ustabilizować uczenie batche po części się pokrywają (procent pokrycia się batchy również jest hiperparametrem).

Te trzy techniki znacznie przyczyniły się do poprawy wydajności naszego modelu w środowisku Trackmania, umożliwiając mu skuteczniejsze i bardziej stabilne uczenie się z doświadczeń w różnych scenariuszach gry.