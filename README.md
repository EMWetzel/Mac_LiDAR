## Mac_LiDAR
Using WSL, Spot_ROS2, and RVIZ to visualize Mac's Lidar

# Spot ROS 2 Wrapper Setup in WSL2 with Velodyne / RViz Fixes

This guide installs ROS 2 Humble and the Boston Dynamics AI Institute `spot_ros2` wrapper inside WSL2 using Ubuntu 22.04. It also documents the Velodyne/RViz fixes needed to visualize the Spot-mounted VLP-16 point cloud in RViz.

---

## Target Environment

* Windows 11
* WSL2
* Ubuntu 22.04 Jammy
* ROS 2 Humble
* BDAI `spot_ros2` wrapper
* Spot with Velodyne VLP-16 accessory

---

# 1. Confirm Correct WSL Distribution

From PowerShell:

```powershell
wsl -l -v
```

If multiple Ubuntu versions are installed, start Ubuntu 22.04 directly:

```powershell
wsl -d Ubuntu-22.04
```

To make Ubuntu 22.04 the default WSL distribution:

```powershell
wsl --set-default Ubuntu-22.04
```

Inside Ubuntu, verify:

```bash
lsb_release -a
```

Expected:

```text
Ubuntu 22.04.x LTS
Codename: jammy
```

---

# 2. Install ROS 2 Humble

Set locale:

```bash
sudo apt update
sudo apt install -y locales software-properties-common curl gnupg lsb-release

sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```

Enable Ubuntu Universe repository:

```bash
sudo add-apt-repository universe -y
```

Add the ROS 2 apt repository:

```bash
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu jammy main" | \
  sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

Install ROS 2 Humble Desktop:

```bash
sudo apt update
sudo apt install -y ros-humble-desktop
```

Source ROS 2:

```bash
source /opt/ros/humble/setup.bash
```

Verify:

```bash
echo $ROS_DISTRO
ros2 --version
```

Expected:

```text
humble
```

Add ROS 2 sourcing to `.bashrc`:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

# 3. Install Build Tools

```bash
sudo apt update
sudo apt install -y \
  git \
  build-essential \
  python3-pip \
  python3-colcon-common-extensions \
  python3-rosdep \
  python3-vcstool
```

Initialize `rosdep`:

```bash
sudo rosdep init 2>/dev/null || true
rosdep update
```

---

# 4. Create the Spot ROS 2 Workspace

```bash
mkdir -p ~/spot_ws/src
cd ~/spot_ws/src
```

Clone the BDAI Spot ROS 2 wrapper:

```bash
git clone https://github.com/bdaiinstitute/spot_ros2.git
```

Initialize submodules:

```bash
cd ~/spot_ws/src/spot_ros2
git submodule update --init --recursive
```

---

# 5. Run the Spot ROS 2 Install Script

```bash
cd ~/spot_ws/src/spot_ros2
chmod +x install_spot_ros2.sh
./install_spot_ros2.sh
```

Do not use the ARM64 option unless installing on ARM hardware such as a Jetson.

---

# 6. Install Dependencies and Build Workspace

```bash
cd ~/spot_ws
source /opt/ros/humble/setup.bash

rosdep install --from-paths src --ignore-src -r -y

colcon build --symlink-install
```

Source the built workspace:

```bash
source ~/spot_ws/install/setup.bash
```

Add workspace sourcing to `.bashrc`:

```bash
echo "source ~/spot_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

# 7. Verify Spot ROS 2 Wrapper Installation

```bash
ros2 pkg list | grep -i spot
```

Expected packages may include:

```text
spot_driver
spot_msgs
spot_description
spot_common
```

Check that the driver launch file is available:

```bash
ros2 launch spot_driver spot_driver.launch.py --show-args
```

If this prints launch arguments, the wrapper is installed correctly.

---

# 8. Create Spot Connection Config File

Create a config folder:

```bash
mkdir -p ~/spot_ws/config
```

Create the config file:

```bash
nano ~/spot_ws/config/spot.yaml
```

Paste the following:

```yaml
/**:
  ros__parameters:
    username: "YOUR_SPOT_USERNAME"
    password: "YOUR_SPOT_PASSWORD"
    hostname: "192.168.80.3"
    spot_name: "spot"
    use_velodyne: True
    velodyne_rate: 10.0
```

Replace:

```text
YOUR_SPOT_USERNAME
YOUR_SPOT_PASSWORD
```

with the Spot SDK credentials.

Save in nano:

```text
Ctrl + O
Enter
Ctrl + X
```

Confirm the file:

```bash
cat ~/spot_ws/config/spot.yaml
```

