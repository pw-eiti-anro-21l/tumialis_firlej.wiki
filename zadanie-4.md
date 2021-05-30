# zadanie 4 #

### Opis węzłów

Naszym zadaniem było stworzenie węzła `jint` który będzie interpolował trajektorię stawów robota w przestrzeni konfiguracyjnej. Oprócz tego trzeba było stworzyć węzeł `oint` który wygeneruje, poprzez interpolację, pozycje pewnego układu w przestrzeni operacyjnej (Kartezjańskiej) 

Węzeł `jint` posiada service który na podstawie otrzymanych danych przeprowadza interpolacje ruchu, i publikuje za pomocą poblishera, kolejne wartości położenia ruchomych stawów naszego robota. Odstęp między kolejnymi wyznaczonymi wartościami położenia `self.time_period` został przyjęty jako 0.05 sekundy. Maksymalny dopuszczalny błąd położenia został `self.max_error` został określony na poziomie 0.05.\
Węzeł `jint` posiada publishera `joint_states` który publikuje wiadomości typu `JointState`. To w nich znajdują się informacje na temat położenia poszczególnych stawów robota. Jego implementacja jest analogiczna do poprzednich laboratoriów, nie będziemy więc się w tym wiki nad nią dłużej rozpisywać.\
Nasz węzeł posiada również service `interpolation_params`. Wywołujemy go za pomocą komendy:\
`ros2 service call /interpolation_params zadanie4_srv/src/JintControlSrv "{newpoz1: 0.0, newpoz2: 0.0, newpoz3: 0.0, time: 5.0, interpolation: spline}"`\
W naszej komendzie musimy podać 5 wartości:
* newpoz1; newpoz2; newpoz3 - nowe położenie trzech ruchomych ramion manipulatora, które chcemy osiągnąć.
* time - czas w sekundach w jakim chcemy aby nowe położenia wartości zostały osiągnięte.
* interpolation - tutaj należy wpisać jedną z dwóch wartości: "spline" lub "linear". Wpisanie wartości "linear" oznacza że będziemy korzystać z interpolacji liniowej. Wartość "spline" oznacza że korzystamy z interpolacji trapezowej, gdzie prędkości na w chwili początkowej i końcowej są równe 0.

Węzeł `oint` działa zasadniczo tak samo jak węzeł `jint`, z paroma różnicami. Po pierwsze węzeł `oint` publikuje na swoim publisherze `pose_stamped_oint` wiadomości typu `PoseStamped`. W nich są przechowywane informacje na temat położenia i orientacji punktu w przestrzeni. Węzeł posiada analogiczny do poprzedniego węzła service `interpolation_params_oint`. Wywołujemy go za pomocą komendy:\
`ros2 service call /interpolation_params_oint zadanie4_oint_srv/src/OintControlSrv "{newx: 0.0, newy: 0.0, newz: 0.0, newroll: 0.0, newpitch: 0.0, newyaw: 0.0, time: 5.0, interpolation: spline}"`\
W naszej komendzie musimy podać 8 wartości:
* newx; newy; newz - nowe położenie punktu, które chcemy osiągnąć
* newroll; newpitch; newyaw - nowa orientacja punktu, któąe chcemy osiągnąć
* time - czas w sekundach w jakim chcemy aby nowe położenia wartości zostały osiągnięte
* interpolation - tutaj należy wpisać jedną z dwóch wartości: "spline" lub "linear". Wpisanie wartości "linear" oznacza że będziemy korzystać z interpolacji liniowej. Wartość "spline" oznacza że korzystamy z interpolacji trapezowej, gdzie prędkości na w chwili początkowej i końcowej są równe 0

Oba servicy w przypadku gdy przekroczą dopuszczalny uchyb 0.05 powiadomią nas o tym wiadomością:\
`"No success! Interpolation wasn't precise enough with linear/spline method!`\
`Absolute errors: (wartość uchybu)"`

