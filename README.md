# Smart-Waste-Segregation-System-Team-15-
Smart Waste Segregator is an engineering project that automatically separates dry and wet waste using sensors and electronic components. It aims to reduce manual effort, promote recycling, improve cleanliness, and support sustainable waste management for a greener future.

# We use a proper code for it-
#include <Servo.h>

Servo servo1;

const int trigPin = 8;
const int echoPin = 9;
const int potPin = A0;

long duration;
int distance = 0;
int soil = 0;
int fsoil = 0;

int maxDryValue = 10;
int Ultra_Distance = 15;
  void moveFlap(int angle) {
  servo1.attach(7);
  servo1.write(angle);
  delay(700);
  servo1.detach();
}

void setup()

{ 
  Serial.begin(9600);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  //servo1.attach(7);
  //servo1.write(102);

  Serial.println("Soil Sensor  Ultrasonic  Servo");
}

void loop()
{
  distance = 0;
  fsoil = 0;
servo1.attach(7);
  servo1.write(102);
  // Ultrasonic sensor reading
  for (int i = 0; i < 3; i++)
  {
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);

    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);

    digitalWrite(trigPin, LOW);

    duration = pulseIn(echoPin, HIGH, 30000);

    if (duration > 0)
    {
      distance += duration * 0.034 / 2;
    }

    delay(50);
  }

  distance = distance / 3;

  if (distance > 1 && distance < Ultra_Distance)
  {
    delay(1000);
     
    // Moisture sensor reading
    for (int i = 0; i < 3; i++)
    {
      soil = analogRead(potPin);
      soil = constrain(soil, 485, 1023);

      fsoil += map(soil, 485, 1023, 100, 0);

      delay(100);
    }

    fsoil = fsoil / 3;

    Serial.print("Humidity: ");
    Serial.print(fsoil);
    Serial.print("%  Distance: ");
    Serial.print(distance);
    Serial.print(" cm");

    if (fsoil > maxDryValue)
    {
      Serial.println(" ==> WET Waste");

      servo1.write(57);
      delay(2000);
    }
    else
    {
      Serial.println(" ==> DRY Waste");

      servo1.write(147);
      delay(2000);
    }

    servo1.write(102);
   // servo1.detach();
  }
  servo1.detach();

  delay(1000);
}
