# zadanie 3 #

### Opis węzłów

Naszym zadaniem było stworzenie dwóch węzłów publikujących pozycję końcówki manipulatora na podstawie danych o położeniu poszczególnych stawów subskrybowanych z tematu `/joint_state_publisher` na temat `joint_states`. Oba węzły pobierają parametry stałe manipulatora z pliku `macierzDH.yaml`. 

Pierwszy z nich, `non_kdl_dkin`,  do obliczenia pozycji końcówki rozwiązuje metodą analityczną prostą kinematykę robota, tworząc macierz MPJ, a następnie odczytując z niej ostateczne informacje o położeniu i orientacji. Następnie publikuje rezultat na temat `/pose_stamped_nonkdl` w postaci danych typu `PoseStamped`.

Drugi węzeł `kdl_dkin` do obliczenia pozycji końcówki wykorzystuje PyKDL *** tutaj cos dopisz jak to dziala ***. Następnie analogicznie do pierwszego węzła publikuje rezultat na temat 'pose_stamped_kdl`.

### Pliki launch

1. `rviz_launch.py` uruchamia odpowiednio skonfigurowany wizualizator Rviz
2. `non_kdl_dkin.launch.py` uruchamia węzły: `non_kdl_dkin`, `joint_state_publisher` oraz `robot_state_publisher` 
3. `kdl_dkin_launch.py` uruchamia węzły: `kdl_dkin`, `joint_state_publisher` oraz `robot_state_publisher` 
4. `both_kdl_and_non_kdl.launch` uruchamia wszystkie wymienione wyżej węzły poza wizualizatorem Rviz

Aby porównań działanie węzłów `non_kdl_dkin` oraz `kdl_dkin` należy uruchomić najpierw plik nr 1, a następnie plik nr 4.

### Zmiany w publisherze `/joint_state_publisher`

Węzeł `state_publisher` od teraz wyświetla błąd, gdy robot osiągnie graniczną wartość położenia któregoś stawu. Następnie ustawia wartość zbyt dużego/małego parametru, który "przekracza" dynamikę manipulatora na wartość graniczną, która nie powoduje błędu.

### Efekty pracy

Na poniższym zdjęciu widoczne są dwa układy współrzędnych związane z końcówką manipulatora (typu `PoseStamped`), nachodzące na siebie. Osie grubsze i krótsze to układ wyprodukowany przez węzeł `non_kdl_dkin`. Osie chudsze i dłuższe to układ wyprodukowany przez węzeł `kdl_dkin`.





