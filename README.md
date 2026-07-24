# UAV Mission Control
This project was my first experience in the entire process of developing a drone project.It is an unmanned aerial vehicle platform that can fly autonomously. It has the functions of autonomous path planning and image recognition. The flight information and image recognition data can be transmitted in real time to the ground station.
This ROS package contains the mission controller, visual detection interface, visual servo control, trajectory optimization helpers, and launch/config files for an autonomous UAV inspection task.

## Main Contents

- `src/`: C++ mission control, planning, detection processing, filtering, and visual servo logic.
- `include/`: Public headers for the UAV mission control modules.
- `scripts/`: Python visual detection and analysis utilities.
- `config/`: Mission, detector, visual servo, landing, and planner parameters.
- `launch/`: ROS launch files for mission startup.

## Notes

Large datasets, YOLO training outputs, model weights, bag files, and generated build artifacts are intentionally excluded from Git. Keep those files in external storage or Git LFS if they need to be shared.
<img width="1280" height="1707" alt="eb40f1e6e81e067443eb2b29c118062c" src="https://github.com/user-attachments/assets/8d5672ae-08fd-4cdb-ae8b-7f7555e2ab11" />
<img width="1280" height="1707" alt="f6ca43a992854c045a135aa9dfc6776f" src="https://github.com/user-attachments/assets/9305f3dc-6315-456a-b776-c009d8115ae6" />