Important:

The Spot config file should point to the robot/Core I/O, not directly to the VLP-16 Ethernet port.

Use this for Spot:

```yaml
hostname: "192.168.80.3"
```

The Velodyne publishing is enabled through:

```yaml
use_velodyne: True
velodyne_rate: 10.0
```

This allows the Spot driver to publish the Velodyne point cloud topic:

```text
/spot/velodyne/points
```

---

# 9. Enable Velodyne in the Robot Description

Before launching the Spot driver, export the Velodyne accessory flag:

```bash
export SPOT_VELODYNE=1
```

This includes the Velodyne hardware in `robot_description`.

When enabled correctly, the robot description should include frames such as:

```text
spot/base_link
spot/body
spot/velodyne
spot/velodyne_cage
```

---

# 10. Required Velodyne / RViz Fixes

The original launch and description files needed several fixes for the Velodyne accessory to appear correctly in RViz.

## 10.1 Enable Velodyne Publishing

Added Velodyne parameters to the runtime Spot config:

```yaml
use_velodyne: True
velodyne_rate: 10.0
```

This enables the Spot driver to publish:

```text
/spot/velodyne/points
```

## 10.2 Enable Velodyne in Robot Description

Exported the Velodyne accessory flag before launching:

```bash
export SPOT_VELODYNE=1
```

This includes the Velodyne hardware in `robot_description`.

## 10.3 Fix Accessory URDF Prefixing

Updated `accessories.urdf.xacro` so Spot accessories use the same `tf_prefix` as the robot model.

This fixed invalid or mismatched frames such as:

```text
base_link
spotbase_link
```

and made the robot description generate properly prefixed frames such as:

```text
spot/base_link
spot/body
spot/velodyne
spot/velodyne_cage
```

## 10.4 Fix RViz Fixed Frame Prefix

Updated the RViz launch config generation so the fixed frame is normalized with a slash.

This fixed:

```text
spotvision
```

to:

```text
spot/vision
```

## 10.5 Add Velodyne RViz Display

Added a default RViz `PointCloud2` display for:

```text
/velodyne/points
```

and updated RViz config generation so it becomes namespaced correctly:

```text
/spot/velodyne/points
```

---

# 11. Rebuild After Package File Changes

After changing package files such as the URDF/Xacro files or RViz config generation, rebuild the affected packages:

```bash
cd ~/spot_ws
source /opt/ros/humble/setup.bash
source install/setup.bash

colcon build --packages-select spot_description spot_driver
source install/setup.bash
```

If the build behaves strangely, do a clean rebuild of those packages:

```bash
cd ~/spot_ws
rm -rf build/spot_description build/spot_driver \
       install/spot_description install/spot_driver \
       log

source /opt/ros/humble/setup.bash

colcon build --packages-select spot_description spot_driver
source install/setup.bash
```

---

# 12. Working Launch Command

Use this launch command after the config and Velodyne fixes are in place:

```bash
cd ~/spot_ws
source /opt/ros/humble/setup.bash
source install/setup.bash

export SPOT_VELODYNE=1

ros2 launch spot_driver spot_driver.launch.py \
  config_file:=/home/carv/spot_ws/config/spot.yaml \
  launch_rviz:=True \
  publish_point_clouds:=False \
  launch_image_publishers:=True \
  spot_name:=spot
```

Notes:

* `SPOT_VELODYNE=1` includes the Velodyne accessory in the robot description.
* `use_velodyne: True` in `spot.yaml` enables the Velodyne point cloud publisher.
* `publish_point_clouds:=False` is acceptable in this working configuration because the Velodyne publishing is controlled through the runtime config parameters.
* `spot_name:=spot` ensures the namespace and frame prefix are consistent.

---

# 13. Optional: Create a One-Command Launch Script

Create a scripts folder:

```bash
mkdir -p ~/spot_ws/scripts
nano ~/spot_ws/scripts/launch_spot_velodyne.sh
```

Paste:

```bash
#!/bin/bash

source /opt/ros/humble/setup.bash
source ~/spot_ws/install/setup.bash

export SPOT_VELODYNE=1

ros2 launch spot_driver spot_driver.launch.py \
  config_file:=$HOME/spot_ws/config/spot.yaml \
  launch_rviz:=True \
  publish_point_clouds:=False \
  launch_image_publishers:=True \
  spot_name:=spot
```

Make executable:

```bash
chmod +x ~/spot_ws/scripts/launch_spot_velodyne.sh
```

Run with:

```bash
~/spot_ws/scripts/launch_spot_velodyne.sh
```

