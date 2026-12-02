# Fire Drone

A 3D-printed, fixed-wing drone that detects wildfires early. Built for my Level 3 Extended Project Qualification (EPQ), designed as a software-first platform so the same airframe can carry different detection software.

**Status:** design and material-testing phase. Nothing has flown yet.

## Aircraft (planned)

| Item | Plan |
|---|---|
| Wingspan | about 1.8 m |
| Target weight | about 2.6 kg |
| Propulsion | pusher motor |
| Tail | V-tail (suits the pusher layout) |
| Flight controller | Pixhawk 6C running ArduPlane |
| Onboard computer | Raspberry Pi 5 with visual and thermal cameras, running AI detection |
| Radio link | ELRS |
| Printer | Bambu Lab X2D |

## Materials plan

| Part | Filament | Why |
|---|---|---|
| Wings and tail | ASA Aero | lightweight foaming ASA, weather resistant |
| Fuselage and motor mount | PETG-CF | stiff and strong |
| Antenna and radio mounts | PA6-GF | heat resistant, and glass fibre does not block radio |
| Heat-critical parts | ASA-CF | higher heat resistance |
| Flexible parts | TPU | landing skid and soft mounts |

## Test plan

Each filament will be tested for strength, heat resistance, stiffness and crash damage, in bench tests and in flight. Results, photos and failures will be posted here.

## Roadmap

1. Material test prints and print-setting calibration
2. Design and print the airframe
3. Electronics integration and ArduPlane setup
4. Ground tests, then flight tests
5. Evaluation, report and poster

## Why

Wildfires are a serious problem in southern Spain, and a small, cheap aircraft that can patrol an area and flag heat and smoke could give firefighters earlier warning.

## Side project

A small plane is being remade in 3D print to learn how printed airframes behave before building the main aircraft.
<img width="2442" height="2442" alt="image" src="https://github.com/user-attachments/assets/aeb1c202-16fe-4ea9-8faa-ca109d594a93" />
