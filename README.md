# Voxel Garage

Seven full-size cars built on a 10 mm voxel grid. Fit a turbo to an E30, check whether the gearbox can take the torque, then take the same build onto the highway.

**[Play Voxel Garage](https://badquestions.github.io/Voxel-garage/)** · [Garage handbook](GARAGE-GUIDE.md) · [Download gameplay (MP4)](https://raw.githubusercontent.com/badquestions/Voxel-garage/main/media/eclipse-drive.mp4)

[![Mitsubishi Eclipse GSX in the garage and accelerating on the highway](media/eclipse-drive.webp)](https://badquestions.github.io/Voxel-garage/)

*Mitsubishi Eclipse GSX. Open the hood in the garage, then follow the speed, gear, and rev counter on the highway.*

## Pick a car and try one thing

| Tesla Model X Plaid | Mitsubishi Eclipse GSX |
| --- | --- |
| ![Model X with its falcon-wing rear doors lifted](media/hero_modelx_falcon.png) | ![Eclipse GSX seen from the rear quarter](media/eclipse_rear.png) |
| Open the falcon wings and follow the two hinges as the doors lift. | Drive the all-wheel-drive Eclipse. Change the suspension setup, then take the same stretch of highway again. |

Use **G** to switch between the garage and driving, **W/S** for throttle and brake, **A/D** to steer, and **C** to change the camera. [All seven cars](GARAGE-GUIDE.md#seven-cars-built-to-the-millimetre) · [Keyboard and controller layout](GARAGE-GUIDE.md#controls)

## Follow a build through the code

The E30 turbo kit makes a good test case. Its extra torque can exceed the stock gearbox rating. The shop explains which part limits the build, and you can change the gearbox before driving.

| Question | Where to look |
| --- | --- |
| Will the combination fit? | [Fitment rules](gar/fit.js) check compatibility. [Part definitions](gar/parts_lib.js) supply the parts being fitted. |
| Do the moving pieces clear each other? | [Collision checks](gar/collision_suite.js) inspect the assembled geometry. In the garage, open **View → Check this build**. |
| Does the car drive in traffic? | The [highway smoke test](t/traffic_smoke.py) accelerates and brakes in the running browser game and checks movement, traffic, and finite state. |

## Run a check locally

With Python, Node.js, and npm installed, run these commands from the repository root.

```sh
python -m pip install playwright
python -m playwright install chromium
npm --prefix t ci
python t/traffic_smoke.py eclipse
```

On December 2, 2026, the Eclipse run reached 218.7 km/h in simulation, registered 94 traffic vehicles, and braked to a stop. The smoke test passed.

The [handbook](GARAGE-GUIDE.md) includes the fleet, parts catalogue, audio, cameras, and geometry checks. The Toyota 2000GT is still under development. The public build has seven selectable cars.

Built by one person directing AI coding agents. The [robotics workshop](https://github.com/badquestions/showbotics) explores physical interaction, and [Missed Call Agent](https://github.com/badquestions/missed-call-agent) shows a local model carrying an intake conversation through to a booking. [Project license](LICENSE)
