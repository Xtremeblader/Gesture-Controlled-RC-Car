# Gesture-Controlled RC Car

![Gesture-controlled RC car with its four-wheel chassis, sensor glove, and portable power bank](https://github.com/user-attachments/assets/d00e2cd4-041c-4f30-baa0-9fd57cf68215)

Built by Anirudh Pradeep and Arman Singh

Tilt your hand to drive forward, reverse, or turn. Return it to a neutral position to stop. We built a four-motor RC car that responds to a sensor glove so the driver can steer without gripping a controller or pressing buttons.

## My contribution

I focused on the car hardware. I assembled the chassis, soldered the motor driver boards, and wired the drivers to the car’s ESP32 to control the motors.

During testing, we needed to distinguish a faulty motor from a problem in the power or control circuit. We ran each motor individually on an external supply, then checked the driver wiring and battery connections. We repaired broken motor leads and replaced a damaged battery pack.

## From hand tilt to wheel motion

```mermaid
flowchart LR
    IMU["MPU6050"] -->|I2C| Glove["ESP32-S3 glove"]
    Glove -->|ESP-NOW| Car["ESP32-WROOM-32 car"]
    Sensor["Ultrasonic sensor"] -->|Distance| Car
    Car --> Drive["Motor shield and four DC motors"]
```

We programmed both boards in **Arduino C++**. The glove reads acceleration along two axes and sends one of five commands directly to the car over **ESP-NOW**. The two boards communicate without a Wi-Fi router.

The car decides whether to act on each command. If the front sensor detects an obstacle within **10 cm**, the car blocks forward motion but still lets the driver back away or turn. If the car receives no command for more than **500 ms**, it stops all four motors.

## Gesture calibration

Small hand movements should leave the car stationary. We recorded these readings to choose a **4.5 m/s²** threshold for distinguishing deliberate tilts from a resting hand.

| Hand position | X (m/s²) | Y (m/s²) | Command |
| --- | ---: | ---: | --- |
| Neutral | −0.49 | −0.02 | Stop |
| Tilt forward | 0.01 | −9.09 | Forward |
| Tilt back | −1.04 | 6.90 | Reverse |
| Tilt left | −9.50 | −1.81 | Turn left |
| Tilt right | 9.63 | −0.14 | Turn right |

For example, tilting back raised the Y reading from −0.02 to 6.90 m/s², well above the threshold. The X reading stayed close to zero, so the glove could distinguish reverse from a turn.

## Prototype results

The prototype responded to all five gestures and stopped about 10 cm from an obstacle even when the driver held a forward tilt. We occasionally saw unreliable left or right turns. Restarting both boards restored steering.
