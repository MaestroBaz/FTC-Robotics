# FTC Reference: 2026-27 Season (BIOBUZZ) for the Software Team

Compiled 2026-11-01, checked against the manual 2026-11-07 (issue 42). Sources: Competition Manual (CM) TU08 dated 2026-11-05 (TU08 changes only G405, R612 and T402), FTC Docs, REV docs, gm0, FtcRobotController v12.0. Items still marked [Verify] are unconfirmed. Check the exact wording in the CM before you quote them to students or judges.

## 1. The season

- Game: BIOBUZZ presented by RTX (FIRST CANOPY season). Kickoff 2026-09-12.
- Two alliances of two robots. Robots collect POLLEN (yellow, about 2.8 in, 40 per match) and NECTAR (about 3.6 in, 8 red + 8 blue), launch them into the alliance HIVE, and place NECTAR into FLOWERS. Enough elements in a CELL tip the HIVE. Each tip scores and releases more NECTAR.
- Robots start touching 4 preloaded POLLEN (CM 10.3.4).
- Match: AUTO 30 s, 8 s transition, TELEOP 2:00. No formal endgame. NECTAR goes into FLOWERS only in the last 60 s (G410, MAJOR FOUL per NECTAR).
- Points (Table 10-2): LEAVE 3 (AUTO). PARK 5, in AUTO and again in TELEOP. LEAVE is judged at the end of AUTO, so a robot parked touching the wall loses LEAVE (Q&A 21). HIVE TIP 20 in AUTO or TELEOP. Ranking points: SWARM, POLLINATOR 1, POLLINATOR 2 (non-Championship thresholds 16 points, 4 tips, 7 tips).
- AprilTags (CM 9.9): 36h11 family, 3.25 in, in clusters of 4 on the bottom of each CELL, facing down toward the tiles. Purpose: navigation and targeting. IDs (Figure 9-17): red far 30-33, red audience 34-37, blue audience 38-41, blue far 42-45.
- LEAVE and PARK, the rule text (CM 10.5.4): LEAVE means the robot "is no longer contacting the perimeter wall". PARK means it is "at least partially in the LOADING ZONE". Both are judged at the end of AUTO. A robot that ends partly inside its LOADING ZONE and off the wall earns both: 8 points.
- Staging (CM 10.3.1): 4 POLLEN in each FLOWER, 4 in each GARDEN, 4 preloaded in each robot. 3 NECTAR in each upward CELL, 5 in each ALLIANCE AREA.
- HIVE calibration (Event Field Setup Guide 12): a HIVE tips with 8 POLLEN, or with 3 POLLEN + 3 NECTAR, in the upward CELL. Software impact: our 4 preloads + the 4 GARDEN POLLEN make one HIVE TIP (20 points) in AUTO.
- Field layout (Event Field Setup Guide 6 and 8): 144 x 144 in, 6 x 6 tiles of 24 in. Columns A to F from the RED wall (A to C = red side), rows 1 to 6 from the audience. Red LOADING ZONE on tile A5 (11 in deep, against the red wall), blue on F2. Red GARDEN on tile A1 (4 POLLEN in a line along the audience wall, from the corner), blue on F6. FLOWERS on the perimeter at about seam 2 of the red wall and seam W of the rear wall, and the 180-degree images on the blue side. HIVE frame in the 4 center tiles.
- The field is point-symmetric, not mirrored: BLUE is RED turned 180 degrees around the center. An AUTO path for BLUE is the RED path turned, not flipped left to right.
- No randomization found this season (fixed staging, CM 10.3.1). Software impact: vision is optional. Encoders, IMU, and launcher velocity control matter more than a camera this year.

Sources:
- Event Field Setup Guide V1.0 (tile coordinates, tape, staging, HIVE calibration): https://ftc-resources.firstinspires.org/ftc/archive/2027/field/eventfieldguide
- https://ftc-resources.firstinspires.org/ftc/game/manual-08
- https://ftc-resources.firstinspires.org/ftc/game/manual-09
- https://ftc-resources.firstinspires.org/ftc/game/manual-10

## 2. Rules every programmer needs (CM Section 12, 10, 11)

