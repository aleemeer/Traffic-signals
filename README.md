# Traffic-signals
import time
from gpiozero import LED

# Assign GPIO pins (BCM numbering)
red_led = LED(22)
yellow_led = LED(27)
green_led = LED(17)

def sequence():
    try:
        while True:
            # Red Phase
            red_led.on()
            time.sleep(10)
            red_led.off()
            
            # Green Phase
            green_led.on()
            time.sleep(8)
            green_led.off()
            
            # Yellow Phase
            yellow_led.on()
            time.sleep(3)
            yellow_led.off()
    except KeyboardInterrupt:
        # Cleanup is automatically handled by gpiozero on exit
        print("Hardware script stopped.")

if __name__ == "__main__":
    sequence()
