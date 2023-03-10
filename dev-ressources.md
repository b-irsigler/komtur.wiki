# Conventions

## Naming
- pascal case for scene/node names
- snake case for in code functions and variables

## Signal usage
- signals should be instanced in code https://docs.godotengine.org/en/3.5/getting_started/step_by_step/signals.html
- we should try not to constantly reroute signals if we go through several layers of nodes

## Dev

# Engines

## Unity
(-) industry standard, but bloated
(-) not enough C# experience in team

## Godot
(+) [Demo](https://godotengine.org/asset-library/asset/112) for isometric game  
(+) Tutorials [GameDev Center](https://www.youtube.com/c/GameDevelopmentCenter)  
(+) sound mixer seems comprehensive  
(+) standalone download 35MB -> easy deployment for debugging and test  
(-) no experience with gdscript -> but similar to Python

## Pygame
(++) most team users experienced with python  
(+) tutorial for isometric game  
(-) deployment only with full python install  
(-) sound mixer not comprehensive  

## Libgdx
(+) team is experienced with java  
(+)   