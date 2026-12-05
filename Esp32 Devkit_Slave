#include <Wire.h>
#include <Adafruit_BNO055.h>

#define SLAVE_ADDR 0x30

// Urutan array: 0 = motor #3, 1 = #4, 2 = #5, 3 = #6
const int ENC_A[4] = {34, 32, 19, 17};
const int ENC_B[4] = {35, 33, 18, 16};

volatile int32_t hitung[4] = {0, 0, 0, 0};

struct Data { int32_t enc[4]; float yaw; };
Data data;

// BNO055 di jalur I2C kedua (Wire1): SDA = GPIO25, SCL = GPIO26
Adafruit_BNO055 bno(55, 0x28, &Wire1);

void IRAM_ATTR isr0() { hitung[0] += digitalRead(ENC_B[0]) ? 1 : -1; }
void IRAM_ATTR isr1() { hitung[1] += digitalRead(ENC_B[1]) ? 1 : -1; }
void IRAM_ATTR isr2() { hitung[2] += digitalRead(ENC_B[2]) ? 1 : -1; }
void IRAM_ATTR isr3() { hitung[3] += digitalRead(ENC_B[3]) ? 1 : -1; }

// Master minta data -> kirim encoder + yaw
void kirimData() {
  Wire.write((uint8_t*)&data, sizeof(data));
}

void setup() {
  Serial.begin(115200);

  for (int i = 0; i < 4; i++) {
    pinMode(ENC_A[i], INPUT_PULLUP);
    pinMode(ENC_B[i], INPUT_PULLUP);
  }
  attachInterrupt(ENC_A[0], isr0, RISING);
  attachInterrupt(ENC_A[1], isr1, RISING);
  attachInterrupt(ENC_A[2], isr2, RISING);
  attachInterrupt(ENC_A[3], isr3, RISING);

  Wire1.begin(25, 26);
  if (!bno.begin()) {
    Serial.println("BNO055 tidak terdeteksi! Cek kabel SDA/SCL (GPIO25/26)");
  }

  Wire.onRequest(kirimData);
  Wire.begin((uint8_t)SLAVE_ADDR, 21, 22, 100000);
  Serial.println("SLAVE siap");
}

void loop() {
  for (int i = 0; i < 4; i++) data.enc[i] = hitung[i];

  imu::Vector<3> e = bno.getVector(Adafruit_BNO055::VECTOR_EULER);
  data.yaw = e.x();

  delay(20);
}
