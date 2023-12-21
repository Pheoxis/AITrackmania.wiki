## Historia
W roku 2021, w erze dynamicznego postępu technologicznego, świat gier komputerowych doświadczył niezwykłych przełomów w dziedzinie sztucznej inteligencji (AI). W tym wyjątkowym okresie, pewna fascynująca sztuczna inteligencja o imieniu ``Sophy``  podbiła serca graczy i ekspertów, zdobywając niekwestionowany szczyt osiągnięć. Jej triumf polegał na przewyższeniu umiejętności najlepszych ludzkich graczy w popularnej grze wyścigowej ``Gran Turismo Sport''. Wydarzenie to okazało się nie tylko powiewem zmiany w kontekście gier, ale również zapowiedzią rewolucji w dziedzinie sztucznej inteligencji.


Nieco inaczej, ale równie ekscytująco, rozwijała się sytuacja w innym ulubionym tytule miłośników gier wyścigowych – Trackmania. To we francuskich kręgach deweloperskich narodziła się koncepcja tworzenia systemów opartych na sztucznej inteligencji, które miałyby konkurować z graczami. Zespół francuskich programistów podjął się tego wyzwania, wykorzystując różnorodne techniki[3]. Efektem tego było stworzenie kilku zaawansowanych modeli AI dla Trackmanii. Przypieczętowaniem ich osiągnięć było zaprezentowanie modelu o nazwie TMAI w jednym z programów telewizyjnych. TMAI osiągnęło zdumiewający czas przejazdu na testowym torze, plasując się jednak nieco poniżej rekordu ludzkiego gracza. To świadczy o zdolnościach technologicznych AI, ale też o pewnych granicach, które nadal stawiają przed nią ludzcy rywale.

Poprzez dokładną analizę różnic między Sophy, AI triumfującą w grze ``Gran Turismo Sport``, a TMAI, triumfującą w Trackmanii, badacze dążą do zgłębienia tajemnic, które skrywają mechanizmy decydujące o sukcesie tych dwóch systemów. Analiza ta, wykraczając poza granice pojedynczych gier, może rzucić światło na ogólną skuteczność różnych technik uczenia maszynowego i algorytmów uczenia ze wzmocnieniem.

Kluczowym aspektem tego badania jest analiza algorytmów wykorzystanych do nauki modelu jak i w jaki sposób jeszcze można go ulepszyć, aby osiągać jeszcze lepsze wyniki. Poprzez to dążenie do doskonalenia systemów AI, badanie to może mieć znaczący wpływ na przyszłość technologii gier, a także przyczynić się do ogólnego postępu w dziedzinie sztucznej inteligencji.

Analizując prace, oraz kod przodowników w danym zakresie zauważyliśmy miejsce do usprawnień oraz poprawy modelu, aby uczył się szybciej, dokładniej oraz aby pobił wynik. Nasz model urozmaiciliśmy o TQC, oraz zamieniliśmy algorytmy takie jak GRU wykorzystywane przez Laurenca na LSTM co wytłumaczymy w dalszej części dokumentu.

## Uruchomienie projektu
Aby uruchomić projekt należy utworzyć 3 konfiguracje projektu w którym to ustawiamy ścieżkę skryptu itp. jak w każdym innym pythonowskim projekcie. Jednak najważniejsza rzecz na którą trzeba zwrócić uwagę to to aby zezwolić na równe odpalanie tych skryptów oraz jako parametr ustawić, --server, --trainer oraz --worker. 

