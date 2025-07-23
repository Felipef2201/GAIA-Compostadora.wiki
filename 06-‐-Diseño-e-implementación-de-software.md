## Diagrama(s) de flujo

<img width="777" height="442" alt="image" src="https://github.com/user-attachments/assets/b92d0337-0459-45ec-9a76-39faab480756" />

## Pruebas

### Código configuración inicial
#include <BluetoothSerial.h>
#include <DHT.h>

// ---------------------------
// CONFIGURACIÓN DE HARDWARE
// ---------------------------
#define DHTPIN 4
#define DHTTYPE DHT22
#define MQPIN 32
#define RL 10.0
#define R0 10.0  // <- Ajusta este valor tras calibración
#define MOTOR1_IN1 21
#define MOTOR1_IN2 23
#define MOTOR2_IN1 5
#define MOTOR2_IN2 18

DHT dht(DHTPIN, DHTTYPE);
BluetoothSerial SerialBT;

unsigned long tiempoInicio;
bool alerta3h = false, alerta6h = false, alerta12h = false;

###  Código medición de CO2 aproximado

// ---------------------------
// LECTURA DE CO2 ESTIMADO
// ---------------------------
float leerMQ135(float temp, float hum) {
  int adc = analogRead(MQPIN);
  float volt = adc * (3.3 / 4095.0);
  if (volt < 0.1) return -1;

  float RS = (3.3 - volt) * RL / volt;
  float ratio = RS / R0;
  float ppm = 110.47 * pow(ratio, -2.862);

  ppm *= (1 + 0.01 * (temp - 20)) * (1 - 0.01 * (hum - 60));
  return ppm;
}

###  Código funciones motores
// ---------------------------
// FUNCIONES DE MOTORES
// ---------------------------
void motorAdelante(int in1, int in2) {
  digitalWrite(in1, HIGH);
  digitalWrite(in2, LOW);
}

void motorAtras(int in1, int in2) {
  digitalWrite(in1, LOW);
  digitalWrite(in2, HIGH);
}

void detenerMotor(int in1, int in2) {
  digitalWrite(in1, LOW);
  digitalWrite(in2, LOW);
}

###  Código funcionamiento motor 2 en base al CO2 registrado
// ---------------------------
// CONFIGURACIÓN INICIAL
// ---------------------------
void setup() {
  Serial.begin(115200);
  SerialBT.begin("ESP32-Compost");
  dht.begin();
  analogReadResolution(12);

  pinMode(MOTOR1_IN1, OUTPUT);
  pinMode(MOTOR1_IN2, OUTPUT);
  pinMode(MOTOR2_IN1, OUTPUT);
  pinMode(MOTOR2_IN2, OUTPUT);

  detenerMotor(MOTOR1_IN1, MOTOR1_IN2);
  detenerMotor(MOTOR2_IN1, MOTOR2_IN2);

  tiempoInicio = millis();

  Serial.println("✅ Sistema listo. Esperando comandos por Bluetooth...");
}

// ---------------------------
// BUCLE PRINCIPAL
// ---------------------------
void loop() {
  float t = dht.readTemperature();
  float h = dht.readHumidity();
  float ppm = leerMQ135(t, h);

  // Lectura directa del MQ-135 para ver si responde
  int adc = analogRead(MQPIN);
  float volt = adc * (3.3 / 4095.0);
  Serial.printf("ADC: %d | Voltaje A0: %.3f V\n", adc, volt);

  unsigned long tiempoActual = millis();
  unsigned long horas = (tiempoActual - tiempoInicio) / (1000 * 60 * 60);

  // Enviar datos por Bluetooth a App Inventor
  if (!isnan(t) && !isnan(h) && ppm > 0) {
    SerialBT.print(ppm, 0);
    SerialBT.print(",");
    SerialBT.print(h, 1);
    SerialBT.print(",");
    SerialBT.println(t, 1);

    Serial.printf("CO2: %.0f ppm | Temp: %.1f °C | Hum: %.1f %%\n", ppm, t, h);
  } else {
    Serial.println("⚠ Error en la lectura de sensores.");
    SerialBT.println("⚠ Error en sensores.");
  }

  // Activar motor 2 si CO2 elevado
  if (ppm > 100) {
    motorAdelante(MOTOR2_IN1, MOTOR2_IN2);
    SerialBT.println("⚠ CO2 elevado. Motor 2 activado.");
  } else {
    detenerMotor(MOTOR2_IN1, MOTOR2_IN2);
  }

###  Código movimiento motor 1
}
  // Comandos Bluetooth
  if (SerialBT.available()) {
    String comando = SerialBT.readStringUntil('\n');
    comando.trim();
    Serial.println("Comando recibido: " + comando);

    if (comando == "DERECHA") {
      motorAdelante(MOTOR1_IN1, MOTOR1_IN2);
      SerialBT.println("▶ Motor 1 girando derecha");
    } else if (comando == "IZQUIERDA") {
      motorAtras(MOTOR1_IN1, MOTOR1_IN2);
      SerialBT.println("⏪ Motor 1 girando izquierda");
    } else if (comando == "PARAR") {
      detenerMotor(MOTOR1_IN1, MOTOR1_IN2);
      SerialBT.println("⏹ Motor 1 detenido");
    } else {
      SerialBT.println("❓ Comando no reconocido");
    }
  }

  delay(2000);  // Refresca datos cada 2 segundos
}

###  Código alertas temporizadas
  // Alertas temporizadas
  if (!alerta3h && horas >= 3) {
    SerialBT.println("🌡 Cambiar temperatura a 20°C (3h)");
    alerta3h = true;
  }
  if (!alerta6h && horas >= 6) {
    SerialBT.println("🌡 Cambiar temperatura a 70°C (6h)");
    alerta6h = true;
  }
  if (!alerta12h && horas >= 12) {
    SerialBT.println("🌡 Volver a temp. ambiente (12h)");
    alerta12h = true;
  }

## Integración

<img width="779" height="416" alt="image" src="https://github.com/user-attachments/assets/ded345b9-3d27-4e30-a962-e82f0e5069cc" />



## Otros códigos
* Códigos MIT App Inventor
<img width="341" height="107" alt="image" src="https://github.com/user-attachments/assets/38525606-33f6-4a2b-8c3a-6d4c51ea7402" />
<img width="533" height="195" alt="image" src="https://github.com/user-attachments/assets/37e35f48-21b9-47c8-8801-464d11e430e0" />
<img width="823" height="384" alt="image" src="https://github.com/user-attachments/assets/a80ffc1b-2eda-4d29-b3ca-e5a7e917928b" />
<img width="1090" height="460" alt="image" src="https://github.com/user-attachments/assets/472b1166-724c-48a4-a7e2-09b7acc23cc0" />
<img width="1090" height="484" alt="image" src="https://github.com/user-attachments/assets/013654cd-d30b-47d7-b1fc-b37c746f14a5" />
* Código Página Web
<img width="564" height="393" alt="image" src="https://github.com/user-attachments/assets/1affd849-5be0-45e0-9135-668df1fad0e3" />

