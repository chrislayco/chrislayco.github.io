---
title: "Biscuits & Rolls"
collection: projects
permalink: /projects/biscuits-and-rolls
excerpt: 'Quick arcade puzzle game made for Brackeys Game Jam 2025.2'
date: 2025-8-31

header:
  overlay_image: /assets/images/biscuits-and-rolls/thumbnail.png
  overlay_filter: 0.5 # same as adding an opacity of 0.5 to a black background
  teaser: /assets/images/biscuits-and-rolls/thumbnail.png

tags:
  - unity
  - gamedev
  - puzzle
  - arcade
  - aseprite


citation: 
---


## Dev Story

My second time completing a game jam was not the second time I attempted making a game. Right before this one, I had run out of time on another game jam and didn't finish. I spent a lot of time fine-tuning basic platforming mechanics, without even finishing a proper game loop. As a result, I decided that for this game, I should plan to implement simple mechanics, so that I can focus on polishing the game as a whole, then adding complexity if I have time. I decided to implement a smaller system from another game, Dicey Dungeon, and use that as the primary mechanics for my game.  The theme of this game jam was "Risk it for the Biscuit". Therefore, for the "Risk it" portion of the theme, I wanted to use a mechanic that leverages chance and randomness. This is what I borrowed from Dicey Dungeon, as I made a similar dice system and a similar objective. Taking inspiration from another game was a good way to limit scope creep and keep my efforts focused. This is a lesson I learned from the previous game, as my fine-tuning was a result of overvaluing game design principles. The "Biscuit" part of the theme comes from the game setting and style. I chose to theme the game as a bakery, and you play as the baker filling orders for customers, hence the three lines. Instead of baking, you roll the dice, and whichever pastries the dice land on, are the orders you are able to fulfill. This integrates the idea of chance and luck in order to hit the pastries needed to fill an order before it runs out.

Coming from a CSE background, I learned to keep my code organized- single-responsibility, low-coupling, high-cohesion, etc. I practiced these ideas in labs, where I had guidance on what to write, but I never really had any practice on knowing how to apply these principles when it is all up to me. I believed that everything that I was writing had to be perfect and follow some type of principle, but I didn't really understand why. So, I spent so much time overanalyzing how I should go about designing the gameplay system to follow good practices.

I chose to implement a Model-View-Controller architecture for the game as it was a design pattern I had found during my research of game design. From my understanding, I decided it would be well applicable to a puzzle style game. I thought it would be straightforward to use the model to represent the game state, as I could implement three queues, with the gameplay interactions being operations on the queue. Then, my UI elements would consist of the controls invoking those operations the queue. My struggle here was dealing with UI in general. I don't have strong foundations in UI design. I felt like a lot of my work was inefficient because I didn't have a good grasp on how to reuse components. I constantly had the feeling that I needed some sort of underlying infrastructure to facilitate UI events and systems better. This made the overall development of the interface slow and the final result felt clunky and poorly put together. However, although it seemed like I was not following good practices, the functionality of the interface itself did its job within the game itself. I seemed to only have issue with the cleanliness of my implementation, but in hindsight, I should have spent less time worrying about how to implement it, as it still served the purpose I needed it to. Finally, the primary game logic was implemented in the Controller class, which links the game data to the view. I was able to practice binding data from the model to the view components to provide a visual representation of the game state to the user. 

Another challenging design choice I made was building my scenes with a single-point-of-entry. This involved creating my Game Scene with only a single game object within it, called the Initiator. From the Initiator, I would then instantiate the rest of my game objects and backend classes to run the game. This was not as easy as working with Game Objects directly in Unity as I wasn't able to directly link classes in the inspector, but rather had to determine how to pass references programmatically within the Initiator. It was a significant amount of extra work, with the only tangible payoff being that my Game Objects being able to be organized and defined in one place. Although, on the surface, it seemed like it did not add much value since Game Objects can just be placed in the scene manually, I could see how this type of architecture could make way for more complex functionality. However, since this was my first time building a game in this way, I was not able to leverage the benefits of it as well, as I spent more time figuring out how to just implement it in general. It was not as intuitive, as previously, I could simply just create a prefab of a Game Object, and then put it in the scene, but now I had to create the prefab, create a field for it in the Initiator, instantiate it within the Initiator script, bind it to the related classes, and position it as needed. This seemed much more complicated to do something as simple as adding something to my game. Additionally, it came at the cost that I was not able to visually place or move objects in my game scene in the Unity Editor, since everything was created at runtime. Coupled with my inexperience with UI, I struggled with how I could work on my UI visually without being able to see it. The solution to this would be to design the UI and visual objects in a separate scene, then is additively loaded from the Initiator to follow the single-point-of-entry principle. I had not learned how to do this yet, so I made it difficult for myself by placing everything that I made into the Initiator, which made it tedious to load everything.

Lastly, a big part of this project was the art. This was my first time using Aseprite to create my sprites, and I took a lot of time drawing the 6 individual pastries for each side of the die. I wanted each pastry to be unique, so I chose a flavor for each pastry and incorporated a single, primary accent color to highlight its identity. I had never done pixel art, but I was surprised how well things turned out. I spent so much time on the pastries itself, I ended up not putting as much effort into the background or setting to really make it seem like a bakery. Putting all the art in was more of a challenge than expected too. Since I was dealing with pixel art, I needed to understand the game resolution and how to set the correct values in the Sprite Renderer. This led to a lot of headache, as I wanted my pixel game font to match the pixel size of the art to make it cohesive. However, I was unable to figure out a good way to do this since I didn't have a good grasp on game and reference resolution, as well as using the Unity Font tool.

One of my favorite and easiest things that I implemented for this project was the sound design. The increasing feedback intensity when getting combinations felt really fun and rewarding. It was also extremely easy to implement, as I spent most of the time looking for the right sound. The only modifications I really had to make was to increase the pitch of the chime to create that buildup effect. Also, I learned to layer sound effects to create a more complex sound, as it was a combination of a random coin jingle sound, and the increasing chime sound effect.

Overall, I learned a great amount during this project. Although, I had much more ideas like adding roguelike elements, multiple phases, and other mechanics. It helped that I was able to start small, and even then, found out how much complexity simple mechanics can still require. Other improvements would be to include a more in-depth tutorial, as I never had any play testing. The game was easy to understand for me, but that is only because I designed it. I hope to use my time better in my future projects so that I have more time to implement everything that I set out to.


## What I Did
- MVC Architecture
- Data Structures
- Single Point of Entry
- UI Design
- Sound Design
- Aseprite

## What Went Well
- Limiting scope
- Sound Design

## What Went Wrong
- Spent too much time following principles
- UI Design
- Game resolution

## What I Learned
- Reuse components
- Set rigid requirements
- Don't follow principles blindly
