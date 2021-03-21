Aby uruchomić system który będzie nam wyświetlać żółwika oraz pozwoli nam go sterować, należy mieć na swoim komputerze folder launch i zadanie1 pobrane z tego repozytorium.
Zależy zacząć od budowy pakietu za pomocą komendy colcon build.
<pre><font color="#55FF55"><b>tumialis123@LAPTOP-K8OKT2OK</b></font>:<font color="#5555FF"><b>~/cos</b></font>$ colcon build --packages-select zadanie1
WARNING: Package name &quot;ZAD1&quot; does not follow the naming conventions. It should start with a lower case letter and only contain lower case letters, digits, underscores, and dashes.
Starting &gt;&gt;&gt; zadanie1
Finished &lt;&lt;&lt; zadanie1 [0.47s]          

Summary: 1 package finished [0.59s]
<font color="#55FF55"><b>tumialis123@LAPTOP-K8OKT2OK</b></font>:<font color="#5555FF"><b>~/cos</b></font>$</pre>

Następnie otwieramy nowy terminal i tam uruchamiamy plik install/setup.bash. Następnie przechodzimy do folderu w którym mamy zapisany plik roslaunch który nazywa się velocity_control_launch.py. Będąc w tym folderze uruchomiamy go poleceniem ros2.
<pre><font color="#55FF55"><b>tumialis123@LAPTOP-K8OKT2OK</b></font>:<font color="#5555FF"><b>~/cos</b></font>$ . install/setup.bash
<font color="#55FF55"><b>tumialis123@LAPTOP-K8OKT2OK</b></font>:<font color="#5555FF"><b>~/cos</b></font>$ cd src/tumialis_firlej/launch
<font color="#55FF55"><b>tumialis123@LAPTOP-K8OKT2OK</b></font>:<font color="#5555FF"><b>~/cos/src/tumialis_firlej/launch</b></font>$ ros2 launch velocity_control_launch.py
[INFO] [launch]: All log files can be found below /home/tumialis123/.ros/log/2021-03-21-15-46-59-607583-LAPTOP-K8OKT2OK-24940
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [turtlesim_node-1]: process started with pid [24942]
[INFO] [talker-2]: process started with pid [24944]
[turtlesim_node-1] QStandardPaths: XDG_RUNTIME_DIR not set, defaulting to &apos;/tmp/runtime-tumialis123&apos;
[turtlesim_node-1] [INFO] [1616338019.861209800] [turtlesim]: Starting turtlesim with node name /turtlesim
[turtlesim_node-1] [INFO] [1616338019.889957900] [turtlesim]: Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]
[INFO] [talker-2]: process has finished cleanly [pid 24944]


</pre>
Po uruchomieniu otworzy sie nam nowe okno terminala z uruchomionym węzłem sterującym oraz okno aplikacji turtlesim na którym będzie wyświetlony nasz żółwik. 