February 29, 2016

Stephen Hu, Michael Eberle, Joey Lazzaro, Taylor Jean-Jacques

Computer Science 426 Campbell

## Design Project User Guide

1. Download the .zip file and unzip it.

2. Open Eclipse and Select File -> Import Projects from Folder. Select the unzipped file from the folder it was downloaded into. In the Import Projects from Folder panel, select Detect and configure nested projects, then click next and Finish. After clicking O.K., our Seals n Balls project show up in Eclipse.

3. Right click on the project, Select Run as-> Android Project.

4. The app opens up to a landing page with a Start and High Score Button. To begin the game click Start.

## Game Rules

The object of the game is to bounce the beach ball on as many seals’ heads as possible as the move across the screen. The game begins with a falling beach ball on the left side of the screen. As the ball falls, click anywhere on the screen to bounce the ball back up. As seals move across the screen, time your clicks so that the ball lands on a seal heads and not the ground. If the ball hits the ground, or a seal is not hit on the head with the ball as it slides across the screen, the game is over. A point is gained each time the beach ball hits a seal’s head and your total score is recorded in the end. To view a list of high scores, return to the landing page and click the High Scores button.

## What works and does not work

The ball, seals, and scores are all dynamically moving and updating. However, when a game ends, there seems to be an error passing the score into the database. This causes the PopupWindow that contains the highest scores to malfunction; however, please check the code if you would like to see our efforts.