- R701: One robot controller. REV Control Hub (only officially supported option), or an Android phone + Expansion Hub. One optional extra Expansion Hub.
- R702: Coprocessor software stays stock. Exception: Limelight 3A, the one reprogrammable vision coprocessor (Table 12-9). Allowed examples: SparkFun OTOS, OctoQuad FTC Edition, HuskyLens, Pixy2. Not allowed: OpenMV, OAK-1, Limelight 3G.
- R707/R708: Only single-sensor UVC webcams supported by the SDK (example Logitech C270). No stereo cameras.
- R503: Max 8 motors and 8 servos total. R505: max 2 motors or 2 servos per hub port.
- R704: No wireless other than the official tools. Disconnect laptops from robot Wi-Fi during matches. R704.D names FTC Dashboard and FTControl Panels with no match-only limit: they stay off at the whole venue, pits and practice fields included. Q&A 26 applies R704.D to Wi-Fi streaming in the pits for a HuskyLens 2 question. The same reading for Dashboard is [Likely]. No continuous video stream. If our code starts FTC Dashboard, it needs a switch to turn it off before we load the robot for an event.
- R705: Name devices `<team#>-RC` and `<team#>-DS`.
- R711: Change the Control Hub Wi-Fi password from the default. Wi-Fi on, Bluetooth off.
- R901/R904: One Driver Station (REV Driver Hub recommended). Wired gamepads only.
- G305 / CM 10.3.3: Select an OpMode and press INIT before the match. An AUTO OpMode needs the 30 s timer enabled on the Driver Station. Tip: `@Autonomous(preselectTeleOp = "Main TeleOp")` loads the TeleOp for the drivers after AUTO.
- G304.H, the rule text: the robot is "fully motionless following completion of OpMode initialization". The rule covers the time after init finishes: from then on, nothing moves until START. Background threads started in init break this rule easily. Team policy is stricter: no movement during INIT at all, so the robot never moves before START.
- G304 A to G: the robot starts fully on its own side (columns A to C for red), touching the perimeter wall, not in the LOADING ZONE, not touching a FLOWER, and touching exactly 4 preloaded POLLEN.
- G402: in AUTO, disrupting the other alliance is a MAJOR FOUL. Crossing to their side (columns D to F for red) is called a risky strategy. Keep AUTO paths on our side.
- R202.F and J: lights that flash faster than 5 Hz, or high-intensity lights left on, invite scrutiny, and the referee may ask the team to turn them off. Keep status lights at 4 Hz or slower.
- G401: No driver interaction from countdown to end of AUTO except pressing start. G403: no powered movement during the transition. G404: no powered movement after TELEOP ends.

Sources: https://ftc-resources.firstinspires.org/ftc/game/manual-11 (G304, G305, G401-G404), https://ftc-resources.firstinspires.org/ftc/game/manual-12 (R rules)

## 3. Awards that reward software

- Control Award: "a team that uses sensors and software to solve game challenges in a creative way." The portfolio lists (A) the control components, (B) the challenge each one solves, (C) the function of each, and shows at least one solution using external feedback (encoders, IMU, vision, color sensor). Full code not required (CM 6.3.7). Session plan for the portfolio page: `follow-up/control-award.md`.
- Think Award: portfolio covers engineering process, lessons learned, comparing choices, or math used in decisions.
- Portfolio (A201): cover page + max 15 pages, US Letter or A4, under 15 MB, content from 2026-01-01 onward, first names and last initials only, no fonts under 10 pt. Judges do not click links or watch videos.
- Judging: at least 2 students in the interview. Coaches do not coach during interviews (A204, A208).

Source: https://ftc-resources.firstinspires.org/ftc/game/manual-06

## 4. AI policy

