# zadanie 3 #

### Opis węzłów

Naszym zadaniem było stworzenie dwóch węzłów publikujących pozycję końcówki manipulatora na podstawie danych o położeniu poszczególnych stawów subskrybowanych z tematu `/joint_state_publisher` na temat `/joint_states`. Oba węzły pobierają parametry stałe manipulatora z pliku `macierzDH.yaml`. 

Pierwszy z nich, `non_kdl_dkin`,  aby obliczyć pozycję końcówki manipulatora, rozwiązuje metodą analityczną prostą kinematykę robota, tworząc macierze MPJ dla każdego stawu, a następnie mnożąc je w celu uzyskania macierzy przekształcenia od bazy robota do ostatniego stawu. Potem odczytuje z niej ostateczne informacje o położeniu i orientacji. Konwertuje dane orientacji do odpowiedniego formatu, najpierw za pomocą funkcji `rot_to_euler(...)`, pobierającej informację z macierzy rotacji do formatu _rpy_, a następnie za pomocą funkcji `euler_to_quaternion(...)`, przekształcającej kąty w postaci _rpy_ do formatu kompatybilnego z typem danych `PoseStamped`. Następnie publikuje rezultat na temat `/pose_stamped_nonkdl` w postaci danych typu `PoseStamped`.

Drugi węzeł `kdl_dkin` do obliczenia pozycji końcówki wykorzystuje PyKDL. Biblioteka ta posiada metodę `.JntToCart(jointPositions, finalFrame)` dla obiektów klasy `ChainFkSolverPos_recursive(chain)` która rozwiązuje zadania kinematyki prostej i wyznacza położenie końcówki manipulatora. Obiekt tej klasy do zainicjowania potrzebuje aby mu podać obiekt klasy `Chain()`. Obiekt tej klasy przechowuje segmenty, czyli kolejne stawy robota. Są one zadeklarowane zgodnie z opisem robota według macierzy DH. W danych segmentach mamy zadeklarowane odpowiednie przesunięcia, obrót i rodzaj transformacji stawu. Do parametrów metody należy podać macierz JntArray która przechowuje wartości nowych położeń stawów, oraz obiekt klasy Frame() które jest rozwiązaniem zadania prostego kinematyki. Następnie z naszego rozwiązania pobieramy połozenie punktu oraz rotację w postaci kwaternionu i przekazujemy je na nasz rezultat klasy `PoseStamped`. Następnie, analogicznie do pierwszego węzła, publikuje rezultat na temat `pose_stamped_kdl`.

### Pliki `launch`

1. `rviz_launch.py` uruchamia odpowiednio skonfigurowany wizualizator Rviz
2. `non_kdl_dkin.launch.py` uruchamia węzły: `non_kdl_dkin`, `joint_state_publisher` oraz `robot_state_publisher` 
3. `kdl_dkin_launch.py` uruchamia węzły: `kdl_dkin`, `joint_state_publisher` oraz `robot_state_publisher` 
4. `both_kdl_and_non_kdl.launch` uruchamia wszystkie wymienione wyżej węzły poza wizualizatorem Rviz

Aby porównań działanie węzłów `non_kdl_dkin` oraz `kdl_dkin` należy uruchomić najpierw plik nr 1, a następnie plik nr 4.

### Zmiany w publisherze `/joint_state_publisher`

Węzeł `state_publisher` od teraz wyświetla błąd w logu ROS, gdy robot osiągnie graniczną wartość położenia któregoś stawu. Następnie ustawia wartość zbyt dużego/małego parametru, który "przekracza" dynamikę manipulatora na wartość graniczną, która nie powoduje błędu.

### Konfiguracja Rviz

Konfiguracja wizualizatora Rviz znajduje się w pliku `manipulator.rviz`. Wraz z uruchomieniem pliku `launch` nr 1 jest ona załadowana do programu. Wizualizator jest skonfigurowany tak, by od początku swojego działania czekał na dane publikowane na tematach `/pose_stamped_nonkdl` i `/pose_stamped_kdl`, a także wyświetlał je w rozróżnialny sposób, opisany w następnym punkcie.

### Efekty pracy

Na poniższym zdjęciu widoczne są dwa układy współrzędnych związane z końcówką manipulatora (typu `PoseStamped`), nachodzące na siebie. Osie grubsze i krótsze to układ wyprodukowany przez węzeł `non_kdl_dkin`. Osie chudsze i dłuższe to układ wyprodukowany przez węzeł `kdl_dkin`.

![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/Zrzut%20ekranu%20z%202021-04-24%2017-53-43.png)

Na poniższym gifie widoczne jest działanie obu węzłów. Jak widać, oba węzły produkują praktycznie ten sam układ współrzędnych związany z końcówką robota.

![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/Peek%202021-04-24%2018-14.gif)

Poniżej gif prezentujący zawartość wiadomości `PoseStamped` publikowanej przez węzły `non_kdl_dkin` i `kdl_dkin` w momencie zmiany pozycji końcówki manipulatora. Okno lewe pokazuje dane z tematu `pose_stamped_nonkdl`, okno prawe dane z tematu `pose_stamped_kdl`. Jak widać, dane są niemal identyczne.

![](https://github.com/pw-eiti-anro-21l/tumialis_firlej/blob/main/zdjecia_do_wiki/wiki_1-4/Peek%202021-04-24%2019-11.gif)

_Uwaga: frame'y `odom` i `baza` mają identyczne i pokrywające się nawzajem układy współrzędnych, więc można ich używać naprzemiennie jako układ odniesienia_

