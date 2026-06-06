# charity-water-game1
Water-io - Game Logic: 

1. Game Start:
   - Players load into the game and there is a charity water logo and a header that says help us bring water to the world and a large “start now” button
   - After clicking the button, users screen changes to a screen with a charity water gerry can and there are water droplets scattered across the screen, some of them are dirty and most of them are clean. There is a legend at the top of the screen that includes a timer that counts down from 30 seconds, a graphic that shows clean droplets = 1 point and dirty droplets =-3 points and a counter starting at 0 and going to 50 that changes according to which droplets are collected.

2. Player Actions:
   -   Players toggle the jerry can around to collect the clean water and their score will increase on the counter by 1 each time. If they collect a dirty droplet their score drops 3 points.

The timer starts counting down as soon as the player toggles the jerry can.

3. Game Logic:
   - The game should stop when 30 seconds have passed or the players counter says 50/50
   - What happens when the player succeeds or fails at something?

4. Score/Feedback:
   - For every clean water droplets collected the score on the counter goes up on and for every dirty water droplet collected the score goes down 3 points
   - There is a water dripping sound every time a clean water droplet is collected by the jerry can and then the water droplet disappears. Every time a dirty water droplet is collected a scratchy sound happens and the water droplet disappears.

5. Win or Lose Conditions:
   - The game ends when the counter reaches 50/50 or the 30 second timer reaches zero.
   - A screen will pop up saying GAME OVER if the player loses and NICE JOB if they win
  


6. Reset/Replay:
   - The player can restart the game and when they do it brings up the original screen shown in step one.
