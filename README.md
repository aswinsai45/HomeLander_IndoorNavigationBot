# HomeLander\_IndoorNavigationBot

An autonomous indoor navigation robot that explores an unknown environment, builds a 2D map, and navigates to a user-defined target, all using a Raspberry Pi, IMU, and a "homemade" ultrasonic LIDAR.



-----

## Core Features

  * **Autonomous Exploration:** Automatically explores an unknown room using a frontier-based algorithm to find the nearest "unknown" area.
  * **Dynamic Mapping (SLAM):** Builds a 2D **`OccupancyGrid`** map in real-time using a spinning "S-LIDAR" (an HC-SR04 ultrasonic sensor mounted on a servo).
  * **Accurate Localization:** Uses an **MPU-9250 IMU** to maintain a precise heading by integrating gyro data, correcting for motor drift and error.
  * **Intelligent Pathfinding:** Implements the **A\* (A-star)** algorithm to find the shortest, obstacle-free path from its current location to any target.
  * **User-Defined Targets:** After exploration, it saves the generated map as `final_map.png` and prompts the user to select a destination (X, Y) coordinate.
  * **Closed-Loop Control:** Performs highly accurate turns using IMU feedback, ensuring it faces the correct heading before moving.

-----

##  Project Overview: The 4 Phases

The robot's entire mission is orchestrated by a `main()` function, which divides the operation into four distinct phases:

### 1\. Phase 1: Exploration

The robot wakes up with no knowledge of its surroundings. Its goal is to build a map until a set percentage (e.g., 85%) is "known."

1.  **Scan:** Performs a 180° sweep with its ultrasonic "S-LIDAR."
2.  **Map:** Updates its `OccupancyGrid` with the new obstacle data.
3.  **Find Frontier:** Calls `find_closest_unknown()` to identify the nearest undiscovered "frontier."
4.  **Plan:** Uses `find_path_astar()` to calculate a path to that frontier.
5.  **Move:** Executes the first step of the path.
6.  **Repeat:** Loops this process until the map is sufficiently filled.

### 2\. Phase 2: Map Saving

Once exploration is complete, the `save_map_pil()` function is called. It converts the internal `numpy` array (the `OccupancyGrid`) into a user-friendly PNG image (`final_map.png`).

  * **White:** Free Space
  * **Black:** Obstacles
  * **Gray:** Unknown (if any)
  * **Red Dot:** Robot's starting position

### 3\. Phase 3: User Target Input

The robot stops and asks the user to open `final_map.png`. The user identifies a valid (X, Y) grid coordinate for their desired destination and inputs it into the terminal. The code then converts this grid coordinate back into real-world meters for the navigation system.

### 4\. Phase 4: Navigation

This is the main "Sense, Plan, Act" loop to reach the user's target.

1.  **Sense:** Performs a new ultrasonic scan to see its immediate surroundings and spot any new obstacles.
2.  **Map:** Updates the `OccupancyGrid` with this new information (this is the **S**imultaneous **L**ocalization **a**nd **M**apping part).
3.  **Plan:** Re-calculates the optimal path from its *current* position to the user's target using `find_path_astar()`.
4.  **Act:** Executes the *first step* of the newly planned path.
5.  **Repeat:** Loops this "Sense, Plan, Act" cycle until it reaches the target coordinates.

-----

##  System Flowchart

This diagram illustrates the main operational logic of the robot, from setup to mission completion.

-----

##  Hardware & Components

  * **Chassis:** 2-wheel drive (2WD) robot chassis
  * **Main Controller:** Raspberry Pi (e.g., 3B+ or 4)
  * **Motor Driver:** L298N
  * **IMU (Heading):** MPU-9250 (communicates via I2C)
  * **Distance Sensor:** HC-SR04 Ultrasonic Sensor
  * **"S-LIDAR" Actuator:** SG90 or similar servo motor
  * **Power:** Battery pack (e.g., 7.4V LiPo or 6V AA pack) & 5V regulator for the Pi.

-----

##  Software & Key Algorithms

This project is built on a few core algorithmic components.

### 1\. SLAM-like algorithm & Pathfinding

  * **`OccupancyGrid` (Class):** The "map." A 2D NumPy array where each cell holds a probability:
      * `0.5`: Unknown (default)
      * `0.0`: Free (scanned and clear)
      * `1.0`: Occupied (obstacle detected)
  * **`update_map()`:** The core SLAM function. It takes local sensor data (e.g., "30cm at 45 degrees") and translates it into global map coordinates, updating the `OccupancyGrid`.
  * **`find_path_astar()`:** The A\* (A-star) pathfinding algorithm. It intelligently searches the `OccupancyGrid` to find the shortest possible path, treating all cells `>= OCCUPANCY_THRESHOLD` as impassable walls.

### 2\. Localization & Sensors

  * **`CarLocalization` (Class):** A simple state-tracking object that stores the robot's estimated `self.x`, `self.y`, and `self.heading`.
  * **IMU Integration (`update_heading()`):** The key to accurate localization. This function integrates the gyro's Z-axis (yaw) rate over time. By constantly adding `(Rate of Turn * Time Elapsed)` to the heading, it maintains a highly accurate "compass" that is immune to wheel slippage.
  * **IMU Calibration (`calibrate_imu()`):** A critical startup step. It measures the IMU's natural "drift" (bias) while stationary and subtracts this bias from all future readings.
  * **S-LIDAR (`perform_scan()`):** The "S-LIDAR" (Servo-LIDAR) function. It sweeps the servo from 0 to 180 degrees, taking ultrasonic distance readings at set intervals (e.g., every 10 degrees).

### 3\. Motor Control

  * **`turn_angle_deg()` (Closed-Loop):** This is a high-precision turn. Instead of turning for a fixed *time*, it turns the motors while constantly checking the IMU's `self.heading`. It only stops when the heading is within a small tolerance (e.g., ±2 degrees) of the target.
  * **`move_distance_cm()` (Dead Reckoning):** This function moves the robot forward based on a pre-calibrated `FORWARD_CM_PER_SEC` value. After the move, it updates its `(x, y)` position using trigonometry, relying on the (highly accurate) IMU heading.

-----

##  How to Use

1.  **Assemble Hardware:** Connect all components as specified (GPIO pinout diagram needed).
2.  **Install Dependencies:**
    ```bash
    pip install numpy pillow smbus
    # Ensure RPi.GPIO is also installed
    ```
3.  **Enable I2C:** Use `sudo raspi-config` to enable the I2C interface for the MPU-9250.
4.  **Calibrate:** Before running, you must calibrate the IMU (`calibrate_imu()`) and the motor speed (`FORWARD_CM_PER_SEC`).
5.  **Run:** Place the robot in the starting area and execute the main script:
    ```bash
    python main_robot_script.py
    ```
6.  **Wait:** Let the robot complete **Phase 1: Exploration**.
7.  **Input Target:** When prompted, open the newly created `final_map.png`, choose your target (X, Y) grid coordinates, and enter them in the terminal.
8.  **Observe:** The robot will begin **Phase 4: Navigation** and drive to your target.
