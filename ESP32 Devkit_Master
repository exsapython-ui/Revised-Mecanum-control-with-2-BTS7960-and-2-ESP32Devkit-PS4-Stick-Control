#include <Wire.h>
#include <PS4Controller.h>

#define SLAVE_ADDR 0x30
#define MAX_PWM 150   // batas kecepatan 0-255, naikkan setelah tes aman

// Urutan array: 0 = BTS #3, 1 = #4, 2 = #5, 3 = #6
const int LEN_PIN[4]  = {19, 23, 13, 14};
const int RPWM_PIN[4] = {25, 27, 33, 17};
const int LPWM_PIN[4] = {26, 32, 16, 18};

// #3 = depan kiri, #4 = depan kanan, #5 = belakang kiri, #6 = belakang kanan
// Kalau ada roda yang berputar terbalik, ubah 1 menjadi -1
const int ARAH[4] = {1, 1, 1, 1};

struct Data { int32_t enc[4]; float yaw; };

void setMotor(int i, int speed) {
  speed = constrain(speed * ARAH[i], -255, 255);
  if (speed >= 0) {
    ledcWrite(i * 2, speed);
    ledcWrite(i * 2 + 1, 0);
  } else {
    ledcWrite(i * 2, 0);
    ledcWrite(i * 2 + 1, -speed);
  }
}

int deadzone(int v) {
  return abs(v) < 15 ? 0 : v;
}

void bacaSlave() {
  Data d;
  if (Wire.requestFrom((uint8_t)SLAVE_ADDR, (uint8_t)sizeof(Data)) == sizeof(Data)) {
    Wire.readBytes((char*)&d, sizeof(d));
    Serial.printf("Enc: %ld %ld %ld %ld | Yaw: %.1f\n",
                  (long)d.enc[0], (long)d.enc[1], (long)d.enc[2], (long)d.enc[3], d.yaw);
  } else {
    Serial.println("Slave tidak menjawab");
  }
}

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);

  for (int i = 0; i < 4; i++) {
    pinMode(LEN_PIN[i], OUTPUT);
    digitalWrite(LEN_PIN[i], HIGH);
    ledcSetup(i * 2, 20000, 8);
    ledcAttachPin(RPWM_PIN[i], i * 2);
    ledcSetup(i * 2 + 1, 20000, 8);
    ledcAttachPin(LPWM_PIN[i], i * 2 + 1);
    setMotor(i, 0);
  }

  PS4.begin("aa:bb:cc:dd:ee:ff");   // ganti dengan MAC hasil SixaxisPairTool
  Serial.println("Menunggu stick PS4...");
}

void loop() {
  // Stick tidak terhubung -> semua motor berhenti
  if (!PS4.isConnected()) {
    for (int i = 0; i < 4; i++) setMotor(i, 0);
    delay(20);
    return;
  }

  // Stick kiri = maju/mundur + geser, stick kanan X = putar
  float vx = deadzone(PS4.LStickX()) / 128.0;   // geser kanan(+)/kiri(-)
  float vy = deadzone(PS4.LStickY()) / 128.0;   // maju(+)/mundur(-)
  float w  = deadzone(PS4.RStickX()) / 128.0;   // putar kanan(+)/kiri(-)

  // Rumus mecanum
  float m[4] = {
    vy + vx + w,   // #3 depan kiri
    vy - vx - w,   // #4 depan kanan
    vy - vx + w,   // #5 belakang kiri
    vy + vx - w    // #6 belakang kanan
  };

  // Jaga agar tidak lebih dari 100%
  float big = 1.0;
  for (int i = 0; i < 4; i++) if (fabs(m[i]) > big) big = fabs(m[i]);
  for (int i = 0; i < 4; i++) setMotor(i, m[i] / big * MAX_PWM);

  // Baca encoder + IMU dari slave tiap 200 ms
  static unsigned long t = 0;
  if (millis() - t > 200) {
    t = millis();
    bacaSlave();
  }
  delay(10);
}
