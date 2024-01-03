W czasie rzeczywistym szkolimy algorytmy z wykorzystaniem różnych rodzajów obserwacji. Wykazujemy, że nasze sztuczne inteligencje potrafią wykorzystać bardziej skomplikowane typy obserwacji do nauki złożonych dynamik, co prowadzi do opracowania bardziej inteligentnych strategii:

Nasz projekt wzoruje się na projekcie od SonyAI o nazwie [Sophy](https://www.researchgate.net/publication/358484368_Outracing_champion_Gran_Turismo_drivers_with_deep_reinforcement_learning) o której wspominaliśmy w innej części Wiki, na tej podstawie wykorzystuje asynchroniczne uczenie za pomocą wielu aktorów oraz wykorzystujemy dane wejściowe jak w artykule.

Każdy wykres z wandb z debuga:<br />
Wstępny podgląd wykresów:
![image](https://github.com/Pheoxis/AITrackmania/assets/114611894/6049a0f0-3417-4e3c-9439-d0181cb5660e)

Do W&B logujemy wykresy takie jak:<br />
``losses/loss_actor``: Reprezentuje stratę aktora w danym kroku treningowym. Strata aktora w SAC ma na celu maksymalizację przewidywanej nagrody i entropii polityki. Wysoka strata może wskazywać na to, że polityka aktora jeszcze się nie ustabilizowała.

``losses/loss_critic``: Strata krytyka mierzy, jak dobrze funkcje wartości Q przewidują przewidywaną wartość nagrody. Wysoka strata krytyka może wskazywać na słabe aproksymacje wartości Q.

``lrs/actor_lr`` i ``lrs/critic_lr``: Te logi pokazują aktualne wartości tempa uczenia się (learning rate) dla optymalizatorów aktora i krytyka. Zmiany w tempie uczenia się mogą być wynikiem planowania tempa uczenia lub innych mechanizmów regulacji.

``debug``: Wszystkie logi w tej kategorii dostarczają szczegółowych informacji na temat działania modelu i procesu treningowego. Zawierają one między innymi średnie i odchylenia standardowe dla różnych metryk, takich jak wartości Q, entropia polityki, nagrody, i akcje. Te dane mogą być użyteczne do diagnozowania problemów z treningiem i zrozumienia, jak model reaguje na różne sytuacje w środowisku.

``loss_entropy_coef``: Strata współczynnika entropii, logowana tylko wtedy, gdy learn_entropy_coef jest ustawione na True. Pokazuje, jak bardzo wartość współczynnika entropii (alpha) odbiega od optymalnej wartości, która zrównoważyła by eksplorację i eksploatację.

``entropy_coef``: Wartość współczynnika entropii (alpha). Wysoka wartość współczynnika entropii może wskazywać na większą eksplorację, podczas gdy niska wartość skupia się bardziej na eksploatacji.

Pozostałe wykresy oraz eksperymenty możecie naleźć [tutaj](https://wandb.ai/inzynierkatrackamania/Final%20Tuning?workspace=user-kamilccc2001)