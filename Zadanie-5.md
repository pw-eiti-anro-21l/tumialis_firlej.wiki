# zadanie 5 #

### Opis węzłów

Naszym zadaniem było stworzenie węzła `ikin` który będzie rozwiązywał odwrotne zadanie kinematyki.\
W tym celu powstał nowy pakiet `zadanie5` który zawiera dwa węzły. Węzeł `oint` który jest identyczny do węzła z poprzedniego pakietu `zadanie4`. Węzeł ten publikuje na swoim publisherze `pose_stamped_oint` wiadomości typu `PoseStamped`. W nich są przechowywane informacje na temat położenia i orientacji punktu w przestrzeni. Posiada on dwa serwisy. Pierwszy, dzięki któremu możemy ustawić końcówkę według układu współrzędnych. Serwis wywołujemy komedendą:\
`ros2 service call /interpolation_params_oint zadanie4_oint_srv/src/OintControlSrv "{newx: 0.0, newy: 0.0, newz: 0.0, newroll: 0.0, newpitch: 0.0, newyaw: 0.0, time: 5.0, interpolation: spline}"`\
W naszej komendzie musimy podać 8 wartości:
* newx; newy; newz - nowe położenie punktu, które chcemy osiągnąć
* newroll; newpitch; newyaw - nowa orientacja punktu, które chcemy osiągnąć (w tym zadaniu te wartości będą przyjmowały raczej wartość 0)
* time - czas w sekundach w jakim chcemy aby nowe położenia wartości zostały osiągnięte
* interpolation - tutaj należy wpisać jedną z dwóch wartości: "spline" lub "linear". Wpisanie wartości "linear" oznacza że będziemy korzystać z interpolacji liniowej. Wartość "spline" oznacza że korzystamy z interpolacji trapezowej, gdzie prędkości na w chwili początkowej i końcowej są równe 0

Drugi, dzięki któremu możemy kazać naszemu manipulatorowi narysować elipse lub prostkąt o wymiarach `a` na `b`. Serwis wywołujemy komedendą:\
`ros2 service call /interpolation_figure_params_oint zadanie5_oint_figure_srv/srv/OintControlFigureSrv "{newx: 0.5, newy: 0.5, newz: 0.5, a: 0.2, b: 0.4, time: 5.0, figure: rectangle}"`\
W naszej komendzie musimy podać 8 wartości:
* newx; newy; newz - środek naszego prostokąta lub elipsy. Figura będzie rysowana wokół tego punktu
* a, b - wymiary figury gdzie `a` to szerokość a `b` wysokość prostokąta, a dla elipsy `a` to oś wielka (pozioma), a `b` to oś mała (pionowa) 
* time - czas w sekundach w jakim chcemy aby nowe położenia wartości zostały osiągnięte
* figure - tutaj należy wpisać jedną z dwóch wartości: "ellipse" lub "rectangle". Wpisanie wartości "rectangle" oznacza że będziemy rysować prostokąt, a wartość "ellipse" oznacza że będziemy rysować elipse.s
Węzeł `ikin` subskrybuje temat `pose_stamped_oint` publikowany przez wezęł `oint`. Na podstawie trzech wartości współrzędnych punktu oblicza wartości położenia stawów manipulatora. Obliczone wartości położenia stawów są publikowane na temat `joint_states`, który jest subskrybowany przez węzeł `robot_state_publisher`.

### Pliki `launch`

1. `rviz_launch.py` uruchamia odpowiednio skonfigurowany wizualizator Rviz
2. `ikin_launch.py` uruchamia węzły `ikin` oraz `robot_state_publisher`
3. `oint_only.launch.py` uruchamia węzły: `oint` bez wizualizatora 
4. `oint_rviz.launch.py` uruchamia węzeł: `oint` oraz wizualizator Rviz

Aby uruchomić działanie naszego węzła i można było obserwować efekty jego pracy, zaleca się uruchomienie pliku launch `oint_rviz.launch.py` za pomocą komendy:\
`ros2 launch zadanie5 oint_rviz.launch.py`\
Gdyby występowały jakieś problemy z tymi plikami launch, można spróbować uruchomić nasz węzeł `oint` plikiem `oint_only.launch.py` za pomocą komendy:\
`ros2 launch zadanie5 oint_only.launch.py`\
A następnie uruchomić nasz wizualizator za pomocą pliku launch `rviz_launch.py` za pomocą komendy:\
`ros2 launch zadanie5 rviz_launch.py`
Węzeł `ikin` oraz `robot_state_publisher` uruchamiamy za pomocą komendy:\
`ros2 launch zadanie5 ikin_launch.py`\

### Testy

Po uruchomieniu naszych węzłów i uruchomieniu serwisu rysującego elipsę otrzymujemy taki przebieg:
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_5/ellipse.gif)

Następnie uruchamiamy serwis dla rysowania prostokąta. Otrzymujemy taki przebieg:
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_5/prostokat.gif)

Na koniec uruchamiamy serwis gdzie nasz manipulator przesuwa się po prostej, metodą linearyzacji trapezowej. Otrzymujemy taki przebieg:
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_5/linia.gif)

Jak widzimy, nasze przebiegi się pokrywają. Ruch końcówki manipulatora jest identyczny do położenia punktu emitowanego przez węzeł `oint`. Oznacza to że nasze odwrotne zadanie kinematyki przebiega w sposób prawidłowy.

