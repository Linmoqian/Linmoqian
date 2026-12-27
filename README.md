<div align="center">

<img src="assets/images/orbit-header.svg" alt="Linfeng Chen · AI × Biology × Robotics" width="100%">

**[English](https://github.com/Linmoqian/Linmoqian/blob/main/README.md)** | **[中文](https://github.com/Linmoqian/Linmoqian/blob/main/README-ZH.md)**　·　[Blog](https://linfengchen.com)　·　[Yunfeng](https://github.com/Linmoqian/Yunfeng)　·　[claw_arm](https://github.com/Linmoqian/claw_arm)　·　[Z-Line](#03-z-line)

**I’m Linfeng Chen. I study biology, write code and tinker with robots.**

</div>

---

## About me

I started competing in robotics in elementary school. These days I study biology at South China Agricultural University. One of my favorite questions is how cells turn, so I track their paths under a microscope.

Here are a few things I’ve had fun building. If you like tinkering too, I’d love to hear what you’re working on.

## Featured projects

### 01　[Yunfeng · 云枫](https://github.com/Linmoqian/Yunfeng)

**A maple hidden in the clouds, rustling in the forest.**

<p align="center">
  <a href="https://github.com/Linmoqian/Yunfeng"><img src="assets/images/yunfeng-plaza.gif" alt="Yunfeng Plaza · Picking up a task and reporting back" width="100%"></a>
</p>

> “Sir, this is going to take quite a few tokens.”
>
> “Wait for me, sir. I might be a little slow.”

I named my personal agent Yunfeng. I use it to write code, then switch to research mode to figure out what experiment to run next.

I set the question and the metric. Yunfeng proposes a plan and runs the scripts. I can look through the record of each run or step in and suggest a different direction.

**Tech stack**　`TypeScript` `React` `Rust` `Pi SDK`

---

### 02　[claw_arm](https://github.com/Linmoqian/claw_arm)

**I gave OpenClaw an arm.**

<p align="center">
  <a href="https://github.com/Linmoqian/claw_arm"><img src="movie%20(1).gif" alt="Agent-controlled robotic arm" width="400"></a>
</p>

When OpenClaw came out, I wanted to see if I could talk a robotic arm into doing some work. I used Python to expose the arm’s controls as tools that OpenClaw could call from a plain-language instruction.

“Move a little to the left” sounds perfectly clear until you have to implement it.

Whose left?

**Tech stack**　`Python` `OpenClaw` `Robotics`

---

### 03 Z-Line

**Draw a loop. Send a robot around it.**

<p align="center">
  <img src="assets/images/z-line.gif" alt="Z-Line Designer and Builder agree on a route, then switch from a 2D drawing to a 3D follow camera" width="100%">
</p>

The Designer finishes the drawing. The Builder has two questions. Where do I start? Which way do I go?

Fair enough. Every point on a closed loop is a perfectly good starting point.

This demo uses a scripted exchange. In 3D, a tripod-mounted total station tracks the virtual robot around the 10.28 m loop. The red dashes travel along the line of sight from the instrument to the prism on the robot.

**Tech stack**　`TypeScript` `Three.js` `ROS 2`

---

<details>
<summary><strong>What I think about · Notes on life, writing and engineering</strong></summary>

### What I think about

How does a collection of molecules end up conscious enough to sit here wondering how it all came together?

Studying biology gave me a follow-up question to “What’s the source code of life?” If I read a cell’s entire DNA sequence, could I tell you which way it would move next?

I like plotting the paths I see under a microscope and trying to reproduce them in a simulation. When the paths look alike, I want to change the conditions and see if they still do.

## Philosophy

### The pen is an extension of the mind

I like writing. An idea can feel perfectly clear in my head right up until I try to write the second sentence. By then, the first one usually needs work too.

### Engineering gives ideas a physical form

“Move the arm a little to the left” fits on one line. Getting the arm to move takes a coordinate system.

### Beyond technology

Kant wrote about the starry heavens above and the moral law within. I’m fond of looking up at the stars myself.

For the ones at the top of this page, [here’s the source](https://github.com/Linmoqian/Linmoqian/blob/main/assets/images/orbit-header.svg).

</details>

<p align="center">
  <img src="assets/images/led.jpg" alt="LED light display" width="300">
</p>