- CM 6.2: Teams use AI to compose portfolios if they credit it (example footnote: "Portfolio created by Team XXXXX and ChatGPT").
- FIRST blog "Expanding the FIRST Toolbox with Artificial Intelligence" (2023-11-01) encourages AI, including for robot code, with credit and attribution. Judges evaluate what the team accomplished.
- Newest FIRST statement found (checked 2026-11-08): the FRC post "Award Deadlines Approaching" (2026-01-29, by the Vice President of FRC and FTC) permits AI for award submissions and "writing robot code", and tells judges not to rank a team lower for using AI. The post addresses FRC. The 2026-27 FTC manual (CM 6.2) covers portfolios only, and a search of the FTC Game Q&A turned up no AI answer. [Verify] FTC robot code: no FTC-specific 2026-27 statement found. Until one appears, follow the 2023 post and the FRC post: use AI, credit AI, explain every line.
- CM 1.4.3 on mentors: involvement is "however much is needed to inspire the youth on the team." Students need to own and explain the robot in judging.
- Team takeaway: banning AI goes against FIRST guidance and does not work. The rule we enforce: no code merges unless the author explains every line in review.

Sources:
- https://ftc-resources.firstinspires.org/ftc/game/manual-01
- https://community.firstinspires.org/expanding-the-first-toolbox-with-artificial-intelligence
- https://www.firstinspires.org/community-blog/2026-award-deadlines-approaching (FRC, 2026-01-29)
- https://ftc-resources.firstinspires.org/ftc/game/manual-06
- Official CM chatbot: https://ftc-cmchatbot.firstinspires.org/

## 5. Hardware

- REV Control Hub: main controller, built-in IMU (BHI260AP since Sept 2022), 4 motor ports, 6 servo ports, digital, analog, I2C, USB, Wi-Fi.
- REV Expansion Hub: more ports. Hubs shipped after 2021-12-01 have no IMU. Use the Control Hub IMU.
- REV Driver Hub: the Driver Station device. Gamepads plug in by USB.
- Servo signal: the SDK sends a 600 us pulse at servo position 0 and 2400 us at 1 (PwmRange default, RobotCore 12.0). Devices that read a servo pulse map onto this range.
- goBILDA RGB Indicator Light (3118-0808-0002): a status light on a servo port, configured as type Servo. Below 1100 us (position 0.278) it is off, above 1900 us (0.722) solid white, and between them it walks through the colors. Daisy-chained lights act as one.
- Firmware: use REV Hardware Client 2 (Windows 10/11, macOS 15+, Ubuntu 24.04). The original Hardware Client is end of life. Devices need 26.x.x firmware. Devices on 2025 or older firmware go through Recovery Mode first.

Links:
- Control Hub: https://docs.revrobotics.com/duo-control/control-system-overview/control-hub-basics
- Control Hub getting started: https://docs.revrobotics.com/duo-control/menu/control-hub-gs
- Expansion Hub: https://docs.revrobotics.com/duo-control/control-system-overview/expansion-hub-basics
- Driver Hub: https://docs.revrobotics.com/duo-control/menu/driver-hub-gs
- Hardware Client 2: https://docs.revrobotics.com/rev-hardware-client-2/rhc2/overview.md

## 6. Software stack

- SDK: FtcRobotController v12.0 (2026-09-12), the official 2026-27 release. Needs Android Studio Narwhal 3 Feature Drop or later. If Android Studio offers to downgrade the Android Gradle Plugin, decline.
- Breaking change in v12.0: AprilTag clusters. Old code looping over `AprilTagDetection` no longer compiles. New code checks `instanceof AprilTagSingleDetection` or `AprilTagClusterDetection`. Guide: https://ftc-docs.firstinspires.org/apriltag-clusters. Expect AI-written AprilTag code from older examples to fail.
- Other new SDK features: gamepad edge detection (`gamepad1.leftBumperWasPressed()`, sample `ConceptGamepadEdgeDetection`), `@Utility` OpModes, Pinpoint v2 support.
- Repo layout: students write only in `TeamCode/src/main/java/org/firstinspires/ftc/teamcode`. Samples live in `FtcRobotController/src/main/java/org/firstinspires/ftc/robotcontroller/external/samples`. To use a sample: copy into TeamCode, rename, change the annotation name, delete `@Disabled`.
- Tool choice: FTC Docs recommends Blocks for starters, OnBot Java for basic Java, Android Studio for advanced users. Our team uses Android Studio because the Git and pull-request workflow needs it.
- Laptop tip: the robot Wi-Fi has no internet. Deploy over the USB-C cable to the Control Hub to keep the laptop on school Wi-Fi, or commit and push before you join robot Wi-Fi.