Optional alias:

```bash
echo "alias spot_velodyne='~/spot_ws/scripts/launch_spot_velodyne.sh'" >> ~/.bashrc
source ~/.bashrc
```

Then launch with:

```bash
spot_velodyne
```

---

# 14. Check Robot Model, TF, and Velodyne Topics

In a second terminal:

```bash
source /opt/ros/humble/setup.bash
source ~/spot_ws/install/setup.bash
```

Check robot description and TF:

```bash
ros2 topic list | grep robot_description
ros2 topic list | grep tf
```

Check for Velodyne topics:

```bash
ros2 topic list -t | grep -i velodyne
```

Expected point cloud topic:

```text
/spot/velodyne/points [sensor_msgs/msg/PointCloud2]
```

Check the point cloud frequency:

```bash
ros2 topic hz /spot/velodyne/points
```

Echo one message header to confirm the frame:

```bash
ros2 topic echo /spot/velodyne/points --once | grep frame_id
```

Expected frame should be related to:

```text
spot/velodyne
```

---

# 15. RViz

If `ros-humble-desktop` was installed, RViz should already be available.

Check:

```bash
which rviz2
rviz2 --help
```

Run:

```bash
rviz2
```

Useful RViz displays:

* `RobotModel`
* `TF`
* `PointCloud2`

For `RobotModel`, set:

```text
Description Topic: /robot_description
```

For the Velodyne point cloud, add a `PointCloud2` display and set the topic to:

```text
/spot/velodyne/points
```

Common fixed frames to try:

```text
spot/vision
spot/body
spot/base_link
spot/velodyne
```

The fixed frame should use the normalized slash format:

```text
spot/vision
```

not:

```text
spotvision
```

---

# 16. Recommended Terminal Layout

## Terminal 1 — Spot ROS 2 Wrapper with Velodyne

```bash
cd ~/spot_ws
source /opt/ros/humble/setup.bash
source install/setup.bash

export SPOT_VELODYNE=1

ros2 launch spot_driver spot_driver.launch.py \
  config_file:=/home/carv/spot_ws/config/spot.yaml \
  launch_rviz:=True \
  publish_point_clouds:=False \
  launch_image_publishers:=True \
  spot_name:=spot
```

## Terminal 2 — Topic Checks

```bash
source /opt/ros/humble/setup.bash
source ~/spot_ws/install/setup.bash

ros2 topic list -t | grep -i velodyne
ros2 topic hz /spot/velodyne/points
```

## Terminal 3 — TF Checks

```bash
source /opt/ros/humble/setup.bash
source ~/spot_ws/install/setup.bash

ros2 topic list | grep tf
ros2 run tf2_tools view_frames
```

---

# 17. Troubleshooting Commands

Check ROS version:

```bash
echo $ROS_DISTRO
ros2 --version
```

Check Spot packages:

```bash
ros2 pkg list | grep -i spot
```

Check nodes:

```bash
ros2 node list
```

Check topics:

```bash
ros2 topic list -t
```

Check Velodyne topics:

```bash
ros2 topic list -t | grep -i velodyne
```

Check PointCloud2 topics:

```bash
ros2 topic list -t | grep PointCloud2
```

Check Velodyne point cloud frequency:

```bash
ros2 topic hz /spot/velodyne/points
```

Check TF:

```bash
ros2 topic list | grep tf
```

Generate TF frame diagram:

```bash
ros2 run tf2_tools view_frames
```

Check frame ID of the point cloud:

```bash
ros2 topic echo /spot/velodyne/points --once | grep frame_id
```

---

# 18. Key Notes

The Spot config file points to Spot/Core I/O:

```yaml
hostname: "192.168.80.3"
```

The Velodyne is enabled through the Spot wrapper config:

```yaml
use_velodyne: True
velodyne_rate: 10.0
```

The Velodyne accessory is included in the robot model by exporting:

```bash
export SPOT_VELODYNE=1
```

The expected working point cloud topic is:

```text
/spot/velodyne/points
```

The expected Velodyne frames are:

```text
spot/velodyne
spot/velodyne_cage
```

If the robot appears in RViz but the Velodyne point cloud does not, check:

```bash
ros2 topic list -t | grep -i velodyne
ros2 topic hz /spot/velodyne/points
```

If the point cloud exists but appears in the wrong location, check the frame prefix and TF tree:

```bash
ros2 run tf2_tools view_frames
```

The most important prefix fixes are:

```text
spot/base_link
spot/body
spot/velodyne
spot/velodyne_cage
spot/vision
```

not:

```text
base_link
spotbase_link
spotvision
```
