# ESP8266_I2C_LCD_MENU
#include <Arduino.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <ESP8266WiFi.h>
#include <WiFiUdp.h>
#include <NTPClient.h>
#include <time.h>

#define BUTTON_PIN 0 // D3 (GPIO0) kullanılıyor, istersen 2 (D4) yapabilirsin

LiquidCrystal_I2C lcd(0x27, 16, 2);
WiFiUDP ntpUDP;
NTPClient timeClient(ntpUDP, "pool.ntp.org", 3 * 3600, 60000);

const char* ssid     = "Kobastar_ARGE";
const char* password = "47805224";
int menu = 0;

void setup() {
  lcd.init();
  lcd.backlight();
  pinMode(BUTTON_PIN, INPUT_PULLUP);

  lcd.setCursor(0,0);
  lcd.print("WiFi Durumu");

  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    lcd.setCursor(0,1);
    lcd.print("Baglaniyor...");
  }
  lcd.clear();
  lcd.setCursor(0,0);
  lcd.print("Baglandi!");
  delay(1000);
  lcd.clear();

  timeClient.begin();
}

void loop() {
  if (digitalRead(BUTTON_PIN) == LOW) {
    static int lastMenu = -1;
    static unsigned long lastButtonPress = 0;
    if (digitalRead(BUTTON_PIN) == LOW && millis() - lastButtonPress > 300) {
      menu++;
    if (menu > 3) menu = 0;
      lastButtonPress = millis();
    }

    if (menu != lastMenu) {
      lcd.clear();
      lastMenu = menu;
    }
  }

  if (menu == 0) {
    lcd.setCursor(0,0);
    lcd.print("KOBASTAR'A");
    lcd.setCursor(0,1);
    lcd.print("HOSGELDINIZ!");
    delay(1000);
  } else if (menu == 1) {
    timeClient.update();
    String formattedTime = timeClient.getFormattedTime();
    time_t rawTime = (time_t)timeClient.getEpochTime();
    struct tm * timeInfo = localtime(&rawTime);

    int day = timeInfo->tm_mday;
    int month = timeInfo->tm_mon + 1;
    int year = timeInfo->tm_year + 1900;

    lcd.setCursor(0,0);
    lcd.print(formattedTime);
    lcd.setCursor(0,1);
    lcd.print(day);
    lcd.print("/");
    lcd.print(month);
    lcd.print("/");
    lcd.print(year);
    delay(1000);
    
  } else if (menu == 2) {
    int wifiStrength = WiFi.RSSI();
    lcd.setCursor(0,0);
    lcd.print("WiFi Sinyal:");
    lcd.setCursor(0,1);
    lcd.print(wifiStrength);
    lcd.print(" dBm   ");
  }
  delay(500);
}
