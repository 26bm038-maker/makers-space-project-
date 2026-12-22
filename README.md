}# makers-space-project-
elderly people falling detection systems
con
st int IR_PIN = 2;
pconst int SOUND_PIN = 3;
const int PIR_PIN = 4;
const int BUZZER_PIN = 8;

const int IR_ACTIVE = LOW;
const int SOUND_ACTIVE = HIGH;
const int PIR_ACTIVE = HIGH;

// TRUE = Both Sound AND Motion must happen within 3 seconds to trigger Fall
const bool REQUIRE_BOTH_FOR_FALL = true;

unsigned long lastSoundTime = 0;
unsigned long lastMotionTime = 0;
const unsigned long COORDINATION_WINDOW = 3000;

void setup() {
  Serial.begin(9600);

  pinMode(IR_PIN, INPUT);
  pinMode(SOUND_PIN, INPUT);
  pinMode(PIR_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  Serial.println("Calibrating sensors for 15 seconds... Please stay still.");
  delay(15000);
  Serial.println("System Ready! Monitoring Fall and Waking...");
}

void loop() {
  if (checkFallDetection()) {
    Serial.println("CRITICAL ALERT: [Sound + Motion] FALL DETECTED!");
    triggerFallAlarm();
  } 
  else if (checkWakingFromBed()) {
    Serial.println("ALERT: [IR Sensor] WAKING FROM BED!");
    triggerWakingAlarm();
  } 
  else {
    digitalWrite(BUZZER_PIN, LOW);
  }
}

bool checkFallDetection() {
  bool soundNow = (digitalRead(SOUND_PIN) == SOUND_ACTIVE);
  bool motionNow = (digitalRead(PIR_PIN) == PIR_ACTIVE);

  if (soundNow) {
    lastSoundTime = millis();
  }
  if (motionNow) {
    lastMotionTime = millis();
  }

  if (REQUIRE_BOTH_FOR_FALL) {
    bool recentSound = (lastSoundTime > 0) && (millis() - lastSoundTime <= COORDINATION_WINDOW);
    bool recentMotion = (lastMotionTime > 0) && (millis() - lastMotionTime <= COORDINATION_WINDOW);
    if (recentSound && recentMotion) {
      lastSoundTime = 0;
      lastMotionTime = 0;
      return true;
    }
    return false;
  } else {
    return (soundNow || motionNow);
  }
}

bool checkWakingFromBed() {
  return (digitalRead(IR_PIN) == IR_ACTIVE);
}

void triggerFallAlarm() {
  for (int i = 0; i < 4; i++) {
    digitalWrite(BUZZER_PIN, HIGH);
    delay(150);
    digitalWrite(BUZZER_PIN, LOW);
    delay(100);
  }
}

void triggerWakingAlarm() {
  digitalWrite(BUZZER_PIN, HIGH);
  delay(120);
  digitalWrite(BUZZER_PIN, LOW);
  delay(120);
  digitalWrite(BUZZER_PIN, HIGH);
  delay(120);
  digitalWrite(BUZZER_PIN, LOW);
  delay(500);
