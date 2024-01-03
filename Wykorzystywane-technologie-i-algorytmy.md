## GRU
W swoim modelu uczącym
AI jak poruszać się po torze Laurence wykorzystał
GRU[11], lecz czym ono jest? Jest to mechanizm
bramkowy wykorzystywany w rekurencyjnych sieciach neuronowych. Jest wykorzystywany do modelowania sekwencji danych np. trajektorie w grach. W
modelu do gry w Trackmanie jest wykorzystywany do
przewidywania i analizy ruchu gracza na torze oraz
jest przydatny przy podejmowaniu decyzji dotyczących odpowiedniej akcji, lub adaptacji do zmieniaących się warunków.

Istnieje kilka wariantów pełnej jednostki bramkowej,
w których bramkowanie odbywa się przy użyciu
poprzedniego stanu ukrytego i obciążenia w różnych
kombinacjach, oraz uproszczona forma zwana minimalną jednostką bramkową.

Operator ⊙ oznacza iloczyn Hadamarda w następujący sposób.
Pełna jednostka bramkowa:<br />
Początkowo, dla t = 0, wektor wyjściowy to ho = 0.<br />
zt = σ(Wz xt + Uz ht−1 + bz ) (1)<br />
rt = σ(Wr xt + Ur ht−1 + br ) (2)<br />
ˆht = φ(Whxt + Uh(rt ⊙ bt−1) + bh) (3)<br />
ht = (1 − zt) ⊙ ht−1 + zt ⊙ ˆht (4)<br />

## LSTM
W naszym modelu natomiast w porównaniu
z Laurencem wykorzystalismy LSTM[11] zamiast
GRU[11]. LSTM[11] jest to rodzaj rekurencyjnej
sieci neuronowej, został stworzony po to aby radzić
sobie z problemem zanikającego lub eksplodującego
gradientu. Jest przydatny do modelowania sekwencji
danych, w porównaniu do innych sieci rekurencyjnych potrafi dłużej przechowywać informacje. Algorytm wprowadza również mechanizmy bramkujące
jak było to z GRU[11]. W tym przypadku jednak
pozwalają one na kontrolowane przepuszczanie informacji przez sieć, co zależy od tego jak istotne jest
dane zadanie. Elementami LSTM[11] są na przykład:
komórka pamięci, bramka zapominania, bramka wejściowa, bramka wyjściowa. W modelu dla Trackmanii może być wykorzystywane do modelowania
sekwencji ruchów gracza podczas jazdy. Model uczy
się wtedy manewrów, ruchów czy też akcji które
prowadzą do lepszego czasu przejścia i co się powinno
wykonać w zależności od sytuacji na torze. Sukces
modelu LSTM[11] jest zależny od jakości danych
treningowych oraz odpowiedniego dostrojenia hiperparametrów.

LSTM[11] z bramką zapominania Zwarte formy równań dla przejścia w przód przez komórkę LSTM[11]<br />
z bramką zapominania są następujące:<br />
ft = σg (Wf xt + Uf ht−1 + bf ) (5)<br />
it = σg (Wixt + Uiht−1 + bi) (6)<br />
ct = σg (Woxt + Uoht−1 + bo) (7)<br />
 ̃ct = σc(Wcxt + Ucht−1 + bc) (8)<br />
ct = ft ⊙ ct−1 + it ⊙  ̃ct (9)<br />
ht = ot ⊙ σh(ct) (10)<br />

## Różnice między GRU a LSTM
Te dwa rodzaje rekurencyjnych sieci neuronowych,
zostały stworzone w tym samym celu, aby radzić sobie z problemem zanikającego gradientu. Lecz różnią
się od siebie w tych segmentach: GR[3]U zawiera
tylko dwie bramki takie jak bramka aktualizacji, oraz
bramkę resetowania. Gdy LSTM[11] zawiera trzy
różne bramki o nazwie bramka zapominania, bramka
wejściowa i bramka wyjściowa Kolejny aspekt to
komórka pamięci, GRU[3] ma tylko jedną komórkę, a
LSTM[11] ma dwie: kórka pamięci oraz stanu ukrytego. LSTM[11] oraz GRU[3] również się różni pod
względem bramki zapominania. U GRU[3] bramka
resetowania kontroluje, które informacje powinny
zostać zapomniane, gdy w LSTM[11] bramka zapominania reguluje usuwanie informacji z komórki
pamięci. Na tej podstawie można wywnioskować, że
LSTM[11] znacznie lepiej sprawuje się jako model do
Trackmani. nasza sieć pobiera dane z kolorowych
zdjęć, przy czym nasz model korzysta z api do
łaczenia się kodu,modelu z grą, po to aby pobierać
dane. Wykorzytujemy również do tego plugin by
na przykład dowiedzieć się o zderzeniu samochodu
ze ścianą. Plugin ten jest napisany w języku AngelScript.

