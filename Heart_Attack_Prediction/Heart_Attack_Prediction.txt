#include <LiquidCrystal_I2C.h>
#include <OneWire.h>
#include <DallasTemperature.h>

// ------------ PIN DEFINITIONS ------------
const int ECG_OUT_PIN   = A0;   // AD8232 ECG OUTPUT
const int LO_PLUS_PIN   = 11;   // LO+
const int LO_MINUS_PIN  = 10;   // LO-
const int BUZZER_PIN    = 9;

// ------------ DS18B20 ------------
#define ONE_WIRE_BUS 2
OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);

// ------------ LCD ------------
LiquidCrystal_I2C lcd(0x27, 16, 2);

// ------------ HEART RATE VARS ------------
// From your plots: baseline ~340–360, peaks 430–700.
// Threshold slightly above baseline:
const int ECG_THRESHOLD = 360;

// Peak detection state
bool peakActive = false;
unsigned long lastPeakTime = 0;

// Window-based counting
unsigned long windowStart = 0;
// 5-second window
const unsigned long WINDOW_MS = 5000;
// need at least 2 beats in window to trust HR
const int MIN_BEATS_WINDOW = 2;

int beatCount = 0;
int lastValidHR = 0;

// LCD refresh
unsigned long lastLCD = 0;
const unsigned long LCD_INTERVAL = 500; // update LCD every 0.5 s

// ------------ RISK LIMITS (for demo) ------------
// Treat 40–120 as NORMAL, so your ~45 bpm won't show risk.
const int LOW_HR_LIMIT   = 20;      // <40 = HR RISK
const int HIGH_HR_LIMIT  = 50;     // >120 = HR RISK
const float HIGH_TEMP_LIMIT = 37.5; // >37.5°C = TEMP RISK

// ----------------------------------------
void setup() {
  Serial.begin(9600);

  pinMode(LO_PLUS_PIN, INPUT);
  pinMode(LO_MINUS_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  sensors.begin();

  lcd.init();
  lcd.backlight();
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Initializing...");
  delay(2000);
  lcd.clear();

  windowStart = millis();
}

// ----------------------------------------
void loop() {

  int ecg = analogRead(ECG_OUT_PIN);
  Serial.println(ecg);                // shows waveform in Serial Plotter

  unsigned long now = millis();

  // Leads ON only when both LO pins are LOW
  bool leadsOn = (digitalRead(LO_PLUS_PIN) == 0 && digitalRead(LO_MINUS_PIN) == 0);

  // ---------- PEAK DETECTION & COUNTING ----------
  if (leadsOn) {
    bool above = (ecg > ECG_THRESHOLD);

    // Detect a new peak (threshold crossing with refractory)
    if (above && !peakActive && (now - lastPeakTime > 250)) {  // 250 ms refractory (~max 240 bpm)
      peakActive = true;
      lastPeakTime = now;
      beatCount++;
      Serial.print("Beat count in window: ");
      Serial.println(beatCount);
    }

    if (!above) {
      peakActive = false;
    }
  } else {
    // Leads off → reset HR-related stuff
    beatCount = 0;
    lastValidHR = 0;
    peakActive = false;
    lastPeakTime = 0;
    windowStart = now; // restart window when leads come back
  }

  // ---------- END OF WINDOW → COMPUTE BPM ----------
  if (now - windowStart >= WINDOW_MS) {
    if (beatCount >= MIN_BEATS_WINDOW) {
      // HR = beats per minute
      int hr = (int)((beatCount * 60000UL) / WINDOW_MS);

      // Accept only realistic HR range to avoid noise
      if (hr >= 30 && hr <= 180) {
        lastValidHR = hr;
        Serial.print("Computed HR = ");
        Serial.println(lastValidHR);
      }
    }
    // reset for next window
    beatCount = 0;
    windowStart = now;
  }

  // ---------- TEMPERATURE ----------
  float tempC = getTemperature();

  // ---------- STATUS & ALERT ----------
  String status = "Status: NORMAL";
  bool alert = false;

  if (!leadsOn) {
    status = "LEADS OFF!";
    alert = true;
  } 
  else if (lastValidHR > 0 && (lastValidHR < LOW_HR_LIMIT || lastValidHR > HIGH_HR_LIMIT)) {
    status = "HR RISK!";
    alert = true;
  } 
  else if (tempC >= HIGH_TEMP_LIMIT && tempC != 0.0) {
    status = "TEMP RISK!";
    alert = true;
  }

  // ---------- LCD UPDATE ----------
  if (now - lastLCD >= LCD_INTERVAL) {
    lastLCD = now;

    // Line 1: HR and Temp
    lcd.setCursor(0, 0);
    lcd.print("                ");
    lcd.setCursor(0, 0);

    lcd.print("HR:");
    if (lastValidHR > 0) lcd.print(lastValidHR);
    else lcd.print("--");
    lcd.print("bpm ");

    lcd.print("T:");
    if (tempC > 0.0) lcd.print(tempC, 1);
    else lcd.print("--.-");
    lcd.print("C");

    // Line 2: Status
    lcd.setCursor(0, 1);
    lcd.print("                ");
    lcd.setCursor(0, 1);
    lcd.print(status);

    // Buzzer
    // ----------- BUZZER (VERY LOUD CONSTANT ALARM) ----------
if (alert) {
    tone(BUZZER_PIN, 3000);   // LOUD constant alarm (3 kHz)
} else {
    noTone(BUZZER_PIN);       // turn buzzer off
}

  }

  delay(5);
}

// ----------------------------------------
float getTemperature() {
  sensors.requestTemperatures();
  float t = sensors.getTempCByIndex(0);
  if (t == DEVICE_DISCONNECTED_C) return 0.0;
  return t;
}
