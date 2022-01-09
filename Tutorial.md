# General Notes
All Commands for this system are all grouped under a section named (of course) “Timer” while the EventHandlers are grouped under a section by the same name. 

# Setting Up a Timer
First, create a Fungus Variable for the ID of the timer you want to mess with. Unless you want to play with the one for keeping track of playtime, make sure that ID isn't 0, since that one is reserved just for it. <br>
 
Then, decide whether you want the timer to be one that counts down or counts up. If it's the latter, use the Set Timer Mode command to set it as such, since all timers (except the one for playtime) are countdown ones by default.
 
# Starting a Timer
If it’s a Countdown, you'll first want to give it a time to start counting down from if it doesn’t have one already. Use the Set Countdown Start Time command for that. Then to start it, just use the Start Timer command.
 
# Stopping a Timer
Just use the StopTimer command.
 
# Resetting a Timer
Just use the ResetTimer command.
 
# Responding to when a Timer Starts, Stops, Countdown-Endings or Resets
You use the TimerStarted, TimerStopped, TimerCountdownEnded and TimerReset EventHandlers.
 
# Seeing this All in Action
Check out the CountupTimers and CountdownTimers demo scenes. Pay special attention to the Logic flowcharts and their blocks.
 