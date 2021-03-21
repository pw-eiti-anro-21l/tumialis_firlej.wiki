Zadanie 1 - stworzenie programu sterującym żółwiem.

W folderze zadanie1/zadanie1 znajduje się plik controls.py. Odpowiada on za utworzenie węzła który publikuje wiadomości typu Twist na temat /turtle1/cmd_vel. Wartości wiadomości są zależne od wciśniętego klawisza na klawiaturze.

Treść controls.py

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist
from curtsies import Input


class VelocityPub(Node):

    def __init__(self):
        # creating node with publisher
        super().__init__('velocityNode')
        self.publisher_ = self.create_publisher(Twist, '/turtle1/cmd_vel', 10)

        # setting up parameters and variables
        self.declare_parameter('goLeft', 'g')
        self.declare_parameter('goRight', 'j')
        self.declare_parameter('goUp', 'y')
        self.declare_parameter('goDown', 'h')
        self.goLeft = 'g'
        self.goRight = 'j'
        self.goUp = 'y'
        self.goDown = 'h'
        self.exitKey = 'q'

        self.get_logger().info(self.welcome_message())

        timer_period = 0.01  # seconds
        self.timer = self.create_timer(timer_period, self.velocity)
        self.i = 0
        self.running_start = 0  # timestamp when turtle has started a move
        self.running_period = 75  # how many iterations until move is considered finished # 5 * (0.1s + 0.1s) = 1s

        self.msg = Twist()
        self.velocity()

    # startup message
    def welcome_message(self):
        message = "\r\n\nWelcome!\nUse these (default) keys to move the turtle:\n" \
                  "LEFT - |" + self.goLeft + "|    RIGHT - |" + self.goRight \
                  + "|    FORWARD - |" + self.goUp + "|    BACKWARDS - |" + self.goDown + "|\n\n" \
                  "Use the |" + self.exitKey + "| button to exit\n "
        return message

    # assign parameters to variables
    def assign_params(self):
        self.goLeft = self.get_parameter('goLeft').get_parameter_value().string_value
        self.goRight = self.get_parameter('goRight').get_parameter_value().string_value
        self.goUp = self.get_parameter('goUp').get_parameter_value().string_value
        self.goDown = self.get_parameter('goDown').get_parameter_value().string_value

    # method to wait for expected input
    def keypress(self):
        with Input(keynames='curses', sigint_event=False) as input_generator:
            try:
                return input_generator.send(0.01)
            except KeyboardInterrupt:
                print('force quit')
                return self.exitKey

    def velocity(self):

        self.assign_params()

        # waiting for proper input
        key = self.keypress()

        # exiting if exitKey pressed
        if key == self.exitKey:
            exit()

        # angular velocity depending on pressed keys
        if key == self.goLeft:
            self.msg.linear.x = 0.0
            self.msg.angular.z = 1.57
            self.running_start = self.i

        elif key == self.goRight:
            self.msg.linear.x = 0.0
            self.msg.angular.z = -1.57
            self.running_start = self.i

        elif self.running_start + self.running_period < self.i:
            self.msg.angular.z = 0.0

        # linear velocity depending on pressed keys
        if key == self.goUp:
            self.msg.angular.z = 0.0
            self.msg.linear.x = 1.5
            self.running_start = self.i

        elif key == self.goDown:
            self.msg.angular.z = 0.0
            self.msg.linear.x = -1.5
            self.running_start = self.i

        elif self.running_start + self.running_period < self.i:
            self.msg.linear.x = 0.0

        # publishing velocity
        self.publisher_.publish(self.msg)
        self.i += 1

def main():
    rclpy.init()
    velocity_pub = VelocityPub()
    rclpy.spin(velocity_pub)

    # Destroy the node explicitly
    # (optional - otherwise it will be done automatically
    # when the garbage collector destroys the node object)
    velocity_pub.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()

Opis kodu:

Na początku pobieramy biblioteki potrzebne do działania. Biblioteka curtsies służy do pobierania informacji o wciśniętym klawiszu na klawiaturze. geometry_msgs.msg import Twist to pobranie typu wiadomości jaką będzie publikować węzeł.
#
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist
from curtsies import Input

Następnie tworzymy klasę która dziedziczy po Node.
class VelocityPub(Node):

W inicjatorze tworzymy pubishera który będzie publikować wiadomości typu Twist na temat '/turtle1/cmd_vel'. Wartość ostatnia (10) jest ustawieniem queue size. Wartość ta ogranicza liczbę wiadomości w kolejce, jeśli subskrybent nie otrzymuje ich wystarczająco szybko.
    #
    def __init__(self):
        # creating node with publisher
        super().__init__('velocityNode')
        self.publisher_ = self.create_publisher(Twist, '/turtle1/cmd_vel', 10)

