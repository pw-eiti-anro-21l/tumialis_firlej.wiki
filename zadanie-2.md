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


## Schemat struktury manipulatora ##
Manipulator jest tworzony na podstawie `pliku manipulator.urdf.xacro.xml` lub `manipulator_fixed.urdf.xacro.xml`. Określają one relacje między trzema członami i bazą. Dane do pliku `.urdf.xacro.xml` pobiera z plików `macierzDH.yaml` i 'parametryURDF.yaml'. Plik manipulator.urdf.xacro.xml wygląda następująco:

<?xml version="1.0" ?>

<robot name="manipulator" xmlns:xacro="http://www.ros.org/wiki/xacro">

    <xacro:property name="macierzDH" value="${load_yaml('macierzDH.yaml')}"/>
    <xacro:property name="params" value="${load_yaml('parametryURDF.yaml')}"/>



    <link name="baza">
            <visual>
                <geometry>
                    <cylinder length="${params['baza']['length']}" radius="${params['baza']['radius']}"/>
                </geometry>
                <origin rpy="0 0 0" xyz="0 0 ${0.5 * params['baza']['length']}"/>
                <material name="gray">
                    <color rgba="0.5 0.5 0.5 1"/>
                </material>
            </visual>
    </link>

    <link name="ramie1">
            <visual>
                <geometry>
                    <box size="${params['ramie1']['x']} ${params['ramie1']['y']} ${params['ramie1']['z']}"/>
                </geometry>
                <origin rpy="0 0 0" xyz="${0.5 * params['ramie1']['x']} 0 ${0.5 * params['ramie1']['z']}"/>
                <material name="gray">
                    <color rgba="0.5 0.5 0.5 1"/>
                </material>
            </visual>
    </link>

    <joint name="baza_do_ramie1" type="fixed">
        <parent link="baza"/>
        <child link="ramie1"/>
        <origin xyz="${macierzDH['ramie1']['a']} ${macierzDH['ramie1']['d'] * sin(macierzDH['ramie1']['alfa']) * (-1)} ${macierzDH['ramie1']['d'] * cos(macierzDH['ramie1']['alfa'])}" rpy="${(macierzDH['ramie1']['alfa'] * pi) / 3.14 } 0 ${(macierzDH['ramie1']['theta'] * pi) / 3.14 }"/>
    </joint>

    <link name="ramie2">
            <visual>
                <geometry>
                    <box size="${params['ramie2']['x']} ${params['ramie2']['y']} ${params['ramie2']['z']}"/>
                </geometry>
                <origin rpy="0 0 0" xyz="${0.5 * params['ramie2']['x']} 0 ${0.5 * params['ramie2']['z']}"/>
                <material name="gray">
                    <color rgba="0.5 0.5 0.5 1"/>
                </material>
            </visual>
    </link>

    <joint name="ramie1_do_ramie2" type="fixed">
        <parent link="ramie1"/>
        <child link="ramie2"/>
        <origin xyz="${macierzDH['ramie2']['a']} ${macierzDH['ramie2']['d'] * sin(macierzDH['ramie2']['alfa']) * (-1)} ${macierzDH['ramie2']['d'] * cos(macierzDH['ramie2']['alfa'])}" rpy="${(macierzDH['ramie2']['alfa'] * pi) / 3.14 } 0 ${(macierzDH['ramie2']['theta'] * pi) / 3.14 }"/>
    </joint>

    <link name="ramie3">
        <visual>
            <geometry>
                    <box size="${params['ramie3']['x']} ${params['ramie3']['y']} ${params['ramie3']['z']}"/>
                </geometry>
                <origin rpy="0 0 0" xyz="${0.5 * params['ramie3']['x']} 0 ${-0.5 * params['ramie3']['z']}"/>
            <material name="gray">
                <color rgba="0.5 0.5 0.5 1"/>
            </material>
        </visual>
    </link>

    <joint name="ramie2_do_ramie3" type="fixed">
        <parent link="ramie2"/>
        <child link="ramie3"/>
        <origin xyz="${macierzDH['ramie3']['a']} ${macierzDH['ramie3']['d'] * sin(macierzDH['ramie3']['alfa']) * (-1)} ${macierzDH['ramie3']['d'] * cos(macierzDH['ramie3']['alfa'])}" rpy="${(macierzDH['ramie3']['alfa'] * pi) / 3.14 } 0 ${(macierzDH['ramie3']['theta'] * pi) / 3.14 }"/>
    </joint>
