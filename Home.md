## Temat pracy

Jako grupa zdecydowaliśmy się na podjęcie zadania:<br />
🥋 6. Reinforcement Machine Learning (RML), zadanie 1: ``Mrówka na krętej ścieżce``.<br />
Mrówką w naszym przypadku jest samochód a krętą ścieżką tor wyścigowy, a to wszystko zaimplementowane w środowisku ``Trackmania``.<br />

Do wykonania tego zadania wykorzystaliśmy wiele bibliotek, modeli, interfejsów, algorytmów itp. a to wszystko mamy opisane w dalszej części ``Wiki``

## Uruchomienie gry z pluginem
Aby pluginy działały należy zainstalować OpenPlanet, a następnie wgrać 2 pluginy.Podajemy link poniżej:
- [link](https://openplanet.dev/plugin/sac_getdata?fbclid=IwAR3_SYN044uBNKPbwSgpbxckrzmKgfiUHSX7b65nLGIM-ydu_QnB5IFcD6Q) do naszego pluginu
- [link](https://openplanet.dev/plugin/playerstate?fbclid=IwAR0vZW1-BZLGCR6Dm_rZ-5GtUjttsR6rDPyssjm-ofrDWr54rHuKNT4AYEE) do pluginu PlayerState

nasz plugin wygląda tak
```json5
bool send_memory_buffer(Net::Socket@ sock, MemoryBuffer@ buf)
{
	if (!sock.Write(buf))
	{
		// If this fails, the socket might not be open. Something is wrong!
		print("INFO: Disconnected, could not send data.");
		return false;
	}
	return true;
}

void append_float(MemoryBuffer@ buf, float val)
{
	buf.Write(val);
}

void append_bool(MemoryBuffer@ buf, bool val)
{
	if (val)
	{
		buf.Write(1.0f);
	}
	else
	{
		buf.Write(0.0f);

	}
}

void append_int(MemoryBuffer@ buf, int32 val)
{
	buf.Write(float(val));
}

void Main()
{

	float prev_speed = 0;
        float speed = 0;
	float prev_acceleration = 0;
        float acceleration = 0;
	float jerk = 0;
	bool isBraking = false;
	bool isFinished = false;
        int _curCP = 0;
        int _curLap = 0;
	while(true)
	{
		CSceneVehicleVisState@ vehicle = VehicleState::ViewingPlayerState();

		CHmsCamera@ cam = Camera::GetCurrent();

		auto sock_serv = Net::Socket();
		if (!sock_serv.Listen("[127.0.0.1](http://127.0.0.1/?fbclid=IwAR3gQySX6GTcUzAyQDsHNWlle_CvYmR6hTZjmiSQPEvPBGoiye-T0IqM5Fc)", 9000)) {
			print("Could not initiate server socket.");
			return;
		}
		print(Time::Now + ": Waiting for incoming connection...");

		while(!sock_serv.CanRead()){
			yield();
		}
		print("Socket can read");
		auto sock = sock_serv.Accept();

		print(Time::Now + ": Accepted incomming connection.");

		while (!sock.CanWrite()) {
			yield();
		}
		print("Socket can write");
		print(Time::Now + ": Connected!");

		// OpenPlanet can store bytes in a MemoryBuffer:
		MemoryBuffer@ buf = MemoryBuffer(0);

		bool cc = true;
		while(cc)
		{
			CTrackMania@ app = cast<CTrackMania>(GetApp());
			if(app is null)
			{
				yield();
				continue;
			}
			CSmArenaClient@ playground = cast<CSmArenaClient>(app.CurrentPlayground);
			if(playground is null)
			{
				yield();
				continue;
			}
			CSmArena@ arena = cast<CSmArena>(playground.Arena);
			if(arena is null)
			{
				yield();
				continue;
			}
			if(arena.Players.Length <= 0)
			{
				yield();
				continue;
			}

			auto player = arena.Players[0];
			if(player is null)
			{
				yield();
				continue;
			}

			CSmScriptPlayer@ api = cast<CSmScriptPlayer>(player.ScriptAPI);
			if(api is null)
			{
				yield();
				continue;
			}
			if(vehicle is null)
			{
				yield();
				continue;
			}
			auto race_state = playground.GameTerminals[0].UISequence_Current;

			speed = api.Speed;
      		        acceleration = speed - prev_speed;
			jerk = acceleration - prev_acceleration;
      		        prev_speed = speed;
			prev_acceleration = acceleration;
			isBraking = api.InputIsBraking;

            if(race_state == SGamePlaygroundUIConfig::EUISequence::Finish || race_state == SGamePlaygroundUIConfig::EUISequence::EndRound)
			{
				isFinished = true;
			}
			else
			{
				isFinished = false;
			}

			if(PlayerState::GetRaceData().PlayerState == PlayerState::EPlayerState::EPlayerState_Driving) 
			{
				auto info = PlayerState::GetRaceData().dPlayerInfo;
				_curCP = info.NumberOfCheckpointsPassed;
				_curLap = info.CurrentLapNumber;
			} 
			else 
			{
				_curCP = 0;
				_curLap = 0;
			}

			buf.Seek(0, 0);
            		append_float(buf, _curCP);
            		append_float(buf, _curLap);	
			append_float(buf, vehicle.FrontSpeed);
			append_float(buf, api.Position.x); 
			append_float(buf, api.Position.y);
			append_float(buf, api.Position.z);
			append_float(buf, api.InputSteer);
			append_float(buf, api.InputGasPedal);
			append_bool(buf, isBraking);
			append_bool(buf, isFinished);
			append_float(buf, acceleration);
			append_float(buf, jerk);
      			append_float(buf, api.AimYaw);
			append_float(buf, api.AimPitch);
			append_float(buf, vehicle.FLSteerAngle);
			append_float(buf, vehicle.FRSteerAngle);
            		append_float(buf, vehicle.FLSlipCoef); 
			append_float(buf, vehicle.FRSlipCoef);			
			append_float(buf, api.EngineCurGear);

			buf.Seek(0, 0);
			
	    		cc = send_memory_buffer(sock, buf);

			yield();  // this statement stops the script until the next frame
		}
		sock.Close();
		sock_serv.Close();
	}
}
```

Następnie należy wejść w ``CREATE -> EDIT MAP -> LOCAL MAP -> TMRL_TEST -> GREEN FLAG``.
A po tym wciskamy F3 wybieramy plugins i reload naszego pluginu i uruchamiamy projekt z pythona opisany niżej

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