Następnie za pomocą metody declare_parameter ustawiamy parametry węzła. W tym przypadku parametrami są klawisze które odpowiadają za sterowanie.
        #
        # setting up parameters and variables
        self.declare_parameter('goLeft', 'g')
        self.declare_parameter('goRight', 'j')
        self.declare_parameter('goUp', 'y')
        self.declare_parameter('goDown', 'h')
        self.goLeft = 'g'
        self.goRight = 'j'
        self.goUp = 'y'
        self.goDown = 'h'
        self.exitKey = 'q'

Ta linijka odpowiada za wyświetlenie wiadomości powitalnej.
        #
        self.get_logger().info(self.welcome_message())

W tym miejscu inicjalizowany jest timer naszego węzła. Co 0.01 sekundy uruchamia on funkcję węzła velocity() która ustawia wartości prędkości żółwia.
        #
        timer_period = 0.01  # seconds
        self.timer = self.create_timer(timer_period, self.velocity)
        self.i = 0
        self.running_start = 0  # timestamp when turtle has started a move
        self.running_period = 75  # how many iterations until move is considered finished # 5 * (0.1s + 0.1s) = 1s

        self.msg = Twist()
        self.velocity()

Funkcja assign_params() ustawia wartości z parametrów na zmienne określające którymi klawiszami sterujemy.
    #
    # assign parameters to variables
    def assign_params(self):
        self.goLeft = self.get_parameter('goLeft').get_parameter_value().string_value
        self.goRight = self.get_parameter('goRight').get_parameter_value().string_value
        self.goUp = self.get_parameter('goUp').get_parameter_value().string_value
        self.goDown = self.get_parameter('goDown').get_parameter_value().string_value

Metoda keypress() zwraca nam wartość wciśniętego klawisza na klawiaturze. 
    #
    def keypress(self):
        with Input(keynames='curses', sigint_event=False) as input_generator:
            try:
                return input_generator.send(0.01)
            except KeyboardInterrupt:
                print('force quit')
                return self.exitKey

Następna fukcja velocity() zmienia treść naszej wiadomości która jest publikowana na temacie. Na początku wywołujemy funkcje assign_params(), a następnie pobieramy wartość wciśniętego klawisza na klawiaturze.
   #
   def velocity(self):

        self.assign_params()

        # waiting for proper input
        key = self.keypress()

Jeżeli jest to klawisz zapisany pod zmienna exitKey czyli klawisz 'q' to zamykamy działanie węzła.
        #
        # exiting if exitKey pressed
        if key == self.exitKey:
            exit()

Jeżeli wcisnęliśmy któryś z klawiszy sterujących wtedy, sprawdzamy jaki klawisz jest wciśnięty, a potem jest zmieniana wartość wiadomości, w zależności od wciśniętego klawisza.
        #
        # angular velocity depending on pressed keys
        if key == self.goLeft:
            self.msg.linear.x = 0.0
            self.msg.angular.z = 1.57
            self.running_start = self.i

        elif key == self.goRight:
            self.msg.linear.x = 0.0
            self.msg.angular.z = -1.57
            self.running_start = self.i

Ten warunek zapewnia nas że nas żółw, po puszczeniu klawisza na klawiaturze, się zatrzyma.
        #
        elif self.running_start + self.running_period < self.i:
            self.msg.angular.z = 0.0

        # linear velocity depending on pressed keys
        if key == self.goUp:
            self.msg.angular.z = 0.0
            self.msg.linear.x = 1.5
            self.running_start = self.i

        elif key == self.goDown:
            self.msg.angular.z = 0.0
            self.msg.linear.x = -1.5
            self.running_start = self.i

        elif self.running_start + self.running_period < self.i:
            self.msg.linear.x = 0.0

Za pomocą metody publish() publikujemy wiadomość na węźle. Po każdym wywołaniu funkcji zwiększamy iterator wywołań o jeden.
        #
        # publishing velocity
        self.publisher_.publish(self.msg)
        self.i += 1

Na koniec tworzymy funkcję main() programu w której inicjalizujemy działanie systemu ros oraz tworzymy wcześniej napisany węzeł i pozwalamy mu pracować.
#
def main():
    rclpy.init()
    velocity_pub = VelocityPub()
    rclpy.spin(velocity_pub)

    # Destroy the node explicitly
    # (optional - otherwise it will be done automatically
    # when the garbage collector destroys the node object)
    velocity_pub.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()