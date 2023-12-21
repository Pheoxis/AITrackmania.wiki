## GRU
W swoim modelu uczącym
AI jak poruszać się po torze Laurence wykorzystał
GRU[11], lecz czym ono jest? Jest to mechanizm
bramkowy wykorzystywany w rekurencyjnych sieci-
ach neuronowych. Jest wykorzystywany do mode-
lowania sekwencji danych np. trajektorie w grach. W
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
zostały stworzone w tym samym celu, aby radzić so-
bie z problemem zanikającego gradientu. Lecz różnią
się od siebie w tych segmentach: GR[3]U zawiera
tylko dwie bramki takie jak bramka aktualizacji, oraz
bramkę resetowania. Gdy LSTM[11] zawiera trzy
różne bramki o nazwie bramka zapominania, bramka
wejściowa i bramka wyjściowa Kolejny aspekt to
komórka pamięci, GRU[3] ma tylko jedną komórkę, a
LSTM[11] ma dwie: kórka pamięci oraz stanu ukry-
tego. LSTM[11] oraz GRU[3] również się różni pod
względem bramki zapominania. U GRU[3] bramka
resetowania kontroluje, które informacje powinny
zostać zapomniane, gdy w LSTM[11] bramka za-
pominania reguluje usuwanie informacji z komórki
pamięci. Na tej podstawie można wywnioskować, że
LSTM[11] znacznie lepiej sprawuje się jako model do
Trackmani. nasza sieć pobiera dane z kolorowych
zdjęć, przy czym nasz model korzysta z api do
łaczenia się kodu,modelu z grą, po to aby pobierać
dane. Wykorzytujemy również do tego plugin by
na przykład dowiedzieć się o zderzeniu samochodu
ze ścianą. Plugin ten jest napisany w języku An-
gelScript.