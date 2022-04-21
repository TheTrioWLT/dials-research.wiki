The point of the task is to distract someone
Trying to center the ball, hard on purpose

While doing that, they have to monitor dials to determine acceptable range
Show acceptable range like debugging mode (maybe keep debugging mode)

At some point it drifts out of the range
The dial moves randomly in the range and then goes out after a random amount of time
The alarm monitors the range forward

How quickly they can identify which one is out of range
based on sound and visual, can they find the result
Similar to a nuclear plant, with lots of information

Visual only, no numbers
Save average distance to ball throughout the simulation
(How well did they keep it toward the center)
Did they correctly identify the alarm by pressing the key, 
and how quickly did they do that
Reaction timer starts when the audio starts playing

Stops when they press any key, however that might
not be the right one

No feedback during the simulation

In the future maybe add second version with feedback (wrong dial pressed, not dismissed for a long time, etc.)
for a training session (back burner)

Ball movement:
The ball should do its own thing
It doesn't need specific configuration
Slow medium fast ball method using `ball_speed = ...` in toml root


Simulation scope
Run until a certain number of trials is complete
When it reaches a certain number of

1 trial is the time from the start to a single dial goes off
The dial that goes out of range

Use dial order specified in config file to determine which one drifts out of range