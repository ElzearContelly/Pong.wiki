This page is about the different Powerups.

Powerups have a chance of 1 on 500 to spawn per tick (12% chance per second) and do have different effects. Most are whites balls.

They spaw at the top of the screen and falls slowly until touching the bottom. They will activate themselves if and only if a ball touch them.

They do not make ball(s) bounce.

#Actions on the game

##The physics

###Gravity Mode

Look : a blue 'G'.
Effect : change the gravity mode to the 'Screw gravity' mode. In this mode, ball(s) will no longer move as line-shaped movements, but instead as curved-shaped movements, in a pseudo-random angle*.

*. Actually, it is not random, it depend on the current angle of the ball. But as the angle of the ball can easily be some weird stuff like -153.155 for example, and switch to 5456.4165 a second later (this is a little bit exagerated), it is better to consider it as random. You might not focus on the angle of the ball.

##The users

###The 'psyche'

Look : a random-colored flashy ball.

Currently, this does have two distinct effects, depending on the gamemode (only changeable within the code, but maybe an option in the future updates ?).
 + in the 'isPsychedeliqueAuthorized = true' mode : When active, the background of the game will change to a random color each ticks, during 2 seconds. This result of extreme flashy-styled gameplay. THIS CAN CREATE SOME HEALTH ISSUES TO SOME PEOPLE. DO NOT ACIVATE IF YOU DON'T FEEL TO. IT WILL RESULT IN 120 DIFFERENT COLORS IN 2 SECONDS.
 + the 'isPsychedeliqueAuthorized = false' mode : when active, the background of the game stops erasing itself. This result of every movements superposed which is confusing.

In both cases, it will last 2 seconds, and will not affect any physics or else, just the displaying.

#Actions on the ball(s)

##Size Ball down

Look : a '-' in black.
Effect : divide by 2 (50% decrease) the size of the ball.

Because the speed of the ball depend on it's size, this will accelerate the ball.

##Size Ball up

Look : a '+' in black.
Effect : similar to Size Ball down, it multiply by 1.5 (50% increase) the size of the ball. This will also slow down the ball.

##Twice balls

Look : a '+' and a number - red.
Effect : create new balls in the center of the screen, moving toward a random direction.

This Powerup will create the same number of new balls that is written in it.

The value is decided randomly, but not with equal chances. This is an approximation (in parenthesis the real number)
 - +20 will spawn 1 time on 100. (1%)
 - +8 will spawn 1 time on 10. (9%)
 - +4 will spawn 1 time on 5. (20%)
 - +2 will spawn 1 time on 5. (20%)
 - +1 will spawn 1 time on 2. (50%)

Note. All the balls, except the original one, have a life-time. When they happen to reach it, they will slowly disappear while creating particles. It happen that they change direction to a circle or so at their death. Otherwise, they are exactly the same as the original one, and do count as a point when you fail to catch it.