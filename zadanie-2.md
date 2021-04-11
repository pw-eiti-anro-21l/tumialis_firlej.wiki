### zadanie 2 ### 

Naszym zadaniem było zamodelowanie oraz wizualizacja manipulatora w programie `Rviz2` z wykorzystaniem opisu robota za pomocą pliku `urdf`.

Plik `urdf` manipulatora jest tworzony z wykorzystaniem `xacro`. W pliku `macierzDH.yaml` znajdują się parametry początkowe manipulatora, takie jak długość członów i ich przesunięcia kątowe, zgodnie z daną macierzą w notacji _Denavita-Hartenberga_. W pliku `parametryURDF.yaml` opisana jest wizualna struktura manipulatora.


Ogólna struktura manipulatora to:
* Nieruchoma `baza`, będąca członem unoszącym całego robota ponad poziom ziemi;
* Obrotowy człon `ramie1`, połączony z górną częścią 'baza';
* Obrotowy człon `ramie2`, połączony z przeciwnym końcem 'ramie1';
* Przesuwny człon `ramie3`, połączony prostopadle z przeciwnym końcem `ramie2`;


Obydwa pliki `*.yaml` są używane przez `xacro` do utworzenia opisu robota w formacie `urdf`. Pliki `manipulator_fixed.urdf.xacro.xml` oraz `manipulator.urdf.xacro.xml` służą do utworzenia opisu robota kolejno _z zablokowanymi stawami_ oraz _z odblokowanymi stawami_.

Utworzone opisy robotów przekazywane są jako parametr `'robot_description'` przy uruchamianiu węzła `robot_state_publisher`.

Plik `joint_state_publisher.py` zawiera program nadający aktualne położenie stawów robota na temat `joint_states` wiadomości typu `sensor_msgs/JointState`. Położenie trzech ruchomych członów manipulatora opisują odpowiednio zmienne `poz1`, `poz2`, `poz3`. Parametry te można zmieniać poleceniem `ros2 param set`, gdy uruchomiony jest węzeł, powodując w ten sposób stopniową zmianę położenia (lub orientacji) poszczególnych członów robota (_z odblokowanymi stawami_). W kodzie wprowadzone są limity wartości poszczególnych członów:
* `poz1` - przyjmuje wartości typu _double_ w zakresie [-3.14; 3.14]
* `poz2` - przyjmuje wartości typu _double_ w zakresie [-2.6; 2.6]
* `poz3` - przyjmuje wartości typu _double_ w zakresie [-0.5; 0.1]\
Wprowadzenie wartości spoza zakresu spowoduje ustawienie członu robota w odpowiadającej jej wartości granicznej.

## Jak uruchomić program ##

W pierwszym podejściu, gdy stawy robota są _zablokowane_, należy wpisać polecenie:\
`ros2 launch zadanie2 manipulator_fixed_robot_state.launch.py`

Uruchomi się program `Rviz2` oraz węzeł `robot_state_publisher`, co spowoduje wyświetlenie na ekranie wizualizatora modelu manipulatora.


W drugim podejściu, gdy stawy robota są _odblokowane_, należy wpisać polecenia:
1. `ros2 launch zadanie2 manipulator_joint_rviz_launch.py`
2. `ros2 launch zadanie2 manipulator_joint_state.launch.py`

Uruchomią się w sumie trzy węzły:
* węzeł `joint_state_publisher`, nadający na temat `joint_states`
* węzeł `robot_state_publisher`, subskrybujący `joint_states`, publikujący na temat `tf`
* wizualizator `Rviz2`, subskrybujący `tf` i wyświetlający odczytaną pozycję stawów robota

Powyższą relację można zobaczyć za pomocą narzędzia `rqt_graph`:



