# My Little Pet

**My Little Pet** is a Windows exercise game developed as a final-year project for lower-limb rehabilitation. Each chapter ties a movement to something your virtual pet does. A knee extension sends a ball across the room, a steady hold keeps your pet balanced, and timed knee raises move it along a garden path.

[**Download the Windows x64 version**](https://github.com/HongJunChea/MyLittlePet/releases/latest)

![Alex welcomes the player in the corner of the main menu, with Start, Pets, and Progress beside the virtual cat](docs/screenshots/main-menu.png)

On your first visit, Alex introduces **Start**, **Pets**, **Progress**, and the pet on the main menu. Select **Guide** to replay the tour. Click your pet to see it react.

## Download and play on Windows

1. Open the [latest release](https://github.com/HongJunChea/MyLittlePet/releases/latest) and download the Windows x64 ZIP under **Assets**.
2. Extract the entire ZIP into a folder, then run `MyLittlePet.exe` from that folder.
3. Choose **Start**, select a chapter and a difficulty, then select **Start selected level**.
4. On the connection screen, choose **keyboard simulation** to play with the keys listed below. For sensor play, follow the in-game placement and calibration instructions for compatible motion sensors.
5. Read the chapter goals, watch the movement demonstration, and try the unscored practice. The training round records your score and rewards.

![The chapter selection screen shows the movement, target angle, hold time, repetitions, and sensor placement for Ball Play](docs/screenshots/chapter-selection.png)

Each chapter has **Easy**, **Medium**, and **Hard** levels. The chapter selection screen previews how the chosen difficulty affects goals such as angle, hold time, repetitions, or timing.

## Four chapters turn movements into games

### 1. Ball Play · Seated knee extension

Extend your lower leg from a seated position and hold at the target to send the ball to your pet. Lower your leg when prompted to finish the repetition and reset for the next one. The HUD shows your extension, hold confirmation, and repetition count.

**Keyboard simulation:** Hold **Space** to extend the leg. Release **Space** to lower it.

![Ball Play shows the seated character, a ball moving toward the cat, and the repetition and hold indicators](docs/screenshots/ball-play.png)

### 2. Steady Together · Supported balance

Lift your knee into the supported position and hold steady as your pet balances. The game tracks valid hold time and shows how far the leg moves from the calibrated hold position. The stability indicator lets you see when to adjust or settle back into position.

**Keyboard simulation:** Hold **Space** to lift and keep the knee raised. Release **Space** to lower it.

![Steady Together shows the balance timer, leg stability indicator, and the cat balancing on a cushion](docs/screenshots/steady-together.png)

### 3. High-Five Jump · Squat

Lower into a squat, hold at the target, then stand up. A completed cycle adds a repetition and prompts your pet to jump over for a high five. The on-screen steps show when to squat, hold, and return to standing.

**Keyboard simulation:** Hold **Space** to squat. Release **Space** to stand up after the hold.

![High-Five Jump shows the cat approaching the player after a completed squat cycle](docs/screenshots/high-five-jump.png)

### 4. Follow the Pawprints · Alternating knee raises

Follow the left and right cues to move your pet along a garden path. Raise the indicated knee in time with the ring, then lower it fully before switching sides. The HUD records left and right steps separately and shows **Good** and **Excellent** timing feedback.

**Keyboard simulation:** **A** raises the left knee and **D** raises the right knee. Release the key to lower the leg.

![Follow the Pawprints shows the pet on the garden path, left and right knee cues, and step counts](docs/screenshots/follow-the-pawprints.png)

## Training earns stars and coins for your pets

- Each scored round combines **completion (50%)**, **accuracy (30%)**, and **movement control (20%)** into a score out of 100. The chapter determines which actions count toward each measure.
- A completed round can earn up to **three stars**. Coin rewards depend on the star rating and the selected difficulty. The main menu also shows a daily coin reward.
- You start with a cat. Earn coins to unlock a dog or rabbit, preview and equip accessories, and choose which companion joins you in training. Completing two different chapters unlocks the Golden Collar.

![The Pets screen shows the starting cat and previews a dog that can be unlocked with coins](docs/screenshots/pet-collection.png)

## Progress is saved on the device

Open **Progress** to see which of the 12 levels you have completed, your best scores, and your stars for each difficulty. The public Windows edition saves player profiles, training progress, coin balances, and pet collections locally.

![The Progress screen shows sample scores and stars for three completed levels across the four chapters](docs/screenshots/progress.png)

Built with **Unity 6**, **C#**, and **SQLite**.
