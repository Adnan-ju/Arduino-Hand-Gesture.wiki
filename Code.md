## Source Code

### Arduino Code

```cpp
const int trigPin1 = 11;
const int echoPin1 = 10;
const int trigPin2 = 6;
const int echoPin2 = 5;

long duration;
int distance1, distance2;
float r;

void find_distance(void) {  
  digitalWrite(trigPin1, LOW); 
  delayMicroseconds(2); 
  digitalWrite(trigPin1, HIGH); 
  delayMicroseconds(10); 
  digitalWrite(trigPin1, LOW); 

  duration = pulseIn(echoPin1, HIGH, 5000); 
  r = 3.4 * duration / 2; 
  distance1 = r / 100.00;

  digitalWrite(trigPin2, LOW); 
  delayMicroseconds(2); 
  digitalWrite(trigPin2, HIGH); 
  delayMicroseconds(10); 
  digitalWrite(trigPin2, LOW); 

  duration = pulseIn(echoPin2, HIGH, 5000); 
  r = 3.4 * duration / 2; 
  distance2 = r / 100.00; 
  delay(100); 
}

void setup() {
  Serial.begin(9600); 
  pinMode(trigPin1, OUTPUT); 
  pinMode(echoPin1, INPUT); 
  pinMode(trigPin2, OUTPUT); 
  pinMode(echoPin2, INPUT); 
  delay(1000); 
}

void loop() {
  find_distance(); 
  if (distance1 <= 45 && distance1 >= 10) { 
    temp = millis(); 
    while (millis() <= (temp + 300)) {
      find_distance();
      if (distance1 <= 45 && distance1 >= 5) {
        temp = distance1;
        int cnt = 10;
        while (distance1 <= 50 && distance1 >= 0) {
          find_distance();
          if (cnt == 0) break;
          if (distance1 == 0) { cnt--; }
          else if ((temp + 3) < distance1) { Serial.println("down"); }
          else if ((temp - 3) > distance1) { Serial.println("up"); }
        }
      }
      else { Serial.println("next"); }
    }
  }
  else if (distance2 <= 45 && distance2 >= 5) {
    temp = millis(); 
    while (millis() <= (temp + 300)) { 
      find_distance(); 
      if (distance1 <= 45 && distance1 >= 5) { 
        Serial.println("change"); 
        l = 1; 
        break;
      }
    }
    if (l == 0) { 
      Serial.println("previous"); 
      while (distance2 <= 45 && distance2 >= 5) {
        find_distance(); 
      }
    }
    l = 0; 
  }
}

### Python Code

```python
import serial
import pyautogui

Arduino_Serial = serial.Serial('com5', 9600)

while 1:
    incoming_data = str(Arduino_Serial.readline())
    print(incoming_data)

    if 'next' in incoming_data:
        pyautogui.hotkey('ctrl', 'pgdn')

    if 'previous' in incoming_data:
        pyautogui.hotkey('ctrl', 'pgup')

    if 'down' in incoming_data:
        pyautogui.scroll(-100)

    if 'up' in incoming_data:
        pyautogui.scroll(100)

    if 'change' in incoming_data:
        pyautogui.keyDown('alt')
        pyautogui.press('tab')
        pyautogui.keyUp('alt')

    incoming_data = ""