## Opis Angelscript
Jest to język opersource stworzony w AngelCode
przez Andreasa Jönssona, który jest strikte zorientowany na gry. Jest to połączenie dwóch języków
C++ oraz C. Cechuje się on statycznym typowaniem
oraz obsługą obiektów.programowaniem obiektowym, pojedynczym dziedziczeniem, wielodziedziczeniem z interfejsami. Pozwala na rejestrację i
przeciążanie operatorów. AngelScript[12] można
używać z dowolnym środowiskiem programistycznym
C++. Składnia tego języka ściśle podąża za klasami
w C++, oraz można w tym środowisku wywoływać
funkcje z języka C i C++. AngelScript[12] jest
używany w branży gier wideo, m.in. w takich
produkcjach jak “Amnesia: The Dark Descent”,
“Amy”, “Dustforce”, “Gekkeiju Online”, “King
Arthur’s Gold”, “Legend of the Guardians: The
Owls of Ga’Hoole”, “Overgrowth”.

## Residual connection
Służy do łaczenia wyników jednej wcześniejszej
warstwy konwulucyjnej z wejściem kolejnej warstwy
i są łączone za pomcą prostego dodawania. W kontekście tych połączeń, termin “rezydualne” ma swoje
źródło. Po przewiezieniu głównego skupienia mapy
cech konwolucyjnej do gałęzi pomijanej, warstwy
konwolucyjne w głównej gałęzi pozostają w fazie
uczenia się mapy cech resztkowej, tj. mapy cech
wynikającej z różnicy pomiędzy mapą cech pierwotną
a tą pomijaną, co może być na przykład negatywną
różnicą.

Takie rozwiązanie ma kilka zalet. Po pierwsze, istnieje dowód sugerujący, że warstwy konwolucyjne
są skuteczniejsze w uczeniu się na bazie mapy cech
resztkowej niż bezpośrednio na mapie cech pierwotnej. Po drugie, zachowanie i propagacja dokładnie dostrojonego sygnału przez sieć jest znacznie
prostsza. W przypadku propagacji sygnału wejściowego do bloku rezydualnego w przód do następnego bloku, bez wprowadzania zmian (np. uczenia
funkcji identyczności), można to osiągnąć poprzez
ustawienie wszystkich wag na połączeniach rezydualnych na wartość zero. Dzięki temu bloki rezydualne sprzyjają naturalnie sparsyfikacji (tj. procesowi
wyłaniania rzadkich i istotnych cech).

Istnieją różne metody układania bloków rezydualnych, z których najlepsze wyniki w praktyce osiąga
się stosując układ “pełnej preaktywacji” (ang. “full
pre-activation”), który zakłada, że połączenie rezydualne odbywa się przed funkcją aktywacji

## Batch normalization
Ocena przeprowadzana przez wiele wiodących firm
na całym świecie potwierdziła znaczną poprawę
jakości danych po wprowadzeniu Batch Normalization, co znacząco wpłynęło na efektywność procesu
uczenia sieci neuronowych. Batch Normalization
jest techniką regularyzacji, która normalizuje dane w
batchu treningowym, poprzez transformację każdego
minibatcha w sposób, który zbliża go do rozkładu o
średniej wartości zero i wariancji jeden.

Technika ta wprowadza stabilność do procesu
uczenia, minimalizując problem zanikającego gradientu, który często występuje w głębokich sieciach
neuronowych. Dzięki zastosowaniu Batch Normalization, wartości wejściowe do każdej warstwy sieci są
bardziej stabilne, co umożliwia efektywniejszą propagację gradientów w procesie wstecznej propagacji
błędów, a co za tym idzie, przyspiesza uczenie się
modelu.

Batch Normalization przyczynia się do skrócenia
czasu treningu, co pozwala na uzyskanie lepszych
wyników w krótszym czasie. Ponadto, działa ona
jako rodzaj regularyzacji, pomagając w zapobieganiu
przeuczeniu. Warto dodać, że dzięki Batch Normalization model jest mniej zależny od początkowych
wag (inicjalizacji), co ułatwia trenowanie modeli z
bardziej złożoną architekturą.

W praktyce, Batch Normalization jest szeroko stosowaną techniką w dziedzinie uczenia
maszynowego, szczególnie w sieciach konwolucyjnych
(CNN) i sieciach rekurencyjnych (RNN). Jej
skuteczność w poprawie wydajności modeli i skrócenie czasu treningu sprawia, że jest to nieodłączny
element tworzenia zaawansowanych modeli w
dzisiejszym świecie sztucznej inteligencji. Batch
Normalization zmniejsza wpływ wartości learning
rate’a co ułatwia uczenie, przy czym w naszym przypadku Batch size jest równy 256, zeby ustabilizowac
uczenie

