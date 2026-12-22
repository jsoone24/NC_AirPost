# AirPost

<p align="center"><img src="./README.assets/airpost_logo.png" alt="AirPost" width="420"></p>

[Watch the demo](https://youtu.be/zj5VMQE8P9Q) · [Simulation guide](simulation/README.md) · [Runbook](docs/RUNBOOK.md)

We built the first AirPost prototype in 2021 at Soongsil University's Network
Computing Lab (NC Lab). Users could register a parcel in the web app and
track the drone on a map. At the delivery point, the drone lowered the parcel
on a winch.

## The 2021 prototype

![The original AirPost delivery drone](README.assets/drone.png)

The drone carried a Jetson Nano, a Pixhawk 4 and an LTE modem. The Jetson
received waypoints over MQTT and sent them to the Pixhawk through MAVROS.
When the drone reached the delivery waypoint, the controller ran the winch
motor to lower the parcel and then reel the line back in.

The [station](README.assets/station.png) provided a landing pad and reported
sensor readings, including temperature, humidity and light levels.
The landing system used a camera and an AprilTag on the pad.

AirPost received the Silver Prize at Soongsil University's 39th Hyungnam Science Award.

[Original project description](https://github.com/jsoone24/NC_AirPost/tree/3721fd85f29a35952e823f8ebdac92b1bc05c207) · [Hardware list](https://github.com/SSU-NC-22/AirPost_Drone/blob/9b1e403f0e0fc81eeaf7b16c5c447fadc088df00/README.md) · [ROS 1 controller](https://github.com/SSU-NC-22/AirPost_Drone/tree/9b1e403f0e0fc81eeaf7b16c5c447fadc088df00/catkin_ws/src/drone_controller/scripts)

## Current implementation

I now use AI coding tools to help fix bugs and improve AirPost. The current
version includes a ROS 2 controller and a simulator built with PX4 v1.17
and Gazebo Harmonic. The two simulations use different flight software.

| Simulation | Flight software | Reported test |
|---|---|---|
| [Fleet](simulation/run_airpost_fleet.sh) | A Python service on the host controls PX4 through MAVSDK. | Four concurrent deliveries |
| [ROS 2](simulation/run_ros2_fleet.sh) | The `airpost_drone` node communicates with PX4 over uXRCE-DDS. | One drone from takeoff to landing |

These results come from software-in-the-loop tests (SITL). A complete flight
with the current ROS 2 system on physical hardware remains [untested](docs/FUTURE_WORK.md).

### How an order moves through the system

1. The [web app](https://github.com/SSU-NC-22/AirPost_UI/tree/3b3030eeb45d548f6f49086cc3454095a4450138) submits a delivery request. The [backend](https://github.com/SSU-NC-22/AirPost_Backend/tree/32120ae63012987c0a71914b54ada54bc97cc687) assigns an available drone and publishes the flight order over MQTT.
2. The selected controller flies to the drop site, lowers the parcel and continues to a landing station. A downward-facing camera locates the AprilTag for landing.
3. The tracking service sends position updates to the map over WebSocket. The demo sends the delivery notification to MailHog.

The [drone](https://github.com/SSU-NC-22/AirPost_Drone/tree/6e03835bcab80efece9807bafda01ccf2e4e1f33) and [station](https://github.com/SSU-NC-22/AirPost_Station/tree/b9acdf8aa3f6b3c8884b2fe036795460b382aae6) also publish telemetry.
[AirPost Sink](https://github.com/SSU-NC-22/AirPost_Sink/tree/d0c136e80375ca6a2d9001beebc38cf2f8e3f618) forwards it from MQTT to Kafka. The backend
processes these events and stores readings in Elasticsearch for display in Kibana.

## Run a simulation

Clone the repository with its submodules.

```sh
git clone --recurse-submodules https://github.com/jsoone24/NC_AirPost.git
cd NC_AirPost
```

For a quick check without PX4 or Gazebo, use Python with pytest installed.

```sh
python -m pytest simulation/tests/test_sim_logic.py -q
```

For a flight, follow the [simulator setup](simulation/README.md) first.
The simulator runs on the host and needs PX4 SITL, Gazebo, graphics support
and the Python environment for the camera and winch. See the
[macOS build notes](simulation/PX4_MACOS_BUILD.md) for the tested setup.

**Before starting**, close other PX4 and Gazebo sessions. The launch scripts
stop matching simulator processes on startup and exit.

### Fleet demo without the web app

Run this from the repository root. The service supplies its own orders.

```sh
cd simulation
DEMO=1 ./run_airpost_fleet.sh 4
```

### Submit orders through the web app

Use Docker Compose v2 on a local development machine. The demo includes
test accounts and an anonymous MQTT broker. Keep the services off public
networks and review the [security checklist](SECURITY.md).

From the repository root, start the services and wait for the API and UI.

```sh
cd AirPost_Backend
docker compose up --build -d
docker compose ps
```

In a second terminal, start the fleet from the repository root.

```sh
cd simulation
SERVICE=1 ./run_airpost_fleet.sh 4
```

Open the [web app](http://localhost:4173), register a delivery and follow
the tracking number. Check [MailHog](http://localhost:8025) for the email.
The [runbook](docs/RUNBOOK.md) includes the demo accounts, API examples,
dashboard setup and troubleshooting.

To test the ROS 2 controller instead, stop the fleet and run
`./run_ros2_fleet.sh 1` in `simulation/`. This requires a ROS 2 Humble workspace
with `px4_msgs` and `airpost_drone`, plus the Micro XRCE-DDS Agent. Check
the [launcher's environment settings](simulation/run_ros2_fleet.sh) first.

Stop the simulator with Ctrl+C and run `docker compose down` in `AirPost_Backend/`.

## Measuring delivery and landing error

[verify_truth.py](simulation/tests/verify_truth.py) reads poses from Gazebo.
It measures each drone's horizontal distance to the nearest station marker
and each parcel's distance and height relative to the nearest drop pad.

In one four-drone simulation, all four drones landed within 2 cm of the
marker centers. Other runs recorded offsets of about 70 cm. The autopilot's
position estimate can differ from the simulated position, so use the Gazebo
measurements when comparing runs. See the [test notes](docs/FUTURE_WORK.md)
for the remaining checks.

<p align="right"><img src="./README.assets/NCLab_logo.png" alt="Network Computing Lab, Soongsil University" width="180"></p>
