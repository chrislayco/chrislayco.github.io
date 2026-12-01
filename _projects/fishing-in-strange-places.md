---
title: "Fishing in Strange Places"
collection: projects
permalink: /projects/fishing-in-strange-places
excerpt: 'Fishing game made for Brackeys Game Jam 2026.1'
date: 2026-2-24

header:
  overlay_image: /assets/images/fishing-in-strange-places/thumbnail.png
  overlay_filter: 0.5 # same as adding an opacity of 0.5 to a black background
  teaser: /assets/images/fishing-in-strange-places/thumbnail.png

tags:
  - unity
  - gamedev
  - aseprite


citation: 
---


## Dev Story
The theme of this game jam was "Strange Places". I know, my title was a bit on the nose, but I intended to make a fishing game in the first place, so I did my best to combine the two ideas however I could. I thought, "What would be the strangest place to fish?" and I realized - on a desert alien planet. No water, no fish. From the beginning, I wanted to keep the game in 2D to keep things simple, so I thought of a top-down fishing simulator as the primary game mechanics. I wanted to retry using the new Unity Input System, so I was set on making a game that could involve moving around using WASD. The other element to player input was the fishing controls, which ended up being very complicated. I believe I ended up breaking down the input system into too many pieces, and didn't know how to pass control between the keyboard and the mouse during different events like the fishing minigame and the pause screen. The complexity grew very quickly as each piece of input added on to the web of controls that I had to manage. Therefore, my mistake here was splitting up components without a good reason, which only made development harder.

The complexity that I had expected and intended to create was from the different types of "fish" that you would fish for in the game. I knew that this would be a good opportunity to create a base prefab, and create a variant for the different fish I would design later. This would allow me to simply configure values and sprites, which would allow me to create many different fish without creating different scripts. A few of the configurations were their names, sprites, difficulty to catch, movement speed, and movement behavior. By making these modular, it was much easier to just modify these values to create new content. This started to show me the capabilities of Scriptable Objects, as I did not have to just limit fields to just values, but rather it could hold functionality. For example, I could have a Scriptable Object that describes how a fish moves, and then assign the behavior field in the fish's settings to that Scriptable Object. I believe these were strong steps in adding modularity within my character design, but my execution could still be much cleaner.

The next component I wanted to implement was a save system. However, I did not just want to make a save system just for this game, but rather a generic save system that I could use for any game. This significantly increased the difficulty of how I should implement this, as I had to think how I could generically store game data unique to this game, but utilize the system in any case. This led me to interfaces. I chose to implement a generic save system that provided an interface for save data. That way, in future games that would use this save system, I could implement its own save and load behavior in the interface. The concept of an interface was new to me, and I was able to understand much more by applying it to this component.

On the theme of reusability, I started to get bogged down by having to implement the same systems for each game like Audio, Scene Managers, Event Managers, and UI. Especially UI was painful because I didn't like working in the Canvas. I ended up following tutorials for creating a generic component for each of these, in hopes that I would be able to reuse these in future projects. These were extremely helpful as it was much easier to do things like play a sound, or switch scenes, or even set up a publisher/subscriber relationship between two components. Creating and working with these components helped me get a better understanding on how to design modular and reusable components.

Towards the end of the game jam however, I ran into a big issue with the Audio System. Within play mode in Unity, the music would work just fine. However, in the WebGL build, the music would play once and never loop. After a bunch of research, I found that the delay function used to replay the music after it is done playing was bugged in WebGL. At this point, I didn't have a strong understanding of how my Audio System worked and had little time to fix it. The final build ended up having the music only play once and I was sad that something like that couldn't be fixed.

The lesson I learned here was that although having premade core systems are very helpful, I needed to have a strong understanding of how they work to prevent any issues, or to be able to debug them as they come up. I assumed that since I was using a system from a tutorial, that it would work perfectly, and also assumed that everything in Unity would stay the same as in the final build. For the future, I aim to further polish these core systems and build them from scratch myself, so that I have a deep understanding on how they work.


## What I Did
- New Unity Input System
- Composition vs Inheritance
- Modularity
- Scriptable Objects
- Prefabs and Variants
- Aseprite
- Save System
- Interfaces

## What Went Well
- Character Design and System

## What Went Wrong
- Complexity
- Too much separation of user input components
- Build errors

## What I Learned
- Spending time on core game systems is not fun
- Build early, test early