##Entropy rate[5]
Jest to pojęcie pochodzące z teorii informacji i procesów stochastycznych. Służy ona do mierzenia średniej niepewności lub nieprzewidywalności sekwencji
zdarzeń lub symboli. Biorąc również pod uwagę jej
wcześniejszą historię

Wskaźnik entropi[5] w matematyce jest zapisywanty
jako:<br />
H(X) = lim
n→∞
H(X1, X2, . . . , Xn)
/n (11)<br />
H(X) to wskaźnik entropii[5] procesu stochastycznego X.<br />
H(X1, X2, . . . , Xn) to wspólna entropia pierwszych
n symboli w sekwencji. n to liczba symboli w sek-
wencji.

Entropy rate[5] służy również do określenia stopnia
niepewności lub zaskoczenia związanego z każdym
nowym symbolem w sekwencji. Niższy wskaźnik
entropii[5] oznacza, że sekwencja jest bardziej
przewidywalna, podczas gdy wyższy wskaźnik
entropii[5] sugeruje większą losowość i nieprzewidywalność.

## Replay Buffer
Jest ważny komponent w dziedzinie uczenia ze
wzmocnieniem, szczególnie w kontekście algorytmów wykorzystujących głębokie sieci neuronowe, takich jak Deep Q-Networks (DQN). Jest to struktura danych lub pamięć, w której gromadzi się
wcześniejsze doświadczenia agenta zdobyte w trakcie jego interakcji ze środowiskiem.
Główne zalety stosowania replay buffer to:

* Redukcja korelacji danych: W trakcie procesu
uczenia ze wzmocnieniem dane doświadczalne
mogą być silnie skorelowane, co prowadzi do
niestabilności w procesie uczenia się. Bufor
powtórek gromadzi wcześniejsze doświadczenia
i umożliwia losowe próbkowanie danych w trakcie treningu, co zmniejsza wzajemne powiązania
między danymi i przyczynia się do stabilizacji
procesu uczenia się.
* Uczenie offline: Bufor umożliwia przechowywanie danych doświadczalnych nawet po
zakończeniu interakcji agenta ze środowiskiem.
Dzięki temu agent może kontynuować proces uczenia się w trybie offline, co może
przyspieszyć i poprawić skuteczność treningu.
*  Efektywne wykorzystanie danych: Gdy
pozyskanie danych doświadczalnych jest
trudne lub kosztowne, bufor powtórek pozwala
wielokrotnie wykorzystać istniejące dane do
uczenia się. Dzięki temu agent może bardziej
efektywnie wykorzystać dostępne informacje.
Bufor powtórek stanowi istotny składnik zaawansowanych algorytmów uczenia ze wzmoc-
nieniem. Jego zastosowanie wpływa na stabilność procesu uczenia się oraz zdolność agenta do
generalizacji na różne sytuacje w środowisku, co
stanowi kluczowy element w osiąganiu lepszych
wyników w zadaniach opartych na uczeniu ze
wzmocnieniem.

## Dropout[9]

Dropout[9] to technika regularyzacji wykorzysty-
wana w treningu sieci neuronowych w celu zmniejszenia zjawiska przeuczenia. Jest to rodzaj
warstwy, która funkcjonuje podczas procesu treningu
poprzez losowe wyłączanie pewnych jednostek (neuronów) w danej warstwie w każdej iteracji.
Główne korzyści z zastosowania techniki Dropout[9]
obejmują:
* Zapobieganie przeuczeniu:
Dropout[9] działa jako rodzaj stochastycznego
procesu, który losowo wyłącza część neuronów
w każdej iteracji treningowej. Dzięki temu
model jest zmuszony do uczenia się bardziej
ogólnych cech, co ogranicza ryzyko nadmiernego
dopasowania do danych treningowych.
* Poprawa generalizacji:
Dzięki losowemu wyłączaniu neuronów, model
ma tendencję do uczenia się różnych cech w
różnych iteracjach, co zwiększa jego zdolność do
generalizacji na nowe dane.
* Zwiększenie odporności:
Model trenowany z wykorzystaniem Dropout[9]
staje się bardziej odporny na szum w danych,
co jest szczególnie korzystne w przypadku
danych treningowych zawierających zakłócenia
lub błędy.
* Zwiększenie niezależności:
Dropout[9] zwiększa niezależność neuronów w
danej warstwie, co przeciwdziała dominacji
pewnych jednostek nad innymi.
* Wspomaganie równoległego przetwarzania:
Dropout[9] pozwala na równoległe
przetwarzanie różnych podzbiorów danych,
co przyspiesza proces uczenia na wielu procesorach lub kartach graficznych.
Jako skuteczna technika regularyzacji, Dropout[9]
jest szeroko stosowana w dziedzinie uczenia
maszynowego. Jest powszechnie wykorzystywana
w różnych rodzajach sieci neuronowych, w tym w
głębokich sieciach konwolucyjnych (CNN) i sieciach
rekurencyjnych (RNN).

