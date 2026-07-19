# Getting Started

The SO101 Platform is a four-wheeled differential-drive mobile base with an SO101 arm mount, optional camera, and BLE teleop from your PC. After assembly, most people interact with the robot through the **SO101 Platform 3D Viewer** — connect a USB leader arm, pair over BLE, and drive the base, map joints, and view sensors in real time.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/Platform.jpg" width="100%" alt="SO101 Platform"/>
      <br/><em>Physical robot</em>
      <br/><sub>Image and design attributed to @BIO-SS</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/AppPreview.png" width="100%" alt="SO101 Platform 3D Viewer"/>
      <br/><em>3D Viewer app</em>
    </td>
  </tr>
</table>

The viewer is located at [**timrobot.github.io/SOBle**](https://timrobot.github.io/SOBle). Before connecting in Chrome, first enable the Bluetooth flags in `chrome://flags`. In the steps below, we explain how to build the platform which is used in SOBle.

### Source the Parts

To build the SO101 Platform, follow the [SOBle README Parts Table](https://github.com/timrobot/SOBle#sourcing-parts). It contains the bill of materials with buy links, optional Raspberry Pi + camera parts, and pointers to the 3D print files in [STL/](https://github.com/timrobot/SOBle/tree/master/STL/). Print files assume roughly 1–2 kg of PLA. We highly recommend a printer with a bed size of at least 200mm x 200mm.

The **SO101 follower arm** (Feetech servos and controller) are purchased separately from the platform electronics in that table. You can find those parts [here](https://github.com/TheRobotStudio/SO-ARM100).

### Assembly

Once parts and prints are ready, follow the step-by-step [**Assembly Guide**](Assembly-Guide).

---

## Tutorials

| # | Tutorial |
| --- | --- |
| 1 | [Detecting an AprilTag cube from camera](ATagDetection) |
| 2 | [Getting the pose of an AprilTag cube](ATagPose) |
| 3 | [Visualizing the pose of an AprilTag (optional)](ATagPoseViz) |
| 4 | [Facing AprilTag using wheels](FaceATagWheels) |
| 5 | [Facing AprilTag using arm](FaceATagArm) |
| 6 | [Moving arm to AprilTag cube (2D plane)](MoveArmToATag2D) |
| 7 | [Grabbing AprilTag cube](GrabATagCube) |
| 8 | [Finding pose of camera relative to AprilTag landmark](ATag2CamPose) |
| 9 | [Mapping AprilTag landmarks on 2D](ATagMap) |
| 10 | [Getting incremental position (IMU-wheel odometry)](ImuWheelOdometry) |
| 11 | [Path planning](PathPlanning) |
| 12 | [Adjusting position (2D) using TagSLAM-odometry fusion](ATagLocalizeFusion) |
