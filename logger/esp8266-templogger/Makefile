ARDUINO_CLI ?= arduino-cli
FQBN ?= esp8266:esp8266:d1_mini
PORT ?= /dev/ttyUSB0
SKETCH := esp8266-templogger.ino
PROVDATE:=$(shell date +%Y-%m-%dT%H:%M:%S)

.PHONY: build upload


build:
	$(ARDUINO_CLI) compile --fqbn "$(FQBN)" "$(SKETCH)"

installlibs:
	$(ARDUINO_CLI) lib install DHTNEW
	$(ARDUINO_CLI) lib install ArduinoJson


upload: build
	@test -n "$(PORT)" || { echo "Set PORT to the Arduino's serial port (for example, PORT=/dev/ttyACM0)." >&2; exit 1; }
	$(ARDUINO_CLI) upload --fqbn "$(FQBN)" --port "$(PORT)" "$(SKETCH)"


console:
	screen /dev/ttyUSB0 9600

provision:
ifdef LOGGER_DEVICE_NAME
	echo LOGGER_DEVICE_NAME is ${LOGGER_DEVICE_NAME}
	curl http://192.168.4.1/format
	curl http://192.168.4.1/df
	curl http://192.168.4.1/ls
	curl http://192.168.4.1/setconfig/devicename/${LOGGER_DEVICE_NAME}
	curl http://192.168.4.1/setconfig/provtime/${PROVDATE}
	curl http://192.168.4.1/setconfig/commithash/`git rev-parse HEAD`
	curl http://192.168.4.1/ls
	mkdir -p provisions/${LOGGER_DEVICE_NAME}/${PROVDATE}/
	curl http://192.168.4.1/wget/configfile.conf >> provisions/${LOGGER_DEVICE_NAME}/config/configfile_${PROVDATE}.conf
	cat provisions/${LOGGER_DEVICE_NAME}/config/configfile_${PROVDATE}.conf
else
	echo LOGGER_DEVICE_NAME is not defined
endif


testpythondecoder:
	python3 -m unittest test_decode_measurements.py

downloadbin:
	curl http://192.168.4.1/base64get/measurement.bin > /tmp/measurement.binb64

decodebase64:
	base64 -d /tmp/measurement.binb64 > /tmp/measurement.bin

decodebintocsv:
	python3 decode_measurements.py --startdatetime 2026-11-28T22:00:00 --deltaTime 30 /tmp/measurement.bin > /tmp/measurement.csv
	date >> /tmp/measurement.csv 
