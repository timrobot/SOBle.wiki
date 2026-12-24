# Getting Started

The SO101 Platform is a four-wheeled differential-drive mobile base with an SO101 arm mount, optional camera, and BLE teleop from your PC. After assembly, most people interact with the robot through **Plugboard** — open a scene on the real robot, pair over BLE, and drive the base, map joints, and view sensors in real time.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/Platform.jpg" width="100%" alt="SO101 Platform"/>
      <br/><em>Physical robot</em>
      <br/><sub>Image and design attributed to @BIO-SS</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/PlugboardScene.png" width="100%" alt="Plugboard"/>
      <br/><em>Plugboard</em>
    </td>
  </tr>
</table>

Plugboard is located at [**timrobot.github.io/SOBle**](https://timrobot.github.io/SOBle). Before connecting in Chrome, first enable the Bluetooth flags in `chrome://flags`. In the steps below, we explain how to build the platform which is used in SOBle.

### Source the Parts

To build the SO101 Platform, follow the [SOBle README Parts Table](https://github.com/timrobot/SOBle#sourcing-parts). It contains the bill of materials with buy links, along with optional Raspberry Pi + camera parts as well. Print files assume roughly 1–2 kg of PLA. We highly recommend a printer with a bed size of at least 200mm x 200mm.

The **SO101 follower arm** (Feetech servos and controller) are purchased separately from the platform electronics in that table. You can find those parts [here](https://github.com/TheRobotStudio/SO-ARM100).

### Assembly

Once parts are ready, follow the step-by-step [**Assembly Guide**](Assembly-Guide).
