# Unitree G1 navigation

Lidar navigation for a Unitree G1 humanoid. I tap a point on the robot's map, and it walks there on its own, around obstacles and people.

[![The robot in the lab, beside the same walk in 3D](g1-walk-to-point.gif)](https://bassamalsabbagh.vercel.app/media/video/g1-walk-to-point.mp4)

**[Watch the full video](https://bassamalsabbagh.vercel.app/media/video/g1-walk-to-point.mp4)** (44 s, no sound). Left: the real robot, filmed on 15 December 2026 in real time. Right: the same walk in 3D, drawn from the robot's own log. The orange line is where it walked, the white ring is the goal. It stopped 0.4 m from it.

## My part

I am a Research Assistant at the Human-Centered Computing (HCC) Lab, German Jordanian University, and the sole developer of navigation and lidar on its Unitree G1 team. That covers everything between the lidar and the walking command: perception, mapping, localisation, planning, the web page I steer it from, the simulations and the tests on the robot.

Unitree's own controller does the balance and the steps. My code tells it how fast to walk and where.

The code is private, so this page shows what it does.

## How it works

1. **See.** Each lidar point is sorted into floor, obstacle or the robot's own body. The torso IMU corrects for the sway of walking.
2. **Find itself.** A particle filter compares the lidar with a saved map of the room and works out where the robot is, without being told where it starts.
3. **Watch people.** People are tracked in the lidar points, and the robot predicts where each one will be over the next 2 seconds.
4. **Plan.** Dijkstra routing finds the way across the map. Several times a second, a local planner scores a set of short paths for clearance, progress and the people nearby, and takes the best one. The robot steers around people instead of stopping for them.
5. **Stay safe.** Every command is slowed down if the robot could not stop in time. It walks at 0.5 m/s at most, and only while a person holds a button on the remote. Letting go stops it.

## Results

| | |
|---|---|
| Walks to a goal, real robot (3–15 Dec 2026) | **24 of 31** arrived |
| Of those, walks to a point on a saved map | **7 of 8** arrived |
| Randomised walks to map goals, in a custom simulator | **1,051 of 1,081** arrived (97%) |
| Slowest planner time on the robot | **804 ms → 93 ms** |
| Automated tests | **250+** |

## What I learned

- **The biggest speed-up was one setting.** The planner's slowest plan took 804 ms on the robot's computer. Limiting numpy to one thread brought the slowest down to 93 ms, almost 9 times faster.
- **A walking robot shakes its own sensor.** The lidar sits in the head and sways with every step, so the points have to be levelled in 25 ms slices before the floor looks flat.
- **Simulation is not the robot.** The real G1 starts late and keeps moving a little after a stop. I measured both and put them into the simulation and the safety check.

## Status

- **On the real robot:** walking to a goal, and to points on a saved map.
- **Tested in simulation so far:** exploring an unknown room and mapping it.
- **Next:** the ROS 2 version. It is written and checked on recordings, and has not run on the robot yet.

## Built with

Python and numpy, ROS 2, MuJoCo (with Unitree's pretrained walking policy), a Livox Mid-360 lidar and the Unitree G1 EDU Plus.

The local planner builds on published ideas: the path sets of CMU's autonomy stack, and predicting people 2 seconds ahead as in g1_patrol.

---

More of my projects: [bassamalsabbagh.vercel.app](https://bassamalsabbagh.vercel.app) · the lab's lidar map in 3D: [/lab](https://bassamalsabbagh.vercel.app/lab/)

<sub>Video shown with the lab's permission. The room in the 3D view is the robot's lidar scan from the day before, with people removed. Robot model in the 3D view: <a href="https://github.com/unitreerobotics">Unitree Robotics</a>, BSD-3-Clause.</sub>
