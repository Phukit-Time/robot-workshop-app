<div align="center">

<img src="pictures/logo.png" width="104" alt="The Robot Workshop logo: a microchip that is also a robot's head">

# Robot Workshop

**Build a robot, wire it, write its code and drive it, all on your computer.**<br>
A Windows app for people who want to learn robots and electronics without buying anything first.

[What you can do](#what-you-can-do) · [Finished robots](#eleven-finished-robots) · [Circuit lab](#the-circuit-lab) · [Get the app](#get-the-app)

**[Download the app for Windows](https://github.com/Phukit-Time/robot-workshop-app/releases/latest/download/Robot-Workshop.zip)** (about 160 MB)

<img src="pictures/grab.webp" width="720" alt="A small car with an arm drives to a wooden block, closes its three hooks around it and carries it away">

<sub>The claw car takes a block. You drive it with W, A, S and D, and G closes the claw.</sub>

</div>

## In short

- **148 robot parts** that you screw, clip and plug together: plates, brackets, motors, wheels, boards, batteries, sensors, lights and screens.
- **Real Arduino code** runs the robot. You can change it and see at once what happens.
- **Electricity and weight count.** With a wrong wire the robot has no power or doesn't listen, and a weak motor can't lift a heavy arm.
- **11 finished robots**, each with a guide that shows every step.
- **A circuit lab** with a breadboard, 312 parts and 90 ready-made circuits.
- **Two robots in one room.** They see each other, talk by radio and do a job together.
- **17 missions**, from switching on a light to a tower that two robots build.
- It works **without internet**, and everything you make stays on your computer.

New to all this? Press `Start` on the first page. The app shows you how to build a small car, one step at a time.

<img src="pictures/home.jpg" alt="The first page of the app, with a button to build your first robot, the missions, the circuits and the finished robots">

## What you can do

### 1. Build

Drag a part onto the robot. A see-through purple copy shows where it will go. A card at the top always says what to do next, and can do it for you.

<img src="pictures/build.jpg" alt="The Building page: a list of sensors on the left, and a spider robot with four orange legs on the right">

### 2. Wire

The app counts the wires that are there and the ones that are missing. It says what each wire is for, and shows both ends of the next one.

<img src="pictures/wire.jpg" alt="The Wiring page: a car with 10 of its 16 wires. A dashed red line shows where the next wire goes">

Every robot also has a flat wiring diagram that you can print or save. You can look at all wires, only the power, or only the signals.

<img src="pictures/diagram.jpg" alt="The wiring diagram of the scout robot, with every part as a box and every wire in its own colour">

### 3. Code

Click a line, and the app says in plain words what it does and which part it is about. Sliders change the numbers while the robot runs. You can also pause and go one line at a time.

<img src="pictures/code.jpg" alt="The Coding page: Arduino code with sliders above it, and an explanation of one line below it">

### 4. Test drive

Put the robot on the floor. Add boxes, lamps, candles, coloured paper or a black line, and see how it copes.

<img src="pictures/floor.jpg" alt="The claw car on a concrete floor, with things on the left that can be put into the room">

### 5. Let two robots work together

Press `Add a robot`, and a second one comes into the room: another finished robot, or one of your own. Each has its own parts, wires and code. With a radio part they send each other words. In this mission you drive the claw car and bring the blocks, and the robot arm builds a tower with them.

<img src="pictures/team.jpg" alt="The claw car holds a red block over yellow corners on the floor. The robot arm waits next to its tower">

## Eleven finished robots

Open one and drive it, or let the guide show you how to build it.

<table>
<tr>
<td align="center" valign="top" width="25%"><img src="pictures/robots/car.jpg" alt="Robot car"><br><b>Robot car</b><br>Drives and avoids things<br><sub>15 steps</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/robots/spider.jpg" alt="Spider"><br><b>Spider</b><br>Walks on four legs, with 12 servos<br><sub>18 steps</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/robots/arm.jpg" alt="Robot arm"><br><b>Robot arm</b><br>Picks things up with three hooks<br><sub>13 steps</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/robots/rover.jpg" alt="Claw car"><br><b>Claw car</b><br>You drive it and grab things<br><sub>16 steps</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><img src="pictures/robots/biped.jpg" alt="Walker"><br><b>Walker</b><br>Walks on two legs<br><sub>13 steps</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/robots/scout.jpg" alt="Scout"><br><b>Scout</b><br>Follows a line and goes round boxes<br><sub>17 steps</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/robots/radar.jpg" alt="Room radar"><br><b>Room radar</b><br>Draws a map of the room<br><sub>11 steps</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/robots/radar3.jpg" alt="3D radar"><br><b>3D radar</b><br>Maps a whole room in 3D<br><sub>14 steps</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><img src="pictures/robots/cone.jpg" alt="Fast 3D radar"><br><b>Fast 3D radar</b><br>Maps a whole room in 5 seconds<br><sub>14 steps</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/robots/radarcar.jpg" alt="Radar car"><br><b>Radar car</b><br>You drive it, and it maps the room<br><sub>18 steps</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/robots/dome.jpg" alt="Laser dome"><br><b>Laser dome</b><br>You aim a laser, all the way round<br><sub>15 steps</sub></td>
</tr>
</table>

The room radar turns a laser sensor and draws the walls and boxes that it finds:

<img src="pictures/radar.jpg" alt="Left, the room seen from above. Right, the map that the radar drew of it">

The 3D radar has a second servo, so its laser also looks up and over. It maps the whole room in about 45 seconds, or in 20 with a quick look. The fast 3D radar has a sensor that sees 64 places at once, in a cone: about 5 seconds, a little less exact. You can turn the map with the mouse:

<img src="pictures/radar3.jpg" alt="Left, a room with a table, a shelf, boxes and a drum. Right, the 3D map that the radar made of it">

The radar car makes its map while you drive it. It works out by itself where it is, and finds its place again after you pick it up and put it somewhere else:

<img src="pictures/radarcar.jpg" alt="Left, a white car with a sensor on its head drives through a room. Right, its map of that room, with a white line for the way it went">

The laser dome turns all the way round. Click a place in the room, and its red cross goes there:

<img src="pictures/dome.jpg" alt="A white half ball on a round base points a red laser cross at a wall. Left, the round field and the sliders that aim it">

You can also draw your own flat parts, and save them as STL files for a 3D printer.

## The circuit lab

A breadboard, an Arduino Uno and 312 parts, without a robot. Start with one of the 90 ready-made circuits, or with an empty board. When something burns, the app says why.

<img src="pictures/lab.jpg" alt="A traffic light on a breadboard, joined to an Arduino Uno, with its code on the left">

Measure volts, amperes and ohms, and look at signals with an oscilloscope:

<img src="pictures/measure.jpg" alt="An oscilloscope shows the wave of a microphone, and a row of green lights shows how loud the sound is">

## Missions

17 small puzzles, from easy to hard. You can also make your own mission and give it to a friend as a file.

<img src="pictures/missions.jpg" alt="The missions page, with a picture of each mission">

## Get the app

You need a computer with Windows 10 or 11 (64 bit).

1. [**Download the app**](https://github.com/Phukit-Time/robot-workshop-app/releases/latest/download/Robot-Workshop.zip). It is one zip file of about 160 MB, and always the newest version.
2. Right-click the zip file, choose `Extract All...`, and wait until it is done.
3. Open the new folder, then the folder `Robot Workshop` with the version number, and start `Robot Workshop.exe`. There is nothing to install.

The app has no paid signature, so Windows may show a warning the first time. Only go on if you got the file from this page or from someone you trust.

### When there is a new version

The app doesn't update itself. [Download the zip](https://github.com/Phukit-Time/robot-workshop-app/releases/latest/download/Robot-Workshop.zip) again and unpack it. Your robots and circuits are still there: they are kept on your computer, not in the folder of the app. After that you can delete the old folder.

What is new in each version is on the [list of versions](https://github.com/Phukit-Time/robot-workshop-app/releases). If you have a GitHub account, click `Watch` at the top of this page, then `Custom` and `Releases`: GitHub tells you when there is a new one.

## Mouse and keys

| To do this | Use |
|---|---|
| Look around | Right mouse button |
| Move the view | Middle mouse button |
| Zoom | Mouse wheel |
| Turn a part, or fit it another way | `R`, or `F`, while you hold it |
| Drive the spider, the walker, the claw car or the radar car | `W` `A` `S` `D` |
| Open or close the claw | `G` |
| Undo and redo | `Ctrl+Z` and `Ctrl+Y` |

The app starts without sound. You can turn it on in the Help menu.

## Good to know before you build a real one

This is a simulation, and it has not been compared with real robots yet.

- Sizes, weights and part values are the common ones. They were not measured on real parts.
- Batteries never get empty, and sensors are cleaner than real ones.
- Check the pins and the voltages against the papers of your own parts before you connect power.
- On the spider, check which servo is on which pin.

## Names and licences

This is a hobby project. It is not made by, or connected to, Arduino.

It comes with Three.js, Rapier, and the fonts Barlow and JetBrains Mono. Their licences are in the folder [`licences`](licences), and those of Electron and Chromium are in the zip. The app itself has no licence yet, so please ask before you use its code or pictures somewhere else.