## Regularyzacja
Regularyzacja to technika używana w uczeniu maszynowym i głębokim uczeniu w celu
zapobiegania przeuczeniu (overfitting) modelu. Przeuczenie to sytuacja, w której
model jest zbyt mocno dopasowany do danych
treningowych, co prowadzi do złego generalizowania na nowe, nieznane dane. Regularyzacja pomaga kontrolować złożoność modelu i zmniejsza ryzyko przeuczenia, co prowadzi do lep-
szej zdolności modelu do ogólnego uogólniania
na różne dane.
Istnieje wiele różnych technik regularyzacji, z
których najpopularniejsze to:
* L1 Regularyzacja (Lasso): Ta technika
polega na dodaniu do funkcji kosztu
(funkcji straty) składnika, który jest proporcjonalny do wartości bezwzględnej wag
modelu. L1 regularyzacja może skutkować
rzadkimi wagami, co oznacza, że niektóre
cechy lub parametry będą miały wartości
bliskie zeru.
* L2 Regularyzacja (Ridge): W L2 regularyzacji składnikiem funkcji kosztu jest
suma kwadratów wartości wag modelu. To
skutkuje “rozmieszczeniem” wag modelu,
ale nie eliminuje ich całkowicie. Jest to
często używane jako część reguły regu-
laryzacji.

* Dropout: Jak już opisano wcześniej,
Dropout to technika losowego wyłącza-
nia neuronów w sieci neuronowej pod-
czas treningu. To pomaga w zapobiega-
niu nadmiernemu dostosowaniu modelu do
danych treningowych poprzez losową elim-
inację pewnych cez do i z warstw neu-
ronowych w każdej iteracji.
* Data Augmentation: Regularyzacja może
również polegać na rozszerzaniu danych
treningowych poprzez wprowadzenie
różnych transformacji do danych, takich jak obracanie, przycinanie, zmiana skali, co pomaga w urozmaicaniu zbioru
treningowego i zwiększa zdolność modelu
do generalizacji.
* Early Stopping: To technika polega na
monitorowaniu wyników na zbiorze walidacyjnym podczas treningu i zatrzymywaniu treningu, gdy wyniki na zbiorze walidacyjnym zaczynają się pogarszać. Pomaga to uniknąć nadmiernej dostosowywania modelu do danych treningowych.

Regularyzacja jest ważnym narzędziem w budowie efektywnych i ogólnie działających modeli
w uczeniu maszynowym. Dobrze dostosowana
technika regularyzacji pomaga w kontrolowaniu
przeuczenia i uzyskiwaniu lepszych wyników na
danych testowych.

## Reward function[10]
Ważnym aspektem przy uczeniu modelu do nauki gry w Trackamnie
ważne jest karanie za błędnie wykonany manewr, źle
podjętą decyzje. Za dobrze podjętą decyzje model
zostaje wynagrodzony dzięki czemu wie jak postąpić
w kolejnej sytuacji o podobnym problemie. Najprostrzy i jeden z najskuteczniejszych technik nauki
w którym to informacje zwrotne wynikające z akcji
są wysyłane do agenta. W przypadku Trackmani reward function[10] może zdefiniowana w różny sposób,
zależnie od tego co chcemy osiągnąć. Można je natomiast wykonac na przykład do:
* Ważne jest skalowanie nagród, aby zachować
równowagę pomiędzy różnymi rodzajami za-
chowań i decyzji.Nagrodom można wyznaczyć
różne wartości, aby wskazać, które zachowania
są bardziej lub mniej pożądane.
* Reward function[10] powinno być na tyle prze-
jżyste aby model podczas nauki mógł sam
rozpoznać jakie zachowanie jest pożądane, a
jakie wręcz przeciwnie.
* Reward function[10] przystosowane jest do
eksperymentowania, a nawet jest do zalecane,
aby uzyskać jak najlepsze rezultaty uczenia
Nasz reward function[10] 

## Optimizer Adam:
Algorytm Adam to metoda optymalizacji stochastycznej, która może być używana zamiast klasycznej
procedury spadku gradientu do aktualizacji wag sieci
neuronowej w sposób iteracyjny na podstawie danych
treningowych.

Adam został przedstawiony przez Diederika Kingmę
z OpenAI i Jimmy’ego Ba z Uniwersytetu w Toronto
w ich artykule z 2015 roku na konferencji ICLR, zatytułowanym „Adam: Metoda optymalizacji stochastycznej“. W niniejszym wpisie będę szeroko korzystał
z treści ich artykułu, o ile nie zostanie to inaczej zaznaczone.<br />
Cechy działania algorytmu:

