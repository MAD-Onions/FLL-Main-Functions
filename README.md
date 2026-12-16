# MAD ONIONS | FLL Main Functions

**Reusable Robot Movement Library for FIRST LEGO League**

A collection of reusable movement, motion-control, initialization, and hardware-configuration functions developed by **MAD ONIONS** for FIRST LEGO League (FLL) robotics.

The library aims to provide a structured and reusable approach to robot movement, focusing on accuracy, consistency, controlled acceleration, and reliable navigation.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Hardware Configuration](#hardware-configuration)
- [Initialization](#initialization)
- [Movement Functions](#movement-functions)
  - [Move](#1-move)
  - [Move with Acceleration](#2-move-with-acceleration)
  - [Turn by Degrees](#3-turn-by-degrees)
  - [Timed Turn](#4-timed-turn)
- [Motion Control](#motion-control)
- [Robot Calibration](#robot-calibration)
- [Usage Workflow](#usage-workflow)
- [Design Principles](#design-principles)
- [Credits](#credits)

---

## Overview

The MAD ONIONS FLL Main Functions library provides a set of reusable functions designed to simplify robot programming for FIRST LEGO League competitions.

Instead of repeatedly implementing low-level motor commands, teams can use standardized movement functions with configurable parameters.

The library focuses on:

- Encoder-based distance measurement.
- Controlled straight-line movement.
- Gyroscope-assisted navigation.
- Precise turning using motor encoders.
- Time-based turning.
- Progressive acceleration and deceleration.
- Centralized hardware and variable initialization.

The goal is to create a modular movement system that can be reused and adapted to different FLL missions and robot configurations.

---

## Features

| Feature | Description |
|---|---|
| Hardware Initialization | Centralized motor and movement configuration |
| Variable Initialization | Centralized robot parameters |
| Encoder-Based Movement | Distance-controlled straight movement |
| Gyro-Assisted Movement | Heading correction during straight driving |
| Acceleration Control | Progressive speed increase |
| Cruise Control | Constant maximum movement speed |
| Gaussian Deceleration | Smooth speed reduction before the target |
| Encoder-Based Turning | Controlled rotations using motor encoders |
| Timed Turning | Rotation based on elapsed time |

---

## Hardware Configuration

The current robot configuration uses two drive motors and two mechanism motors.

### Motor Mapping

| Component | Hub Port |
|---|---|
| Right Drive Motor | F |
| Left Drive Motor | B |
| Right Caliper Motor | E |
| Left Caliper Motor | A |

### Sensor Mapping

| Component | Hub Port |
|---|---|
| Right Color Sensor | C |
| Left Color Sensor | D |

The configuration should be updated if the physical robot hardware changes.

---

## Initialization

The library uses two main initialization functions.

### 1. Initialise Variables

Centralizes the robot's configuration parameters.

The currently configured parameters include:

| Variable | Description |
|---|---|
| `wheels_diameter` | Drive wheel diameter in millimeters |
| `circumference` | Wheel circumference in centimeters |
| `degrees_per_cm` | Motor rotation degrees required per centimeter |
| `yaw_reset_delay` | Delay after resetting the gyro |
| `gyro_straight_PK` | Proportional gain for straight-line gyro correction |
| `default_drive_speed` | Default drivetrain speed |
| `default_caliper_speed` | Default mechanism speed |

### 2. Initialise Hardware

Configures the robot hardware before executing movement commands.

Responsibilities include:

- Assigning the drivetrain motors.
- Configuring the caliper motors.
- Setting motor rotation units.
- Configuring motor acceleration.
- Setting motor holding behavior.
- Applying default movement speeds.

**Important:** Hardware initialization should be executed before running movement functions.

---

## Movement Functions

### 1. Move

**Purpose:** Move the robot forward or backward for a specified distance.

**Parameters:**

| Parameter | Description |
|---|---|
| `direction` | Movement direction (`forward` / `backward`) |
| `cm` | Target distance in centimeters |
| `speed` | Movement speed in percentage |

**Operation:**

1. Set the drivetrain movement speed.
2. Reset the relative encoder positions.
3. Calculate the average movement from the two drive motors.
4. Convert encoder degrees into centimeters.
5. Continuously monitor the traveled distance.
6. Stop the robot when the target distance is reached.

The function uses encoder feedback to determine the distance traveled.

**Example:**

```text
Move(forward, 50, 50)
```

Moves the robot forward for 50 cm at 50% speed.

```text
Move(backward, 20, 35)
```

Moves the robot backward for 20 cm at 35% speed.

---

### 2. Move with Acceleration

**Purpose:** Execute controlled straight-line movement using a configurable velocity profile.

This function introduces progressive acceleration, constant-speed cruising, and Gaussian deceleration.

**Parameters:**

| Parameter | Description |
|---|---|
| `direction` | Movement direction |
| `cm` | Target distance in centimeters |
| `max_speed` | Maximum movement speed |
| `min_speed` | Minimum movement speed |
| `ramp_distance` | Acceleration and deceleration ramp distance |

**Motion Profile**

The function divides the movement into three stages:

1. Acceleration
2. Cruise
3. Deceleration

**Acceleration**

The robot progressively increases its speed using a square-root profile.

\[
limit=\sqrt{\frac{d}{R}}
\]

Where:

- \(d\) is the traveled distance.
- \(R\) is the acceleration ramp distance.

**Cruise**

When the acceleration ramp is completed, the robot maintains maximum speed.

\[
limit=1
\]

**Gaussian Deceleration**

During the final ramp, the robot progressively reduces its speed using a Gaussian-based deceleration profile.

First, calculate the remaining distance ratio:

\[
r=\frac{D-d}{R}
\]

Then calculate the velocity limit:

\[
limit=
\frac{e^{-2(1-r)^2}-e^{-2}}
{1-e^{-2}}
\]

**Final Speed Calculation**

\[
speed=minSpeed+(maxSpeed-minSpeed)\cdot limit
\]

This allows the robot to maintain its maximum speed during the cruise stage and gradually reduce speed as it approaches the target.

**Example:**

```text
Move(forward, 100, 80, 12, 20)
```

Moves the robot forward for 100 cm with:

- Maximum speed: 80%
- Minimum speed: 12%
- Ramp distance: 20 cm

**Note:** The current implementation uses the same ramp distance for acceleration and deceleration. The acceleration and deceleration distances can be separated in a future version.

---

### 3. Turn by Degrees

**Purpose:** Rotate the robot by a specified angle using drivetrain encoder feedback.

**Parameters:**

| Parameter | Description |
|---|---|
| `direction` | Rotation direction (`right` / `left`) |
| `degrees` | Target rotation angle |
| `speed` | Rotation speed percentage |

**Operation:**

1. Set the rotation speed.
2. Reset the relative encoder positions.
3. Start the drivetrain motors in opposite directions.
4. Monitor the relative encoder movement.
5. Calculate the average motor rotation.
6. Stop the robot when the target rotation is reached.
7. Restore the default drive speed.

**Example:**

```text
Turn(right, 90, 40)
```

Rotates the robot 90 degrees to the right at 40% speed.

```text
Turn(left, 180, 35)
```

Rotates the robot 180 degrees to the left at 35% speed.

**Note:** Encoder-based turning accuracy depends on wheel traction, drivetrain geometry, battery condition, and robot weight distribution.

---

### 4. Timed Turn

**Purpose:** Perform a rotation for a specified duration.

**Parameters:**

| Parameter | Description |
|---|---|
| `direction` | Rotation direction (`right` / `left`) |
| `seconds` | Rotation duration in seconds |
| `speed` | Rotation speed percentage |

**Operation:**

1. Set the rotation speed.
2. Reset the timer.
3. Select the rotation direction.
4. Start the drivetrain motors in opposite directions.
5. Monitor the elapsed time.
6. Stop the motors when the specified duration is reached.
7. Restore the default drive speed.

**Example:**

```text
Turn(right, 0.75, 40)
```

Rotates the robot to the right for 0.75 seconds at 40% speed.

**Important:** Timed turning does not guarantee a specific rotation angle. The resulting angle depends on battery level, motor speed, traction, and robot configuration.

For repeatable angular positioning, encoder-based turning or gyroscope-based turning is preferable.

---

## Motion Control

### Encoder-Based Distance Measurement

The drivetrain uses the relative positions of the two drive motors to estimate the distance traveled.

The average encoder displacement is calculated as:

\[
Position=\frac{|F-B|}{2}
\]

The corresponding distance is:

\[
Distance=\frac{Position}{DegreesPerCm}
\]

This approach helps reduce the influence of small differences between the two drive motors.

### Gyroscope-Assisted Straight Movement

The robot configuration includes a gyroscope-based straight-line correction parameter:

`gyro_straight_PK`

This parameter is intended for proportional heading correction to help maintain a straight trajectory.

The correction gain should be calibrated experimentally according to the robot's drivetrain and mechanical configuration.

---

## Robot Calibration

Accurate movement depends on correct drivetrain calibration.

### Wheel Diameter

The current robot configuration uses:

\[
WheelDiameter=62.4\text{ mm}
\]

### Wheel Circumference

\[
C=\pi\cdot D
\]

For a 62.4 mm wheel:

\[
C=3.14159\cdot62.4
\]

\[
C\approx195.9\text{ mm}
\]

Or:

\[
C\approx19.59\text{ cm}
\]

### Degrees per Centimeter

The motor rotation required to travel one centimeter is calculated as:

\[
DegreesPerCm=\frac{360}{C}
\]

For the current wheel configuration:

\[
DegreesPerCm\approx18.37
\]

These values should be recalibrated if wheel diameter, drivetrain gearing, or mechanical configuration changes.

### Calibration Recommendations

- Measure the effective wheel diameter.
- Verify the drivetrain gear ratio.
- Test movement over a known distance.
- Compare encoder-based distance with actual distance.
- Adjust calibration values accordingly.
- Repeat tests under realistic robot loading conditions.

---

## Usage Workflow

A typical program should follow this sequence:

### 1. Initialize the robot

```text
Initialise variables
Initialise hardware
```

### 2. Execute movement commands

```text
Move(forward, 30, 40)

Turn(right, 90, 35)

Move(forward, 50, 60)

Turn(left, 90, 35)
```

### 3. Use controlled movement profiles

```text
Move with Acceleration(
    forward,
    100,
    80,
    12,
    20
)
```

The exact block arguments should follow the function definition in the project.

---

## Design Principles

The MAD ONIONS FLL Main Functions library follows several engineering principles:

**1. Modularity**

Movement operations are organized into reusable functions.

**2. Consistency**

Common hardware and movement parameters are centralized.

**3. Precision**

Encoder feedback and gyroscope-based correction support more accurate navigation.

**4. Configurability**

Movement speeds, distances, and calibration parameters can be adjusted without rewriting the movement logic.

**5. Reusability**

Functions are designed to be adapted to different FLL missions and robot configurations.

---

## Credits

**Developed by MAD ONIONS**

FIRST LEGO League Robotics

Repository: [MAD ONIONS / FLL-Main-Functions](https://github.com/MAD-Onions/FLL-Main-Functions)

The library is developed as part of the MAD ONIONS robotics engineering and programming workflow.

---

*Build. Test. Improve. Repeat.*

**MAD ONIONS | Robotics Engineering**
