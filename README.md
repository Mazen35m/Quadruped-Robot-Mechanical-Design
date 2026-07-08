# Quadruped Robot Preliminary Mechanical Design

This repository contains the preliminary mechanical design specifications for a simple quadruped robot, focusing on the fundamentals of standing, walking, and mechanical stability.

---

### 1. Body and Chassis Design
* **Shape:** A simple rectangle acting as the central base (Chassis).
* **Material:** It is preferable to use lightweight and rigid materials like aluminum, or 3D print the chassis (using PLA or PETG) to reduce the overall weight.
* **Weight Distribution:** The chassis must be symmetrical to ensure the battery and microcontroller (like Arduino or Raspberry Pi) are centered perfectly, simplifying balance calculations.

---

### 2. Leg Design
* **Type:** We will adopt the "Mammalian" design where the knee bends forward or backward like real dogs, rather than a sprawling (spider-like) design.
* **Parts:** Each leg consists of two main links:
    * **Thigh:** The upper link connected to the robot's body.
    * **Calf:** The lower link ending with the foot.
* **Feet:** A rubber material must be added to the end of the calf (the contact point with the ground) to increase friction and prevent slipping.

---

### 3. Number of Joints and Degrees of Freedom (DOF)
To make the robot capable of walking forward, backward, and standing, we need a minimum number of degrees of freedom:
* **2 Degrees of Freedom (DOF) per leg:** 
    * **Hip Pitch:** To move the leg forward and backward.
    * **Knee Pitch:** To bend the leg and lift it off the ground.
* **Total:** 8 degrees of freedom (8 joints) for the entire robot. 
*(Note: To add the ability to turn left and right smoothly, a third joint (Hip Roll) can be added to each leg, making the total 12 DOF, but for simplicity, we will stick to 8).*

---

### 4. Motor Selection
* **Ideal Type:** Servo motors are the best choice for beginners because they have an internal position control system and do not require external encoders.
* **Recommendation:** **MG996R** motors. These are standard servo motors with metal gears, providing good torque at a low cost and can withstand minor mechanical shocks.

---

### 5. Preliminary Torque Calculation (Hip Joint)
To calculate the maximum torque that the hip joint will withstand, we will assume the worst-case dynamic scenario: the robot is standing on only two legs, and the leg is fully extended horizontally (a theoretical case to ensure maximum design safety).

#### Given Assumptions:
* Total robot mass: 2 kg.
* Mass supported by one leg in the worst case ($m$): 1 kg.
* Length of the extended leg ($L$): 0.15 meters (15 cm).
* Gravity acceleration ($g$): $9.81 m/s^2$.

#### Mathematical Equation for Torque:
$$\tau = F \times L$$
$$F = m \cdot g$$
$$\tau = m \cdot g \cdot L$$

#### Substitution:
$$\tau = 1 \cdot 9.81 \cdot 0.15 = 1.4715 N\cdot m$$

To convert torque to the common servo unit (kg.cm):
$$1 N\cdot m \approx 10.197 kg\cdot cm$$
$$\tau \approx 1.4715 \times 10.197 \approx 15 kg\cdot cm$$

* **Conclusion:** A servo motor with a torque of no less than **15 kg.cm** must be selected. The MG996R motor provides about 11 kg.cm, which means we must either reduce the robot's weight, shorten the legs, or use stronger motors to ensure they do not burn out.

---

### 6. Stability and Center of Gravity
* **Center of Gravity (CoG):** Should be at the geometric center of the robot.
* **Support Polygon:** The imaginary geometric shape formed between the contact points of the robot's feet with the ground.
* **Stability Condition:** To prevent the robot from falling, the vertical projection of the Center of Gravity (CoG) must always fall *inside* the support polygon.

---

### 7. Proposed Walking Gait
The best way to start is the **Creep Gait** or Static Walking:
* **Mechanism:** The robot moves by lifting only one leg at a time while the other three legs remain firmly on the ground.
* **Advantage:** This method ensures that the support polygon is always a triangle, making it easy to keep the center of gravity inside this triangle, completely preventing the robot from falling without the need for complex balance sensors.

---

### 8. Expected Mechanical Issues
* **Backlash:** The gears inside cheap servo motors may have small gaps, causing the robot's legs to jitter slightly or not stand with perfect precision.
* **Motor Overheating:** When the robot stands for a long time with bent knees, the motors exert continuous effort to resist gravity, which can lead to overheating and damage. This can be solved by designing the leg angles to be as straight as possible during static standing.
* **Foot Slippage:** If the surface is smooth, the legs will slip when trying to push the robot forward. (Solved by adding rubber tips as mentioned in the leg design section).
