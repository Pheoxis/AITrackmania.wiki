Wykorzystaliśmy TrackMania Reinforcement Learning (TMRL) - wrapper Gymnasium od OpenAI do uczenia ze wzmocnieniem w TrackMania. TMRL oferuje zaawansowane klasy abstrakcji, ułatwiające personalizację i skalowanie naszego projektu. Projekt zawierał gotowe modele, pluginy i algorytmy, które posłużyły nam za punkt odniesienia. Skupiliśmy się na dwóch modelach: pierwszym, opartym na danych numerycznych, analizującym odległości pojazdu od krawędzi toru, oraz drugim, wykorzystującym kolejkę FIFO klatek z gry, metodę często stosowaną w badaniach nad uczeniem ze wzmocnieniem. Napotkaliśmy jednak wyzwania związane z replay bufferem przechowującym obrazy, które wydłużały proces uczenia ze względu na zróżnicowany teren gry. W odpowiedzi, zastosowaliśmy podejście polegające na próbkowaniu danych w odstępach około 10 jednostek dystansu, dostarczając modelowi informacji o dystansie próbek w osi X i Y od krawędzi i środka toru względem pojazdu, co znacząco poprawiło proces uczenia. Model otrzymuje również dane o:
- prędkości
- przyspieszeniu
- zrywie (pochodnej przyspieszenia)
- własnym inpucie
- kątach pitch i yaw
- współczynniku tarcia przednich opon
- biegu samochodu 
- kącie nachylenia przednich kół
![Yaw_Axis_Corrected](https://github.com/Pheoxis/AITrackmania/assets/30904370/45f8262e-9596-446c-92e4-130da9c8f242)

By poprawić wydajność modelu dodaliśmy:
- PER (Prioritized Experience Replay), gdzie wagami losowań są znormalizowane sumy nagród z epizodów   
- TQC (Truncated Quantile Critics), gdzie krytycy zwracają rozkład normalny możliwych akcji dla danych obserwacji oraz ~8% (liczba obcinanych próbek jak i liczba próbek są hiperparametrami) najwyższych wykonywanych akcji jest obcinane dla stabilniejszego uczenia
- R2D2 (Recurrent Experience Replay in Distributed Reinforcement Learning), który łączy rekurencyjne przetwarzanie danych, rozproszone uczenie, technikę powtarzania doświadczeń oraz różne strategie stabilizacji i optymalizacji, aby efektywnie radzić sobie z trudnymi problemami wymagającymi zarówno krótko-, jak i długoterminowej analizy danych.