</robot>

Tworzymy w nim trzy elementy (link baza, link ramie1, link ramie2, link ramie3) oraz połączenia między nimi (joint baza_do_ramie1, joint ramie1_do_ramie2, joint ramie2_do_ramie3). Wymiary elementów są pobierane z pliku 'parametryURDF.yaml'. Relacje miedzy elementami są przeliczane w tym pliku dzięki metodom xacro. Wartości te są przeliczane na podstawie danych z pliku 'macierzDH.yaml' zgodnie z zasadami. Aby zmienić wymiary i relacje między elementami robota, należy zedytować te dwa pliki `.yaml`.

Manipulator, po uruchomieniu plików launch (z wartościami plików `.yaml` takimi jakimi podano w repozytorium) prezentuje się następująco:
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/Manipulator.jpg)
Jak widać posiada cylindryczną bazę, dwa ramiona obrotowe (które w tej pozycji mają pokrywającą się oś x) oraz jedno ramię przesuwne.

## Schemat struktury systemu ##
Plik launch `manipulator_fixed_robot_state.launch.py` uruchamia dwa węzły:
* `robot_state_publisher`, który tworzy wizualizacje robota na podstawie pliku `urdf`
* manipulator_rviz2, czyli uruchamianie rviz'a aby móc obserwować symulację

Relację między nimi przedstawione dzięki `rqt_graph` wyglądają następująco:
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/fixed_robot_graph.jpg)
Jak widać węzeł `robot_state_publisher` subskrybuje `/joint_states` oraz publikuje na temat `/robot_description`. Węzeł rviza subskrybuje temat `/robot_description`, i na podstawie danych z tego tematu tworzy wizualizacje. Na temat `/joint_states` nie napływają żadne nowe dane, zatem robot się nie porusza (_nawet gdyby napływały, stawy robota nie zmienią swojej pozycji, ponieważ są one w tym podejściu zablokowane_).

Plik launch `manipulator_robot_state.launch.py` uruchamia trzy węzły:
* `joint_state_publisher`, który jest tworzony w programie `joint_state_publisher.py` i jest odpowiedzialny za ruch stawami manipulacyjnymi - publikuje na temat `/joint_states`,
* `robot_state_publisher`, który tworzy wizualizacje robota na podstawie pliku `urdf`,
* `manipulator_rviz2`, czyli okno rviz'a do wizualizacji robota.

Relacje między nimi przedstawione dzięki `rqt_graph` wyglądają następująco:
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/manipulated_state_launch_graph.jpg)
Węzeł `joint_state_publisher` publikuje na temat `/joint_states`. Tam podaje wartości położenia stawów ruchomych. Relacje węzłów `robot_state_publisher` i `manipulator_rviz2` są identyczne jak w poprzednim przypadku.

Dane o ruchu i pozycji manipulatora są nadawane przez `joint_state_publisher` oraz `robot_state_publisher` na temat `/tf`, który jest subskrybowany przez węzeł `transform_listener [...]`. Ten węzeł to wątek programu `rviz`, dzięki któremu w oknie wizualizatora widoczne są zmiany położenia/orientacji stawów. Prezentuje to poniższy obrazek:
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zadanie2/rosgraph6.png)


## Działanie programu ##
![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/dzialanie_zadanie2.gif)