* Jedną z funkcji Adama jest śledzenie średniego
gradientu z przeszłości, co jest pomocne przy
stabilizacji procesu uczenia się. Jednak śledzi
on też średnią kwadratów gradientów.Pomaga
to w dostosowywaniu tempo uczenia się w zależności od wariacji gradientów.
* Adam posiada hiperparametry jak na przykład
współczynnik uczenia się i współczynniki beta1,
beta2, służące do optymalizacji algoytmu.
* Adam ma wbudowaną korekcję obciążenia, co
pomaga w początkowej fazie uczenia się. Pomaga to zapobiec temu, aby tempo uczenia się
było zbyt duże na początku, co może prowadzić
do niestabilności.
* Optimalizer ten działa szybko i dobrze, szybko znajduje minimum funkcji celu w porównaniu do niektórych innych optymizerów. Lecz
wymaga ingerencji w postaci wyznaczenia
odpowiednich hiperparametrów
Jest on najczęściej stosowanym Optimizerem jeśli
chodzi o uczenie maszynowe.

## GELU[6]?
Funkcja aktywacji o nazwie “GELU”[6] (Gaussian
Error Linear Unit) stanowi jedną z opcji funkcji
aktywacji używanych w sieciach neuronowych. Jej
wprowadzenie miało na celu zwiększenie wydajności modeli wykorzystywanych w głębokim uczeniu maszynowym, szczególnie w przypadku sieci
typu Transformer, które znajdują zastosowanie w
zadaniach przetwarzania języka naturalnego i innych
dziedzinach.

