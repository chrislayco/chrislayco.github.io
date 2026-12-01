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

<!-- AI edit
My second time completing a game jam was not the second time I attempted making a game. The theme for this game jam was "Risk it for the Biscuit." Going into it, I wanted to approach development differently from my previous game jam. In that project, I had spent too much time refining the platforming mechanics before I had even finished implementing the core gameplay loop. As a result, I never finished the game jam.

This time, I made a conscious effort to keep the scope smaller and prioritize getting a working game together first. I decided to build a bakery-themed game centered around a dice mechanic, taking inspiration from Dicey Dungeons. Rather than designing an entirely new gameplay system from scratch, I wanted to adapt an existing concept into something that would fit the theme.



The game revolved around fulfilling customer orders using dice, with each die representing one of six different pastries. I designed the game around three customer lines, each containing a sequence of orders. The player would roll five dice and use the results to fulfill orders, deciding when to reroll and when to lock in particular dice.

I liked this mechanic because it introduced an element of risk and decision-making without requiring an overly complicated gameplay system. It also gave me a clear foundation to build the rest of the game around.

[ORIGINAL SUGGESTION: Explain why you chose to adapt an existing mechanic rather than create one from scratch.]

I wanted to avoid spending too much time designing and balancing an entirely new system. Using an established dice-based mechanic gave me a starting point, allowing me to spend more time implementing the game and developing its presentation.

Architecture and Implementation

Coming from a computer science background, I naturally gravitated toward thinking about how to structure the game's underlying systems. I wanted to make sure the code was organized, reusable, and maintainable, so I decided to use the Model-View-Controller (MVC) pattern.

The Model was responsible for maintaining the game's data, the View handled its visual representation, and the Controller managed gameplay interactions and logic.

For the Model, I used three queues to represent the three customer lines in the bakery. Each queue stored the orders belonging to that line, with the order at the front being the next one the player needed to fulfill. Although only the front order could be completed, I needed to generate and maintain the orders behind it as well, since players could see upcoming orders and use that information to plan their rolls. Using queues felt like a natural fit because they represented the sequential nature of each customer line.

The Controller served as the intermediary between the Model and View. When a player interacted with the game, the corresponding View component would invoke an event that the Controller listened for. The Controller would then process the interaction, modify the Model's state, and update the View based on the new values.

To accomplish this, my UI components exposed specific public methods that the Controller could call to update their displays. However, I eventually recognized a limitation with this approach. These methods were tailored to the specific data structures used by the game, meaning the UI components needed to understand how the Model's data classes were organized. Although the Controller handled the communication between the two, the View was still coupled to the Model's implementation. This made the approach less reusable and scalable than I had originally intended.

[EXPANDED: SINGLE POINT OF ENTRY ARCHITECTURE]

I also decided to use a single point of entry architecture to handle the initialization of the game's objects and systems. I created a central GameObject called the Initiator, which was responsible for instantiating the necessary components and establishing the references between them.

The Initiator itself did not contain any gameplay logic. Instead, it instantiated the Controller, which was responsible for managing the game's logic. Because the Initiator created the different components, it also held references to them, allowing me to connect their data and functionality after instantiation. For example, I could use it to bind a score value from the Model to the UI text element responsible for displaying it.

While this gave me centralized control over how the different parts of the game were initialized and connected, it also introduced some workflow challenges.

One of the difficulties I encountered was making my UI functionality reusable while maintaining the separation of responsibilities I had originally intended with MVC. I found myself repeatedly writing basic view functions, such as showing and hiding UI elements, for different parts of the interface. More importantly, I began implementing state-related logic directly within View components. This meant that some UI elements were not only responsible for displaying information but also managing aspects of the game's state. At the time, I didn't recognize how much this contradicted the separation of concerns I had initially set out to achieve. It was only when reflecting on the project afterward that I realized I hadn't consistently followed my own architectural principles.

