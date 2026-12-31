# SPAppstore dev

Test builds of [Android Auto+](https://github.com/aaayd/SensusAndroidAutoPlus), Player for Plex, Notify App, Display Sample, Internet Sample and Web Browser, for [Homebrew](https://github.com/aaayd/SPAppstore), the app installer for Volvo Sensus head units.
Released versions are in [SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo), which Homebrew starts with.

> [!CAUTION]
> **These builds have been tested on a PC only, not in a car.** Try them parked. Installing unofficial software can permanently damage your car's head unit; you do it at your own risk.

To add it: open **Homebrew**, then **Repositories**, **Add repository**, and type `aaayd/SPAppstore-DevRepo`.

| App | Version | IHU | By | Source |
|---|---|---|---|---|
| Android Auto+ | 3.8.18 | 3.2 | aaayd | [Source](sources/AndroidAutoPlus-3.8.18.zip) ([GPL 3.0](licenses/androidautoplus.txt)) |
| Player for Plex (unofficial Plex client) | 0.1.3-beta | 3.2 | aaayd | [Source](sources/PlayerForPlex-0.1.3-beta.zip) (GPL 3.0, [parts by others](licenses/playerforplex.md)) |
| Notify App | 0.4.0-beta | 3.0, 3.2 | aaayd | [Source](sources/NotifyApp-0.4.0-beta.zip) (PolyForm Noncommercial 1.0.0) |
| Display Sample | 1.0.1 | 3.0, 3.1, 3.2 | aaayd | [Source](sources/DisplaySample-1.0.1.zip) (MIT, the part that drives the display GPL 3.0) |
| Internet Sample | 0.3.0 | 3.0, 3.1, 3.2 | aaayd | [Source](sources/InternetSample-0.3.0.zip) (MIT, with [BearSSL](https://www.bearssl.org/) by Thomas Pornin and others: `THIRD-PARTY.md` in it) |
| Web Browser | 0.1.0 | 3.2 | aaayd | [Source](sources/WebBrowser-0.1.0.zip) (MIT) |

To go back, choose an older version of Android Auto+ in Homebrew: those from 3.4.8 on are here too. The [sources](sources) go back further.

## Web Browser 0.1.0, and how to try it

A proof of concept: a small browser on the web engine that the car already has (WebKit of Qt 5.1, from 2013). It has a start page, an address and search field, a keyboard, zoom and full screen.

**It has not been in a car.** On a PC the same engine, with this app's own network code, opened all nine pages of the start page. Whether an app may load the engine in the car, and whether the car's firewall lets it out, is what this build is to find out.

Park, and make sure the car is online:

| Step | How to try it | Expected |
|---|---|---|
| Engine | Tap *Test page* | a white page, "Example Domain". If a sentence comes instead, that is the result: please send the log |
| Real pages | *Wikipedia*, then *BBC News* | text and pictures; a finger scrolls, a tap opens a link |
| Typing | *DuckDuckGo*, tap its field, type, *Enter* | the keyboard comes by itself, then results |
| Size | the button with four corners, and the one with 100% | full screen; bigger text |

What it cannot do: video and sound, most modern web apps, sites with a "checking your browser" page. A drop-down list takes its next entry with each tap. The engine is old and has known security holes: **type no passwords**.

For the log, plug in a USB stick while the app is open and wait 10 seconds: `Web Browser-view.log` is on it. It names the websites you opened. The lines that matter most: `Qt5WebKit.dll: loaded` or `NOT loaded`, and `the first connection works without registration` or `after registration`.

## Internet Sample 0.3.0, and how to try it

A small sample for developers: how an app makes requests to the internet. Eight buttons send GET, POST, PUT, PATCH and DELETE to [JSONPlaceholder](https://jsonplaceholder.typicode.com), a free test server, over HTTPS or plain HTTP, and show what it answers. Nothing is sent before you tap a button, and nothing about you or the car is in the requests. It has no service and changes no setting of the car.

**It has not been in a car.** One build for the IHU 3.0, 3.1 and 3.2. All functions it uses are in the software of the 3.0 and the 3.2; none of the 3.1 was there to check.

Park, and make sure the car is online:

| Step | How to try it | Expected |
|---|---|---|
| HTTPS | Tap *Get* | `HTTP/1.1 200 OK` and a post. This way out, port 443, is known to work on an IHU 3.2 |
| HTTP | Tap *HTTP*, then *Get* | the same. **Whether the unit lets port 80 out is what this build is to find out** |
| The others | Tap each button once, with *HTTPS* | 200, and 201 for *Create*. *List* is long: scroll in it |
| Size | Look at the app on the home screen | it opens short, below the car's own bar, with nothing cut off |

If something fails, the reason is on the screen. For the log, plug in a USB stick while the app is open and wait 10 seconds: `Internet Sample-view.log` is on it.

## Display Sample 1.0.1, and how to try it

A small proof of concept: shows pictures and a video on the 12.3-inch driver display, where the car's map is. It was called Display Probe before, whose 0.1.0 has shown its test pictures this way in one car; **this version and its video have not been in a car.** It changes no setting of the car, and nothing runs unless the app is open.

New in 1.0.1: it knows the display driver of the IHU 3.0 (11.37) as well as that of the 3.2 (11.103), whose registers have other numbers. Both were read from the firmware and tried in an emulator only. With any other driver it says so in the log and leaves the display alone. It also copies its pictures faster.

Only parked:

| Step | How to try it |
|---|---|
| Before | Close Android Auto+, and choose the map view on the driver display |
| Pictures | Tap *Grid*, *Colours* or *White*. Tap another one to change, or the same one again to take it off |
| Video | Tap *Bad Apple*: 3:39, 30 pictures a second, no sound. Is it smooth? |
| Log | After a tap it says which driver was found: `the driver is version ..., as on an IHU ...` |

The car's own map comes back when the video ends, when you leave the app or drive off, and after a crash, at the latest when the app is opened again. *Full screen* takes the picture off too.

The log is at `\HDD3\Qt\0x000000DD\data\view.log`, that of the run before beside it as `view.1.log`. 0.1.0, which logged the display unit's registers and the themes, is still here as Display Probe: [source](sources/DisplayProbe-0.1.0-beta.zip).

The Bad Apple!! video belongs to its makers and is not covered by the app's licence.

## Notify App 0.4.0-beta, and how to try it

Tries out the unit's own notifications, one tap for each kind. It has no service: nothing runs unless the app is open, and nothing starts with the car. They appear in a car with an IHU 3.2 (0.1.0). On an IHU 3.0 it has not been in a car yet: everything it uses was found in the 3.0's software, with the same code behind the notifications.

New in 0.4.0:

- **One *Centre only* button** instead of two.
- **One *Progress* button.** In the car the progress of 0.3.0 worked, but each step popped up as a new notification. Now it counts from 0 to 90 % in the notification centre without a banner. Then that message is taken back, and 100 % comes as one banner. **Whether the steps stay quiet is what this build is to find out.**

*Presentation*, as seen in the car: with 2 and 3 the message can be opened up in the notification centre; 4 comes as a banner but is empty in the notification centre. The unit's own percentage always says 0, so the progress uses the app's own pictures and text. *Duration* counts only with *Hide trigger* 2. The unit keeps the kind that it saw first for a message number, so do not change the kind while *Message number* is on *Same*.

Icons, as seen in the car: 1 busy, 4 busy with a cross, 6 a percentage that stays at 0, *App's* the app's own picture. 2, 3 and 5 drew nothing.

| Step | How to try it |
|---|---|
| Progress | Tap *Progress* and open the notification centre: one entry should count up, with no banner until 100 % |
| Each kind | Tap *Banner*, *Centre only* and the four *Pop-up* buttons, one after the other. Look at the notification centre too |
| Away from the app | *Wait before sending*, *15 s*, tap *Banner*, then go to the home screen, the radio or CarPlay |
| Buttons | Tap *Pop-up, 3 buttons* and press one: the line under the app's name says which |
| Settings | Change **one** at a time, *Duration* first, and send the same kind again |

*Take back* removes the last message, or stops one that is waiting. A pop-up without buttons is taken back after 30 seconds, in case the unit leaves it there.

The log is at `\HDD3\homebrew\logs\NotifyApp\view.log`, and as `NotifyApp-view.log` on a USB stick that is plugged in while the app is open. Each message is in it with its settings: `[notify] message 3: method=0 ...`.

## Player for Plex 0.1.3-beta, and how to try it

New in 0.1.3: Plex's icon, and the app calls itself what it is, an unofficial Plex client. Nothing else has changed.

New in 0.1.2:

- **The app brings its own decoder for the picture** (FFmpeg's, built in). If it is too slow, the car's takes over. *Settings*, *Decoder for the picture* lets you choose.
- **The picture no longer waits for the car to say that it stands.** The new setting *Picture only while the car stands* is **off** in this build. The driver must not watch while driving. Switched on, the car counts as standing until it says that it drives; before, the app waited for a message that only comes after driving off and stopping.
- When the server cannot start converting a film, the app tries simpler ways: once more, then without subtitles.

New in 0.1.1: it goes online the way Homebrew and Weather do. It asks the unit anew when the unit has dropped its permission, gives the permission back when nothing is connected, and also tries the way that is known to work (port 443) when the server's own port is blocked. While the car is not online yet, the login goes on trying by itself.

**Unofficial Plex client**: films, series and music from your own Plex server. Not made or endorsed by Plex; Plex and its icon are trademarks of Plex, Inc. The server needs Remote Access, and the unit an internet connection that lets apps out, such as a phone's hotspot. A film uses about 0.8 GB an hour.

Its films have not been seen in a car yet. Try it parked, in this order; each step needs the one before:

| Step | How to try it | Not known until then |
|---|---|---|
| Login | *Log in to Plex*, scan the code with your phone or type it at plex.tv/link | |
| Server | The libraries appear by themselves | Whether the unit lets an app out to a server's port, which is seldom 443. If only the relay works, *Settings* says *by relay, slow*. Then set the public port to 443 in the server's *Remote Access* settings, and forward it in your router |
| Music | An album; next, pause and the wheel's buttons; the driver display | |
| Film | A film. Then the same with *Settings*, *Decoder for the picture*, *The car's* | Which of the two is smoother. The log says how long the app's own takes: `own decoder: … ms for a picture on average`; up to about 40 is fast enough |
| Standing and driving | *Settings*, *Picture only while the car stands*, *Yes*: the picture should show while standing, go away when you drive off and come back when you stop | Whether the car's messages are right: the log has a line `[car] speed level` for each |

Its log is at `\HDD3\homebrew\logs\SensusPlex\app.log`. No titles, names, addresses or logins are in it. The login is kept unencrypted on the unit; *Log out* deletes it there.

## What is new in Android Auto+ 3.8.18, and how to try it

**Telephone calls are meant to go through the car now.** Tried on a PC only, not in a car. The sound of a call goes over Bluetooth, also with Android Auto on the cable. The car's own Android Auto tells the phone the car's Bluetooth address, so that the phone connects for calls and sends them there. This app never did, and then the phone decides: a call can end up on its own loudspeaker and microphone. Now the app asks the car for the address and tells the phone.

- **Pair the phone with the car**, and leave *Phone calls* on for the car in the phone's Bluetooth settings. The app does not pair it.
- **The part for wireless leaves a phone on the cable alone.** Up to now the phone asked it every 5 seconds and was sent away each time. In one log the phone then lost the car's Bluetooth, calls included. That this was the reason is likely, not proven.
- ***Mic channel* is set back to *Shared*, once.** *Car's own*, as 3.8.16 and 3.8.17 came, can make the car refuse a call its sound. You can choose it again once calls work.
- While the phone uses the car for calls, it does not play music over Bluetooth. With the car's own Android Auto it is the same.
- If calls got worse: `bluetooth_address = off` in the app's `settings.txt` leaves the first part out.

| Try this first | What should happen |
|---|---|
| Update, restart the unit, unlock the phone and plug it in. Wait a minute | the phone's Bluetooth settings show the car as connected **for calls** |
| Parked: call somebody from the car's screen | **you hear each other through the car** |
| Have somebody call you | the same |
| Have the assistant call somebody | the same |
| Send the log, whatever happened | it says whether the phone was told the address, whether it asked, and whether a call's sound came to the car |

## From 3.8.17

Four pull requests. Their changes were tried on a PC in this build, not in a car.

**Head-up display** ([#56](https://github.com/aaayd/SensusAndroidAutoPlus/pull/56) by elliotnash). Up to now the part of the app that draws the next turn on the windscreen never started. Now it does, in the author's 3.2 car. It is off as it comes: *Settings*, *Driver display*, *Head-up display*. It puts a small library into the memory of the car's own program for the driver display, so **switch it on for the first time while parked**: a mistake there can make the driver display go dark until the unit restarts. Added here: it does nothing if that program is not exactly one of the two that are known, and it has been run on a PC against a stand-in for it. On an IHU 3.0 nobody has seen it.

**Made small while the car drives, the app stays small** ([#54](https://github.com/aaayd/SensusAndroidAutoPlus/pull/54) by samazak). It could go back to full screen by itself in the first two minutes. If the unit itself makes it small while you drive, you now have to make it large by hand.

**A smoother live map on an IHU 3.0** ([#55](https://github.com/aaayd/SensusAndroidAutoPlus/pull/55) by Salru13). Measured in the author's 3.0 car with nearly the same code: 28 pictures a second in place of 21. An IHU 3.1 or 3.2 draws its map as before.

**Faster and more tests** ([#46](https://github.com/aaayd/SensusAndroidAutoPlus/pull/46) by samazak). Nothing in the app. One of them showed that 3.8.16 kept the car's microphone for a moment too long when a call came in: now it is given back as soon as the car takes the sound.

**From 3.8.16: the car's own microphone channel.** The app asks the car for its microphone and its noise canceler before the assistant listens, as the car's own software does it for an app. In *Settings*, *Advanced*, *Mic channel*: *Car's own*, or *Shared*, as it comes again and as in 3.8.2 to 3.8.15.

**Mind your telephone calls with it.** While an app has the microphone in this way, the car can refuse a call its sound, and nobody hears anybody. That is why 3.8.2 had stopped asking. Now the microphone is given back as soon as the assistant has finished or the car takes the sound, and after 12 seconds in any case. A call that comes in while the assistant listens may still be hit. If a call has no sound all the same, choose *Shared* and send the log.

**Directions on the car's own channel** (*Voice channel*: *Car's own*): the app now asks for the car's second sound output beside it and switches its muting off, which may be what it takes to hear them.

**From 3.8.15: a button for whose sound plays, the car's or the phone's.** The car's own page for the radio or a USB stick takes the place of Android Auto+ on the home screen, and the app often closes then. With this button that page need not be opened:

- In the small view: the third round button. A radio brings the car's sound, a phone brings the phone's.
- On the app's own page, by the gear in the small view and then *Home*: *Sound*, *Car audio* or *Phone*. Full screen itself has no button, as the phone's picture fills it.

*Car audio* is what played last before the phone: the radio, a USB stick, Bluetooth. To change from the radio to a USB stick, the car's own page is still needed. The button is there only with the setting below, and once the app has seen the car play something.

**The setting is now called *Car audio*: *Stops* or *Stays on*.** In *Settings*, *Advanced*. It was *Keep radio on* in 3.8.14, and what was chosen there stays. As it comes it is *Stops*, and nothing changes. With *Stays on*, opening Android Auto+ does not end the radio, and a phone that connects does not start its music by itself.

**From 3.8.15: the voice button on the steering wheel.** It often had to be held a second time. The car's word that the button is held can be gone after 3 ms, and the app missed it now and then: seen in the logs of a car. Now it looks more often and takes the word at once. If it misses the hold all the same but saw the press, it asks the phone when you let go. A short press is still the car's own voice control.

**The volume of directions.** *Settings*, *Advanced*, *Voice channel*: *Car's own* plays them on the car's own channel for directions, with the car's volume for it. The car allows that, as logs show. But the app ran out of speech there several times a second, which made clicks and could make gaps: that is corrected. Whether it is heard well is still open, as another developer found this channel silent in their car when it was asked for in another way. If you hear no directions, set it back to *With music*, and use *Voice volume* there.

**None of the car audio part has been tried in a car.** The way the car is asked for another source is the one of [SensusCarPlay](https://github.com/klusekP/SensusCarPlay-Source), where it works in cars. The rule for who gets the sound is by samazak. Only for IHU 3.1 and 3.2; in a car whose software differs, the app leaves the source alone and the log says so.

| Try this | What should happen |
|---|---|
| Update from 3.8.14 to 3.8.17 in Homebrew and restart the unit. *Settings*, *Advanced*, *Car audio*: *Stays on* | |
| Play the radio, then open Android Auto+ | a short gap, then the radio goes on |
| Connect the phone, and tap the round button with the phone | the phone plays |
| Tap the round button with the radio | the radio plays. **Does Android Auto+ stay on the screen?** |
| The same with music from a USB stick in place of the radio | the music of the stick goes on |
| Change the station or the song with the steering wheel | |
| Hold the voice button for a second, five times, each time after the assistant has finished | it listens every time |
| Ask the assistant something at a normal voice, once with *Mic channel*: *Car's own*, once with *Shared* | **which one understands you better?** |
| With *Car's own*: have the assistant call somebody, and have somebody call you right after a question to it | **do both sides hear each other?** Best tried parked |
| *Voice channel*: *Car's own*, with a route running | **are the directions heard? Does the volume knob change them while they speak?** |
| Parked, a route running, *Driver display*, *Head-up display* on, in a car that has one | **is the next turn on the windscreen, and does the driver display stay as it was?** "Calculating..." may be there for a moment |
| Drive off within two minutes of starting the car, and make the app small | it stays small |
| Send the log, and say in which order you played radio, USB and Bluetooth | the lines with `[radio]` hold the number of each source. With them the app can offer all of them |

If the app closes or something else goes wrong, set *Car audio* to *Stops*: then the button and all that belongs to it are gone.

**The fourteenth test of Android Auto without a cable.** That part is the same as in 3.8.11 to 3.8.17, and has not been seen working in a car. With a cable, everything else is as in 3.8.12 on the beta list.

**From 3.8.10: *Force Wi-Fi* and *Hotspot address* are always there.** In 3.8.9 both were hidden while the part of the app that meets phones did not run, and nothing said so. The unit starts that part with the car; after a bad start Homebrew turns that off. Now the app's first page says that it does not run, and the app starts it by itself after about 20 seconds, or at once when you tap *Force Wi-Fi*. Started that way it runs as long as the app is open.

**From 3.8.11: Android Auto+ is an audio app again,** in the media place of the home screen, as up to 3.8.8. 3.8.9 and 3.8.10 had it at the bottom, with the other apps. The media place is the radio's own, so the radio and Android Auto+ take turns there.

**Do not install it over 3.8.9 or 3.8.10.** The unit remembers which app was open in each place of the home screen. After such an update it still looks for Android Auto+ among the other apps. At the next start it then waits for an app that never comes: the home screen stands still, and no app of Homebrew opens properly. This happened in a car, the other way round. Remove the old version and restart the unit before installing, as in the table below. If it has happened: open another app from the bottom of the home screen, so that it takes that place, and restart the unit. If that does not help, remove Android Auto+ in Homebrew and restart.

**From 3.8.8: the button *Force Wi-Fi*** on the app's first page, for tests. One tap has it tried now, without waiting and whatever was given up before: the hotspot goes on, and the phone is asked over Bluetooth. The phone has to be in the car's Bluetooth, and not on a cable. If nothing comes of it, the car gets its Wi-Fi back after two minutes.

The rest is as in 3.8.7, which was compared step by step with another developer's program that has done this in their car. What was missing or different:

- **The service is shown to the phone later**, once the car has finished connecting to it: 20 to 30 seconds after the phone came, not 10. Too early, and the car may never get to the phone's internet, which this needs.
- The unit's number of devices on the hotspot was taken for its band. Both are read rightly now, and the log says whether a phone has really joined.
- When the car's internet is switched to the phone, the hotspot may go off for a moment. That is no longer taken for somebody turning it off, which had stopped everything for ten minutes.
- The log has the car's answer to being asked for the phone's internet: it tells whether Bluetooth tethering is the trouble.
- The service signs off properly when the car is turned off, and clears away what a crash has left in the car's Bluetooth.

| Step | How |
|---|---|
| Install over 3.8.9 or 3.8.10 | In Homebrew **remove** Android Auto+ first, **restart the unit**, then install 3.8.18, and restart once more. Removing wipes the app's settings |
| Install over 3.8.11 to 3.8.17, or 3.8.8 and older | Update it in Homebrew, then restart the unit |
| **Hotspot address** | **Most phones do not join without it, and no program can read it from the car.** Turn on the car's Wi-Fi hotspot and read its **BSSID**, such as `00:10:02:1A:2B:40`: in a Wi-Fi analyser app on a phone, or on a Windows computer that has joined it, with `netsh wlan show interfaces`. In the app: *Settings*, *Hotspot address*, type it in |
| **Phone** | Turn on **Bluetooth tethering**, and leave Wi-Fi on. The car uses the phone's mobile data while the hotspot is on |
| Pair | Remove the car in the phone's Bluetooth settings and pair it again, once |
| **No cable** | A phone on the cable goes first, and then nothing is done without one |
| Wait | Stay parked for two minutes. The hotspot goes on and the app opens by itself |
| To try again | Tap *Force Wi-Fi* on the app's first page, and give it a minute and a half |
| If it does not connect | The app's first page says why. Then plug the cable in: that must work as ever |
| Go back | Remove it, restart, and install 3.8.2 |

If you had 3.8.5, look at the internet connection in the car's settings once, and choose there what you had: that build may have changed it for good.

While a phone is connected without a cable, the car is not in any other Wi-Fi network. To send logs over Wi-Fi, turn the phone's Bluetooth off and wait two minutes. *wireless = 0* in `settings.txt` turns all of this off.

The logs are `service.log` and `view.log` in `\HDD3\homebrew\logs\AAProdigy`. No name, password or address is in them. The lines in the order in which they should come:

| Line in `service.log` | Meaning |
|---|---|
| `[hotspot] its address is typed in` | good. `is not typed in` instead: see above |
| `[phone] one is in the car's Bluetooth` | the car has the phone |
| `[bluetooth] the service is shown to phones: 0` | the phone can find it |
| `[phone] one has opened the service` | the phone has come. Without this line: pair it anew |
| `[hotspot] it is on` | the car's hotspot |
| `[internet] the car has it from a phone, over Bluetooth` | the car can be reached. `none from the phone in 40 s` instead: is Bluetooth tethering on? |
| `[phone] it is told where the app listens: ...` | with the address on the internet's side, or else the one on the car's own network, which is not likely to work |
| `[phone] on the hotspot: 0` | it has joined. `-11` or `-3`: check the address |
| `[app] 1 connections have come to it so far` | **the phone got through to the unit: none has come this far before** |
| `[phone] Android Auto runs` | all of it worked |

## What is new in Android Auto+ 3.8.2, and how to try it

**Phone calls and the Assistant's microphone.** It has not been in a car.

The app no longer claims the microphone from the car; it only opens it, as the car's original Android Auto does. While an app holds that claim, the car refuses a phone call its sound, so that nobody hears anybody. And the car could take the claim back while you spoke, after which the phone got nothing but silence.

- A microphone that does not open, or that stops, is opened again by itself after half a second.
- The app no longer switches on the car's noise canceler, which stayed on for whatever used the microphone next.
- The car's second sound output is given back when music starts.

It is built on 3.8.0, without the wireless test of 3.8.1. From 3.8.0 it has *Head-up display*, on the driver display's page of the settings: off as it comes, and not tried in a car either.

| Step | How to try it |
|---|---|
| Install | If **3.8.1** is installed: **remove** it in Homebrew, **restart the unit**, then install 3.8.2. Removing wipes the app's settings. From any other version, just update |
| Restart | Restart the unit once after installing: an older version may have left the microphone switched over |
| Calls | Make one and take one, by cable, with music on. Start one with the Assistant too, and have somebody call while it listens. Do both sides hear each other? |
| Assistant | Use it several times: with music, with the radio, right after a spoken direction, and with the voice button pressed again while it listens |
| Loudness | Does it understand you as well as before while driving? Without the noise canceler the microphone may be louder or noisier |

The log is `view.log` in `\HDD3\homebrew\logs\AAProdigy`. The lines that tell:

| Line | Meaning |
|---|---|
| `[mic] waveInOpen, device ...: 0` | the microphone is open |
| `[mic] closed: ... the loudest ... of 32767` | how loud you were; near 0 is silence |
| `[mic] opened again in half a second` | it had stopped or did not open, and is tried again |

## What is new in Android Auto+ 3.8.1, and how to try it

**A test of Android Auto without a cable, on top of 3.8.0.** It has not been in a car. Everything else is as in 3.8.0.

This build has a second program, a service that the unit starts with the car. It does nothing until a phone is connected to the car's Bluetooth, and nothing at all after three starts in a row that did not end well.

What it does: a phone that is paired with the car opens a service in the car's Bluetooth by itself. The car's hotspot is turned on, the app is opened, and the phone is told the hotspot's name and password. Then the phone joins and Android Auto starts.

**It depends on the phone.** A phone wants the address of the hotspot's radio, and the car does not tell it to any program: the unit's software was read for it once more, and no answer of the car's modem has it. So the phone is told the hotspot in two ways, in turn: with a made-up address at 5 GHz, and with no address. Each works only where Google has turned on a switch for that phone. A phone that has neither does not connect this way; the cable and *Start head unit server* work as before.

| Step | How to try it |
|---|---|
| Install | In Homebrew **remove** Android Auto+ first, **restart the unit**, then install 3.8.1. An update over a running service is rolled back. Removing wipes the app's settings |
| Start | Restart the unit once more, so that it starts the service. Stay parked |
| Pair | Remove the car in the phone's Bluetooth settings and pair it again, once. A phone paired before does not look for the new service. Leave the phone's Wi-Fi on, and no cable |
| Wait | Up to three minutes. The hotspot comes on and the app opens by itself; the phone tries up to four times, about 40 seconds each |
| If it does not connect | The app's first page says why. Then plug the cable in: that must work as ever |
| Go back | Remove it, restart, and install 3.8.0 or 3.7.1 |

The logs are `service.log` and `view.log` in `\HDD3\homebrew\logs\AAProdigy`. No name, password or address is in them. The lines that tell how far it came:

| Line in `service.log` | Meaning |
|---|---|
| `[wireless] ready for a phone` | the service is in the car's Bluetooth |
| `[phone] one has opened the service` | the phone has come. Without this line: pair it anew |
| `[phone] it is told the hotspot, at 5 GHz, with a made-up address` / `with no address` | which of the two ways this try is |
| `[phone] on the hotspot: 0` | it has joined. `-11`: it did not find it this way |
| `[phone] it has found the hotspot by its name alone` / `with a made-up address` | the way that worked; it is the first from then on |
| `[phone] it does not find the hotspot, neither with ...: given up for this drive` | the phone has neither switch |
| `[phone] Android Auto runs` | all of it worked |
| `... no connection of its has begun Android Auto in 45 s` | the phone joined, but the car's modem does not let it through to the unit |

## What is new in Android Auto+ 3.7.1, and how to try it

- Music on the driver display switches on and off at once, with no question of a new connection.
- Transparency is shown only with Turn by turn: Ours.
- Whoever still has the 720p picture as it came gets the upright one (720x1280), once; any other choice stays. Not on an IHU 3.0.

## What is new in Android Auto+ 3.7.0, and how to try it

- **Advanced → Position: Phone / Car.** With Car, the phone is offered the position from the car's own GPS (IHU 3.2). Phone is how it comes.
- Settings has a page for each display; on the driver display the map, the song, both or neither.
- Day or night stays as the car last told it while its signal is not known (tunnels).
- And the delay measurement of 3.6.3 (`[lag]` lines in the log).

## What is new in Android Auto+ 3.6.3, and how to try it

The log now says how long a picture of the phone is on its way through the unit, step by step (`[lag] 300 pictures ...`), and, after a finger on a still picture, when the phone's next picture came and when it was on the screen (`[lag] a finger ...`). Nothing else is changed: use Android Auto for a few minutes, tap around on still screens, and send the log.

## What is new in Android Auto+ 3.6.2, and how to try it

For a smoother picture with less delay, at every resolution. A picture of the phone is on the screen within 5 ms of its arrival (20 before, which let through fifty a second at best). OpenGL is given only the rows of a picture that are other than in the one before: a menu or a song that stands still costs next to nothing. A picture is passed over if a newer one is there already, so that the screen does not fall behind.

To try it: *Settings*, 60 pictures a second, with 720 and with *Upright*; then 1080. A moving map at 1080 still asks more of the unit than it has. The log tells: `[video] taking a picture over ... passed over`, `[screen] ... of 100 rows had to be given`, and the `[stats]` lines with how many pictures came and were drawn.

## What was new in 3.6.1

Fixes from the audit in issue #32 of the app's repository (by kamilpiwko), nothing new to see. A phone can no longer make the app write past the end of a name, get its own data sent back unencrypted during the handshake, or have 10 MB kept for a message it only announces. A live map that cannot be drawn is taken off the driver display instead of staying as a still picture. A stream of sound starts with what it should have in hand. Smaller things: the day and night fade, an IHU 3.0's display registers after a run that died, the Wi-Fi writer, the log (a turn's picture is no longer written into it whole).

To try it: use it as ever, by cable and Wi-Fi, with the live map; nothing should be different.

## What was new in 3.6.0

Three contributions, on the main channel too. None of the three has been in a car in this form.

| New | How to try it |
|---|---|
| **The song with its cover below the live map** (by Salru13), off as it comes | *Settings*, *Music*, with the live map on; then plug the phone in again and play a song |
| **Japanese street names and song titles in their own letters** (by donaldchi) | A route or a song with a Japanese name, with *Turn by turn: Ours* for the street |
| **Arabic, Hebrew, Thai, Korean, Chinese and other writing**, drawn by the unit itself (by Salru13). Should the app end while the unit draws such a line, it is not tried again and the line is question marks as before | The same, in such writing. The log has `[words]` lines |

## What was new in 3.5.0

The release on the main channel. As it comes, *Turn by turn* is *App's*, *Roundabouts* is *App's picture* and the *Live map* is *Standard*: set once on a unit that has its settings from before, and to be changed on the *Advanced* screen as ever. The trial of 3.4.10 is taken out again: the car and the unit are named to the phone as before.

## What was new in 3.4.10

A trial for the bars that stay dark by day. The car's own Android Auto sends day and night as this app does, and no theme; what it does differently is how it names itself. This build names the car and the head unit the same way (*Volvo Cars*, *Mitsubishi Electric Corp.*, *SPA Plus*, *519A*, read in the car's program). The phone may take it for a car it has not seen and ask its first questions again. `car_identity = 0` in `settings.txt` goes back.

To try it: plug the phone in, then *Settings*, *Theme*, *Light* and *Dark* by day, and see whether the bars follow with the map.

## What was new in 3.4.9

A trial: the phone is told the theme "automatic" for its bars (`phone_bars = 3`, as it comes), in the hope that it then follows day and night itself, bars and map together, as *Theme* changes. A fixed light or dark (`phone_bars = 1`) it takes as it connects only.

To try it: plug the phone in again after the update, then *Settings*, *Theme*, *Light* and *Dark* by day. Do the bars follow, with the map, without a break? If they stay dark whatever is chosen, the phone does not do it.

## What was new in 3.4.8

Seen in a car with 3.4.7: asked for another theme three seconds into a running picture, the phone said nothing more, as it did in 3.4.5. So the phone is told the theme for its bars as it connects and not again (`bars_theme = 1`, as it comes now). A change of *Theme*, or dusk, changes the map at once and the bars when the phone connects the next time.

## What was new in 3.4.7

On a unit that had run 3.4.5, 3.4.6 never asked the phone for the other theme: 3.4.5 had saved `ui_theme = 1`, which in 3.4.6 meant "only as the phone connects". The setting is now called `bars_theme` (2 as it comes), and the old line is dropped. Try it as written for 3.4.6 below.

## What was new in 3.4.6, and how to try it

In 3.4.5 a change of *Theme* ended the connection: the phone was asked for the other theme in the moment its picture started again, and said nothing more. Now it is asked three seconds into a running picture. Should the phone end the connection over that as well, the app notes it (`bars_theme = 1` in `settings.txt`) and from then on tells the theme only as the phone connects.

To try it: *Settings*, *Theme*, *Dark*, back to Android Auto, and wait five seconds. Either the bars turn dark without a break, or the connection ends once more and never again for this reason. The log tells which.

## What was new in 3.4.5

By day Android Auto drew its map light but its own bars and menus dark, with *Theme* on *Auto* and on *Light*: the phone takes day and night for the map only. It is now told a theme for its bars as well, light by day and dark by night, at the start and again when day turns to night.

To try it: connect by day and look at the bars; then *Settings*, *Theme*, *Dark* and back to *Light*: the bars should follow without plugging in again. The log has a line `[aa] the phone is asked to draw its bars dark` (or `light`) for each change. `ui_theme = 0` in `settings.txt` turns it off.

## What is new in 3.4.4

The *Voice volume* on the Advanced screen is 175% as it comes, no longer 100%. A unit that has saved its settings with 3.4.1 to 3.4.3 keeps the 100% it saved: move the slider there.

## What is new in 3.4.3, and how to try it

| New | How to try it |
|---|---|
| **Turn by turn: Ours / App's** on the Advanced screen, *Ours* as it comes. With *App's*, the phone draws its own card with the next turn into the live map on the driver display, as Waze or Google Maps make it, and this app's card stays away. Waze's own card knows a roundabout's exit | Settings, *Advanced*, *Turn by turn*: *App's*, then plug the phone in again. Drive a route with Waze through a roundabout, with the live map on |

*App's* is for the live map. The phone's card is larger than ours and is drawn by the phone where it likes; the *Transparency* slider is for our card only. The words and the small picture that the driver display shows without the live map stay ours: for a roundabout there, see *Roundabouts* in 3.4.2 below.

## What is new in 3.4.2, and how to try it

Roundabouts with Waze. In the drive of 28 December Waze told the app "exit 5" at a roundabout whose second exit of three was the one, and went on saying 5 for the turns after it, the arrival too. So the number Waze gives a car's turn display is not the exit. Waze's own picture on the screen was right, because Waze draws that itself.

| New | How to try it |
|---|---|
| No arrow is made up from a roundabout's number any more, and the number is not written. A roundabout that comes with a number and no angle (Waze) is shown as a plain ring; one that comes with an angle (Google Maps) has its arrow and its exit as before | A route through roundabouts with Waze: a ring, the word *Roundabout*, no "exit 5" |
| **Roundabouts: Drawn here / App's picture** on the Advanced screen. With *App's picture* the phone is asked for the navigation app's own picture of each turn, and a roundabout is shown with that on the driver display | Settings, *Advanced*, *App's picture*, then plug the phone in again. **Whether Waze sends its picture this way is not known yet**: this build is to find out |
| The arrow of a roundabout stays clear of the edge of its picture: one straight up lost its tip | A roundabout with Google Maps, straight over |

With *App's picture*, the log tells what came: `[aa] the navigation app's own picture of the turn: N bytes` for each, and the first few pictures themselves, as lines `[dim] png ...`. Send the log after a drive through a roundabout or two: with the pictures in hand the card on the live map can show them too. That card has the plain ring for now. If no such line is in the log, the phone sends no pictures in this way, and that is worth knowing as well.

## What is new in 3.4.1, and how to try it

| New | How to try it |
|---|---|
| **Voice volume**, a slider on the Advanced screen: how loud directions and the assistant are beside the music, from 50% to 300% of how the phone sends them. They come softer than music does | Settings, *Advanced*. It holds at once: ask the assistant something, slide, ask again. Every unit |
| The switch of 3.4.0 is called **Voice channel**: *With music* or *Car's own*. Its name was cut off | |

At 300% loud speech is cut off at the top and can sound rough: go as far as it sounds good.

## What is new in 3.4.0, and how to try it

**Voice on its own volume** (from 3.4.1: *Voice channel*, *Car's own*): a setting, off as it comes. IHU 3.2 only. **Not yet heard in any car.**

| New | How to try it |
|---|---|
| Directions and the assistant are played on the car's own source for spoken directions instead of inside the music. The car has a volume of its own for that source: the dial should set the voice while it speaks, and the music otherwise | Settings, *Advanced*, *Voice on its own volume*: *On*. Play music, start a route, and turn the dial while a direction is spoken; then again while only music plays. Ask the assistant something too |
| Whenever the car refuses the source or does not answer within 0.8 s, that prompt is mixed into the music as before, and the car is not asked again for half a minute | A phone call is one case |
| While the phone listens (the assistant's microphone), speech stays in the mix, so that the microphone keeps its way | |

What to look for in the log, lines with `[guide]` and `[sound] the car's source for directions`:

- `[guide] the car's own source for directions can be asked for`: the way into the car's programs is up. If it says `is not used`, the line before says why.
- `is ours after N ms: speech is played there`: the car gave it. **Was the voice heard, and did the dial set it alone?** That is the question of this build.
- `refused` or `no answer in 800 ms`: mixed as before.

It is done as another Android Auto for these units does it, which found on a car that the car's "second output" (what this app asks for while the radio plays) is given and then heard nowhere, and that the source asked for from the HMI manager is the one that plays. This needs an end of the app in the car's internal messaging library, made in memory of the app: so the library is checked to be exactly the one of an IHU 3.2 first, and a run that ends while it starts is not followed by another try until the setting is chosen anew. If the app closes when the setting is put on: send the log, and it stays off by itself.

## What is new in 3.3.9, and how to try it

| New | How to try it |
|---|---|
| The resolution for *Custom* is typed into two fields, width and height, with the × between them: no × to type | Settings, *Advanced*, *Custom*, tap *Resolution*: type the width, tap the other field (or *Next*), type the height, *Save* |

## What is new in 3.3.8, and how to try it

| New | How to try it |
|---|---|
| **Live map: Standard, Full or Custom** on the Advanced screen. *Standard*: the car's own driver display. *Full*: all of the 640x480 the unit sends, nothing counted as covered. *Custom*: a resolution of one's own | Settings, *Advanced* |
| With Custom, a tap on **Resolution** brings keys over the page: type `2400`, `×`, `700`, *Save* | Used when the phone next connects. The log says `[session] the live map is asked for in` |

Custom draws the map in that shape and puts it over all of the 640x480 the unit sends, for a driver display that stretches it over its opening. In `settings.txt`: `live_map_area` 0, 2 or 3, `live_map_width`, `live_map_height`.

## What is new in 3.3.7, and how to try it

The Advanced screen made plain. This replaces what 3.3.3 to 3.3.6 had there.

| New | How to try it |
|---|---|
| **Live map: Standard or Full.** Standard is the car's own driver display. Full is for a driver display with a larger opening for the map | Settings, *Advanced* |
| With Full: **two fields, width and height**, typed with the keys below them. Tap a field, type the size of the opening, such as 2400 and 700 | Used when the phone next connects. The log says `[session] the live map is asked for in` |

With Full and a size, the phone draws its map in that shape and it is put over all of the 640x480 the unit sends, for a driver display that stretches it over its opening. With a field empty, Full is 640x480 with nothing counted as covered. More than a phone sends is asked for smaller in the same shape.

In `settings.txt` as before: `live_map_area` (0 Standard, 2 Full), `live_map_width`, `live_map_height`, and `live_map_fill = 0` to keep the picture's shape on the plane instead.

## What is new in 3.3.6, and how to try it

For a driver display with an opening for the map of another shape, such as 2400x700.

| New | How to try it |
|---|---|
| *Live map picture: on the display* on the Advanced screen: **Keep shape** (as 3.3.5: the picture in its own shape on the plane, black beside it) or **Fill** (the picture over all of the plane, squeezed if need be) | Settings, *Advanced*. *Fill* is for a driver display that stretches the plane over its opening: the picture then comes out in its right shape there |
| Width and height take the size of the opening itself, up to 3840. More than a phone sends is asked for in the same shape, a half or a third of it: 2400x700 is asked for as 1200x350, the middle of 1280x720 | Width 2400, height 700, *Fill*, then plug the phone in again. The log says `1/2 of it is asked for` and `shown as 640x480 on the plane` |

How a wide opening is filled, and what limits it: the phone draws its map in the shape of the opening (2400x700 is 24 to 7). The unit sends the driver display a plane of 640x480 and no more. With *Fill* the wide picture is squeezed onto all of that plane, and a driver display that stretches the plane over its 2400x700 shows it wide again, edge to edge. What arrives is 640 points across, however large the opening: sharper needs a larger plane from the unit, which is not built. With the car's own driver display *Fill* looks squeezed: that is as it should be.

## What is new in 3.3.5, and how to try it

| New | How to try it |
|---|---|
| The live map's picture to the point: any width and height, odd ones too, such as 900x909. In 3.3.4 an odd number lost a point and the screen went in twenties only | Settings, *Advanced*: beside −20 and +20 there are −1 and +1. The log says `[session] the live map is asked for in 900x909` |

All else as in 3.3.4, below: the unit still shows it on its plane of 640x480, and the large sizes are much work.

## What is new in 3.3.4, and how to try it

For a driver display theme of one's own: the picture the phone draws for the driver display, in any size.

| New | How to try it |
|---|---|
| *Live map picture: width* and *height* on the Advanced screen, 20 points at a time, from 200x200 up to 1920x1080 (or 1080x1920). *Auto* is the usual 640x480. Also `live_map_width` and `live_map_height` in `settings.txt`, to the point | Settings, *Advanced*, set both, then unplug the phone and plug it in again. The log says what was asked: `[session] the live map is asked for in` |
| A phone sends only a few sizes: 800x480, 1280x720, 1920x1080 and the two upright ones. The size wanted is asked for as the middle of the smallest that holds it: 900x900 is the middle of 1920x1080, 1000x600 of 1280x720, 700x440 of 800x480 | |
| *Live map area* (3.3.3) says what of that picture the theme covers. With a size of one's own, the numbers `live_map_edge_...` in the file are in points of that picture | |

What it does not do yet, and what it costs:

- **The unit still shows it on its plane of 640x480.** That is all the unit sends to the driver display today. A larger picture is fitted into it in its own shape, with black beside it, by the nearest point: 900x900 is shown as 480x480. So until the driver display's side takes more, a larger size gives another shape and another layout, not more detail.
- **It is decoded on the processor**, beside the big picture. 800x480 is what has run in cars. 1280x720 is about two and a half times the work and 1920x1080 six times: expect the live map to stutter at the large ones, and try 1280x720 or less first. The log says how long each picture takes: `[map] last ... decoding`.
- An IHU 3.0 keeps 640x480.

On the PC a picture of 400x400 went through the whole program onto the display; the larger sizes only as far as what the phone is asked for.

## What is new in 3.3.3, and how to try it

For a driver display theme that shows more of the live map than the car's own.

| New | How to try it |
|---|---|
| *Live map area* on the Advanced screen: **Standard** (the car's own theme, with the gauges over both sides), **Larger**, or **Full**. It is told to the phone when it connects, and the phone spreads its map, its signs and Waze's bar over that area | Settings, *Advanced*, pick one, then unplug the phone and plug it in again. With the car's own theme, Larger and Full put things under the gauges: that is as it should be, they are for another theme |
| Exact numbers in `settings.txt`, in points of the plane of 640x480: `live_map_edge_sides`, `live_map_edge_top`, `live_map_edge_bottom` (-1 = by the choice above). Picking a choice on the screen puts them back to -1 | `live_map_edge_sides = 20` and so on, for a theme whose opening has been measured |

What this is and is not: the picture for the driver display stays 640x480, the size of the plane the unit has for it. The setting changes what the phone is told is free on it. Standard is 80 at each side, 44 above, 72 below; Larger is half of that until a theme has been measured; Full is nothing covered. Our own turn card keeps its place at the top in all three. The log says what was told: `[session] the live map: the phone is told that`.

## What is new in 3.3.2, and how to try it

| New | How to try it |
|---|---|
| The phone no longer thinks the car is driving while it stands. The car tells the app only when that changes, and the app took it for driving until told: started in a standing car, it stayed so until the first drive and stop. Now the car counts as standing until it says that it drives | Start the car, connect, and before moving off open the keyboard in Maps or scroll a long list in Spotify: nothing should be locked. Drive off: it locks. Stop: it unlocks |

The log says `[car] speed level 3, the driver is restricted` when the car reports driving and `speed level 1, the driver is free` when it stands.

## What is new in 3.3.1, and how to try it

Everything of 3.3.0, and steadier fingers:

| New | How to try it |
|---|---|
| Two fingers are put right before the phone hears of them. The screen sometimes mixes the two up: it mirrors a twist, loses a finger and finds it again, or lets one jump while the other stands still. Each report is now laid against where the fingers were going | Google Maps: twist the map with two fingers, both ways, and pinch in and out. It should turn the way the fingers turn and not snap back or zoom wildly |
| A finger lost for a moment in a drag does not end the drag | Drag the map slowly a long way |
| Touches are timed the way the car's own Android Auto does (in nanoseconds; before in microseconds) | Flick a long list and the map: they should glide on as on the phone. If something feels worse than 3.3.0, set `touch_micros = 1` in `settings.txt` and say so |
| Never more than two fingers are passed on; a third is mostly a palm | |

After a two-finger gesture the log says what was put right: a line that begins `[touch] two fingers for`. Those lines from a drive show whether the screen does mix fingers up in this car, so send the log either way.

Not tried in a car yet: on the PC only, with reports made up to be like the faults others saw on this screen.

## What is new in Android Auto+ 3.2.3, and how to try it

| New | How to try it |
|---|---|
| A roundabout's arrow points to its exit. In 3.2.2 every one pointed straight up: the phone gives most roundabouts with the number of the exit only, and the arrow needed an angle. Now it is taken from that number: the first exit a quarter of the way round, the second straight over, the third three quarters, later ones further round | A route with roundabouts and different exits, *Maps on the driver display* on |
| Where the phone does give an angle, the arrow follows that | |
| The arrow is no longer cut off at the edge of its picture | |

With the number alone the arrow is an estimate, as if the exits lay evenly round the ring: on a roundabout with five or six exits it can be a little off. The words beside it give the number of the exit.

## What was new in 3.2.2

| New | How to try it |
|---|---|
| The roundabout on the driver display is drawn cleanly now - a plain ring, the way in from the bottom, and a crisp arrow leaving at the exit - instead of the earlier lumpy shape | A route through a roundabout, *Maps on the driver display* on |

The exit angle came out right on a left-hand-traffic drive (the arrow leans the correct way). Tell me if a roundabout still looks wrong anywhere.

## What is new in 3.2.1, and how to try it

| New | How to try it |
|---|---|
| Roundabouts on the driver display are drawn with the exit at its real angle, so every exit looks different, and the ring turns the right way for the country | A route through a roundabout, *Maps on the driver display* on |
| The live map's light or dark follows the app's *Theme* setting (Auto = day and night as the car), like the main picture | Theme *Auto*, after dark, with the live map on |
| A day/night change fades the live map through black instead of flashing the driver | Drive from day into evening with the live map on |
| An advanced setting for how many pictures the phone sends ahead over a **cable** (1 to 12, 4 as it comes): fewer feels quicker to the touch when you drag, more is smoother | Settings, then *Advanced*. It takes hold when the phone next connects. Wi-Fi is left as it was |

The roundabout direction (which way the ring turns) is worked out from the protocol but not yet confirmed in a car; tell me if a roundabout looks mirrored.

## What is new in 3.1.2, and how to try it

From the pull requests of Salru13 (#17), kamilpiwko (#20) and AYastrebov (#13, #14).

| New | How to try it |
|---|---|
| The live map keeps clear of more rows at its bottom, so that Waze's bar with the arrival time is not cut off | Waze with a route, *Maps on the driver display* on |
| Only what has changed on the live map is written to the display, which takes less time | Drive with the map on. The log says how much: `of 100 points written` |
| The live map does not close and open again at a dark picture, and stays when the car takes the display back now and then | A longer drive, also in the dark |
| `live_map_dpi` (80 to 240, 140 as it comes): how large things are on the live map. `map_theme` (0 as the car, 1 light, 2 dark) | In `settings.txt`, in the folder `AAProdigy` on a USB stick; then connect the phone anew |
| The hint under *Maps on the driver display* follows what the car's driver display is set to | Change the driver display application in the car, and look at the settings |
| An 8-inch driver display, which shows no map, is not sent one | Only in a car with that display |
| Safer inside: a broken message from the phone cannot write into other memory; the connection, sound, decoder and crash handler wait for each other properly | Plug the phone in and out a few times, change between Wi-Fi and cable, close and open the app |
| On an IHU 3.0, the picture comes back after the reversing camera (this build is offered for the 3.2 only) | |

## What was new in 3.1.1

Everything since 3.1.0. Each test build is one higher than the last.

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

After a drive, the log of Android Auto+ is at `\HDD3\homebrew\logs\AAProdigy\view.log` on the unit. No names, titles, streets or addresses are in it.

This project is not affiliated with Volvo, Google or Plex.
