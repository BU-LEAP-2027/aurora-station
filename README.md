# Aurora

You have been hired to look after Aurora, a space station with a kitchen, a gym, a greenhouse and one air monitor that measures CO2.

**The station rule:** seal a module when its CO2 is at or above 4,000 ppm (ppm = parts per million).

You don't need any coding experience.

## What's in here

| Folder | What it's for |
|---|---|
| `demos/` | Small demos we run together |
| `station/missionX/` | Missions for you to complete. Each mission has a `README.md` with a quick fun fact and instructions |

Every mission has a **core** task for everyone and a **stretch** task for when you finish early. Most of the missions have a reward (some do not, because I could not come up with one. Feel free to give me ideas!)

## Your first run

1. Open `station/mission1/station.py`.
2. Do you see a yellow bar that says "No Python interpreter configured"? Click **Create a virtual environment using requirements.txt** and wait until the bar is gone. This sets up Python for your project.

   <img src="img/no-interpreter.png" alt="The yellow bar in PyCharm, with Create a virtual environment using requirements.txt marked in red" width="800">

3. Right-click anywhere in the code and choose **Run**.

   You will see 15 lines and then it crashes! Don't worry, it should. Is this your last line?

   ```
   NameError: name 'alarm' is not defined. Did you mean: 'alarms'?
   ```

   If yes, your setup works and you will fix the crash after lunch. If it says something else, raise your hand.
4. Open the **Terminal** at the bottom of PyCharm, type `pip install pytest` and press Enter. The last lines should say `Successfully installed` or `already satisfied`.

**To run a file, right-click it and choose Run.**

**If your windows look different from the ones on the big screen:** menu **Window -> Layouts**, then restore the default layout.

## New missions on Day 2

You get new missions twice: in the morning and after the break. Your own work stays.

1. Commit and push your work first. Mission 2 shows you how.
2. Open your repo on GitHub. Click **Sync fork**, then **Update branch**.
3. In PyCharm, choose **Git -> Pull** and click **Pull**.

On Day 3 your team gets a new repo, so you don't need this any more.

## When you are stuck

1. Read the error from the bottom line up. The bottom line says what went wrong and the lines above it say where.
2. Ask your AI tutor for a hint. Copy all of `aitutor/tutor-prompt.md` and paste it as the first message of a new chat.
3. Raise your hand and I will come over.
4. Still stuck when the next mission begins? Start it anyway. Mission 2 uses your `station.py` as it is. From mission 3 on, each folder has everything you need.
