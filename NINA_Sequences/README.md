# N.I.N.A. Sequences by Naztronomy

A collection of N.I.N.A. Advanced Sequencer templates that I've created over the years. So far the ones listed have been used in remote observatories unattended. Each sequence has its own section below, and its screenshots are stored in a matching subfolder under [assets](assets).

## Sequences

| Sequence                                                                                | Description                                                               |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [TargetScheduler_Perpetual_Run_with_Safety](#targetscheduler_perpetual_run_with_safety) | Unattended, multi-night Target Scheduler run with safety monitor handling |

---

## TargetScheduler_Perpetual_Run_with_Safety

**File:** [TargetScheduler_Perpetual_Run_with_Safety.json](TargetScheduler_Perpetual_Run_with_Safety.json)

This sequence runs on its own, night after night. It starts before sunset, cools the camera in stages, focuses, and hands imaging over to Target Scheduler. If the safety monitor reports unsafe, it parks and waits. At dawn it shuts everything down, then waits for the next sunset and starts again.

### Required Plugins

- **Sequencer+**: provides `Set Constant`, `Loop While`, `When Unsafe`, `Once Safe`, and `If` containers
- **Target Scheduler**: picks targets and runs imaging
- **Night Summary**: sends a summary at the end of each session

### Setup

1. Load the JSON in the Advanced Sequencer.
2. Add and manage your targets under **Plugins > Installed > Target Scheduler**. You don't need to edit the Target Scheduler container in the sequence.
3. Review the cooling temperatures (20°C, 0°C, and -10°C) and adjust them for the season.
4. Update the Alt/Az slew position used for autofocus to suit your site.

### Overview

![Sequence Overview](assets/perpetual_with_safety/00_sequence_overview.png)

The top-level structure. The **Start** area sets the `Autorun` constant to `5`. The **Daily Loop** repeats while `Autorun > 0`. To stop the perpetual run, set `Autorun` to `0` or lower.

### Start of Night

![Start of Night](assets/perpetual_with_safety/01_start_of_night.png)

Waits until 10 minutes before sunset and starts the Night Summary. It then connects equipment and waits a short time in case the safety monitor is slow to connect. Imaging only continues after the safety monitor reports safe.

### CCC - Cool, Connect Camera

![CCC - Cool, Connect Camera](assets/perpetual_with_safety/02_ccc_cool_connect_camera.png)

Connects all equipment 10 minutes before civil dusk. It makes sure tracking and the dew heater are off, then cools the camera to 20°C. Second-stage cooling takes the camera to 0°C over 3 minutes and turns on the dew heater. The sequence then waits for nautical dusk.

### Mount and Camera Ready

![Mount and Camera Ready](assets/perpetual_with_safety/03_mount_and_camera_ready.png)

Third-stage cooling takes the camera to -10°C over 3 minutes. At the same time, the sequence unparks the scope, turns off the flat panel light, and opens the cover.

### Autofocus

![Autofocus](assets/perpetual_with_safety/04_autofocus.png)

Waits a minute and checks the safety status again. If safe, it turns on tracking, slews to a fixed Alt/Az position, and runs autofocus.

### Imaging Loop

![Imaging Loop](assets/perpetual_with_safety/05_imaging_loop.png)

The main imaging block, driven by the Target Scheduler container. The loop runs until 10 minutes past astronomical dawn, though Target Scheduler's own limits usually end it first. Triggers in this block:

- **Reconnect**: tries to reconnect any equipment that disconnects
- **Restore Guiding**: restarts guiding if it stops or doesn't resume after a dither
- **Meridian Flip**: only fires near a flip. You can swap in a DIY meridian flip if you prefer.

### When Becomes Unsafe

![When Becomes Unsafe](assets/perpetual_with_safety/06_when_becomes_unsafe.png)

When the roof or safety monitor reports unsafe, the sequence parks the scope, stops guiding, and closes the flat panel cover with the light off. It keeps waiting until conditions are safe again or an outer condition ends the loop, such as reaching astronomical dawn. Once safe, it runs recovery steps in parallel. This includes slewing back to the autofocus position and refocusing, which helps if the temperature has changed during a long wait.

### End of Night

![End of Night](assets/perpetual_with_safety/07_end_of_night.png)

When imaging finishes, the sequence parks the scope, stops guiding, closes the cover, and warms the camera to 27°C over 30 minutes, all in parallel. A 10-minute wait gives each step time to finish. **Until Next Night** then disconnects all equipment, ends the Night Summary, and waits for the next sunset, when the Daily Loop starts again.

> If you add switch controls here, also add them to **Start of Night** so they turn back on.

### End of Night (Hard Stop)

![End of Night Hard Stop](assets/perpetual_with_safety/08_end_of_night_hard_stop.png)

Uses the same instructions as **End of Night**, but only runs once `Autorun` drops to `0` or lower and the Daily Loop exits. Use it as a hard stop for the imaging session. Otherwise it goes unused.