![image](https://github.com/Pheoxis/AITrackmania/assets/114611894/dd8351c4-d5be-4bcc-b098-ae0712ab6bfc)

W takiej też kolejności należy włączyć skrypty. Server nawiązuje połączenie z Trackmanią dzięki pluginom, oraz Trainerem i Workerem. Trainer pobiera dane i uczy się, a Worker na tej podstawie próbuje jechać w zależności jak dobrze wytrenowany jest model, będzie albo poprawie jechać albo uderzać ciągle w ściane i wykonywać różne dziwne ruchy.

## Środowisko
W tej wersji środowiska dostępne są informacje, dane które dostajemy z API i następnie przetwarzamy dzięki sieciom neuronowym, w tym dane te są wykorzystywane w ``R2D2``, ``SAC`` i innych algorytmach do nauki dzięki którym usprawniana jest nauka modelu. Dodatkowo, wersja ta obejmuje prędkość, bieg oraz obroty na minutę (RPM). To rozwiązanie działa na dowolnej trasie, przy użyciu dowolnej (rozważnej) konfiguracji kamery. Ma też on informacje o nagrodach, checkpointach, okrążeniach i nie tylko.
```json5
"ENV": {
    "RTGYM_INTERFACE": "TM20_BEST_MTQC",
    "SEED": 213769,
    "MAP_NAME": "tmrl_test",
    "MIN_NB_STEPS_BEFORE_FAILURE": 105,
    "MAX_NB_STEPS_BEFORE_FAILURE": 260,
    "OSCILLATION_PERIOD": 50,
    "NB_OBS_FORWARD": 500,
    "CRASH_PENALTY": 0.02,
    "CRASH_COOLDOWN": 6,
    "CONSTANT_PENALTY": 0.0008,
    "LAP_REWARD": 0.15,
    "LAP_COOLDOWN": 6,
    "CHECKPOINT_REWARD": 0.04,
    "CHECKPOINT_COOLDOWN": 6,
    "END_OF_TRACK_REWARD": 0.06,
    "WINDOW_WIDTH": 958,
    "WINDOW_HEIGHT": 488,
    "USE_IMAGES": false,
    "IMG_WIDTH": 127,
    "IMG_HEIGHT": 72,
    "IMG_GRAYSCALE": true,
    "SLEEP_TIME_AT_RESET": 1.5,
    "IMG_HIST_LEN": 3,
    "RTGYM_CONFIG": {
      "time_step_duration": 0.05,
      "start_obs_capture": 0.04,
      "time_step_timeout_factor": 1.0,
      "act_buf_len": 2,
      "benchmark": false,
      "wait_on_done": true
    }
```
Warto zaznaczyć, że gracze korzystający z tego środowiska posiadają dostęp do informacji wzrokowych lub dźwiękowych: nie wprowadzamy żadnych "oszustw", które uniemożliwiłyby przeniesienie tej metodyki do prawdziwego świata. Niemniej jednak, jeśli zechcesz "oszukiwać", możesz łatwo zainspirować się naszymi interfejsami rtgym, aby stworzyć własne niestandardowe środowisko do gry w TrackMania.
 
## Szczegóły uczenia

W tmrl wstawiamy taką sztuczną inteligencję (model), która nie ma pojęcia o jeździe ani nawet o tym, co to jest droga. Stawiamy ją na początku trasy. Jej zadaniem jest nauczyć się jak najszybciej przejechać trasę, eksplorując swoje możliwości i otoczenie.

Samochód dostarcza obserwacje, jak na przykład obrazy, do sztucznej sieci neuronowej. Sieć ta musi na podstawie tych obserwacji wygenerować najlepsze możliwe sterowanie. To oznacza, że sztuczna inteligencja musi w jakiś sposób zrozumieć, co się dzieje wokół. Aby to osiągnąć, samochód przez kilka godzin (czasami nawet kilka dni) bada świat, stopniowo ucząc się, jak działać efektywnie. Wszystko to opiera się na metodzie głębokiego uczenia ze wzmocnieniem (RL).

## Soft Actor-Critic

Soft Actor-Critic (SAC) to taki algorytm, który uczy się jak kontrolować coś, na przykład samochód, w sposób ciągły i niepewny.

Robi to za pomocą dwóch różnych "mózgów" komputerowych:

Jeden z nich, nazywany "polityką" (lub po prostu "aktorem"), jest jak mózg, który decyduje, co robić, patrząc na to, co dzieje się wokół. To jak kierowca samochodu.
Drugi to "krytyk", który pomaga polityce nauczyć się jak działać lepiej. To jak nauczyciel, który mówi, czy polityka robi dobre rzeczy czy nie, a polityka się uczy, jak robić lepiej.
Oba te "mózgi" uczą się razem, pomagając sobie nawzajem. Dzięki temu komputer może uczyć się jeździć, obserwując co się dzieje i próbując robić to coraz lepiej.

SAC ma kilka fajnych rzeczy:

* Może zapamiętywać, co się wydarzyło i użyć tych wspomnień do nauki. Jest to ważne, zwłaszcza gdy nie ma zbyt dużo czasu na uczenie się.
* Może dawać sterowanie, które nie jest tylko "włącz/wyłącz", ale bardziej "analogowe", jak np. w grze wideo.
* Stara się robić rzeczy w taki sposób, żeby było możliwie dużo chaosu. To pomaga w badaniu otoczenia i tworzeniu sposobów działania, które są trudniejsze do zepsucia przez niespodziewane rzeczy, takie jak trudne warunki na drodze podczas jazdy samochodem.

## Nagrody

Funkcja nagród przy uczeniu z nadzorem w tym projekcie jest bardzo potrzebna, oraz usprawnia/poprawia naukę modelu. W zależności od działań jakie wykona nasz samochód/model tak zostanie oceniony. Na ocenę, czyli ilość otrzymanej nagrody lub kary wpływa to jakie dzianie wybrał model, im bardziej satysfakcjonujące działanie, np jedzie prosto, rozpędza się, nie uderza w ścianę, tym większa nagroda. Jeśli jednak uderzy w ścianę, źle skręci, czy też pojedzie do tyłu, wtedy otrzymuje kare. Dzięki temu systemowi model chce dostawać jak najwięcej nagród, co doprowadza do poprawy nauki modelu.
![Reward](https://github.com/Pheoxis/AITrackmania/assets/114611894/1c67d6bc-8c1f-4f50-9a76-57e065b9bfd3)