Another difficulty was adjusting to the workflow that came with my single point of entry architecture. Since the Initiator was responsible for creating the game objects at runtime, my main game scene didn't contain a camera or the usual visual setup I was accustomed to working with. I created UI elements in the Prefab Editor, but when it came time to place them into the game, I had to position them through code rather than visually arranging them in the scene. This made it harder to iterate on the UI and see how everything would look together while working in the editor.

In hindsight, I eventually realized that I could have separated the visual elements of the game into their own scene and loaded that scene additively alongside the scene containing the Initiator. This would have allowed me to retain the centralized initialization approach while still using Unity's editor to arrange and adjust visual elements. However, I hadn't learned this workflow at the time, so I continued working with a more cumbersome setup.

[EXPANDED: REFLECTION ON ARCHITECTURE AND SCOPE]

These architectural issues weighed on me throughout development. Coming from a computer science background, I was often concerned with finding the most optimal and maintainable way to structure my code. I spent considerable time thinking about how I could improve the architecture, even when I didn't yet have much of a game to show for it.

Eventually, I had to recognize that a game jam wasn't the right environment to pursue an ideal implementation at the expense of finishing the project. I learned that having a working solution was more valuable than having an optimal one, especially when time was limited.

I also had to make compromises with the game's original design. What I initially envisioned was more than a single-level arcade experience. I had planned for multiple levels, roguelike elements, different modifiers, and a more complex gameplay loop. However, as development progressed, I realized that implementing all of these features would take time away from completing the core experience. I ultimately decided to cut these features and focus on delivering a functional version of the game. While it meant scaling back my original vision, it reinforced the importance of prioritizing a finished experience over an ambitious but incomplete one.

Art and Presentation

For the game's visual assets, I decided to use Aseprite to create pixel art. I designed six different pastries to represent the faces of the dice, giving each one its own appearance and color scheme. I wanted the pastries to be visually distinct so players could recognize the different outcomes without having to rely entirely on reading their names.

[ORIGINAL SUGGESTION: Explain the visual design choices and how they supported gameplay.]

One challenge I encountered was working with pixel art resolution and sprite sizing. I struggled with getting the sprites to appear at the right scale in the game, as well as maintaining consistency between the different assets. I also had difficulty keeping the font and other visual elements consistent with the overall presentation.

[NEEDS YOUR INPUT: Add a specific example of the resolution or sprite-sizing problem you encountered, if you remember one. Also clarify whether the font issue was related to pixel resolution, visual style, or sizing.]

Sound Design

For sound design, I wanted to make the player's actions feel rewarding. One of the sounds I created was a layered coin jingle combined with a chime that increased in pitch. The intention was to make successful combinations feel more satisfying by giving the player an auditory indication of their progress.

[NEEDS YOUR INPUT: Clarify exactly when this sound played and what player action or achievement triggered it.]

Lessons Learned

Looking back, I think this game jam was an improvement over my previous experience. I was more conscious of keeping the scope manageable, and I made a deliberate effort to prioritize getting the core game working before expanding on it. I also learned that there is a difference between knowing good software engineering principles and knowing when to apply them. While maintainability and separation of concerns are important, spending too much time pursuing an ideal architecture can become counterproductive when working under tight deadlines.

However, I still found myself falling into some of the same habits as my previous project. I didn't leave enough time for playtesting, polishing, or creating a proper tutorial. Because I had already spent so much time developing the game, I understood how everything worked and didn't always consider how someone experiencing it for the first time might approach it.

[NEEDS YOUR INPUT: Was there a particular mechanic or interaction that you realized needed more explanation after watching someone else play? Or was the lack of a tutorial and playtesting more of a general lesson?]

Ultimately, this project taught me that finishing a game requires more than getting the underlying systems working. It also means knowing when to compromise, prioritizing the player's experience, and recognizing when additional development time is better spent improving what already exists rather than adding something new. -->



