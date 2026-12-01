---
title: "Bunnytale"
collection: projects
permalink: /projects/bunnytale
excerpt: "Interactive visual novel game made for Brackey's Game Jam 2025."
date: 2025-2-27
tags:
  - unity
  - c#
  - art
  - paint.net

header:
  overlay_image: /assets/images/bunnytale/thumbnail.png
  overlay_filter: 0.5 # same as adding an opacity of 0.5 to a black background
  teaser: /assets/images/bunnytale/thumbnail.png



citation: 
---
# Development Story

This was my first time at both making a game in Unity and participating in a game jam. Despite this, my background and programming experience helped me learn and overcome a lot of the challenges that came with developing a game. Not only that, I was quite happy with how everything turned out. The theme of the jam was "Nothing Can Go Wrong." I was excited to participate in my first game jam, but I also had to be realistic about my experience with Unity and what I could accomplish within the time available. 

My idea ended up being a sort of interactive visual novel. To incorporate the theme of "Nothing Can Go Wrong," I decided to set the game within a children's story about a bunny. Like many children's stories, the narrative is supposed to be perfect, where nothing bad can happen. However, the story is being told by an older brother to his younger sister, who needs it to fall asleep. Although the story starts off calm and relaxing, the brother gradually introduces unnecessary dangers. The player's objective is to prevent these dangers from affecting the bunny as the story progresses.

I initially thought this would be relatively simple to implement, as the game could be divided into two main components: the dialogue system and the interactive game world. 

For the dialogue system, I ended up building a custom editor tool to construct the different paths of the story. I chose to implement this because I realized the events in the game were dependent on how the dialogue path is traversed. This felt much more natural to me instead of storing a bunch of strings in scriptable objects, because I would be able to create branching paths and organize the story visually. Not only that, I implemented different types of nodes: Dialogue Nodes simply displayed text; Choice Nodes presented a choice for dialogue options to the player; Event Nodes would trigger events in the game world; Action Nodes waited for an action to be completed within the game world, i.e. the player protected the bunny or not. Through these types of nodes, I was able to both control the flow of dialogue in my script, as well as establish communication between in-game actions and the dialogue system. Although creating a custom editor was fairly ambitious for my first game, it showed me how useful development tools can be when building a game. Rather than having to manage every part of the story through code, I could organize its progression through a visual interface.

The other major component was the game world itself. I chose to develop it in 3D because I already had a particular art direction in mind. I wanted the world to have a Paper Mario-like aesthetic, with flat, two-dimensional paper elements existing within a three-dimensional environment. I also wanted to implement a paper flutter effect when objects were hit, making them appear as though they were falling off the page. This was done by moving the position of the sprite down in the Y direction, while applying a random tilt in the Z direction, which would cause a contrast between all the flat elements on the page, as if it was coming off the screen. This was all done within a coroutine to handle timing without holding up the game loop. This was also a good introduction to coroutines, but in hindsight, I believe this approach could have still been done using an animation.


For the artwork, I used Paint.NET, which I was already familiar with from previous personal graphic design projects. I don't consider drawing one of my strengths, but the art direction worked well with my abilities. I wanted the artwork to have a hand-drawn appearance, almost as if a child had drawn it, so I didn't need particularly refined illustrations. This naturally came as I drew everything with my mouse, and the inaccuracy of it caused organic shapes and lines. Sometimes I would even draw with my left hand.


Animation was another new area for me in Unity. I learned how to connect animations to an Animator Controller and control animation states through scripts. Fortunately, the animation state machine was relatively simple, consisting of only a few states, so it wasn't too difficult to manage. The animations were not dependent on input, rather they were just triggered on a specific timed loop, synced with the motion of the bunny. Nevertheless, it was a good opportunity to gain some hands-on experience with Unity's animation system.

Overall, I was happy with the systems I implemented and how they came together to create the game I envisioned. However, one of my biggest shortcomings was the lack of playtesting and polish. This became apparent when players struggled to understand how to interact with the game. I had assumed the mechanics would be intuitive because the primary interaction involved simply clicking on objects, but I hadn't considered how unclear that might be to someone playing the game for the first time. I assumed it would be self explanatory that a player should click whatever seemed to be harmful to the bunny, but in reality there was no in-game guidance on what to do when faced with a threat. It was ambiguous whether you had to even use the keyboard or not. A good solution to this would be to include an in-game, interactive tutorial that teaches you the game, not just throws you in.


Looking back, I was so focused on implementing the systems I wanted that I neglected to give enough attention to the actual gameplay experience. I also assumed the game concept would be interesting enough on its own, but without sufficient guidance, the intended experience didn't translate as well as I had hoped.

This taught me that successfully implementing the systems behind a game doesn't necessarily mean the game itself will be engaging or intuitive to play. Despite these shortcomings, the project gave me valuable experience working with Unity, introduced me to several new areas of game development, and provided me with feedback that I could carry into my next project.

## What I Did
- Made a game in 3D
- Custom Editor for Dialogue Tree
- Animations
- Mouse input 
- Paint.NET

## What Went Well
- Art
- Custom Editor and workflow

## What Went Wrong
- Gameplay / Fun
- 3D space

## What I Learned
- Playtest
- Simplify components
- General Unity Knowledge