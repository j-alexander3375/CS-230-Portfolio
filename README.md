# CS-230-Portfolio

## The client and their requirements
 
The Gaming Room offers an Android app called Draw It or Lose It, inspired by the 1980s TV show Win, Lose or Draw. Teams race against the clock to guess what’s being drawn on screen.

They now want to develop a version that works across multiple platforms, including Windows, Mac, Linux, iOS, and Android. At a minimum, the new game should:

- Allow any number of teams, with any number of players on each team, to play.
- Not allow teams to have the same name as another team in the game.
- Not allow more than one game to be running at the same time.
- Assign each game, team, and player a unique ID.
- Protect a player's information.

## What I did well
 
I linked each design decision to the client’s requirements and the code itself. The design document points to where those decisions show up in `GameService` and in `addGame()`, `addTeam()`, and `addPlayer()`, and explains which requirement each one addresses. I also flagged some genuine risks in the existing code before they could cause trouble: `getInstance()` isn’t thread-safe, shared lists could cause problems when multiple players access them at once, and all in-memory data would be lost if the application restarted.
 
## How the design document helped with the code
 
Working through the domain model first gave me a clear picture of the classes and how they fit together before I started coding. Since I’d already explained why `Entity` was needed and why `GameService` had to be a singleton, most of the implementation decisions were clear before I wrote a line of code. The document also helped me spot gaps. Writing down that “only one instance can exist” made me realize two simultaneous requests could still create separate instances.
 
## What I would revise
 
I’d revise the Evaluation section. The first version did a good job comparing the platforms’ strengths and weaknesses, but it didn’t directly address two of the client’s questions: whether multiple development teams would be needed and how much the development tools would cost. I’d reorganize the table so each platform has a clear, labeled answer for every requirement instead of burying those details in general paragraphs.
 
## Interpreting the user's needs

The Gaming Room needed its game to work on any device, so I designed it with all the game logic on the server and each client as a simple interface that connects through a REST API. That gives players on every platform the same game and data, while letting The Gaming Room maintain the game logic in one place. Security was another key requirement, so the GameAuth work checks roles on every request, and the recommendations include HTTPS, hashed passwords, and per-request authorization.

Keeping the user’s needs in view is important because a technically sound design can still miss the mark. Software that works on only one platform, or runs quickly but isn’t secure, wouldn’t address The Gaming Room’s real problem. Starting with what users need helps ensure each design choice serves a clear, practical purpose.
 
## My approach to software design
 
I began by breaking the requirements into business and technical needs, then looked at how a web-based, multi-user environment would affect the existing code. Next, I modeled the domain in UML, compared platforms against the client’s needs, and made recommendations grounded in those requirements.

For a similar project in the future, I would:
 
- **Trace requirements:** keep a list mapping each requirement to the design element that satisfies it, so gaps show up early.
- **Model before coding:** use UML class and sequence diagrams to agree on structure and responsibilities first.
- **Design for concurrency and scale from the start:** ask early what happens when many users act at once, or when one server becomes several.
- **Evaluate options against criteria:** compare platforms and tools on cost, time, expertise and security instead of defaulting to what's familiar.
- **Iterate on the design document:** treat it as a living document that gets revised as the code and requirements reveal new information.
