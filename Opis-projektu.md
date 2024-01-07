Skorzystaliśmy z TMRL, ponieważ jest wrapperem Gymnasium od OpenAI do uczenia ze wzmocnieniem do Trackmani i posiada klasy abstrakcji, które pozwalają na szybką zmianę i rozszerzenie kodu. Projekt posiadał gotowe modele, plugin i algorytmy, na których mogliśmy się wzorować budując ten projekt. Głównie zainteresowały nas dwa modele: jeden posiadający tylko dane numeryczne, gdzie głównym inputem były próbkowane odległości pojazdu od poprzedzających go krawędziach toru a drugi używał kolejki FIFO klatek z gry o wielkości koło 4 (co często jest używane w papierach naukowych o uczeniu ze wzmocnieniem testowanych na grach z Atari). Po wielu próbach okazało się, że replay buffer przechowujący zdjęcia, nawet gdy zdjęcia mają małą rozdzielczość (128x64) za długo się trenuje oraz przez różnorodny teren w grze modelowi trudno było się uczyć/ za długo to zajmowało. Zamiast zdjęć model otrzymuje kilkanaście próbek w odstępach ~10 jednostek dystansu w środowisku, zawierające informacje o dystansie próbki w osi X i Y krawędzi oraz środku trasy od pojazdu. Model również otrzymuje informację o:
- prędkości
- przyspieszenia
- zrywu (pochodnej przyspieszenia)
- informację o własnym inpucie
- kąt pitch i yaw
![Yaw_Axis_Corrected](https://github.com/Pheoxis/AITrackmania/assets/30904370/45f8262e-9596-446c-92e4-130da9c8f242)
- współczynnik tarcia przednich opon
- obecna przekładnia silnika
- kąt nachylenia przednich kół