Links:
- SDK repo: https://github.com/FIRST-Tech-Challenge/FtcRobotController
- Releases: https://github.com/FIRST-Tech-Challenge/FtcRobotController/releases
- Javadoc: https://javadoc.io/doc/org.firstinspires.ftc
- FTC Docs Android Studio tutorial: https://ftc-docs.firstinspires.org/en/latest/programming_resources/android_studio_java/Android-Studio-Tutorial.html
- Choosing a language: https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/choosing_program_lang/choosing-program-lang.html
- Hardware configuration: https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/index.html
- Forum: https://ftc-community.firstinspires.org/

## 7. SDK samples worth teaching (all in v12.0)

| Topic | Sample |
|---|---|
| OpMode skeleton | BasicOpMode_Linear |
| Mecanum TeleOp | BasicOmniOpMode_Linear |
| Field-relative mecanum | RobotTeleopMecanumFieldRelativeDrive |
| Auto by time | RobotAutoDriveByTime_Linear |
| Auto by encoder | RobotAutoDriveByEncoder_Linear |
| Auto by gyro | RobotAutoDriveByGyro_Linear |
| One shared hardware class | externalhardware/RobotHardware.java + ConceptExternalHardwareClass |
| IMU | SensorIMUOrthogonal |
| Color sensor | SensorColor |
| Distance sensor | SensorREV2mDistance |
| Touch sensor | SensorTouch, SensorDigitalTouch |
| Odometry | SensorGoBildaPinpoint, SensorSparkFunOTOS |
| Bulk reads | ConceptMotorBulkRead |
| Telemetry | ConceptTelemetry |
| Gamepad edges | ConceptGamepadEdgeDetection |
| AprilTag | ConceptAprilTagEasy, ConceptAprilTag, ConceptAprilTagLocalization |
| Color vision | ConceptVisionColorSensor, ConceptVisionColorLocator_Circle |
| Limelight 3A | SensorLimelight3A |

The RobotHardware sample is FIRST's own model for structure: one plain class, private motors, an `init()` method, helper methods. No inheritance tree, no threads. Use it as the template for our code.

## 8. Sensors and how code reads them

| Sensor | Code |
|---|---|
| Built-in IMU | `hardwareMap.get(IMU.class, "imu")`, `new RevHubOrientationOnRobot(logo, usb)`, `imu.getRobotYawPitchRollAngles().getYaw(AngleUnit.DEGREES)` |
| REV Color Sensor V3 | `hardwareMap.get(NormalizedColorSensor.class, "color")`, `getNormalizedColors()`. Distance: `((DistanceSensor) color).getDistance(DistanceUnit.CM)` |
| REV 2m Distance | `hardwareMap.get(DistanceSensor.class, "dist")`, `getDistance(DistanceUnit.MM)` |
| Touch sensor | `TouchSensor.isPressed()`, or `DigitalChannel.getState()` where false means pressed |
| Motor encoder | `motor.getCurrentPosition()`, `RUN_TO_POSITION`, `DcMotorEx.getVelocity()` |
| REV Through Bore Encoder | Plugs into a motor encoder port. Incremental only (REV docs). Read the count through the paired motor's `getCurrentPosition()` (gm0, not yet tested on our hardware) |
| goBILDA Pinpoint | `hardwareMap.get(GoBildaPinpointDriver.class, "pinpoint")`, set offsets and pod type, call `update()` each loop, then `getPosition()` |

| SparkFun OTOS | Optical tracking sensor, driver since SDK 9.2, sample `SensorSparkFunOTOS`. Mounts about 10 mm above the tiles. Calibrate the linear and angular scalars, or expect 3 to 5% error. |

Tracking in AUTO, cheapest fix first (lab tab 8 shows the ladder):
1. Tape-check COUNTS_PER_INCH: command 48 in, measure, fix. Strafing slips more and needs its own constant.
2. Ramp the drive power. A hard start spins the wheels and the encoders count turns the robot never made.
3. Hold heading with the IMU and the team PIDController (SDK sample `RobotAutoDriveByGyro_Linear`).
4. Odometry: goBILDA Pinpoint (driver since SDK 10.3, about $80 alone or $280 with two pods) or SparkFun OTOS (about $85, R702 allows it). Session plan: `follow-up/odometry.md`.