W przypadku prawidłowej interpolacji uzyskamy wiadomość:\
`"Successfully interpolated with linear/spline method!`\
`Absolute errors: (wartość uchybu)"`

### Interpolacja

Nasz węzeł posiada dwie metody do interpolacji - jedna do interpolacji liniowej druga do interpolacji trapezowej.\
Interpolacja liniowa:\
`def interpolate_linear(x0, x1, t0, t1, time_passed):`\
`    return x0 + ((x1 - x0) / (t1 - t0)) * (time_passed - t0)`\
Gdzie:
* x0 - położenie początkowe
* x1 - położenie końcowe
* t0 - czas początkowy (z reguły wynosi on 0)
* t1 - czas końcowy, czyli czas po jakim chcemy aby nasza interpolacja się zakończyła
* time_passed - czas jaki upłynął od wywołania service

Interpolacja trapezowa:\
`def interpolate_spline_cubic(x0, x1, t0, t1, time_passed):`\
    `tx = (time_passed - t0) / (t1 - t0)  # wzor z wiki`\
    `k1 = 0  # pochodna rowna zero v(t0) = 0`\
    `k2 = 0  # pochodna rowna zero v(t1) = 0`\
    `a = k1 * (t1 - t0) - (x1 - x0)`\
    `b = - k2 * (t1 - t0) + (x1 - x0)`\
    `qx = (1 - tx) * x0 + tx * x1 + tx * (1 - tx) * ((1 - tx) * a + tx * b)`\
    `return qx`\
Gdzie:
* x0 - położenie początkowe
* x1 - położenie końcowe
* t0 - czas początkowy (z reguły wynosi on 0)
* t1 - czas końcowy, czyli czas po jakim chcemy aby nasza interpolacja się zakończyła
* time_passed - czas jaki upłynął od wywołania service

Do wywoływania metod służy metoda `interpolate` która oprócz zmiennych wymienionych wcześniej przyjmuje również zmienną która określa metodę interpolacji:\
`def interpolate(x0, x1, t0, t1, time_passed, method):`\
    `if method == "linear":`\
        `return interpolate_linear(x0, x1, t0, t1, time_passed)`\
    `elif method == "spline":`\
        `return interpolate_spline_cubic(x0, x1, t0, t1, time_passed)`\

### Pliki `launch`

1. `rviz_launch.py` uruchamia odpowiednio skonfigurowany wizualizator Rviz
2. `jint_only.launch.py` uruchamia węzły: `jint` oraz `robot_state_publisher` bez wizualizatora 
3. `jint_rviz.launch.py` uruchamia węzeł: `jint`, `robot_state_publisher` oraz wizualizator Rviz
4. `oint_only.launch.py` uruchamia węzły: `oint` bez wizualizatora 
5. `oint_rviz.launch.py` uruchamia węzeł: `oint` oraz wizualizator Rviz

Aby uruchomić działanie naszego węzła i można było obserwować efekty jego pracy, zaleca się uruchomienie pliku launch `jint_rviz.launch.py` za pomocą komendy:\
`ros2 launch zadanie4 jint_rviz.launch.py`\
lub pliku `oint_rviz.launch.py` za pomocą komendy:\
`ros2 launch zadanie4 oint_rviz.launch.py`\
Gdyby występowały jakieś problemy z tymi plikami launch, można spróbować uruchomić nasz węzeł `jint` plikiem `jint_only.launch.py` za pomocą komendy:\
`ros2 launch zadanie4 jint_only.launch.py`\
lub węzeł `oint` plikiem `oint_only.launch.py` za pomocą komendy:\
`ros2 launch zadanie4 oint_only.launch.py`\
A następnie uruchomić nasz wizualizator za pomocą pliku launch `rviz_launch.py` za pomocą komendy:\
`ros2 launch zadanie4 rviz_launch.py`


### Testy i przebiegi
### _Dla węzła jint_

