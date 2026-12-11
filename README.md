# robot_arm


sudo apt-get update
sudo apt-get install -y docker.io curl git
sudo usermod -aG docker "$USER"
sudo curl -fsSL https://www.pjrc.com/teensy/00-teensy.rules -o /etc/udev/rules.d/00-teensy.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
newgrp docker



///////////////////////////


mkdir -p ~/ar4_ws
cd ~/ar4_ws
git clone https://github.com/ycheng517/ar4_ros.git ar4
cd ~/ar4_ws/ar4/docker
sudo ./run.sh

///////////////////////////////
cd /home/developer/ws
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install --packages-up-to ar4_mujoco_bringup ar4_realbot_bringup
source install/setup.bash

curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
arduino-cli config init
arduino-cli core update-index
arduino-cli core install teensy:avr@1.62.0
arduino-cli lib install AccelStepper@1.64.0
arduino-cli compile --fqbn teensy:avr:teensy41 /home/developer/ws/src/project/ar4_hardware_interface/ar4_firmware/teensy_arm

///////////////////////////////
# لتشغيل المحاكاة (MuJoCo + RViz + MoveIt):
cd /home/developer/ws
source /opt/ros/jazzy/setup.bash
[ -f install/setup.bash ] && source install/setup.bash
ros2 launch ar4_mujoco_bringup main.launch.py

# لفحص بورت Teensy وفتح Serial Monitor للمعايرة (JC):
ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
export PATH="$HOME/.local/bin:$PATH"
arduino-cli monitor -p /dev/ttyACM0 -c baudrate=115200

# لتشغيل الذراع الحقيقي بعد المعايرة (وقفل Serial Monitor بـ Ctrl+C):
ros2 launch ar4_realbot_bringup main.launch.py calibrate:=False serial_port:=/dev/ttyACM0









