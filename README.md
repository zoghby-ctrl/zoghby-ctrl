<p>
  <a href="#user-content-meet-the-robot">
    <img src="assets/ahmed-on-mars.webp" width="100%" alt="Ahmed Abdelghafar Mohamed. Meet the white, orange and black robot waving from a ridge on Mars.">
  </a>
</p>

I study computer science at **Egyptian Chinese University**. I’ve used A* to plan a walk across Mars and to chase a player through an arcade maze. In both projects, the fun part was deciding **what a step should cost**.

[LinkedIn](https://www.linkedin.com/in/ahmed-el-zoghby-8320ab278) · [Email](mailto:zoghby2007@gmail.com) · [Meet the robot](#user-content-meet-the-robot) · [Repositories](https://github.com/zoghby-ctrl?tab=repositories)

## Marswalk

✦ **[NASA Space Apps 2026 Global Nominee](https://www.spaceappschallenge.org/2026/find-a-team/quantumions/)**

Would you walk **930 extra metres on Mars** for better elevation data? My teammate and I built a route planner for Jezero Crater as Team Quantumions. The mint line connects two sites Perseverance visited.

<p>
  <a href="https://github.com/zoghby-ctrl/zoghby-ctrl/blob/main/assets/jezero-relief.stl">
    <picture>
      <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/zoghby-ctrl/zoghby-ctrl/main/assets/jezero-orbit.webp">
      <img src="assets/jezero-relief.png" alt="3D relief of Jezero’s western delta. A mint line traces the planned route from Butler landing (A) to the sol 1100 site (B). Open the terrain model.">
    </picture>
  </a>
</p>

**[Plan a route](https://zoghby-ctrl.github.io/quantumions-martian-map/)** · [3D view](https://github.com/zoghby-ctrl/zoghby-ctrl/blob/main/assets/jezero-relief.stl) · [GLB file](https://github.com/zoghby-ctrl/zoghby-ctrl/raw/refs/heads/main/assets/marswalk.glb) · [Source](https://github.com/zoghby-ctrl/quantumions-martian-map)

<details>
<summary><strong>Compare the two routes</strong></summary>

Keep the default endpoints, set **Slope** to **100%** and click **Plan traverse**. That also sets the weight for interpolated elevation to zero.

| Measure | Default | Slope at 100% |
| --- | ---: | ---: |
| Distance | 9.55 km | 8.62 km |
| Ascent | 234 m | 229 m |
| Estimated elevations | 6 of 19 | 8 of 17 |

The shorter route relies on estimated elevations for nearly half its points. The steepest step stays at **8.3%** on both paths.

</details>

<sub>Terrain shown at 5× vertical scale. MGS/MOLA elevations from NASA GSFC and the MOLA Science Team. MRO/CTX imagery from NASA, JPL-Caltech, MSSS and USGS Astrogeology. <a href="https://zoghby-ctrl.github.io/quantumions-martian-map/#sources">Data sources</a></sub>

## Search Arcade

In my arcade game, a button on the ESP32 controller changes how a ghost chases you. Here’s a puzzle from the Python version.

**Reach the flag with 4 units of charge.** Pay the number on each tile you enter. No diagonal moves.

<img src="assets/route-puzzle.svg" width="100%" alt="Reach the flag with 4 units of charge. Bottom row, left to right — robot, 7, flag costing 1. Top row — 1, 1, 1. Move one square at a time, horizontally or vertically.">

<details>
<summary><strong>Two moves or four? Reveal the answer</strong></summary>

**Four moves.** Go up, right, right, then down. You spend exactly **4** units. The shortcut costs **7 + 1 = 8**.

Breadth-first search takes the fewest steps. Uniform-cost search keeps track of what those steps cost, so it takes the detour. [See the test that checks both paths](https://github.com/zoghby-ctrl/ai-pacman-esp32/blob/main/tests/test_search.py#L9-L15).

</details>

**[Explore the arcade](https://github.com/zoghby-ctrl/ai-pacman-esp32)** · [ESP32 setup](https://github.com/zoghby-ctrl/ai-pacman-esp32/blob/main/arcade/SETUP.md) · [Training a ghost](https://github.com/zoghby-ctrl/ai-pacman-esp32/blob/main/docs/experiment.md)

## Meet the robot

How do you get a robot to say hello without a word? For our **Computer Architecture** project, my team designed a four-wheel robot with a tilting head, two vented arms and a 2.42-inch OLED face. We chose a white shell, black frame and bright orange grille and side rails. Watch it roll up, turn toward you and wave in this 3D preview.

<p>
  <a href="https://github.com/zoghby-ctrl/zoghby-ctrl/raw/refs/heads/main/assets/mobile-robot.glb">
    <picture>
      <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/zoghby-ctrl/zoghby-ctrl/main/assets/mobile-robot.webp">
      <img src="assets/mobile-robot.png" alt="A white robot with a black faceplate, orange grille and orange side rails smiles and waves at sunset on Mars. Download the animated color model.">
    </picture>
  </a>
</p>

**[Download the animated color model (GLB)](https://github.com/zoghby-ctrl/zoghby-ctrl/raw/refs/heads/main/assets/mobile-robot.glb)** · [Rotate the unpainted model (STL)](https://github.com/zoghby-ctrl/zoghby-ctrl/blob/main/assets/mobile-robot.stl)

## Research and tools

### Q-Rescue

For my Quantum AI course, I tested a simulated quantum optimizer against an exact classical solver for emergency routing. Across **1,800 matched trials**, the XY variant only produced valid routes. Its average probability of picking the best one was **42.5%**.

`Python` `PennyLane` · [Read the findings](https://github.com/zoghby-ctrl/Q-Rescue/blob/main/FINAL_RESEARCH_STATUS.md) · [Source](https://github.com/zoghby-ctrl/Q-Rescue)

<details>
<summary>See the route comparison console</summary>

![Q-Rescue decision console with a synthetic road grid, a deadline control, and the classical-to-quantum processing steps.](https://raw.githubusercontent.com/zoghby-ctrl/Q-Rescue/dba597a1aaa3075c1334a1bce7cc965c151f1d22/output/playwright/final-polish-desktop.png)

</details>

### Semester OS

I wanted one place to check my next classroom, read my notes and track deadlines. Semester OS turns a timetable PDF or photo into an offline planner. Even the text recognition runs in your browser.

`TypeScript` `IndexedDB` · [Try a demo semester](https://semester-os-4y6.pages.dev/) · [Source](https://github.com/zoghby-ctrl/semester-os)

<details>
<summary>See a day in the demo semester</summary>

![Semester OS Today view with the next class, weekly schedule, and study progress.](https://raw.githubusercontent.com/zoghby-ctrl/semester-os/bfbc1e5be38a4ed01d51372d77439bb68024f6c3/docs/screenshots/01-today-prism.png)

</details>

### Circuit Copilot

Wire a circuit, flip its inputs and export an Arduino or ESP32 sketch. A browser agent can work on the same canvas. Try the half adder and turn both switches on to see the carry LED light up.

`TypeScript` `React Flow` `WebMCP` · [Open the canvas](https://circuit-copilot.vercel.app/) · [Source](https://github.com/zoghby-ctrl/Circuit-Copilot)

<details>
<summary>See a one-bit half adder on the canvas</summary>

![Circuit Copilot running its half-adder demo with DIP switches, XOR and AND gates, and two output LEDs.](assets/circuit-canvas.png)

</details>

<details>
<summary><strong>Four more builds</strong> · developer tools, city maps, games and electronics</summary>

- **[Forge](https://github.com/zoghby-ctrl/Forge)** saves the reasoning behind a pull request alongside the diff that supports it. [Open Forge](https://forge-woad-eight.vercel.app/)
- **[Converge](https://github.com/zoghby-ctrl/Converge)** helps inspectors tell when several incident reports come from a single observation. [Explore the map](https://converge-uni-bud.vercel.app/)
- **[Multiplayer Pong](https://github.com/zoghby-ctrl/Multiplayer-Pong-CPP)** keeps two players in sync over a LAN. Our team used C++, Win32 sockets and OpenGL.
- **[Smart Assistant Cane](https://github.com/zoghby-ctrl/AI-Smart-Assistant-Cane)** uses an ESP32 and an ultrasonic sensor to vary the warning sound as an obstacle gets closer.

</details>

## GitHub activity

<!-- stats:start -->
**419** contributions in the past year · **17** public repositories · **3** stars across original public repositories · **40** followers

<sub>Updated December 12, 2026 · Refreshes weekly</sub>
<!-- stats:end -->
