Welcome to the 18w-paintthetown wiki!

# PaintTheTown
### By Wyatt Prill, Mauricio Esquivel Rogel, Morgan Philie, Alexander Sheehan, Theodore Bausch, Acacia Hoisington  | CS98 18W

![Team Photo 2](https://media.giphy.com/media/U6pnEoi4Y5S2k/giphy.gif)

## Problem Statement

What is the problem you are aiming to solve? Who are your target users?
- make traveling more fun, allow user to interact with their environment in a different, fun, competitive way.
- encourage players to visit new or off the beaten path locations
- target users: everyone. app game players. travelers.

## Impact

Briefly explain how the project meets a real-world need.
- allows people to be creative and "draw on buildings" (lol) without actually putting real graffiti on things.
- allows people to connect and interact with their environment in a new, fun way through our game
- drive traffic to unrecognized/underrated attractions

## Prior Work

Include any existing solutions and explain how you plan on differentiating your product. You should have ~10 different sources. These can range from commercial/competitive solutions to research papers that inform some part of your product.
- existing apps include VR
- existing travel/recommendation apps for POIs (including Apple/Google maps). Our major differentiation is game-play/game mechanics
- Existing AR games, especially Ingress, which focuses on points of interest suggested by users and features team competition. Our differentiation is the painting angle, along with deeper interaction with POIs (in Ingress for example, every location serves the same game-play purpose)

## Proposed Solution

We propose a location-based, A-R painting app that pins users against each other in an exciting, "color the world," competition. Users will be able to travel from location to location covering their favorite POI's in silly and fun buckets of paint. As cities are being filled in, users will earn points and unlock new ways to out paint the opposing teams. Users can compete in challenges (both individually and as a team), compete against one another, or just have fun painting buildings and visiting POIs without the competitive nature.

## Team

Who are your team members? Identify what skills each team member brings to the table as well as preferred work style (take charge, work alone, pair programming, etc).

- Mauricio Esquivel Rogel - experience displaying GeoJSON and TopoJSON topological objects with D3, machine learning, AI, web development, MySQL; no experience with computer graphics, AR, or VR.


- Morgan Philie - enjoys working in a team dynamic; flexible schedule; excited about our team idea; willing to self-teach in unfamiliar skill areas; no experience with games/graphics/AR, but experienced with C/Java/Python/NoSQL/MySQL/MongoDB and GIS spatial data modeling


- Acacia Hoisington - experience with database systems (noSQL, MySQL, MongoDB), smartphone programming (android), machine learning, web dev (nodeJS, reactJS). likes working on a team. no experience with 3D modeling or AR but excited to learn and excited about our idea!


- Theodore Bausch - experience with Android development, computer architecture, and databases (MariaDB/MongoDB). No experience with web dev or 3d modeling/graphics, but excited to learn more! Languages: Python, Java, and a little C and assembly. 


- Wyatt Prill - Loves working in a team, enjoys managing and organizing. Likes hanging out in 3FB and working with friends. Worked with Android smartphones and app creation, database systems (MongoDB, MySQL, NoSQL), and linux systems. No experience in 3D modelling or Unity. Languages: Python, Java


- Alexander Sheehan - 
I've had experience working with mobile programming, database management, web app development, and I've worked internships with companies that built mobile apps using unity. I've also been a gamer for years, playing both mobile apps as well as console based games.


## Strategy

Outline your development strategy with general feature milestones - identify minimum viable product features and optional stretch goals. Explain how you plan to test your product.

small scale: detection (1 building)
medium scale: finer accuracy; building POIs
large scale: global stats

Workflow
1. Select Buildings
2. 3D Model/AR Overlay
3. Basic POIs (Global)
4. Paint Basic
5. Paint Persistence
6. Paint TURBO
7. Game Mechanics
8. Finished Product

Breakdown:
- 3D POIs- specific buildings --> numerous buildings --> generated buildings --> user-input buildings
- Paint Graphics- one touch coloring --> basic shapes --> realistic shapes --> drip animation --> launch animation --> textures
- Game Mechanics- teams/players --> user statistics --> team statistics --> point system --> challenges --> trivia

Testing:
- create various "dummy users"; play game through their perspective; try things out on buildings of Hanover/Dartmouth

## Implementation Challenges

What development challenges have you thought about so far?  Identify any risks and briefly discuss possible workarounds / alternatives.
- access to necessary data and libraries (3D models) --> we are researching possible avenues of approach for this problem
- paint persistence across users --> this will be tricky and it's a key aspect of our mechanics; database implementation will help alleviate problems here
- efficiency (fast loads, no lag) --> have a sturdy database (MongoDB?)

## Meeting Schedule

You are required to spend at least 10 hours/week on development. Outline a general weekly meeting schedule with at least 1 time that everybody can make. At least that one meeting must include the entire team in the same room, in person. The rest of the 10 hours may be split into several sessions throughout the week. A nice tool for this is [when2meet](https://www.when2meet.com/).

Sunday 4-5pm ...subject to change, pending availability :)
