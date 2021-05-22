# zadanie 5 #

### Opis węzłów

Naszym zadaniem było stworzenie węzła `ikin` który będzie rozwiązywał odwrotne zadanie kinematyki.W tym celu powstał nowy pakiet `zadanie5` który zawiera dwa węzły. Węzeł `oint` który jest identyczny do węzła z poprzedniego pakietu `zadanie4`. Posiada on serwis który wywołujemy komedendą:\n
`ros2 service call /interpolation_params_oint zadanie4_oint_srv/src/OintControlSrv "{newx: 0.0, newy: 0.0, newz: 0.0, newroll: 0.0, newpitch: 0.0, newyaw: 0.0, time: 5.0, interpolation: spline}"`\
W naszej komendzie musimy podać 8 wartości:
* newx; newy; newz - nowe położenie punktu, które chcemy osiągnąć
* newroll; newpitch; newyaw - nowa orientacja punktu, któąe chcemy osiągnąć
* time - czas w sekundach w jakim chcemy aby nowe położenia wartości zostały osiągnięte
* interpolation - tutaj należy wpisać jedną z dwóch wartości: "spline" lub "linear". Wpisanie wartości "linear" oznacza że będziemy korzystać z interpolacji liniowej. Wartość "spline" oznacza że korzystamy z interpolacji trapezowej, gdzie prędkości na w chwili początkowej i końcowej są równe 0
