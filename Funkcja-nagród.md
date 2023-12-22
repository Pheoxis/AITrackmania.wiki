## Nagrody

Funkcja nagród przy uczeniu z nadzorem w tym projekcie jest bardzo potrzebna, oraz usprawnia/poprawia naukę modelu. W zależności od działań jakie wykona nasz samochód/model tak zostanie oceniony. Na ocenę, czyli ilość otrzymanej nagrody lub kary wpływa to jakie dzianie wybrał model, im bardziej satysfakcjonujące działanie, np jedzie prosto, rozpędza się, nie uderza w ścianę, tym większa nagroda. Jeśli jednak uderzy w ścianę, źle skręci, czy też pojedzie do tyłu, wtedy otrzymuje kare. Dzięki temu systemowi model chce dostawać jak najwięcej nagród, co doprowadza do poprawy nauki modelu.
Tworzenie funkcji nagród dzieli się na trzy etapy:

![Reward (1)](https://github.com/Pheoxis/AITrackmania/assets/114611894/ec251aea-8399-4459-8850-1743225c1d96)

1 etap to nagranie

2 to interpolacja z ułożeniem punktó równomiernie

3 etap to tam później