# Project index

[← Profile](README.md) · [Portfolio](https://wuisabel-gif.github.io/) · [All repositories](https://github.com/wuisabel-gif?tab=repositories)

[USC AUV](#usc-auv) · [RPL](#rocket-propulsion-lab) · [RoboLAND](#curve-research-at-roboland) · [TAC 348](#assisting-tac-348--making-smart-devices) · [AI toolkit](#ai-toolkit) · [Hardware](#hardware) · [Music](#music) · [Games](#games) · [Embedded and FPGA](#embedded-systems-and-fpga) · [GPU and ML](#gpu-and-machine-learning) · [Developer tools](#developer-tools) · [Open source](#open-source-contributions)

## USC AUV

As software co-lead for [USC AUV](https://uscfrl.com), I work on [Barracuda 2.0](https://drive.google.com/file/d/1BrcK6pGdd4CBl9zglACMc6I8wHD-CQNz/view). Our ROS 2 and GTSAM estimator combines inertial measurements, velocity, depth, and stereo point clouds. A behavior tree coordinates missions.

[CAD model](assets/barracuda-cad.jpg) · [Simulation and point cloud](assets/barracuda-sim.jpg) · [Pool test GIF by me](https://uscfrl.com/blog-jun-23-wet-test.gif)

- [barracuda-supervisor](https://github.com/wuisabel-gif/barracuda-supervisor) is a diagnostic tool I’m building for pool tests. It checks ROS 2 sensor data for faults and draws on past failures to suggest what to check next. [How it spots a stuck altimeter](https://github.com/wuisabel-gif/barracuda-supervisor/blob/main/runs/2026-10-29_depth_crosscheck_14.md)
- [FlashICP](https://github.com/wuisabel-gif/FlashICP) uses CUDA to process 3D scans. On one 113,301-point scan, voxel downsampling took 1.0 ms on the Jetson AGX Orin GPU and 3.0 ms on its CPU. [Benchmark log](https://github.com/wuisabel-gif/FlashICP/blob/master/docs/jetson_runlog.md)
- [AUVSimBench](https://github.com/wuisabel-gif/AUVSimBench) simulates vehicle motion and sensor failures so I can check our position estimate against ground truth.
- [FrameForge](https://github.com/wuisabel-gif/FrameForge) checks robot coordinate frames and ranks suspect transforms.
- [robotics-tools](https://github.com/wuisabel-gif/robotics-tools) diagnoses sensor faults from simulated logs and suggests another motion test when the evidence is weak.
- [ThrusterHelper.jl](https://github.com/wuisabel-gif/ThrusterHelper.jl) tests thruster layouts and allocates thrust in Julia.

## Rocket Propulsion Lab

At the [USC Rocket Propulsion Lab](https://www.uscrpl.com/), I work on STM32 and Mbed OS firmware for data acquisition, accelerometer bring-up, sensor health checks, and radio ranging.

[DAQ enclosure](assets/rpl-daq-box.png) · [Handheld unit](assets/rpl-handheld.png) · [Daybreak, photographed by Leo Li](assets/rpl-daybreak.webp)

## CURVE research at RoboLAND

My [CURVE fellowship](https://viterbiundergrad.usc.edu/research/curve/) in [USC RoboLAND](https://sites.google.com/usc.edu/roboland) focuses on robot–terrain interaction. I use Python to study the forces a robot’s foot experiences as it moves through sand.

## Assisting TAC 348 — Making Smart Devices

As a learning assistant for [USC’s smart devices class](https://makingsmartdevices.com/), I help students wire sensors, write C++ firmware, and debug Particle Photon 2 projects. I also designed the course’s Google Gemini integration and built [GeminiWebhook](https://github.com/wuisabel-gif/GeminiWebhook) to handle requests, timeouts, and errors.

## AI toolkit

- [MemoryWhale](https://github.com/wuisabel-gif/MemWhale) keeps a searchable local record of terminal failures and fixes for developers and coding agents.
- [Cadence](https://github.com/wuisabel-gif/Cadence) highlights phrases that make writing sound robotic and explains each flag. [Check a draft](https://wuisabel-gif.github.io/Cadence/check.html)

## Hardware

I design boards in KiCad, simulate circuits in LTspice, and debug them with an oscilloscope. I do my own surface-mount soldering.

- **EE 202L** · I designed a [196 Hz notch filter](https://github.com/wuisabel-gif/corrupted-chord-guitar) for an electric guitar to suppress the open G string’s fundamental frequency. [Soldering](assets/pcb-soldering.jpg) · [Bench test](assets/pcb-bench.jpg) · [Wired PCB](assets/pcb-wired.jpg)
- **EE 354L** · A [three-lane rhythm game](https://wuisabel-gif.github.io/beatlane/) in Verilog on a Nexys A7 FPGA. One sequencer keeps the audio and falling notes on the VGA display in sync. [Watch the demo](assets/beat-lanes.gif)
- [Transistor Lab](https://github.com/wuisabel-gif/transistor_lab) identifies TO-92 transistors and measures gain and leakage on an ESP32 bench station.
- [SoundHunter](https://github.com/wuisabel-gif/SoundHunter) points toward a beeping phone, alarm, or tracker.
- [PixelLink](https://github.com/wuisabel-gif/PixelLink) sends telemetry between two ESP32 boards over CC1101 radios and displays it in Python.
- [Plant Saver](https://github.com/wuisabel-gif/plant_saver) characterizes a capacitive moisture sensor and automates watering and misting.
- [PosturePilot](https://github.com/wuisabel-gif/PosturePilot) uses ultrasonic distance measurements to tell you when you slouch.
- [AI Desk Buddy](https://github.com/wuisabel-gif/AI_Desk_Buddy) filters Discord mentions and plays different audio alerts on an ESP32.

I also wrote drivers for [air quality](https://github.com/wuisabel-gif/MQ135-Air-Quality-Driver) and [soil moisture](https://github.com/wuisabel-gif/soil-moisture-sensor), and tools for exploring the [ATmega328P](https://github.com/wuisabel-gif/AVRInsight) and checking [Jetson boards](https://github.com/wuisabel-gif/jetson_doctor).

## Music

- [Cello Analyzer](https://github.com/wuisabel-gif/Cello-Analyzer) shows playing dynamics on an OLED and logs temperature and humidity with a Particle Photon 2.
- [BowTrack](https://github.com/wuisabel-gif/BowTrack) tracks wrist motion and shoulder elevation in practice videos using OpenCV and MediaPipe.
- [Piano Pathfinder](https://github.com/wuisabel-gif/sheet2finger) searches for fingerings that reduce hand movement over a melody.

## Games

- [Backrooms Level 0](https://github.com/wuisabel-gif/backroom_level_0) streams rooms in Three.js and tracks encounters as you move through the maze. [Play](https://wuisabel-gif.github.io/backroom_level_0/) · [Gameplay](https://www.youtube.com/watch?v=mtCEmOLThiI&t=34s)
- [Plants vs. Zombies](https://github.com/wuisabel-gif/plants_vs_zoombies_cpp) is my first C++17 and SFML game, with four levels, timed waves, and saved progress. [Gameplay](https://www.youtube.com/watch?v=2EqATLMfwcs&t=14s)
- [Neon Breach](https://github.com/wuisabel-gif/Top-Down-Shooter) is a browser roguelike built with HTML, CSS, and JavaScript. [Play](https://wuisabel-gif.github.io/Top-Down-Shooter/) · [Gameplay](https://youtu.be/rsETcoiq-Rg)
- [Thronglets](https://github.com/wuisabel-gif/Thronglets) is a Rust terminal simulation where creatures exchange ideas and develop a culture. [Video](https://www.youtube.com/watch?v=GRO-5Mw0oL4)
- [NPC-FSM](https://github.com/wuisabel-gif/npc-fsm) is a Squirrel library for coordinating guards across patrols, searches, and chases. [Project site](https://wuisabel-gif.github.io/npc-fsm/)
- [University of Spoiled Children](https://github.com/wuisabel-gif/university-of-spoiled-children) turns Cal Newport’s *How to Win at College* into a walk around USC. [Play](https://wuisabel-gif.github.io/university-of-spoiled-children/) · [Devlog](https://www.youtube.com/watch?v=m8fQC5L1Y3s)
- [The Atrium](https://github.com/wuisabel-gif/the-atrium) is a haunted hotel with twelve portraits and two hidden rooms. [Play](https://wuisabel-gif.github.io/the-atrium/)

## Embedded systems and FPGA

- [WireDAQ](https://github.com/wuisabel-gif/WireDAQ) lets simulated sensors and real firmware share a packet format. It includes a Python simulator, C/C++ codec, and experimental Rust backend. [Try the demo](https://wuisabel-gif.github.io/WireDAQ/) · [Check a capture with WireDAQ Health](https://github.com/wuisabel-gif/Wiredaq-health)
- [preflight](https://github.com/wuisabel-gif/preflight) tests whether a sensor health check can tolerate an isolated bad reading.

## GPU and machine learning

- [Morpheus](https://github.com/wuisabel-gif/Morpheus) measures vLLM latency under load and flags p99 estimates with too few samples. [Explore the benchmark](https://wuisabel-gif.github.io/Morpheus/)
- [Joule](https://github.com/wuisabel-gif/Joule) estimates energy use per inference request and tracks the effect of trimming prompts.
- [MoA Prediction](https://github.com/wuisabel-gif/biological-response-modeling) placed in the top 3% on Kaggle’s Mechanisms of Action leaderboard.
- [Kaggriculture](https://www.kaggle.com/competitions/kaggriculture) earned our team a silver medal, placing 413th of 10,148 teams. Our agent planned crops, livestock, and market sales over a 720-turn season.

## Developer tools

- [Delphin](https://github.com/wuisabel-gif/Delphin) lets you keep talking to a coding agent while it works.
- [SwapAI](https://github.com/wuisabel-gif/SwapAI) runs Ollama, llama.cpp, and vLLM behind one OpenAI-compatible API using POSIX shell.

## Open source contributions

- **Robotics and embedded systems** · [Rerun model errors](https://github.com/rerun-io/rerun/pull/12858) · [Modly on Jetson](https://github.com/lightningpixel/modly/pull/195) · [Mbed CE](https://github.com/mbed-ce/mbed-os) · [RocketPy simulation](https://github.com/RocketPy-Team/RocketPy/pull/1085) and [animation tests](https://github.com/RocketPy-Team/RocketPy/pull/1084)
- **Inference and agents** · [WebGPU GRU support in ONNX Runtime](https://github.com/microsoft/onnxruntime/pull/29840) · [rho](https://github.com/matthewyjiang/rho) · [CodeWhale](https://github.com/Hmbown/CodeWhale) · [Jan](https://github.com/janhq/jan) · [LocalAI](https://github.com/mudler/LocalAI)
- **Games** · [Proton-GE crash fix](https://github.com/GloriousEggroll/proton-ge-custom/pull/674)

[Back to my profile](README.md)
