// Smart Medicine Reminder: Arduino Uno, DS3231 RTC, 16x2 I2C LCD, LED, button, buzzer
#include <Wire.h>
#include <RTClib.h>
#include <LiquidCrystal_I2C.h>

RTC_DS3231 rtc;
LiquidCrystal_I2C lcd(0x27, 16, 2);

const byte LED_PIN = 8;
const byte BUTTON_PIN = 2;
const byte BUZZER_PIN = 9;
const byte TIMES[][2] = {{8, 0}, {14, 0}, {20, 0}};  // hour, minute (24-hour)

bool alarmOn = false;
int lastMinute = -1;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  lcd.init();
  lcd.backlight();
  if (!rtc.begin()) {
    lcd.print("RTC not found");
    while (true);
  }
  if (rtc.lostPower()) rtc.adjust(DateTime(F(__DATE__), F(__TIME__)));
}

void loop() {
  DateTime now = rtc.now();
  int minuteOfDay = now.hour() * 60 + now.minute();

  if (minuteOfDay != lastMinute) {
    lastMinute = minuteOfDay;
    for (auto &t : TIMES) {
      if (now.hour() == t[0] && now.minute() == t[1]) alarmOn = true;
    }
  }

  if (digitalRead(BUTTON_PIN) == LOW) alarmOn = false;
  digitalWrite(LED_PIN, alarmOn);
  if (alarmOn) tone(BUZZER_PIN, 2000);
  else noTone(BUZZER_PIN);

  char line[17];
  snprintf(line, sizeof(line), "Time %02d:%02d:%02d", now.hour(), now.minute(), now.second());
  lcd.setCursor(0, 0);
  lcd.print(line);
  lcd.setCursor(0, 1);
  lcd.print(alarmOn ? "Take medicine!  " : "                ");
  delay(100);
}
