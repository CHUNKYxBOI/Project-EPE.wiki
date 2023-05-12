``#define BLYNK_TEMPLATE_ID "TMPL6RFXN-Nzg"``
``#define BLYNK_TEMPLATE_NAME "Quickstart Template"``
``#define BLYNK_AUTH_TOKEN "tHp77O4tAssqdAV09mrd-u9KiJeTpGqy"``
``#define BLYNK_FIRMWARE_VERSION "0.1.0"``
``#include <HardwareSerial.h>``
``HardwareSerial PZEMSerial(2);``
``#include <WiFi.h>``
``#include <BlynkSimpleEsp32.h>``
``#include <TridentTD_LineNotify.h>``
``#include <DHT.h>``
``#include <Adafruit_Sensor.h>``
``#include <ModbusMaster.h>``
``char auth[] = "tHp77O4tAssqdAV09mrd-u9KiJeTpGqy";``
``#define MAX485_DI 16``
``#define MAX485_RO 17``
``//------------- WiFI -------------``
``#define ssid "MO"``
``#define pass "12345678"``
``#define LINE_TOKEN "ZyeUfkcNvMJgxp3wV0qO7dYTG6AQr3S2RgwBfJBEVxT"``
``//------------- Temp -------------``
``#define DHTPIN_1 12``
``#define DHTPIN_2 13``
``#define DHTTYPE_1 DHT11``
``#define DHTTYPE_2 DHT11``
``DHT dht1(DHTPIN_1, DHTTYPE_1);``
``DHT dht2(DHTPIN_2, DHTTYPE_2);``
``//------------- PZEM017 -------------``
``static uint8_t pzemSlaveAddr = 0x01;``
``static uint16_t NewshuntAddr = 0x0003;``
``ModbusMaster node;``
``float PZEMVoltage =0;``
``float PZEMCurrent =0;``
``float PZEMPower =0;``
``float PZEMEnergy=0;``
``unsigned long startMillisPZEM;``
``unsigned long currentMillisPZEM;``
``const unsigned long periodPZEM = 1000;``
``/* 2 - Data submission to Blynk Server */``
``unsigned long startMillisReadData;``
``unsigned long currentMillisReadData;``
``const unsigned long periodReadData = 1000;``
``int ResetEnergy = 0;``
``int a = 1;``
``unsigned long startMillis1;``
``void setup()``

``53``

