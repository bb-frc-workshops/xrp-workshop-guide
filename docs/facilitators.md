# For facilitators

Notes for running an XRP + WPILib workshop with this guide.

For each year's game, volunteer briefing and session notes, see the
[For_Mentors](https://github.com/bb-frc-workshops/For_Mentors/tree/main/XRP) repository.
This page only covers getting robots built, flashed and connected.

## Before the workshop

- [ ] **Versions.** Use the latest **v3.x firmware (Bluetooth)** with **WPILib 2027 or later**.
      Re-flash any robots left over from earlier seasons, because their WiFi firmware (v2.x)
      won't connect to WPILib 2027.
- [ ] **Sort and label the kits.** Mark each one **Beta** or **Non-beta** ([how to tell](boards.md)).
      Each type needs a different firmware file and a different USB cable (Micro-USB or USB-C).
- [ ] **Batteries.** Charge plenty of NiMH AAs. Flat batteries are the top cause of
      "it stopped connecting" problems. Bring spares and a charger.
- [ ] **Cables.** Test the USB cables for **data**, not just charging. Have both Micro-USB
      and USB-C if you have both board types.
- [ ] **Firmware files.** Put both `.uf2` files on a USB stick or local share, in case the
      venue's internet is slow.
- [ ] **WPILib installers.** The WPILib installer is large (over 1 GB). Ask participants to
      install it beforehand, or bring offline copies.
- [ ] **Template repository.** If you're using GitHub, set it up (see below) and put its URL
      in [Save your code with GitHub](github.md). Search for `TEMPLATE_URL`.
- [ ] **Browser check.** Confirm the [system check](https://bb-frc-workshops.github.io/xrp-system-test/)
      connects from the venue's loaner laptops, if any. iPads need **Bluefy**.

## During the workshop

- **Bluetooth names.** Every robot advertises as `WPIXRP-xxxx-xxxx`. Have teams write their
  robot's name on its tape label as soon as the firmware is installed. Use **Identify** to
  match names to robots.
- **One connection per robot.** A forgotten system check tab blocks WPILib from
  connecting. "Close the tab" fixes a lot of problems.
- **No pairing.** Anyone in range can connect to an idle robot. In a crowded room, ask
  people to connect only to their own robot, and to set a **Computer label** in WPILib so
  others can see who's using which robot.
- **Calibration.** Remind people to leave the robot still while the status LED blinks after
  power-on.
- **Hands off the servo arm.** Moving the arm by hand while the robot is on strips the servo
  gears. Say it out loud at the start, and keep a few spare servos.
- **Lift the wheels** before running the system check's motor tests, or robots drive off
  tables.

## Teaching the code

[Inside the reference code](reference-code/index.md) walks through the XRP Reference
example file by file. Each page has hidden-answer questions and a **For facilitators**
box, and [Exercises](reference-code/exercises.md) has graded tasks with solutions.
[Build your own autonomous](reference-code/build-an-autonomous.md) is a step-by-step
plan → code → test → tune activity. It works well as a timed challenge on a taped course.
Use it as a self-paced track for fast groups, or as the script for a led code-reading
session.

## Setting up a template repository

A template repo gives every participant the same starting project, which they copy with one
click.

1. In WPILib 2027 VS Code, create a project: **WPILib: Create a new project → Example →
   Java → XRP Reference**. Or start from **XRP - Command Robot** or **XRP - Timed Robot**
   if you want something simpler.
2. Make any workshop changes, such as the Xbox controller axis fix from
   [Run the XRP Reference example](reference-example.md#drive-in-teleop), or comments
   that point to the exercises.
3. Check the generated `.gitignore` excludes `build/`, `.gradle/` and similar folders.
   WPILib's generated `.gitignore` already does.
4. Create the repository under your organization, for example
   `bb-frc-workshops/xrp-workshop-template`, and push the project to it.
5. On GitHub, go to **Settings → General** and tick **Template repository**.
6. Replace `TEMPLATE_URL` in `docs/github.md` with the repository's URL.

!!! tip "Template, not fork"
    Ask participants to use **Use this template** rather than **Fork**. Template copies are
    independent repositories with a clean history. They can be private, and they can't
    accidentally open pull requests against your repo.

## Keeping this guide up to date

The guide's source is Markdown in `docs/`, built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).
Preview it locally:

```sh
pip install -r requirements.txt
mkdocs serve        # then open http://127.0.0.1:8000
```

Pushing to `main` publishes the site to GitHub Pages. Pull requests run a strict build that
fails on broken internal links.

Things to recheck at each new firmware or WPILib release:

- When the system check gains a **Rename** button, uncomment the drafted "rename your
  robot" section in `docs/firmware.md` and match its steps to the real UI.

- The firmware version and file names on [Install the WPILib firmware](firmware.md).
- The sim GUI steps on [Run the XRP Reference example](reference-example.md). They were written
  against the firmware v3.0.0 README before WPILib 2027 was released.
- The code excerpts in [Inside the reference code](reference-code/index.md). They follow
  the Java example from WPILib 2027.0.0-alpha-8. Newer builds merge `RobotContainer.java`
  into `Robot.java` and rename some methods and classes (see the table on that page).
  Recheck the exercise solutions against the new code, and check where `Telemetry.log`
  values appear in the simulator.
- Whether the arm resting position in [Fit the servo arm](system-check.md#fit-the-servo-arm)
  matches the `setAngle(0)` position in the example code.
