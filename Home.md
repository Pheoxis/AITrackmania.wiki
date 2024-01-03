## Temat pracy

Jako grupa zdecydowaliśmy się na podjęcie zadania:<br />
🥋 6. Reinforcement Machine Learning (RML), zadanie 1: ``Mrówka na krętej ścieżce``.<br />
Mrówką w naszym przypadku jest samochód a krętą ścieżką tor wyścigowy, a to wszystko zaimplementowane w środowisku ``Trackmania``.<br />

Do wykonania tego zadania wykorzystaliśmy wiele bibliotek, modeli, interfejsów, algorytmów itp. a to wszystko mamy opisane w dalszej części ``Wiki``

## Uruchomienie projektu
Aby uruchomić projekt należy utworzyć 3 konfiguracje projektu w którym to ustawiamy ścieżkę skryptu itp. jak w każdym innym pythonowskim projekcie. Jednak najważniejsza rzecz na którą trzeba zwrócić uwagę to to aby zezwolić na równe odpalanie tych skryptów oraz jako parametr ustawić, --server, --trainer oraz --worker. 

![image](https://github.com/Pheoxis/AITrackmania/assets/114611894/dd8351c4-d5be-4bcc-b098-ae0712ab6bfc)

W takiej też kolejności należy włączyć skrypty. Server nawiązuje połączenie z Trackmanią dzięki pluginom, oraz Trainerem i Workerem. Trainer pobiera dane i uczy się, a Worker na tej podstawie próbuje jechać w zależności jak dobrze wytrenowany jest model, będzie albo poprawie jechać albo uderzać ciągle w ściane i wykonywać różne dziwne ruchy.