Na poniższym gifie widać jak zmienia się położenie ramion. Ich początkowe położenie to 0.0, 0.0, -0.5. Następnie, za pomocą interpolacji trapezowej, zadano im serwis które zmienił jego położenie na 3.0, 2.0, 0.1. Po chwili tą samą metodą wrócono do położenia początkowego.
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/spline_video.gif)
Na poniższej grafice widać przebiegi położenia ramion w czasie.\
Zmienna `/joint_states/position[0]` dotyczy położenia ramienia 1.\
Zmienna `/joint_states/position[1]` dotyczy położenia ramienia 2.\
Zmienna `/joint_states/position[2]` dotyczy położenia ramienia 3.
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/spline_obraz.png)

Analogiczny test przeprowadzamy dla interpolacji liniowej. Początkowe położenie ramion to 0.0, 0.0, -0.5. Następnie zadano im serwis które zmienił jego położenie na 3.0, 2.0, 0.1. Po chwili tą samą metodą wrócono do położenia początkowego.
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/linear_video.gif)
Na poniższej grafice widać przebiegi położenia ramion w czasie.\
Zmienna `/joint_states/position[0]` dotyczy położenia ramienia 1.\
Zmienna `/joint_states/position[1]` dotyczy położenia ramienia 2.\
Zmienna `/joint_states/position[2]` dotyczy położenia ramienia 3.
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/linear_obraz.png)

### _Dla węzła oint_
Dla węzła `oint` przeprowadzamy analogiczny eksperyment. Tym razem najpierw zmieniamy położenie obiektu z punktu (0,0,0) na punkt (3,2,1) w ciągu 10 sekund, i po chwili z powrotem do punktu (0,0,0) w tym samym czasie. Na poczętek interpolacje przeprowadzamy metodą trapezową. Na poniższej grafice widać przebiegi położenia ramion w czasie.\
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/oint_spline_xyz.png)
To samo robimy dla orientacji. Przechodzimy z początkowej orientacji (0,0,0) do orientacji (PI/2;PI/2;PI/2) w ciągu 10 sekund, i po chwili z powrotem do orientacji (0,0,0) w tym samym czasie.\
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/oint_spline_rpy.png)
Na poniższym gifie widzimy połączone oba wyżej przedstawione przekształcenia.\
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/spline_oint.gif) 

Analogiczny test przeprowadzamy dla interpolacji liniowej. Najpierw przeprowadzimy eksperyment dla położenia przechodzimy z (0,0,0) do (3,2,1) w ciągu 10 sekund, i w tym samym czasie z powrotem do (0,0,0).\
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/oint_linear_xyz.png)
To samo robimy dla orientacji. Przechodzimy z początkowej orientacji (0,0,0) do orientacji (PI/2;PI/2;PI/2) w ciągu 10 sekund, i po chwili z powrotem do orientacji (0,0,0) w tym samym czasie.\
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/oint_linear_rpy.png)
Na poniższym gifie widzimy połączone oba wyżej przedstawione przekształcenia.\
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/linear_oint.gif)

### _Wniosek_
Jak widzimy, jedna i druga metoda jest dokładna. Uzyskany błąd wynosi 0 z dokładnością do 0.05. Przebiegi są inne. Widzimy że interpolacja liniowa ma charakter "ostry", składa się prostej łamanej. Przebieg interpolacji trapezowej ma już charakter łagodny. Nie widzimy tutaj żadnych ostrych załamań. Widzimy to też na naszych gifach. Ruch robota metodą interpolacji liniowej jest "szarpany". Widzimy że rozpoczęcie ruchu jest nagłe a prędkość w czasie ruchu - stała. W przypadku ruchu metodą interpolacji trapezowej widzimy płynne przejście z ruchu do zatrzymania. Ruch nie jest "szarpany" oraz widzimy że prędkość nie jest stała. Widzimy że prędkość zaczyna od zera i powoli rośnie do wartości maksymalnej po czym zaczyna maleć aby osiągnąć wartość zerową.