``{``
``startMillis1 = millis();``
``Serial.begin(115200); Serial.println();``
``dht1.begin();``
``dht2.begin();``
``PZEMSerial.begin(9600, SERIAL_8N2);``
``WiFi.begin(ssid, pass);``
``Serial.printf("WiFi connecting to %s\n", ssid);``
``while (WiFi.status() != WL_CONNECTED) {``
``Serial.print(".");``
``delay(400);``
``}``
``Serial.printf("\nWiFi connected\nIP : ");``
``Blynk.begin(auth, ssid, pass);``
``startMillisPZEM = millis();``
``node.preTransmission(preTransmission);``
``node.postTransmission(postTransmission);``
``node.begin(pzemSlaveAddr,PZEMSerial);``
``delay(1000);``
``startMillisReadData = millis();``
``while (millis() - startMillis1 < 5000) {``
``delay(500);``
``Serial.print(".");``
``}``
``setShunt(pzemSlaveAddr);``
``changeAddress(0xF8, pzemSlaveAddr);``
``//resetEnergy();``
``Serial.println(LINE.getVersion());``
``LINE.setToken(LINE_TOKEN);``
``LINE.notify("เชื่อมต่อ WiFi ส ําเร็จ");``
``LINE.notify("นอ้งกะทิพร้อมรับใชเ้จํา้นํายแลว้ มีอะไรใหน้ อ้งกะทิช่วยไหมคะ ?");``
``}``
``void loop()``
``{``
``Blynk.run();``
``currentMillisPZEM = millis();``
``if (currentMillisPZEM - startMillisPZEM >= periodPZEM)``
``{``
``uint8_t result;``
``result = node.readInputRegisters(0x0000, 6);)``
``if (result == node.ku8MBSuccess)``
``{``
``uint32_t tempdouble = 0x00000000;``
``PZEMVoltage = node.getResponseBuffer(0x0000)/ 100.0;``
``PZEMCurrent = node.getResponseBuffer(0x0001) / 13.00;``

``tempdouble = (node.getResponseBuffer(0x0003) << 16) +``

``node.getResponseBuffer(0x0002);``
``PZEMPower = tempdouble * 1.80;``
``tempdouble = (node.getResponseBuffer(0x0005) << 16) +``

``node.getResponseBuffer(0x0004);``
``PZEMEnergy =``

``tempdouble;``
``}``
``else``
``{``
``PZEMVoltage = NAN;``
``PZEMCurrent = NAN;``
``PZEMPower = NAN;``
``PZEMEnergy = NAN;``
``}``
``startMillisPZEM = currentMillisPZEM ;``
``}``
``currentMillisReadData = millis();``
``if (currentMillisReadData - startMillisReadData >= periodReadData)``
``{``
``Serial.print("Vdc : "); Serial.print(PZEMVoltage); Serial.println(" V``
``");``
``Serial.print("Idc : "); Serial.print(PZEMCurrent); Serial.println(" A``
``");``
``Serial.print("Power : "); Serial.print(PZEMPower); Serial.println(" W``
``");``
``Serial.print("Energy : "); Serial.print(PZEMEnergy); Serial.println("``
``Wh ");``
``Blynk.virtualWrite(V2,PZEMVoltage);``
``Blynk.virtualWrite(V5,PZEMCurrent);``
``Blynk.virtualWrite(V6,PZEMPower);``
``Blynk.virtualWrite(V9,PZEMEnergy);``
``startMillisReadData = millis();``
``}``
``//---------------- Voltage Battery 12V ----------------``
``int raw = analogRead(A0);``
``float volt = 5.0*raw / 1023.0;``
``Blynk.virtualWrite(V4, volt);``
``Serial.print("Battery 12V: ");``
``Serial.print(volt);``
``Serial.println(" V");``
``//---------------- Temperature Batter 12V and 72V ----------------``
``float temperature1 = dht1.readTemperature();``
``float temperature2 = dht2.readTemperature();``
``Blynk.virtualWrite(V7, temperature1);``
``Serial.print("Temperature 72V: ");``

``55``

``Serial.print(temperature1);``
``Serial.println(" °C");``
``Blynk.virtualWrite(V8, temperature2);``
``Serial.print("Temperature 12V: ");``
``Serial.print(temperature2);``
``Serial.println(" °C");;``
``}``
``void preTransmission()``
``{``
``if(millis() - startMillis1 > 5000)``
``{``
``delay(1);``
``}``
``}``
``void postTransmission()``
``{``
``if(millis() - startMillis1 > 5000)``
``{``
``delay(3);``
``}``
``}``
``void setShunt(uint8_t slaveAddr)``
``{``
``static uint8_t SlaveParameter = 0x06;``
``static uint16_t registerAddress = 0x0003;``
``uint16_t u16CRC = 0xFFFF;``
``u16CRC = crc16_update(u16CRC, slaveAddr);``
``u16CRC = crc16_update(u16CRC, SlaveParameter);``
``u16CRC = crc16_update(u16CRC, highByte(registerAddress));``
``u16CRC = crc16_update(u16CRC, lowByte(registerAddress));``
``u16CRC = crc16_update(u16CRC, highByte(NewshuntAddr));``
``u16CRC = crc16_update(u16CRC, lowByte(NewshuntAddr));``
``preTransmission();``
``PZEMSerial.write(slaveAddr);``
``PZEMSerial.write(SlaveParameter);``
``PZEMSerial.write(highByte(registerAddress));``
``PZEMSerial.write(lowByte(registerAddress));``
``PZEMSerial.write(highByte(NewshuntAddr));``
``PZEMSerial.write(lowByte(NewshuntAddr));``
``PZEMSerial.write(lowByte(u16CRC));``
``PZEMSerial.write(highByte(u16CRC));``
``delay(10);``
``postTransmission();``
``delay(100);``

``}``
``BLYNK_WRITE(V4)``
``{``
``if(param.asInt()==1)``
``{``
``uint16_t u16CRC = 0xFFFF;``
``static uint8_t resetCommand = 0x42;``
``uint8_t slaveAddr = pzemSlaveAddr;``
``u16CRC = crc16_update(u16CRC, slaveAddr);``
``u16CRC = crc16_update(u16CRC, resetCommand);``
``preTransmission();``
``PZEMSerial.write(slaveAddr);``
``PZEMSerial.write(resetCommand);``
``PZEMSerial.write(lowByte(u16CRC));``
``PZEMSerial.write(highByte(u16CRC));``
``delay(10);``
``postTransmission();``
``delay(100);``
``}``
``}``
``void changeAddress(uint8_t OldslaveAddr, uint8_t NewslaveAddr)``
``{``
``static uint8_t SlaveParameter = 0x06;``
``static uint16_t registerAddress = 0x0002;``
``uint16_t u16CRC = 0xFFFF;``
``u16CRC = crc16_update(u16CRC, OldslaveAddr);``
``u16CRC = crc16_update(u16CRC, SlaveParameter);``
``u16CRC = crc16_update(u16CRC, highByte(registerAddress));``
``u16CRC = crc16_update(u16CRC, lowByte(registerAddress));``
``u16CRC = crc16_update(u16CRC, highByte(NewslaveAddr));``
``u16CRC = crc16_update(u16CRC, lowByte(NewslaveAddr));``
``preTransmission();``
``PZEMSerial.write(OldslaveAddr);``
``PZEMSerial.write(SlaveParameter);``
``PZEMSerial.write(highByte(registerAddress));``
``PZEMSerial.write(lowByte(registerAddress));``
``PZEMSerial.write(highByte(NewslaveAddr));``
``PZEMSerial.write(lowByte(NewslaveAddr));``
``PZEMSerial.write(lowByte(u16CRC));``
``PZEMSerial.write(highByte(u16CRC));``
``delay(10);``
``postTransmission();``
``delay(100);``
``}``