AprilTag localization (`robotPose`, since SDK 10.0) does not fit BIOBUZZ: the SDK 12.0 notes say the tags move this season, so they are not an absolute field reference. Use them for aiming at the HIVE.

Path following: a waypoint list on the go-to-point loop, no library, after the odometry session. Session plan: `follow-up/path-following.md`. Road Runner and Pedro Pathing only when the switch rule in that plan passes. LEAVE + PARK needs two moves and a turn.

REV sensor docs: https://docs.revrobotics.com/duo-control/sensors/i2c/imu

## 9. Vision

- VisionPortal hosts processors: AprilTagProcessor, ColorBlobLocatorProcessor (Color Locator), PredominantColorProcessor (Color Sensor).
- Webcams: UVC only. Built-in calibration for Logitech C270 (640x480 only), C920 (several resolutions), C310, LifeCam HD-3000, goBILDA USB camera. Other cameras need calibration for AprilTag pose.
- Limelight 3A: class `Limelight3A`, plugs into Control Hub USB. `getLatestResult()` never returns null, so check `isValid()`.
- This season: the camera helps with targeting the HIVE, not with randomization. Lower priority for the crash course. Session plan: `follow-up/vision.md`.

Links:
- Vision overview: https://ftc-docs.firstinspires.org/en/latest/programming_resources/vision/vision_overview/vision-overview.html
- AprilTag: https://ftc-docs.firstinspires.org/en/latest/apriltag/index.html
- Color processing: https://ftc-docs.firstinspires.org/en/latest/color_processing/index.html
- Webcams: https://ftc-docs.firstinspires.org/en/latest/apriltag/vision_portal/visionportal_webcams/visionportal-webcams.html
- Limelight FTC API: https://docs.limelightvision.io/docs/docs-limelight/apis/ftc-programming

## 10. REV learning material

- Hello Robot (OnBot Java, concepts transfer to Android Studio): https://docs.revrobotics.com/duo-control/hello-robot-java/welcome
- 2026-27 REV DUO FTC Starter Bot: https://docs.revrobotics.com/ftc-kickoff-concepts/home/2026-27-rev-duo-ftc-starter-bot
- Starter Bot programming (TeleOp and Auto): https://docs.revrobotics.com/ftc-kickoff-concepts/home/programming-teleop-and-auto
- The Starter Bot code (`REVStarterBotJava2026`, `REVStarterBotJavaAuto2026`) is one OpMode with plain helper functions (`arcadeDrive`, `intakeControls`, `flywheelControls`) and flywheel velocity control. Good model of the level our code should sit at. Available on the REV docs pages, not on GitHub.
- REV's GitHub org (github.com/REVrobotics) holds mostly FRC code. No FTC starter bot repo exists there.

## 11. Community tools

| Tool | Use for us |
|---|---|
| Game Manual 0, https://gm0.org/en/latest/docs/software/index.html | Main reference. Mecanum, encoders, bulk reads, state machines, control loops |
| FTC Dashboard | Tuning tool for the lab at school. Off at the whole venue, pits included (R704.D, Q&A 26) |
| Road Runner, Pedro Pathing | Path following. Not for this course. Revisit when the switch rule in `follow-up/path-following.md` passes |
| FTCLib | Unmaintained since 2024 and adds command-based abstraction. Avoid |

## 12. Why no threads

- gm0: every hardware call takes a lock on the hub's USB connection, so "multithreading hardware calls is at best not helpful and typically harmful to performance." Each call takes about 2 ms on a Control Hub.
- Ryan Brott (author of Road Runner and FTC Dashboard): threads cannot raise hardware throughput, they add unpredictable latency, and exceptions inside threads disappear silently.
- SDK README: threads still running after STOP cause the app to log an error and force a restart.
- Replacement: one loop, short non-blocking code, state machines with `ElapsedTime`, and bulk reads in AUTO mode.

Sources:
- https://gm0.org/en/latest/docs/software/adv-control-system/sdk-communication.html
- https://gist.github.com/rbrott/83c8c54dc1776fb91f2c2000af92ec29
- https://gm0.org/en/latest/docs/software/concepts/finite-state-machines.html
- https://gm0.org/en/latest/docs/software/tutorials/bulk-reads.html
