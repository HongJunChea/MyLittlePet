# My Little Pet

**My Little Pet** is my final-year project (FYP), a Windows exercise game built with Unity for lower-limb rehabilitation practice. A wearable motion sensor turns each exercise into something your virtual pet can do, such as catching a ball, balancing on a cushion, or following a garden trail.

[**Download My Little Pet for Windows x64**](https://github.com/HongJunChea/MyLittlePet/releases/latest)

![The main menu shows Alex's first-time guide, the cat companion, and the Start, Pets, and Progress buttons](docs/screenshots/main-menu.png)

## Start your first session on Windows

1. Download the **Windows x64 ZIP** from **Assets** on the [latest release](https://github.com/HongJunChea/MyLittlePet/releases/latest).
2. Extract the whole ZIP into a folder. Open that folder and run `MyLittlePet.exe`. Keep the data folder and the other extracted files beside the executable.
3. On your first visit, Alex introduces **Start**, **Pets**, and **Progress**. You can replay the tour with **Guide** or click your pet to see it react.
4. Choose **Start**, then try **Chapter 1: Ball Play** on **Easy**. Select **Start selected level**.
5. On the sensor setup screen, select **Keyboard mode**, **Continue in simulation**, or **Use keyboard simulation**, depending on the chapter. For motion controls, [prepare the wearable and connect it in the game](#set-up-the-wearable-with-arduino).
6. Read the goals, watch the movement demonstration, and try the unscored practice. Start the scored round when you are ready. The results screen shows your score, stars, and coins earned.

![The chapter selection screen shows Ball Play on Easy, including the exercise goals and where the sensor goes](docs/screenshots/chapter-selection.png)

## Set up the wearable with Arduino

### The XIAO nRF52840 Sense has a built-in motion sensor

| What you need | How it is used |
| --- | --- |
| **Seeed Studio XIAO nRF52840 Sense** | The **Sense** model includes an LSM6DS3TR-C six-axis IMU with an accelerometer and gyroscope. The IMU is already wired to the microcontroller on the board. |
| **One or two boards** | Chapters 1 to 3 use one board. Chapter 4 uses two, with one on each thigh. |
| **A USB-C data cable and Arduino IDE 2** | Use Arduino IDE to compile the sketch and a USB connection to upload it to the XIAO. Use a cable that can carry data. |
| **A strap and a power source for each board** | Keep the sensor flat against your leg and powered while you play. A USB power bank is one way to power it without keeping the computer cable attached. |
| **A Windows PC with Bluetooth Low Energy (BLE)** | The game receives motion data wirelessly once the sketch is running. |

[Seeed's XIAO nRF52840 Sense setup guide](https://wiki.seeedstudio.com/XIAO_BLE/)

### Install the board package and compile the sketch

1. Install [Arduino IDE 2](https://www.arduino.cc/en/software/). In the IDE, open **File > Preferences**. Add this address to **Additional Boards Manager URLs**.

   ```text
   https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json
   ```

2. Open **Boards Manager**, search for **Seeed nRF52 mbed-enabled Boards**, and install version **2.9.3**.
3. Open **Library Manager** and install **ArduinoBLE 2.1.0** and **Seeed Arduino LSM6DS3 2.0.7**. These are the versions used to verify the sketch.
4. In this GitHub repository, choose **Code > Download ZIP** and extract it. Open [`MyLittlePetUsbImu.ino`](firmware/MyLittlePetUsbImu/MyLittlePetUsbImu.ino) in Arduino IDE. Keep it inside the `MyLittlePetUsbImu` folder.

   The supplied sketch uses the following settings. Leave them as supplied for a board that advertises as `GAIT-THIGH`. The same sketch works for all four chapters, including both boards in Chapter 4.

   ```cpp
   #define SEGMENT SEG_THIGH
   #define SENSOR_ROLE ROLE_SINGLE
   ```

5. Plug in the XIAO by USB. Under **Tools > Board**, choose **Seeed XIAO nRF52840 Sense** from the mbed-enabled package, then choose the board's **COM** port under **Tools > Port**.
6. Click **Verify** to compile. When that succeeds, click **Upload** to program the board. For Chapter 4, repeat the upload on the second board. Close **Serial Monitor** if it is open.
7. Power each board and keep it still for about three seconds after startup as it measures the gyroscope's resting offset. Leave the board powered while playing.

The **COM** port is for uploading the sketch. The game discovers the running sensor over **BLE**. Turn on Bluetooth in Windows and use the connection screen in My Little Pet to find the board directly.

[Arduino's guide to verifying and uploading a sketch](https://support.arduino.cc/hc/en-us/articles/4733418441116-Upload-a-sketch-in-Arduino-IDE)

### Connect and calibrate in My Little Pet

On the main menu, select **Start**, choose a chapter and difficulty, then select **Start selected level**. Use the placement picture on the setup screen and follow the steps below.

| Chapter | Placement | Position when you calibrate |
| --- | --- | --- |
| **1. Ball Play** | One sensor on the front of your lower leg | Sit with the lower leg resting naturally and keep it still. |
| **2. Steady Together** | One sensor on the front of your thigh, above the knee | Stand upright with both feet down. |
| **3. High-Five Jump** | One sensor on the front of your thigh, above the knee | Stand upright with both feet down. |
| **4. Follow the Pawprints** | One sensor on the front of each thigh | Stand upright with both feet down and keep both legs still. |

**Chapters 1 to 3**

1. Select the Bluetooth name used by your firmware. The supplied sketch uses **GAIT-THIGH**, even when you wear the board on the lower leg for Ball Play. Choose **GAIT-SHANK** if your board was flashed with `SEGMENT` set to `SEG_SHANK`.
2. Click **Connect** and wait for **Live BLE data**.
3. Take the resting position listed above, click **Calibrate**, and hold still for about two seconds.
4. When the status shows **Ready**, select **Start training**. Follow the demonstration and practice to check that the game responds to your movements.

![Ball Play sensor setup showing lower-leg placement and a connected GAIT-SHANK board ready to calibrate](docs/screenshots/sensor-setup-ball-play.jpg)

The Ball Play recording shows a board flashed as **GAIT-SHANK**. With the supplied default, select **GAIT-THIGH** on the same screen.

**Chapter 4**

1. Power both boards and keep them near the computer. Switch off any spare compatible boards so the game finds the intended pair.
2. Click **Connect both**. The game discovers the pair automatically. Both boards can use the same Bluetooth name.
3. Once both are connected, stand upright with both feet down, click **Calibrate both**, and hold still for about two seconds.
4. At **2 / 2 ready**, select **Start training**. Use the practice round to check the left and right cues. If raising one leg moves the opposite side on screen, swap the two boards between your thighs and calibrate again.

![Follow the Pawprints setup shows one device on each thigh and both sensors ready before training](docs/screenshots/sensor-setup-pawprints.jpg)

If you change the sensor's position or reconnect it during a session, calibrate again from the resting position before you continue.

## Four chapters turn movements into games

Each chapter offers **Easy**, **Medium**, and **Hard**. The chapter screen previews what changes with difficulty, such as the target angle, hold time, repetition count, or timing window. The movement cues and your pet's reactions tell you when to move, hold, lower, or switch sides. Use **Pause** during training when you need to stop, then resume from the pause menu. **Settings** lets you adjust music and sound effects.

### 1. Ball Play · Seated knee extension

Extend your lower leg from a seated position and hold at the target to send the ball to your pet. Lower your leg when prompted to finish the repetition and reset for the next one. The HUD shows your extension, hold confirmation, and repetition count.

**Keyboard simulation:** Hold **Space** to extend the leg. Release **Space** to lower it.

![Ball Play shows the seated character, the ball, and the repetition and hold indicators](docs/screenshots/ball-play.png)

### 2. Steady Together · Supported balance

Lift your knee into the supported position and hold steady as your pet balances. The game tracks valid hold time and shows how far the leg moves from the calibrated hold position. The stability indicator lets you see when to adjust or settle back into position.

**Keyboard simulation:** Hold **Space** to lift and keep the knee raised. Release **Space** to lower it.

![Steady Together shows the balance timer, leg stability indicator, and the cat balancing on a cushion](docs/screenshots/steady-together.png)

### 3. High-Five Jump · Squat

Lower into a squat, hold at the target, then stand up. A completed cycle adds a repetition and prompts your pet to jump over for a high five. The on-screen steps show when to squat, hold, and return to standing.

**Keyboard simulation:** Hold **Space** to squat. Release **Space** to stand up after the hold.

![High-Five Jump shows the cat approaching the player after a completed squat cycle](docs/screenshots/high-five-jump.png)

### 4. Follow the Pawprints · Alternating knee raises

Follow the left and right cues to move your pet along a garden path. Raise the indicated knee in time with the ring, then lower it fully before switching sides. The HUD tracks left and right steps separately and shows **Good** and **Excellent** timing feedback.

**Keyboard simulation:** **A** raises the left knee and **D** raises the right knee. Release the key to lower the leg.

![Follow the Pawprints shows the pet on the garden path, left and right knee cues, and step counts](docs/screenshots/follow-the-pawprints.png)

## Training earns stars and coins for your pets

- A scored round combines **completion (50%)**, **accuracy (30%)**, and **movement control (20%)** for a total score out of 100. Each chapter defines which actions count.
- Completed rounds can earn up to **three stars** and pay coins according to the level's reward rules. A daily coin reward is also available from the main menu.
- You start with a cat. Spend coins to unlock a dog or rabbit, preview and equip accessories, and choose which pet joins the next session. Complete two different chapters to unlock the **Golden Collar**.

![The Pets screen shows the starting cat and previews a dog that can be unlocked with coins](docs/screenshots/pet-collection.png)

## Progress is saved on the device

Open **Progress** to review completed levels, best scores, and stars across the 12 chapter and difficulty combinations. The public Windows edition saves player profiles, training progress, coin balances, and pet collections locally.

![The Progress screen shows example scores and stars across the four chapters](docs/screenshots/progress.png)

## Most setup issues can be fixed at the board or in the game

| If you see this | Try this |
| --- | --- |
| The board has no COM port in Arduino IDE | Unplug and reconnect it using a USB-C data cable. Check **Tools > Port** again. If the sketch blocks normal uploading, double-press the XIAO reset button to enter bootloader mode and check for the new port. |
| Verify reports a missing header or an error involving USB serial | Check that **ArduinoBLE** and **Seeed Arduino LSM6DS3** are installed and that **Seeed XIAO nRF52840 Sense** is selected from the **mbed-enabled** board package. |
| The game shows **Offline** or keeps searching | Check Windows Bluetooth and sensor power. Wait for the board's startup calibration, bring it closer, and confirm that the name in the game matches the firmware. Close any phone BLE tools or other apps connected to the board and retry. |
| The game finds only one sensor in Chapter 4 | Power both boards, check that both have the sketch, then click **Connect both** again. |
| **Start training** is unavailable or an angle looks wrong | Wait for live data, check the sensor is firmly in the shown position, then calibrate while still. Chapter 4 needs **2 / 2 ready** before you can start. The keyboard option on the setup screen lets you try the same chapter while troubleshooting. |

Built with **Unity 6**, **C#**, and **SQLite**. The wearable sketch uses **ArduinoBLE** to send orientation data to the Windows game.
