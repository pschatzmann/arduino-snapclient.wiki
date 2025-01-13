- On the ESP32 this library uses the built in logger provided by Espressif/Arduino that can be configured in the __Arduino Tools menu__.
- Additionally you can activate the __AudioTools__ logging with 

      AudioToolsLogger.begin(Serial, AudioToolsLogLevel::Info);

