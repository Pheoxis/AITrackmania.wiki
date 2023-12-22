## Nagrody

Funkcja nagród przy uczeniu z nadzorem w tym projekcie jest bardzo potrzebna, oraz usprawnia/poprawia naukę modelu. W zależności od działań jakie wykona nasz samochód/model tak zostanie oceniony. Na ocenę, czyli ilość otrzymanej nagrody lub kary wpływa to jakie dzianie wybrał model, im bardziej satysfakcjonujące działanie, np jedzie prosto, rozpędza się, nie uderza w ścianę, tym większa nagroda. Jeśli jednak uderzy w ścianę, źle skręci, czy też pojedzie do tyłu, wtedy otrzymuje kare. Dzięki temu systemowi model chce dostawać jak najwięcej nagród, co doprowadza do poprawy nauki modelu.
Tworzenie funkcji nagród dzieli się na trzy etapy:

![Reward (1)](https://github.com/Pheoxis/AITrackmania/assets/114611894/ec251aea-8399-4459-8850-1743225c1d96)

1 etap to nagranie

2 to interpolacja z ułożeniem punktó równomiernie

3 etap to tam później

A tu fragment kodu z naszej pracy odpowiadający za nagrody:

```python
def record_reward_dist(path_reward=PATH_REWARD):
    positions = []
    client = TM2020OpenPlanetClient()
    path = path_reward

    is_recording = False
    while True:
        if keyboard.is_pressed('e'):
            logging.info(f"start recording")
            is_recording = True
        if is_recording:
            data = client.retrieve_data(sleep_if_empty=0.01)  # we need many points to build a smooth curve
            terminated = bool(data[9])
            if keyboard.is_pressed('q') or terminated:
                logging.info(f"Computing reward function checkpoints from captured positions...")
                logging.info(f"Initial number of captured positions: {len(positions)}")
                positions = np.array(positions)

                final_positions = [positions[0]]
                dist_between_points = 1.05
                j = 1
                move_by = dist_between_points
                pt1 = final_positions[-1]
                while j < len(positions):
                    pt2 = positions[j]
                    pt, dst = line(pt1, pt2, move_by)
                    if pt is not None:  # a point was created
                        final_positions.append(pt)  # add the point to the list
                        move_by = dist_between_points
                        pt1 = pt
                    else:  # we passed pt2 without creating a new point
                        pt1 = pt2
                        j += 1
                        move_by = dst  # remaining distance

                final_positions = np.array(final_positions)
                upsampled_arr = interp_points_with_cubic_spline(final_positions, data_density=3)
                spaced_points = space_points(upsampled_arr)
                print(f"final_positions: {final_positions}", end="\n\n")
                print(f"upsampled_arr: {upsampled_arr}", end="\n\n")
                print(f"spaced_points: {spaced_points}", end="\n\n")
                logging.info(f"Final number of checkpoints in the reward function: {len(spaced_points)}")

                pickle.dump(spaced_points, open(path, "wb"))
                logging.info(f"All done")
                return
            else:
                positions.append([data[3], data[4], data[5]])
        else:
            time.sleep(0.05)  # waiting for user to press E
```python