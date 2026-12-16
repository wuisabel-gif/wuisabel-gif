# Hi, I'm Isabella Wu 👋

I study Computer Engineering and Computer Science at USC. I co-lead software for **USC AUV**, write avionics firmware at **RPL**, and study how robots move through sand as a **CURVE Fellow at RoboLAND**.

[Portfolio](https://wuisabel-gif.github.io/) · [Project index](PROJECTS.md) · [Writing](WRITING.md) · [Convictions](CONVICTIONS.md)

<p align="center">
  <a href="#usc-auv"><img src="assets/barracuda-cad.jpg" width="39%" alt="CAD model of USC’s Barracuda underwater vehicle"></a>
  <a href="#rocket-propulsion-lab"><img src="assets/rpl-daybreak.webp" width="15%" alt="USC RPL’s Daybreak rocket beside a horse statue on campus"></a>
  <br>
  <sub>Barracuda CAD model · Daybreak photo by Leo Li</sub>
</p>

## USC AUV

I designed the ROS 2 and GTSAM state estimator for [USC AUV](https://uscfrl.com)’s [Barracuda 2.0](https://drive.google.com/file/d/1BrcK6pGdd4CBl9zglACMc6I8wHD-CQNz/view). It combines inertial measurements, velocity, depth, and stereo vision to track the sub’s position underwater.

I’m building [**barracuda-supervisor**](https://github.com/wuisabel-gif/barracuda-supervisor) to help us debug the sub at the pool. In [one test replay](https://github.com/wuisabel-gif/barracuda-supervisor/blob/main/runs/2026-10-29_stale_dvl_06-07.md), I fed it the same velocity reading **60 times a second**. The message rate looked healthy. The supervisor caught the fault by checking whether the values changed.

[FlashICP on Jetson](https://github.com/wuisabel-gif/FlashICP/blob/master/docs/jetson_runlog.md) · [Seeing Ourselves Like Robots](doc/seeing-ourselves-like-robots.md)

## Rocket Propulsion Lab

At [USC RPL](https://www.uscrpl.com/), I write C++ firmware for STM32 boards that collect flight data. I co-developed a DMA pipeline for sampling sensors, wrote drivers for two vibration sensors, and moved telemetry from UART to USB 2.0.

I built [**WireDAQ**](https://github.com/wuisabel-gif/WireDAQ) to test how telemetry software handles dropped packets before the boards arrive. [Try the demo](https://wuisabel-gif.github.io/WireDAQ/)

## CURVE research at RoboLAND

As a [CURVE Fellow](https://viterbiundergrad.usc.edu/research/curve/) in [Professor Feifei Qian’s lab](https://sites.google.com/usc.edu/roboland), I study how a robot’s foot interacts with sand. I write Python tools to analyze force measurements and help the team model how the ground responds to each step.

## Assisting TAC 348 — Making Smart Devices

As a learning assistant for [USC’s smart devices class](https://makingsmartdevices.com/), I help students wire sensors, write C++ firmware, and debug Particle Photon 2 projects. I also designed the course’s Google Gemini integration and built [GeminiWebhook](https://github.com/wuisabel-gif/GeminiWebhook) to handle requests, timeouts, and errors.

## AI toolkit

- [**MemoryWhale**](https://github.com/wuisabel-gif/MemWhale) saves terminal errors and the commands that fixed them in a local database. When a bug comes back, my coding agents and I can find the fix. [Watch a replay](https://github.com/wuisabel-gif/MemWhale/blob/main/assets/recall-demo.gif)
- [**Cadence**](https://github.com/wuisabel-gif/Cadence) highlights phrases that make a draft sound robotic and explains why it flagged each one. [Check a draft](https://wuisabel-gif.github.io/Cadence/check.html)

## Hardware and FPGA

**EE 202L** · I designed a [notch filter PCB](https://github.com/wuisabel-gif/corrupted-chord-guitar) to suppress the 196 Hz fundamental of an electric guitar’s open G string.

<p align="center">
  <img src="assets/pcb-soldering.jpg" width="27%" alt="Me soldering the guitar filter PCB under a magnifying lens">
  <img src="assets/pcb-bench.jpg" width="27%" alt="Test probes clipped to the guitar’s notch filter PCB on the bench">
  <img src="assets/pcb-wired.jpg" width="40%" alt="Close-up of the assembled PCB with its wiring and two blue tuning trimmers">
  <br>
  <sub>Soldering the board · Bench testing · Final wiring</sub>
</p>

**EE 354L** · A [three-lane rhythm game](https://wuisabel-gif.github.io/beatlane/) in Verilog on a Nexys A7 FPGA. One sequencer keeps the audio and falling notes on the VGA display in sync.

<p align="center">
  <a href="https://wuisabel-gif.github.io/beatlane/"><img src="assets/beat-lanes.gif" width="460" alt="EE 354L gameplay on a VGA monitor with notes falling toward three targets"></a>
</p>

## Music and cello

I take music classes at USC. Right now, I’m working on Édouard Lalo’s *Cello Concerto in D minor*.

I built [**Cello Analyzer**](https://github.com/wuisabel-gif/Cello-Analyzer) to see my dynamics on an OLED screen while I play. After practice, I use [**BowTrack**](https://github.com/wuisabel-gif/BowTrack) to follow my wrist in the video and catch my shoulder creeping up as I bow.

## Games

- [**Backrooms Level 0**](https://github.com/wuisabel-gif/backroom_level_0) feels endless, but I only keep a 3 × 3 grid of rooms active in Three.js. The game remembers which terminals you’ve read even after their rooms disappear. [Play in your browser](https://wuisabel-gif.github.io/backroom_level_0/)
- [**Plants vs. Zombies**](https://github.com/wuisabel-gif/plants_vs_zoombies_cpp) was my first C++ game. I used SFML and built a state machine to handle level transitions, wins, and losses. Players can pick up at the last level they unlocked. [Watch gameplay](https://www.youtube.com/watch?v=2EqATLMfwcs&t=14s)

[More projects](PROJECTS.md) · [Open source contributions](PROJECTS.md#open-source-contributions) · [Writing](WRITING.md)
