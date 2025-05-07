# PADME Target Notes

These notes serve as a practical guide for operating the PADME target system. The first section describes how to set up the hardware connections, including cabling, power supplies, digitizer, network, and control systems, with illustrative pictures provided where useful. The second section focuses on the currently adopted Ethernet-based control system, detailing its functionalities, software interface, monitoring tools (including camera and position tracking), and usage instructions. The third section explains how to control the target movement using the legacy CAN-USB controller, although this is no longer the standard. 

All the credentials needed are written on the "target pc access" ELog entry of 07.05.2025

## Table of Contents

- [Hardware Set-Up and Connections](#hardware-set-up-and-connections)
- [Ethernet-Controlled Motor Controller](#ethernet-controlled-motor-controller)
- [CAN-USB Motor Controller](#can-usb-motor-controller)

---

## Hardware Set-Up and Connections

The Active Diamond Target detector area is the one between the DHSTB002 BTF magnet and the PADME magnet. The Run IV target position has been moved downstream by 30 cm. Starting from the gate valve of the beam pipe, there are 2 components before the PADME vacuum chamber: the bellow and the cross, where the target is. 
The whole target front-end electronics is inside one of the cross arms, namely on the door side. The target can be moved in and out of the beam line with a system of a Pfeiffer and Nanotec stepper motor, controlled with a Nanotec motor controller (USB-Can controller during first 3 runs and an ethernet controlled one during Run IV). A small camera and a Gefran Transducer are installed for movements monitoring.

The system is powered by two HV power supplies: one for the target at -250 V and one for the motors at 24 V. This is based on the N5 controller manual:

[Download Nanotec documentation](https://www.nanotec.com/eu/it/prodotti/1599-n5-1-2-controllo-motore-per-canopen)


## Ethernet-Controlled Motor Controller

The N5 Nanotec controller is managed using Plug&Drive (Windows) on the Target PC. For remote control, use Team Viewer application
  
[Download TeamViewer](https://www.teamviewer.com/it/)

In order to really control the motor, the procedure consists in connecting the controller, setting the proper configuration values and do operations using NanoJ codes or directly the graphic interface. NanoJ codes are written in a syntax similar to Java and C++ (here a reference
[Reference - NanoJ code](https://www.nanotec.com/eu/en/knowledge-base-article/nanoj-v2-library)

**Reminders:**

- After changing values in the GUI, click **Apply** and **Save**.
- Monitor camera at: [http://192.168.62.106:8080](http://192.168.62.106:8080)
- DCS Monitor: [http://l0padme3.lnf.infn.it:9090/dcs](http://l0padme3.lnf.infn.it:9090/dcs)

### Position References

- **On-beam:** 5.15 cm / 170 (potentiometer)  
- **Out-of-beam:** 0.2 cm / 871 (potentiometer)

### Potentiometer Calibration

The potentiometer has a 100 μm precision. Active range: 7.5 cm. Mechanical range: 8.5 cm.  
Initial calibration (05.05.2025):

$$
\Delta V = -141.7671 \cdot x + 899.3565
$$

Where \( \Delta V \) is the read voltage, \( x \) is position on the ruler.

[Gefran Transducer Info](https://www.gefran.it/prodotti/sensori-di-posizione/potenziometri/pa1-potenziometro-con-stelo/)

### End-of-Run Info

Mechanical stops:
- Out-of-beam: beyond 0 cm, approx. 900 (potentiometer)
- On-beam: above 5.8 cm, approx. 50 (potentiometer)

If hit, reboot the system.

### Procedure

1. Launch Plug&Drive software
2. Connect to IP: `192.168.62.200`
3. Verify setup under **Setup → Drive** and **Setup → Current**
4. Check motor and brake parameters...


###
**Author:** M. Mancini, for more information marco.mancini@lnf.infn.it

