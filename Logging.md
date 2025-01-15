- On the ESP32 this library uses the built in logger provided by Espressif/Arduino that can be configured in the __Arduino Tools menu__. For other environments you have to edit the SnapLogger.h to activate the output for info or debug.

- Additionally you can activate the __AudioTools__ logging with 

      AudioToolsLogger.begin(Serial, AudioToolsLogLevel::Info);

