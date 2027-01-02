# SPAppstore dev

Test builds of [Android Auto+](https://github.com/aaayd/SensusAndroidAutoPlus), Player for Plex, Notify App, Display Sample, Internet Sample, Web Browser, Screen Off and Themes, for [Homebrew](https://github.com/aaayd/SPAppstore), the app installer for Volvo Sensus head units.
Released versions are in [SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo), which Homebrew starts with.

> [!CAUTION]
> **These builds have been tested on a PC only, not in a car.** Try them parked. Installing unofficial software can permanently damage your car's head unit; you do it at your own risk.

To add it: open **Homebrew**, then **Repositories**, **Add repository**, and type `aaayd/SPAppstore-DevRepo`.

| App | Version | IHU | By | Source |
|---|---|---|---|---|
| Android Auto+ | 3.8.34 | 3.0, 3.1, 3.2 | aaayd | [Source](sources/AndroidAutoPlus-3.8.34.zip) ([GPL 3.0](licenses/androidautoplus.txt)) |
| Player for Plex (unofficial Plex client) | 0.1.3-beta | 3.2 | aaayd | [Source](sources/PlayerForPlex-0.1.3-beta.zip) (GPL 3.0, [parts by others](licenses/playerforplex.md)) |
| Notify App | 0.4.0-beta | 3.0, 3.2 | aaayd | [Source](sources/NotifyApp-0.4.0-beta.zip) (PolyForm Noncommercial 1.0.0) |
| Display Sample | 1.0.1 | 3.0, 3.1, 3.2 | aaayd | [Source](sources/DisplaySample-1.0.1.zip) (MIT, the part that drives the display GPL 3.0) |
| Internet Sample | 0.3.0 | 3.0, 3.1, 3.2 | aaayd | [Source](sources/InternetSample-0.3.0.zip) (MIT, with [BearSSL](https://www.bearssl.org/) by Thomas Pornin and others: `THIRD-PARTY.md` in it) |
| Web Browser | 0.1.0 | 3.2 | aaayd | [Source](sources/WebBrowser-0.1.0.zip) (MIT) |
| Screen Off | 1.0.0 | 3.0, 3.2 | aaayd | [Source](sources/ScreenOff-1.0.0.zip) (MIT) |
| Themes | 0.4.0-beta | 3.2 | aaayd | [Source](sources/Themes-0.4.0-beta.zip) (MIT) |

To go back, choose an older version of Android Auto+ in Homebrew: those from 3.4.10 on are here too. The [sources](sources) go back further.

## Themes 0.4.0-beta, and how to try it

Sets **the theme of the driver display (DIM) and the theme of the centre screen (IHU) apart from each other.** The car's own menu always sets both at once. Two sections, each with Default, Chrome Rings, Performance, Minimalistic and Polestar; the lit one is what the unit has stored.

Earlier builds only wrote the stored value and nothing changed, because the displays do not read it live. This build, after writing, asks the unit to re-apply the current driver profile through IPILib (`IPI_VF::NotifyUserProfileId`, the same channel the Android Auto app uses) - which is when VehicleFunction re-reads and re-applies the stored themes. The profile is not switched; only the two themes should move. **Experimental, not yet confirmed in a car.**

1. Open the app. Pick a theme in the **IHU** section, then one in the **DIM** section. Each tap stores it and asks the unit to re-apply.
2. Watch both displays. If nothing moves, tap **Re-apply now**. If still nothing, the log will say what each call returned.
3. To undo, pick a theme in the car's own menu: it sets both again.

The log is at `\HDD3\homebrew\logs\Themes\view.log`: it has the profile id, what was stored, each `NotifyUserProfileId(...)` result, and every later change by the unit.

## Screen Off 1.0.0, and how to try it

Turns the **backlight** of the centre screen off, not just the picture: the car's own "screen off" leaves the light on behind a black picture. A tap on the screen or the home button turns it on again, as bright as it was.

![Screen Off in full screen and on the home screen](docs/screen-off.png)

**Off and on work in one car with an IHU 3.2** (0.1.1). The same package is on the main list as 1.0.0, with [a page of its own](pages/0x000000E1/README.md). What is new since 0.1.1 has only run on a PC against stand-ins, and no version has been in a car with an IHU 3.0:

| New | What it does |
|---|---|
| A fade | the picture fades to black and the light goes down with it in about 0.7 seconds; up again in a quarter of a second |
| *On for camera and sensors* (on as shipped) | while the screen is off, it comes on for the parking camera, the parking sensors, a pop-up or a call of the car's own |
| *Off again when that is over* (off as shipped, under the switch above) | when the screen came on for the car, it goes off again once the camera is done or the car says that nothing covers the screen. Nothing tells when the parking sensors alone are done |
| A tap anywhere | the display's own sign for a touch is watched, so a tap turns the screen on whatever is shown, also outside the app |
| The brightness dial | turned while the screen is off, it no longer turns the screen on; the new brightness is used when it comes back |
| *Follow the car's own screen off* (off as shipped) | holding the home button turns the light off too. A small program does that in the background. **Not on an IHU 3.0**, where the car gives no sign of its own screen off: the switch is greyed there |
| *Start with the car* (off as shipped) | the unit starts that background program by itself. Only together with the switch above |

Park for the first try:

| Step | How to try it | Expected |
|---|---|---|
| Fade | Open the app, tap the round button | full screen, then a soft fade to dark. Even, or in jumps? |
| Tap, home button | Tap the screen; off again, press the home button | on again each time |
| Camera, sensors | Off, then choose reverse, or drive up to something | on again by itself |
| Follow (IHU 3.2) | Switch *Follow the car's own screen off* on, leave the app, hold the home button | the car's own screen off, and a moment later the light goes out. A tap brings both back |
| Start with the car | Switch it on, restart the unit, do not open the app, hold the home button | as above, from about a minute after the start |

**A car without CarPlay:** the car tells about its own screen off through its CarPlay program, which probably runs in every car, with CarPlay or not; no such car was looked at. If it does not run, *Follow the car's own screen off* does nothing, and from 0.2.1 the app says so. The button, tap, home button and the first switch do not need it.

Starting with the car is only ever switched on by its switch. It is switched off by that switch, by **Homebrew's recovery stick** (a USB stick with a file whose name begins with `homebrew_recovery`; Homebrew does it for every app it installed, and Screen Off's own programs look for the same stick), and by itself if the unit went down within a minute of its last start. The app can be uninstalled at any time: the background program does not run from the app's folder, and ends when the app is gone.

If the screen ever stays dark: tap it, press the home button, or restart the unit (hold the home button until it restarts, about 20 seconds). If the car says something that the app does not hear, the light stays as it was: hold the home button and tap once more.

The logs are in the folder all Homebrew apps share, `\HDD3\homebrew\logs\ScreenOff`, which Remote Logger sends: `view.log` (the app), `watch.log` (the background program), `boot.log` (what the unit started). The lines that matter most: `[words] the car tells DIPO: screen status N`, `[screen] off: brightness 0 is set`, `[screen] on again (...)` with the reason.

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

## Android Auto+ 3.8.34: the same as on the beta list, and how to try what is new

This is the very package of the [beta list](https://github.com/aaayd/SPAppstore-Repo/tree/beta), byte for byte. **A new first page**, and the pages in the logo's purple. Not tried in a car: looked at on a PC.

| Step | How to try it | Expected |
|---|---|---|
| Map off | with the live map and *Music* on, *Settings, Driver display*, switch *Map* off | at once the car's own driver display: the song with its cover while the phone plays. *Music* shows off too |
| Music alone | then switch *Music* on and reconnect | the song alone, drawn by the app, as before |
| Android Auto as before | connect the phone as ever | everything as in 3.8.32. *How to connect* on the first page has a new choice, *Android Auto* or *CarLife*; leave it on *Android Auto* |
| Voice button | with the phone connected, hold the steering wheel's voice button | the phone listens, as before |
| CarLife (only with a phone that has it) | first page, *How to connect*, choose *CarLife*; car and phone in the same Wi-Fi, start the wireless connection in CarWith or CarLife+ | the phone's picture with touch and sound. Tried by its author on a 3.2 only |
| Car start after Android Auto | play music from the phone, shut the car off and lock it, start it again a while later | no radio: silence until the phone is connected, then the phone's music. The *Car audio / AA* switch shows AA |
| Car start after the radio | choose the radio, shut the car off, start it again | the radio plays, as before |
| Turn by turn: App | *Settings, Driver display, Turn by turn: App* (as it comes), reconnect the phone, start a route | the navigation app's own turn card is in the live map on the driver display. Please say whether it was there in 3.8.30 too |
| Turn by turn: Off | choose *Off*, reconnect, start a route | the map alone, no card of either kind |
| Turn by turn: Ours | choose *Ours*, reconnect, start a route | this app's card over the map's upper edge |
| Picture by itself | open the app's pages (the arrow on Android Auto's bar), unplug the phone, plug it in again | Android Auto's picture comes by itself. In 3.8.29 the page turned green and waited for a tap |
| Open the app, no phone | look at the page | the logo in a grey ring of seven parts, *Connect your phone*, one line below it, the link *How to connect*, *Try again* |
| How to connect | tap the link | the instructions in a box, *Close* |
| Plug the phone in | watch the ring | the parts fill in purple one after the other, the one under way pulses, and its name is above the headline |
| Connected | wait | the ring turns green, a wave goes out from it once, and Android Auto's picture comes |
| Back on the page | the arrow on Android Auto's bar | the green ring, *Android Auto is connected*, the phone's name, *Sound* with *Car audio* and *AA*, a green button back |
| Back to the picture | tap the green ring, or the button | Android Auto's picture |
| Small view | make the app small while the page shows | the ring on the left, what is going on beside it, and the same switch for the sound |
| It fails | pull the cable while it connects | the part where it stopped is red |

The *Sound* switch is there when *Car audio* is *Stays on* or *Car's own* and the car has said what it plays.

## Android Auto+ 3.8.26: the same as on the beta list, and how to try what is new

This is the very package of the [beta list](https://github.com/aaayd/SPAppstore-Repo/tree/beta), byte for byte. Not tried in a car. New beside 3.8.21:

| Step | How to try it | Expected |
|---|---|---|
| The button | small view, look at the third button | the radio's sign while the radio plays, the phone's while the phone plays. A tap changes to the other |
| The radio stays | choose the radio, touch nothing for a minute | it plays on. Before 3.8.26 the phone took the sound back after a few seconds |
| Alerts over the radio, without asking | radio on, let Waze speak or use the voice button | it is heard, and the radio goes on about three seconds after it |
| Music at once | *Car audio: Car's own*, radio on, press play on the phone | the car changes to the app and the music is heard within a second or two, at the first try. Before 3.8.25 the radio fell silent and nothing came until a second tap |
| Alerts over the radio | radio on, let Waze speak or ask the assistant | it is heard, and after it the radio goes on by itself |
| Voice | ask the assistant something; drive with Waze | both are heard again, with the music's volume. 3.8.21 to 3.8.23 had set *Voice channel: Car's own*, which was silent in the car; it is set back once |
| Warning | Bluetooth off on the phone, plug it in, wait half a minute | a strip above the picture: the phone is not connected to the car's Bluetooth, calls will not go through the car. The picture is a little smaller below it |
| Small view | make the app small | the strip is there too |
| OK | tap *OK* | it goes; plug the phone in again and it comes again |
| For good | tap *Don't show again* | never again, until *Settings, Advanced, Call warning: On* |
| By itself | Bluetooth on, let the phone connect to the car | within half a minute the strip goes |
| The arrow | full screen, look at Android Auto's own bar | the arrow that leads out of Android Auto to the app's pages is there again, as up to 3.4. The round button of 3.8.22 is gone. Not there, or the phone connects worse: please send the log; `protocol_plain = 1` in `settings.txt` is the way back |

If the warning comes although the phone is in the car's Bluetooth, or never comes: please send the log, the lines with `[calls]` and `[view]`.

## What is new in Android Auto+ 3.8.21, and how to try it

**The car's sound as with the car's own Android Auto.** Not tried in a car: it ran only on a PC. On an IHU 3.0 nothing changes.

The app cannot be the car's source "Android Auto" itself: the car's own program holds that, and runs all the time. What it does now is behave as that program does, as read in it. *Settings, Advanced, Car audio* has a third choice, **Car's own**, and it is on after the update (once; *Stops* is how it was before).

| Step | How to try it | Expected |
|---|---|---|
| Radio stays | Radio on, open the app, plug in the phone, start nothing | the radio plays on |
| Phone plays | Press play on the phone or in Android Auto | within a second or so the car changes to the app, the music is heard |
| Back to the radio | Choose the radio in the car (the media tile, or the *Car audio* button in the app) | the radio plays, the phone's music stops |
| And back | Open the app's tile again, or the *Phone* button | the phone goes on playing by itself: the app presses play for you |
| Directions | Radio on, start a route | the car changes to the app for the direction, so that it is heard |
| A call | Take a call while music plays | after it the music goes on |

If the app has no sound at all, or the radio stops by itself: *Car audio: Stops* is the way back, and please send the log. The lines that matter begin with `[radio]`, `[sound]` and `[guide]`.

Else it is 3.8.20 of the [beta list](https://github.com/aaayd/SPAppstore-Repo/tree/beta), which is here under *Versions* too. Whoever has a wireless test (3.8.5 to 3.8.18) removes it and restarts the unit first.

## Android Auto+ 3.8.20: the same as on the beta list

This is the very package of the [beta list](https://github.com/aaayd/SPAppstore-Repo/tree/beta), byte for byte: what is in it is in its [changes](https://github.com/aaayd/SPAppstore-Repo/blob/beta/pages/0x000000DA/CHANGELOG.md). It has **no Android Auto without a cable**: the wireless tests ended with 3.8.18, whose source is in [sources](sources). Not tried in a car.

Whoever has a wireless test (3.8.5 to 3.8.18) removes it and restarts the unit first.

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
