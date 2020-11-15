**Compile uROS library**
```bash
export LIB_DIST=$HOME/Arduino/libraries/micro_ros_arduino
git clone -b feature-arduino-due https://github.com/lukicdarkoo/micro_ros_arduino.git $LIB_DIST
docker build ${LIB_DIST}/extras/library_generation/ --file $LIB_DIST/extras/library_generation/Dockerfile --tag micro_ros_arduino_builder
docker run -it --rm -v $LIB_DIST:/arduino_project micro_ros_arduino_builder -pcortex_m0
```

**Prepare Arduino**
```bash
arduino-cli core update-index
arduino-cli core install arduino:samd
```

**Compile and upload the Arduino project**
```
arduino-cli compile --upload --port=/dev/ttyACM0 -b arduino:samd:arduino_zero_native $LIB_DIST/examples/micro-ros_publisher/micro-ros_publisher.ino
```

**Run uROS Agent**
```
docker run -it --rm -v /dev:/dev --privileged --net=host microros/micro-ros-agent:foxy serial --dev /dev/ttyACM0 -b 115200
```