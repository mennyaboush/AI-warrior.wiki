Welcome to the AI-warrior wiki!
This project was submitted as a final course in the AI course. In the project, I used OpenGL to draw the game mode.
The code was written in C ++ and used extensively in the A * algorithm, which was implemented in a different form for different purposes in the work.
When you run the code, a map will be created, consisting of rooms and hallways.
In two different rooms, two points will be placed representing the fighters.
Each fighter uses the A * algorithm to choose one of four combat missions \ escape \ search weapons \ search drugs.
The task selection is done using A *
As well as navigation of the warrior across the map.
The fighters can throw grenades or shoot but these actions are not visible on the map and these are printed in consul along with life points that can descend to the second warrior.
While navigating the warrior on the map, he takes into account the location of the second warrior, his safety status (the more walls around him, the safer he is) and the destination he is supposed to reach.