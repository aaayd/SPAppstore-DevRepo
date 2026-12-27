# SPAppstore dev

Test builds of [Android Auto+](https://github.com/aaayd/SensusAndroidAutoPlus), for [Homebrew](https://github.com/aaayd/SPAppstore), the app installer for Volvo Sensus head units.
Released versions are in [SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo), which Homebrew starts with.

> [!CAUTION]
> **These builds have been tested on a PC only, not in a car.** Try them parked. Installing unofficial software can permanently damage your car's head unit; you do it at your own risk.

To add it: open **Homebrew**, then **Repositories**, **Add repository**, and type `aaayd/SPAppstore-DevRepo`.

| App | Version | IHU | By | Source |
|---|---|---|---|---|
| Android Auto+ | 3.1.1 | 3.2 | aaayd | [Source](sources/AndroidAutoPlus-3.1.1.zip) ([GPL 3.0](licenses/androidautoplus.txt)) |

To go back, choose an older version of the app in Homebrew: 3.1.0 and those before it are here too, with their [sources](sources).

## What is new in 3.1.1, and how to try it

Everything since 3.1.0. Each test build from here on is one higher: 3.1.2, 3.1.3 and so on. (3.1.1 takes the place of 3.14.0-beta.)

| New | How to try it |
|---|---|
| A *Transparency* slider for the turn card on the driver display's map, 0 to 100 %. 20 % as it comes | Settings, with *Maps on the driver display* on |
| Slovak, Czech, Polish, Hungarian, Turkish, Greek and Cyrillic letters in street names on that card | A route there |
| Theme *Auto* goes dark in the evening, by the car's own day and night signal | Theme on *Auto*, after dark |
| Two fingers turn and zoom the map | Google Maps, two fingers |
| *Portrait* under Resolution: 720 x 1280, of which more fits the screen. Goes back by itself if the decoder refuses it | Settings, Resolution, *Portrait*, *Reconnect* |
| No grey or smeared picture after the decoder has been started anew | Nothing to do |
| The faster of two ways to copy each picture is found out by itself | The log says which |
| Over Wi-Fi: music as AAC, and more of it kept in hand, so that hold-ups make no holes | Music over Wi-Fi, with the phone's head unit server |
| The driver display's card in the live map: lanes, the exit of a roundabout, and the car's own arrows | Maps on the driver display on, with a route |
| No arrow when the phone does not say which turn it is, and no old distance beside a new turn | A route |
| A `settings.txt` on a stick changes only what is in it | |
| An iPhone in the car does not hide the Android phone | |
| On an IHU 3.0, the mark of a take-over goes after a minute in every case (this build is offered for the 3.2 only) | |

## Logs

After a drive, the log is at `\HDD3\homebrew\logs\AAProdigy\view.log` on the unit. No names, titles, streets or addresses are in it.

This project is not affiliated with Volvo or Google.
