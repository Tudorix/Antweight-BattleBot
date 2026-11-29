# Hedgehog — 500g Antweight Combat Robot

## Project Overview

Hedgehog is my combat robot, built for the 2026 RoboChallenge competition. It is a 500g vertical spinner designed to drive both right-side up and upside down.

The main goals of the project were to build a compact and reliable robot while keeping the design relatively simple and within the 500g weight limit.

![Antweight-BattleBot](Media/cover.jpeg)

## Technical Specifications

- **Weight:** ~500g
- **Drive:** 2× N20 500 RPM motors
- **Weapon:** Vertical spinner
- **Weapon Motor:** A2212 1400KV brushless motor
- **Weapon Transmission:** Belt drive, 13T → 25T pulley (1.92:1 reduction)
- **Chassis:** 3D-printed Nylon PA6/66
- **Side Armor:** TPU 95A
- **Wheels:** TPU 95A
- **Battery:** 2S LiPo

# Progress

## The Drivetrain

I started by designing the robot's frame in CAD, taking material strength, weight, and component placement into consideration while trying to make the robot as compact as possible.

The frame is 3D-printed from Nylon PA6/66, a material I found to be strong, rigid, impact-resistant, and relatively affordable.

The drivetrain uses two N20 500 RPM motors. The wheels are printed from 95A TPU and have a radius larger than half the thickness of the robot. Because of this, they extend past both the top and bottom of the chassis, allowing Hedgehog to drive both right-side up and upside down.

*[Drivetrain CAD / photo]*

The side armor is also made from TPU 95A. I chose a flexible material to help absorb energy from impacts instead of transferring all of it directly into the chassis.

Instead of using solid blocks of TPU, I designed the armor with multiple spike-like structures. This allows individual sections to deform during an impact rather than transferring the force through the entire armor.

These spikes are also the reason I named the robot **Hedgehog**.

*[Side armor photo]*

## The Weapon

The weapon is constructed from four steel plates sandwiched between Nylon spacers and held together using two long screws.

I decided to use a belt-driven weapon to reduce the amount of shock transferred directly to the brushless motor during impacts.

Initially, I considered manufacturing the weapon from a single solid block of steel. However, this proved difficult to manufacture, expensive, and, most importantly, too heavy for a 500g robot.

The final design instead uses stacked steel plates with two sharp impact points, allowing the weapon to remain relatively light while providing more effective contact with opposing robots compared to the initial, duller design.

*[Weapon CAD / assembly photo]*

The weapon transmission uses a **13-tooth motor pulley** and a **25-tooth weapon pulley**, resulting in:

**25 / 13 ≈ 1.92:1 reduction**

This increases the torque available at the weapon while reducing its rotational speed.

The maximum weapon speed is approximately **5200 RPM**. During testing, this speed provided a good compromise between weapon energy and robot stability, without causing excessive gyroscopic effects during turns.

*[Weapon spin-up video / GIF]*

# Challenges

## 1. Printing PA6/66

Printing the Nylon components was one of the main manufacturing challenges of the project.

The biggest problems were warping and poor adhesion to the print bed. I improved this by adding larger brims and using additional bed adhesion.

I also found that increasing the printing temperature and reducing cooling resulted in cleaner and more consistent Nylon parts.

## 2. Space and Weight Management

Keeping the robot both compact and under the 500g weight limit was another major challenge.

Some of the electronic components I had available, especially the ESCs and the FS-i6 receiver, were relatively large and difficult to fit inside a chassis thin enough to maintain the robot's ability to drive upside down.

One of the solutions was shortening the ESC cables. This reduced unnecessary weight and made cable management significantly easier, allowing all the components to fit inside the chassis.

*[Internal electronics photo]*

# Possible Improvements

## 1. Smaller Electronics

The current electronic components could be replaced with smaller and lighter alternatives.

The weight saved could then be used for a heavier weapon, additional armor, or a stronger chassis.

## 2. Carbon Fiber Top and Bottom Plates

The current top and bottom plates are made from the same Nylon material as the chassis.

A future version could use thin carbon fiber plates instead, potentially reducing weight while maintaining good stiffness and strength.

## 3. Better Wheels

The current TPU wheels work reasonably well, but they lack grip on some surfaces.

A future improvement would be to manufacture silicone tires or wheels, which could provide significantly better traction.

## 4. Better Motors

I want to use better and more reliable motors for both the weapon and the drivetrain to improve performance and achieve higher speeds.

# Demo

*[Competition / driving / weapon test video]*

# RoboChallenge 2026

Hedgehog was designed and built for the **500g combat robot category at RoboChallenge 2026**.

Unfortunately, the weapon motor burned out after the first hit, and I didn't have a functional backup.

However, I got the chance to meet some really talented and cool people at the event who gave me valuable feedback and helped me understand what went wrong and what I could still improve.

I'm really excited for the next antweight competition, where I hope to compete with **Hedgehog V2**!

*[Competition photos / results]*
