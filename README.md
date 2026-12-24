# Alice: Madness Returns VR 0.944

An unofficial OpenXR mod by **J.ShodanVR**. Play Chapter 1 in first or third person with tracked weapons and hands. You need your own installed copy of Alice: Madness Returns. No game installation or save files are included.

**[Download 0.944 for Windows or Linux](https://github.com/jshodanVR/Alice-Madness-VR-Releases/releases/tag/0.944)**

Only **Chapter 1** is playable in VR in this release. Loading a later chapter displays a notice. Confirm it to return to the main menu. Back up your saves before testing.

## Windows

1. Extract the entire Windows ZIP to a writable folder outside the game. Keep the launcher, libraries and Music folder together.
2. Run the original game once, then close it. Start your headset and OpenXR runtime.
3. Open **AliceVR-Launcher.exe** and select your headset. The first launch defaults to Pimax, Native Stereo, 3200 × 3200 per eye and Full Pepper Grinder effects. On a slower GPU, start at 1700 or 2100 and reduce the effects.
4. Launch in VR. Keep the launcher open until it restores the game files after you exit. If interrupted, reopen the same launcher to finish recovery.

Native Stereo is recommended. AER is extremely experimental. See Readme.txt for compatibility mode, older installations and troubleshooting.

## Linux / Steam Proton

Use the separate Linux ZIP. Read **Linux/README.txt** before installing. It includes the Steam launch options for gestures and the custom trail, plus check, install, report and restore commands. This experimental package is Steam-only, Native Stereo at 2800 × 2800 per eye. Installation and restore were tested in a simulated environment. A live Proton headset test is pending.

## Controls

| Action | Input |
| --- | --- |
| Switch first / third person | Click right stick |
| VR settings | Insert or left menu |
| Recenter | F9 or left grip + Y |
| Show or hide HUD | Double-click left stick |
| Draw Vorpal Blade | Right grip at left hip |
| Draw Hobby Horse | Right grip behind right shoulder |
| Draw umbrella | Left grip behind left shoulder |
| Guard / parry | Hold LT / press LT just before impact |
| Draw watch | Left grip at right hip |
| Place / detonate rabbit | Press LT once, then again |
| Adjust watch / umbrella | F1 / F2 |
| Adjust Pepper Grinder / Hobby Horse | F5 / F7 |
| Calibrate Vorpal Blade | F6 with the blade drawn |
| Calibrate empty hands | F11 in first person with both hands empty |

Gestures apply in first person and require the relevant equipment to be unlocked. In blade calibration, A locks or releases the blade, B locks or releases the hand, X saves and Y cancels. Use **Positions → Default** to restore the built-in poses.

## Reporting problems

Include your headset, GPU, OpenXR runtime, rendering mode and steps to reproduce. Review **AliceVR-Debug.log** for personal paths before sharing it privately. On Windows look beside the launcher. On Proton use the report command in the Linux instructions.

