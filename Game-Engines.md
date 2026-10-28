## What is a game engine?

A game engine (especially something like Unity) might initially seem to be an intimidating concept, but it isn’t too different from other types of software. 

On a basic level, the engine exists to make creating games easier. The idea is that it provides a set of common tools for a developer that mean you don’t have to write a program from a blank slate every time you want to make a game. It is easiest to think about software as a stack of different things:

<p align="center">
<img width="411" height="667" alt="stack drawio (1)" src="https://github.com/user-attachments/assets/c54656f9-26bd-47a3-9124-145b136107ea" />
</p>

Each layer in this stack can be referred to as an **abstraction**, which basically just means a simplification of the layer below it by hiding unimportant details. For example, it would suck if we had to write unique instructions for every operating system a program runs on, so we invented programming languages that simplify this process. 

Game engines are yet another layer of simplification, where a developer doesn’t really need to worry about the way a programming language communicates with the computer. Instead, they can use the engine’s **abstractions**. For example, when animating a sprite using Unity’s animation system, it would be much worse if you had to write code that defined all the keyframes, so instead the engine converts your work to this necessary code on your behalf. You don’t need to be aware of how the sprite animation code actually works, so it is hidden for convenience.

## Engine Anatomy

Most game engines are structured in a similar way to each other. If you’ve played games, you might already be familiar with terminology like **frames**, or **ticks**. 

From an animation perspective, these are quite similar to the frames you’re already familiar with. If we want to create the illusion of movement, we must display slightly different images rapidly to trick the brain into perceiving it as a continuous, fluid motion. Rendering a moving object in a game is the same kind of problem, so to trick our brains we need to display a lot of still images of the game’s state and change it a little bit in between. The snapshots you see on the screen are the **frames**.

**Ticks** are another layer of this concept. You may notice that most games can render in the hundreds of **FPS** (frames per second), meaning the engine is sending hundreds of updates to your monitor in that second, but you may also notice that this number is not usually consistent. This could be a problem when simulating the physics of the game world, as the behaviour might be inconsistent depending on what the FPS is. To address this, most engines simulate the world at regular intervals decoupled from FPS (often 60 times per second), and these are known as **ticks**. They are best thought of like the rhythm of a clock, where every time the clock ‘ticks’, the game’s state updates at a predictable interval.

Because game engines are constantly running ticks and frames, it is useful to think of the game itself running in a **game loop**. The game loop is a routine the engine follows to keep the game operating, where it completes a list of tasks and then goes back to the beginning to do the tasks again:

<p align="center">
<img width="874" height="594" alt="loop drawio" src="https://github.com/user-attachments/assets/d37cfdb6-8911-4b5c-9069-1b35d1ea161f" />
</p>

This process is one of the **abstractions** the game engine provides for you. You don’t have to worry about writing the loop yourself, and every piece of code you write for the game is run inside the loop. As in the Unity animation system example before, the code you write to decide the animator’s state will be run every **tick**, and then the animation will be rendered to the screen every **frame**.

## Index
- **Abstraction**: Simplifying a concept by removing unnecessary details.
- **Frame**: A visual snapshot of the game's state.
- **FPS**: The amount of frames the game renders to the screen in 1 second.
- **Tick**: A function that executes at regular intervals like a clock, where the game's state updates each tick.
- **Game loop**: A cycle that constantly runs while the game is open, running ticks and rendering frames until the game is closed.