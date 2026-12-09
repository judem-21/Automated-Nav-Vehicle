# ESP32 Autonomous Navigation Vehicle

An ESP32-based autonomous navigation system that guides a mobile vehicle toward a predefined source location, representing the user's static coordinates, using coordinate-based distance evaluation, MQTT communication, and iterative direction searches.

## Overview

The vehicle receives its own coordinates and the target user's coordinates through MQTT. It calculates the distance between the two points using the Haversine formula and controls its motors to determine a direction that progressively reduces the distance to the target.

Instead of relying on a conventional navigation or path-planning algorithm, the system uses an iterative search strategy: the vehicle tests movement in different directions, evaluates the resulting change in distance, selects the best-performing heading, and continues moving along that heading until a better direction is iteratively found.

Additionally, a rule-based speed-control mechanism monitors the reception of vehicle-position updates over MQTT. When the interval since the last received update exceeds a predefined threshold, the system reduces motor speed to limit movement using potentially outdated position information. Normal motor speed is restored when position updates resume.

## Key Features

- ESP32-based autonomous vehicle
- MQTT for sharing vehicle and target coordinates
- Distance calculation using the Haversine formula
- Direction search based on changes in distance to the target
- Clockwise and counter-clockwise movement testing
- Saves the best direction found during the search
- Repeats the search if the vehicle starts moving away from the target
- Configurable destination threshold
- MQTT communication maintained while the motors are running
- Rule-based monitoring of incoming vehicle-position updates
- Automatic motor-speed reduction when position updates are delayed
- Automatic restoration of normal motor speed when updates resume
- PWM-based motor-speed control integrated with the existing navigation algorithm

## System Architecture

```text
                    Target / User
                         |
                         | Target Coordinates
                         v
                     MQTT Broker
                         |
                         v
                       ESP32
                    /         \
                   /           \
          AGV Coordinates    Navigation Algorithm
                 |                  |
                 v                  |
        MQTT Update Monitoring     |
                 |                  |
                 v                  |
        Timestamp Evaluation       |
                 |                  |
                 v                  |
        Rule-Based Decision         |
          (Update Delay)            |
                 |                  |
                 v                  |
        Motor Speed Selection       |
         /             \            |
        /               \           |
   Normal Speed     Reduced Speed   |
        \               /           |
         \             /            |
          v           v             v
                Motor Control
                      ^
                      |
              Direction Selection
                      ^
                      |
              Distance Calculation
                      ^
                      |
              Haversine Formula
                      ^
                      |
              AGV Coordinates
                      |
                      v
              Autonomous Vehicle
                      |
                      | Updated Position
                      v
                 MQTT Broker
                      |
                Distance Evaluation
                      |
               +------+------+
               |             |
           Improving      Worsening
               |             |
               v             v
           Continue       Iterative
           Forward        Direction
                          Search
                             |
                             └------> Direction Selection
```

## Rule-Based Speed Response

The system incorporates an additional rule-based mechanism to account for delays in receiving the vehicle's position updates over MQTT.

The ESP32 records the timestamp of every incoming AGV-coordinate update using its internal `millis()` timer. It continuously evaluates the elapsed time since the most recent update while the motors are operating.

A predefined delay threshold of 3 seconds determines the motor-speed response:

- **Normal operation:** When position updates are received within the specified interval, the motors operate at the normal PWM duty cycle of 255.
- **Delayed updates:** When no new position update is received for more than 3 seconds, the system reduces the PWM duty cycle to 150.
- **Resumption of updates:** When a new position update arrives, the system restores the normal PWM duty cycle.

The speed-control mechanism is integrated into the existing motor-control functions and does not alter the navigation algorithm's direction-selection decisions. It operates as an additional control layer that adjusts motor speed according to the freshness of incoming position information.

The delay threshold and PWM duty-cycle values are configurable and can be calibrated according to communication intervals and motor characteristics.

## Navigation Algorithm

The navigation process consists of an initial forward movement followed by iterative direction testing.

1. **Baseline Movement:** The vehicle moves forward for a predefined duration, and the change in distance to the target is evaluated.

2. **Initial Direction Test:** The vehicle performs an initial counter-clockwise rotation and forward movement to determine whether this heading produces progress toward the target.

3. **Iterative Direction Search:** Depending on the outcome of the initial test, the vehicle performs clockwise or counter-clockwise directional sweeps. Each heading is evaluated based on the resulting change in distance.

4. **Best Direction Selection:** The direction producing the greatest improvement is retained, and the vehicle returns to that heading.

5. **Continue-Forward Mode:** The vehicle continues moving along the saved direction while monitoring the distance to the target.

6. **Direction Re-evaluation:** If the distance increases beyond a predefined threshold, the saved direction is discarded and the iterative search is performed again.

7. **Destination Detection:** The vehicle stops when its calculated distance from the target falls below the configured destination threshold.

Throughout the movement and direction-search operations, the rule-based speed-control mechanism independently monitors MQTT position-update intervals and adjusts the motor PWM duty cycle when necessary.

## Motor Control

The ESP32 controls the vehicle's motors through four output pins corresponding to the forward and backward directions of the two motors.

PWM-based output control allows the motor duty cycle to be adjusted dynamically without modifying the navigation algorithm. The rule-based mechanism selects between normal and reduced duty-cycle values according to the elapsed time since the latest position update.

The implementation assumes that the motor driver supports PWM control on the configured direction inputs; the output configuration must be compatible with the actual motor-driver circuit.
