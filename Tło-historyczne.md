## Co to jest Trackmania?
    
Trackmania to seria komputerowych gier wyścigowych, w których kluczowym aspektem jest rywalizacja na nietypowych torach charakteryzujących się złożonym układem, różnorodnością i często surrealistycznymi elementami. Centralną koncepcją tej serii jest kształtowanie umiejętności kierowcy poprzez koncentrację na precyzji, szybkości i zdolności do przewidywania dynamicznych warunków toru. Gracze mają możliwość tworzenia indywidualnych tras wyścigowych, co wprowadza element kreatywności i interakcji społecznościowej.

Znaczącym aspektem Trackmanii jest konkurujący charakter rozgrywki, zarówno w trybie dla pojedynczego gracza, jak i w trybach wieloosobowych. Gracze rywalizują o uzyskanie jak najlepszych czasów przejazdu na wybranych torach, a ich osiągnięcia są udokumentowane na tzw. ``liderboardsach``. Ta koncentracja na umiejętnościach kierowcy, szybkości reakcji i zdolności do efektywnego wykorzystania toru stanowi fundamentalną dynamikę rozgrywki w świecie Trackmanii.

Zespół deweloperów skonstruował strukturę o nazwie tmrl (Trackmania Reinforcement Learning), która umożliwia szkolenie sztucznych inteligencji do autonomicznej jazdy w grze Trackmania. W ramach tej rozprawy, wykorzystujemy model sztucznej inteligencji oparty na technologii lidar, stanowiący nasz punkt odniesienia. W naszy modelu nie wykorzystujemy lidar, co jest spowodowane tym ,że trasy na których uczymy na trasach o różnych wzniesieniach co automatycznie wyklucza dany system .W celu uproszczenia, w dalszej części pracy będziemy używać określenia ``TMAI`` (Trackmania AI) w odniesieniu do tego modelu.
## Tor dla AI
![track-map](https://github.com/Pheoxis/AITrackmania/assets/114611894/56a7bf6d-04b2-4708-8e48-a7c2800a552a)

Francuscy programiści stworzyli specjalnie zaprojektowany tor o nazwie ``tmrl-test``, na którym przeprowadzili serię 10 prób z wykorzystaniem swojego modelu sztucznej inteligencji. Uzyskany średni czas wyniósł 47,176 sekundy. W celu zdobycia bardziej osobistej perspektywy, samodzielnie podjął próbę pokonania tego toru i uzyskał średni czas 38 sekund. Tym samym jawi się przestrzeń dla potencjalnych udoskonaleń.


Niezmiernie interesującym przykładem sztucznej inteligencji zdolnej do samodzielnej jazdy w grze wyścigowej jest również AI o nazwie ``Sophy``, rozwijana przez zespół Sony AI. Przy czym warto zauważyć, że to rozwiązanie zostało zoptymalizowane z myślą o innym tytule wyścigowym, mianowicie ``Gran Turismo Sport`` (GTS).

## Co to jest Tmrl

Struktura o nazwie “tmrl” (Trackmania Reinforcement Learning) stanowi istotny kamień milowy w
dziedzinie sztucznej inteligencji stosowanej w grach
wyścigowych, zwłaszcza w kontekście gry Trackmania. Owa platforma została stworzona przez
grupę programistów, w celu rozwijania i doskonalenia umiejętności autonomicznej jazdy sztucznych inteligencji w tym konkretnej środowisku.

W ramach tego nowatorskiego podejścia, deweloperzy opracowali system, który umożliwia trening i
dostosowywanie algorytmów uczenia maszynowego,
umożliwiających sztucznej inteligencji nauczenie się
skomplikowanych zachowań związanych z jazdą na
różnorodnych trasach w grze Trackmania. Kluczowym celem tmrl jest osiągnięcie wyższych osiągów
AI w obszarze jazdy, co może prowadzić do zwiększenia atrakcyjności rozgrywki dla graczy oraz ot-
warcia nowych możliwości eksploracji w dziedzinie
technologii uczenia maszynowego.

Warto podkreślić, że tmrl stworzyło dogodne
środowisko do testowania różnych strategii uczenia
maszynowego w warunkach symulacji, co pozwala
na ewolucję modeli AI na przestrzeni czasu. Os-
iągnięcie przez grupę deweloperów średniego czasu
47,176 sekundy na torze “tmrl-test” stanowi punkt
odniesienia, który przyczynia się do dalszego
doskonalenia i wnikliwej analizy wyników.

Wszystkie te inicjatywy wchodzą w skład rosnącego
nurtu badawczego, mającego na celu przekroczenie granic osiągalności sztucznej inteligencji w
środowiskach gier wyścigowych, co może wpłynąć na
przyszły rozwój zarówno technologii, jak i samych
produkcji gier komputerowych