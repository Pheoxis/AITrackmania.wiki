## Temat pracy

Jako grupa zdecydowaliśmy się na podjęcie zadania:<br />
🥋 6. Reinforcement Machine Learning (RML), zadanie 1: ``Mrówka na krętej ścieżce``.<br />
Mrówką w naszym przypadku jest samochód a krętą ścieżką tor wyścigowy, a to wszystko zaimplementowane w środowisku ``Trackmania``.<br />

Do wykonania tego zadania wykorzystaliśmy wiele bibliotek, modeli, interfejsów, algorytmów itp. a to wszystko mamy opisane w dalszej części ``Wiki``

## Uruchomienie projektu
Aby uruchomić projekt należy utworzyć 3 konfiguracje projektu w którym to ustawiamy ścieżkę skryptu itp. jak w każdym innym pythonowskim projekcie. Jednak najważniejsza rzecz na którą trzeba zwrócić uwagę to to aby zezwolić na równe odpalanie tych skryptów oraz jako parametr ustawić, --server, --trainer oraz --worker. 

![image](https://github.com/Pheoxis/AITrackmania/assets/114611894/dd8351c4-d5be-4bcc-b098-ae0712ab6bfc)

W takiej też kolejności należy włączyć skrypty. Server nawiązuje połączenie z Trackmanią dzięki pluginom, oraz Trainerem i Workerem. Trainer pobiera dane i uczy się, a Worker na tej podstawie próbuje jechać w zależności jak dobrze wytrenowany jest model, będzie albo poprawie jechać albo uderzać ciągle w ściane i wykonywać różne dziwne ruchy.

## Środowisko
W tej wersji środowiska dostępne są informacje, dane które dostajemy z API i następnie przetwarzamy dzięki sieciom neuronowym, w tym dane te są wykorzystywane w ``R2D2``, ``SAC`` i innych algorytmach do nauki dzięki którym usprawniana jest nauka modelu. Dodatkowo, wersja ta obejmuje prędkość, bieg oraz obroty na minutę (RPM). To rozwiązanie działa na dowolnej trasie, przy użyciu dowolnej (rozważnej) konfiguracji kamery. Ma też on informacje o nagrodach, checkpointach, okrążeniach i nie tylko. W tym dane wejściowe brane są z [pluginu](https://openplanet.dev/plugin/sac_getdata?fbclid=IwAR1Y-MtafPdQ1bQY5XGIC1yhZCbDjTILbHkE-PYaJsY4MxPf8ndfK2ok2Is)
```json5
{"RUN_NAME": " ",
"RESET_TRAINING": false,
"BUFFERS_MAXLEN": 1250000,
"RW_MAX_SAMPLES_PER_EPISODE": 7500,
"CUDA_TRAINING": true,
"CUDA_INFERENCE": true,
"VIRTUAL_GAMEPAD": true,
"DCAC": false,
"LOCALHOST_WORKER": true,
"LOCALHOST_TRAINER": true,
"PUBLIC_IP_SERVER": "0.0.0.0",
"PASSWORD": "",
"TLS": false,
  "TLS_HOSTNAME": "default",
  "TLS_CREDENTIALS_DIRECTORY": "",
  "NB_WORKERS": -1,
  "WANDB_PROJECT": " ",
  "WANDB_ENTITY": " ",
  "WANDB_KEY": " ",
  "WANDB_GRADIENTS": true,
  "WANDB_DEBUG_REWARD": true,
  "PORT": 55555,
  "LOCAL_PORT_SERVER": 55556,
  "LOCAL_PORT_TRAINER": 55557,
  "LOCAL_PORT_WORKER": 55558,
  "BUFFER_SIZE": 5368709120,
  "HEADER_SIZE": 12,
  "SOCKET_TIMEOUT_CONNECT_TRAINER": 300.0,
  "SOCKET_TIMEOUT_ACCEPT_TRAINER": 300.0,
  "SOCKET_TIMEOUT_CONNECT_ROLLOUT": 300.0,
  "SOCKET_TIMEOUT_ACCEPT_ROLLOUT": 300.0,
  "SOCKET_TIMEOUT_COMMUNICATE": 30.0,
  "SELECT_TIMEOUT_OUTBOUND": 30.0,
  "ACK_TIMEOUT_WORKER_TO_SERVER": 300.0,
  "ACK_TIMEOUT_TRAINER_TO_SERVER": 300.0,
  "ACK_TIMEOUT_SERVER_TO_WORKER": 300.0,
  "ACK_TIMEOUT_SERVER_TO_TRAINER": 7200.0,
  "RECV_TIMEOUT_TRAINER_FROM_SERVER": 7200.0,
  "RECV_TIMEOUT_WORKER_FROM_SERVER": 600.0,
  "WAIT_BEFORE_RECONNECTION": 10.0,
  "LOOP_SLEEP_TIME": 1.0,
  "DEBUGGER": {
    "WANDB_DEBUG": true,
    "PROFILE_TRAINER": false,
    "CRC_DEBUG": false,
    "CRC_DEBUG_SAMPLES": 100,
    "PYTORCH_PROFILER": false
  },
  "MODEL": {
    "MAX_EPOCHS": 10000,
    "ROUNDS_PER_EPOCH": 1,
    "TRAINING_STEPS_PER_ROUND": 768,
    "MAX_TRAINING_STEPS_PER_ENVIRONMENT_STEP": 4.0,
    "ENVIRONMENT_STEPS_BEFORE_TRAINING": 4096,
    "UPDATE_MODEL_INTERVAL": 9000,
    "UPDATE_BUFFER_INTERVAL": 4500,
    "SAVE_MODEL_EVERY": 20,
    "MEMORY_SIZE": 500000,
    "BATCH_SIZE": 128,
    "CNN_FILTERS": [16, 32, 32],
    "CNN_OUTPUT_SIZE": 64,
    "RNN_SIZES": [72],
    "RNN_LENS": [1],
    "API_MLP_SIZES": [196, 98],
    "API_LAYERNORM": false,
    "MLP_LAYERNORM": true,
    "NOISY_LINEAR_ACTOR": false,
    "NOISY_LINEAR_CRITIC": false,
    "OUTPUT_DROPOUT": 0.1,
    "RNN_DROPOUT": 0.0,
    "SCHEDULER": {
      "NAME": "COSINEANNEALINGWARMRESTARTS",
      "T_0": 125,
      "T_mult": 2,
      "eta_min": 0.00016,
      "last_epoch": -1
    }
  },
  "ALG": {
    "ALGORITHM": "TQC",
    "LEARN_ENTROPY_COEF": false,
    "LR_ACTOR": 2.5e-4,
    "LR_CRITIC":2.75e-4,
    "LR_ENTROPY":3e-4,
    "ADAM_EPS": 1e-8,
    "GAMMA":0.96,
    "POLYAK":0.995,
    "TARGET_ENTROPY":-0.5,
    "ALPHA":0.01,
    "REDQ_N":10,
    "REDQ_M":2,
    "REDQ_Q_UPDATES_PER_POLICY_UPDATE":20,
    "TOP_QUANTILES_TO_DROP": 3,
    "QUANTILES_NUMBER": 32,
    "R2D2_REWIND": 0.75,
    "N_STEPS": 5,
    "ACTOR_WEIGHT_DECAY": 0.005,
    "CRITIC_WEIGHT_DECAY": 0.005,
    "CLIPPING_WEIGHTS": false,
    "CLIP_WEIGHTS_VALUE": 0.98,
    "NUMBER_OF_POINTS": 15,
    "POINTS_DISTANCE": 3.75,
    "SPEED_BONUS": 0.00504,
    "SPEED_MIN_THRESHOLD": 40
  },
    "ENV": {
    "RTGYM_INTERFACE": "TM20_BEST_MTQC",
    "SEED": 6969,
    "MAP_NAME": "test_2",
    "MIN_NB_ZERO_REW_BEFORE_FAILURE": 40,
    "MAX_NB_ZERO_REW_BEFORE_FAILURE": 60,
    "MIN_NB_STEPS_BEFORE_FAILURE": 150,
    "OSCILLATION_PERIOD": 50,
    "NB_OBS_FORWARD": 500,
    "CRASH_PENALTY": 0.02,
    "CRASH_COOLDOWN": 6,
    "CONSTANT_PENALTY": 0.00005,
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
  }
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

## Autorzy

* ``Kamil Czyżewski``

* ``Kuba Szulc``