Funkcja GELU[6] jest matematycznie zdefiniowana jako: <br />
GELU[6](x) = 0.5x
(
1 + tanh
(√ 2
π
(x + 0.044715x3)((
(12)

GELU[6] to funkcja aktywacji nieliniowa, charakteryzująca się płynnym przejściem między wartościami oraz różniczkowalnością na całym swoim obszarze działania. Funkcja GELU[6] posiada właściwości zbliżone do innych popularnych funkcji aktywacji, takich jak ReLU (Rectified Linear Unit), ale
jest bardziej wyważona i lepiej radzi sobie z problemem zanikających gradientów (ang. vanishing gradients), który może występować w głębokich sieciach
neuronowych.

Warto zaznaczyć, że funkcja GELU[6] nie jest jedyną
dostępną opcją w dziedzinie głębokiego uczenia. Istnieją również inne funkcje aktywacji, takie jak ReLU,
sigmoid czy tanh, które są szeroko stosowane w zależności od konkretnego modelu i zadania. Wybór
funkcji aktywacji może znacząco wpłynąć na zdolność modelu do nauki oraz jego efektywność, dlatego
eksperymentowanie z różnymi funkcjami aktywacji
stanowi często ważny etap procesu projektowania i
uczenia modeli neuronowych.

## Wykorzystanie Bellman Backup w Modelu do Trackmanii.
Bellman backup to kluczowy element w uczeniu
ze wzmocnieniem, zwłaszcza w kontekście algorytmów dynamicznego programowania, takich jak pro-
gramowanie dynamiczne Bellmana. Pomaga on
obliczać wartości stanów w procesach decyzyjnych
Markowa (MDP) i umożliwia agentowi podejmowanie optymalnych decyzji w danym środowisku.
W grze Trackmania, która jest grą wyścigową, można
wykorzystać Bellman backup do uczenia modelu, jak
podejmuje decyzje w grze. Oto, jak to działa w kontekście tej gry:

(a) Definiowanie MDP: Na początek należy
zdefiniować model procesu decyzyjnego
Markowa (MDP) dla gry Trackmania. MDP
obejmuje stany, akcje, funkcję nagrody i prawdopodobieństwo przejścia między stanami po
podjęciu określonych akcji.

(b) Wartość stanów: Bellman backup pomaga w
obliczeniach wartości stanów w MDP. Wartość
stanu to oczekiwana suma nagród, którą można
osiągnąć, rozpoczynając od tego stanu i działając zgodnie z określoną strategią. Bellman
backup pozwala na aktualizację tych wartości
na podstawie informacji o wartościach innych
stanów.

(c) Iteracyjne uczenie się: W algorytmach
uczenia ze wzmocnieniem, takich jak Q-learning
lub algorytm wartości stanowej (Value Iteration), stosuje się iteracyjne procesy aktualizacji wartości stanów za pomocą Bellman backup.
To umożliwia agentowi uczenie się optymalnej
strategii, która prowadzi do maksymalizacji na-
gród w grze.

(d) Decyzje agenta: Po obliczeniach wartości
stanów za pomocą Bellman backup, agent jest
w stanie podejmować lepsze decyzje w grze. Na
podstawie aktualnych wartości stanów i strategii wybiera akcje, które mają największą oczekiwaną nagrodę.
Bellman backup stanowi istotne narzędzie w uczeniu
ze wzmocnieniem i pomaga agentom uczyć się optymalnych strategii w dynamicznych środowiskach, takich jak gry komputerowe, w tym Trackmania. Implementacja może być bardziej zaawansowana i zależy od konkretnego modelu uczenia maszynowego,
który jest używany w grze.

## Noisy Linear.
Noisy jak nazwa wskazuje jest związane z szumem, a
konkretniej jest to technika wprowadzenia szumu do
warstw liniowych lub neuronów. Wprowadza stopień
losowości do modelu. Pomaga to w zmniejszeniu
bodźców które mogą rozpraszać model przed podejmowaniem dobrej decyzji, oraz zmniejksza prawdopodobieństwo overfittingu.<br />
Jak można zastosować Noisy Linear przy do modelu?
* Poziom szumu można dodać do danych które
są przekazywane do modelu które opisują stan
gry. Ten aspekt wpływa właśnie na ułatwienie,a
raczej pomoc w zmniejszeniu bodźców które
mogą rozpraszać model przy podejmowaniu decyzji. Dzięki temu model musi radzić sobie z
niestabilnymi danymi, co może poprawić jego
zdolność do generalizacji.

* Noisy Linear w warstwie można użyć do
wprowadzenia losowości w procesie propagacji
wstecznej i aktualizacji wag modelu. Taki zabieg pomaga modelowi w poprawieniu zdolności
działania w różnych warunkach, dlatego nie dostosowywuje się do danych trenignowych.
* Trzeba zważać na poziom szumu, trzeba dopa-
sowywać go w zależności od procesu jaki się
wykonuje oraz od wartości jakie są przysyłane.

Wprowadzenie noisy linear do modelu w Trackmanii
może pomóc w lepszym dostosowaniu modelu do
różnych tras, warunków i zachowań w grze, co z kolei
może przyczynić się do osiągnięcia lepszych wyników
w rozgrywce
## SAC.
SAC [4] to inaczej mówiąc “Soft
Actor-Critic”. Jest to algorytm wykorzystywany do
modeli przy uczeniu podejmowania decyzji, gdy występuje duży poziom niepewności jak na przykład
w Trackmani, w której to można wykonać wiele
manewrów. Wykorzystywany w akcjach gdzie występuje eksploatacja z eksploracją. Jest to bardzo
ważny element w modelu przy nauce modelu w grze
Trackmania.

Cechy SAC[4]:
* SAC[4] zawiera mechanizmy służące do eksploracji oraz zbieraniu różnych doświadczeń
* Wwykorzystywana jest metoda różnicy czasowej
,do oceny jakości podejmowanych decyzji
* SAC[4] wykorzystuje funkcje która zwraca
rozkład prawdopodobieństwa akcji, co pozwala
uwzględnić niepewność w podejmowaniu decyzji.
* SAC[4] jest zdolny do pracy w przestrzeniach
ciągłych, co oznacza, że może obsługiwać gry,
w których akcje nie są dyskretnymi wyborami.
Wykorzystanie SAC[4] w Trackmanii polegałoby na
zaimplementowaniu i dostosowaniu tego algorytmu
do środowiska gry, uwzględniając specyfikę Trackmanii, takie jak ciągłe przestrzenie działań i dynamiczne trasy wyścigowe. Agent uczony za pomocą SAC[4] mógłby być w stanie lepiej radzić sobie w grze, podejmując bardziej przemyślane decyzje,
zarówno w kwestii kierowania pojazdem, jak i optymalizacji czasu przejazdu na różnych torach. Jednak
zaimplementowanie SAC[4] może być trudne i wymagać zaawansowanej wiedzy w dziedzinie uczenia ze
wzmocnieniem oraz dostosowania do specyfiki gry.

## TQC[8].
Jest to skrót od ``Truncated Quantile Critics``, jest
to technika mająca na celu poprawienie stabilności
uczecnia modelu oraz jest jednym z podejść do
radzenia sobie z problemem nadmiernego estymowania wartości.TQC[8] jest rozwinięciem innej techniki znaną jako ``Deep Deterministic Policy Gradient`` z krytykami opartymi na kwantylach. Jest ona
najczęściej stosowana gdy podczas nauki występują
duże fluktuacje w nagrodach lub trudności z wykorzystaniem algorytmów opartych na wartościach
przy zadaniach. Do rozkładu danych TQC[8] wykorzystuje kwantyle, ponieważ technika ta próbuje os-
iągnąć bardziej stabilne i efektywne uczenie poprze estymację kwantyli rozkładu nagród zamiast estymować oczekiwane wartości.
* Estymacja rozkładu kwantyli: TQC[8] estymuje rozkład kwantyli nagród, które mogą
być uzyskane przez różne akcje w danym
stanie. Kwantyle pozwalają na określenie
różnych poziomów nagród, co jest bardziej zaawansowaną miarą niż oczekiwane wartości.
* Generowanie aktora: TQC[8] ma aktora, który
jest odpowiedzialny za generowanie akcji na
podstawie estymowanego rozkładu kwantyli.
Aktor próbuje wybrać akcje, które mają szansę
na uzyskanie lepszych wyników w dłuższym
okresie.
* Uczenie krytyka: TQC[8] ma krytyków, którzy
oceniają, jak dobrze model radzi sobie z
generowaniem akcji. Krytycy pomagają w
doskonaleniu strategii aktora poprzez ocenę
jakości wybranych akcji.
W kontekście gry Trackmania, TQC[8] można wykorzystać do nauki modelu AI, który podejmuje decyzje dotyczące zachowania samochodu na torze wyścigowym. Poprzez estymację rozkładu kwantyli nagród, model może dokładniej ocenić, które akcje,
takie jak przyspieszanie, hamowanie, skręcanie, są
bardziej opłacalne w danym momencie, nawet jeśli
niekoniecznie dają najwyższe oczekiwane nagrody.
To pozwala na bardziej elastyczne i adaptacyjne zachowanie modelu w trakcie gry, co jest kluczowe w
dynamicznych środowiskach takich jak Trackmania.
Warto zauważyć, że implementacja TQC[4] w
środowisku Trackmania może być skomplikowana,
ale może prowadzić do stworzenia modelu AI, który
osiąga lepsze wyniki i bardziej realistycznie reaguje
na zmieniające się warunki na torze wyścigowym.
TQC[8] i SAC[4] to dwie różne kategorie metryk
i podejść używanych w dziedzinie teorii obliczeń i
uczenia maszynowego do analizy i oceny algorytmów.<br />
Oto podstawowe różnice między nimi:<br />
Cele:

SAC[4]: Głównym celem SAC[4] jest maksymalizacja kumulacyjnej nagrody w procesie uczenia ze
wzmocnieniem. TQC[8]: koncentruje się na estymacji rozkładu kwantyli nagród, aby lepiej zrozumieć
ryzyko i wartość różnych akcji. Stochastyczność:
SAC[4]: wprowadza stochastyczność w akcjach, co
pozwala na generowanie różnych akcji w tym samymstanie. TQC[8]: jest stochastyczny, ale stochastyczność dotyczy estymacji rozkładu kwantyli nagród,
a nie bezpośrednio akcji. Exploracja:<br />
SAC[4]: promuje eksplorację poprzez uwzględnienie
entropii polityki, co zachęca do różnorodności akcji.
TQC[4]: skupia się na estymacji rozkładu kwantyli,
co pomaga w ocenie ryzyka i wartości akcji, ale
niekoniecznie korzysta z entropii polityki. Uczenie
offline:<br />
Zarówno SAC[4], jak i TQC, mogą być stosowane
do uczenia offline, ale implementacja TQC[4] jest
bardziej zaawansowana. Podsumowując, SAC[4]
kładzie nacisk na maksymalizację kumulacyjnej nagrody i eksplorację przez stochastyczność akcji, podczas gdy TQC[4] koncentruje się na bardziej zaawansowanej analizie rozkładu kwantyli nagród w celu
oceny ryzyka i wartości akcji.

## RTGYM?
Jest to skórt od “Real-Time Gym”, jest zazywczaj
używany przy próbie użycia algorytmów dla nauki
pod nadzorem, na przykład w robotyce czy też grach
wideo.

Real-Time Gym (rtgym) to prosty i efektywny framework w czasie rzeczywistym, zbudowany na bazie
Gymnasium. Jest napisany w języku Python.

rtgym umożliwia implementacje procesów decyzyjnych opóźnionych w czasie rzeczywistym w
aplikacjach realnych. Jego celem jest elastyczne
ograniczanie momentów wysyłania akcji i pobierania
obserwacji w sposób transparentny dla użytkownika.
Dostarcza minimalnego interfejsu abstrakcyjnego w
języku Python, który użytkownik po prostu dostosowuje do swojej własnej aplikacji.
Niestandardowe interfejsy muszą dziedziczyć po
klasie RealTimeGymInterface i zaimplementować
wszystkie jej metody abstrakcyjne. Metody nieabstrakcyjne można przesłonić, jeśli jest to konieczne.
Następnie skopiuj domyślny słownik konfiguracji rtgym do swojego kodu i zamień wpis “interface” na
klasę swojego niestandardowego interfejsu. Prawdopodobnie chcesz również zmodyfikować inne wpisy
w tym słowniku, zależnie od swojej aplikacji.


Po zaimplementowaniu niestandardowego interfejsu,
rtgym używa go do utworzenia w pełni rozwiniętego
środowiska Gymnasium, które automatycznie radzi
sobie z ograniczeniami czasowymi. To środowisko
można używać, stosując standardowy schemat Gymnasium, dlatego jest kompatybilne z wieloma zaimplementowanymi algorytmami uczenia ze wzmocnieniem (RL).
## Markovian reward.
Markovian reward[2] w kontekście uczenia
maszynowego w grach opiera się na koncepcji,
gdzie agent (np. sztuczna inteligencja) w grze
otrzymuje nagrody w oparciu o bieżący stan gry i
podejmowane przez niego decyzje. Istotą jest to, że
przyszłe nagrody, jakie agent może otrzymać, zależą
wyłącznie od jego obecnego otoczenia i działań, a
nie od historii poprzednich działań lub stanów.
W kontekście gry w trackamnie (np. wyścigowej),
Markovian reward[2] może być wykorzystywany do
pomocy agentowi w podejmowaniu trafnych decyzji,
takich jak utrzymanie się na torze, dostosowywanie
prędkości, a nawet podejmowanie ryzykownych
manewrów. Wartość Markovian reward[2] jest wskazówką, która pozwala agentowi ocenić, jak dobrze sobie radzi w danej chwili.
Można także dostosowywać te nagrody w celu zachęcania agenta do osiągania konkretnych celów, takich
jak pokonywanie konkretnej trasy lub wyprzedzanie
rywali. W ten sposób agent może doskonalić swoje
umiejętności w grze na podstawie tego, co obserwuje
w bieżących warunkach.

W skrócie, Markovian reward[2] jest narzędziem w
uczeniu maszynowym, które pomaga agentowi w grze
podejmować odpowiednie decyzje na podstawie jego
bieżącego otoczenia i stanu gry, a także pomaga w
ocenie jego wydajności.

## PER 
Użycie pamięci replikacji wiąże się z podejmowaniem decyzji na dwóch poziomach: które doświadczenia przechowywać oraz które doświadczenia odtwarzać. Polega ona na priorytetyzowaniu przechowywanych doświadczeń, gdzie niektóre są wybierane częściej niż inne podczas procesu uczenia.

Zasadniczo, PER przypisuje doświadczeniom w pamięci wagę lub priorytet, oparty na błędzie oszacowania wartości przez model. Gdy agent dokonuje predykcji i ocenia wartość akcji, większe błędy w oszacowaniu są interpretowane jako większe znaczenie danego doświadczenia.
## N-step learning
N-Step Learning to technika używana w uczeniu ze wzmocnieniem, szczególnie w algorytmach wykorzystujących metody uczenia wielokrokowego, takie jak Q-learning czy SARSA.

W uczeniu jednokrokowym (single-step learning), agent aktualizuje swoje oszacowania wartości akcji na podstawie jednego kroku czasowego, czyli informacji z jednego punktu czasu (stanu, akcji, nagrody, nowego stanu). Jednak w uczeniu wielokrokowym, takim jak N-Step Learning, aktualizacja wartości akcji następuje na podstawie sekwencji kolejnych kroków czasowych o długości N.

W praktyce, korzystając z N-Step Learning, aktualizacja wartości funkcji wartości (np. Q-function w Q-learningu) jest oparta na sekwencjach N kolejnych kroków czasowych, które agent przebywa w środowisku. Agent oblicza zdyskontowaną sumę nagród za te N kroków, a następnie aktualizuje swoje oszacowania wartości akcji na podstawie tej zdyskontowanej sumy.

Wykorzystanie N-Step Learning może przyspieszyć uczenie agenta, szczególnie w przypadku zadań, w których długoterminowe zależności między akcjami a nagrodami są istotne. Jednakże, wybór optymalnej długości N zależy od konkretnego problemu i może wymagać eksperymentowania z różnymi wartościami, by znaleźć optymalną.
## R2D2 

## LR scheduler 

LR Scheduler, czyli Scheduler szybkości uczenia (Learning Rate Scheduler), to technika wykorzystywana w uczeniu maszynowym, szczególnie w treningu sieci neuronowych. Jest to mechanizm automatycznego regulowania szybkości uczenia w trakcie treningu modelu.

Szybkość uczenia (learning rate) jest jednym z kluczowych hiperparametrów algorytmu uczenia maszynowego, określającym, jak szybko model aktualizuje swoje wagi na podstawie obserwowanych danych. Optymalna wartość szybkości uczenia może mieć duże znaczenie dla efektywności i skuteczności procesu uczenia modelu.

Scheduler szybkości uczenia pozwala na dynamiczne zmienianie wartości szybkości uczenia w trakcie treningu. Może to być zmiana w zależności od numeru epoki, wyników walidacyjnych, spadku funkcji straty czy innych kryteriów.

Te schedulery pozwalają na bardziej elastyczne dostosowywanie procesu uczenia modelu do różnych warunków i charakterystyk danych. Przykładowo, redukcja szybkości uczenia może pomóc uniknąć przetrenowania (overfitting), podczas gdy dynamiczne zwiększenie wartości może pomóc w wyjściu z lokalnych minimów.

Podsumowując, Scheduler szybkości uczenia to mechanizm, który pozwala regulować szybkość uczenia podczas procesu trenowania modelu, co może prowadzić do lepszego uczenia się i ogólnie lepszych rezultatów.