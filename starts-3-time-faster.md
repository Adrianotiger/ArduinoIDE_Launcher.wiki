 # starts 3 time faster
The application will remove the values of this parameters, when the IDE is started:
 - last.*
 - recent.sketches

This will speed up the launch speed of the Arduino IDE.

 | Start type    | Time    |
 |---------------|---------|
 | Normal        | 19.8sec |
 | Application   | 7.8sec  |
 | Optimisations | 7.2sec  |

You can optimise a little bit the startup process, by removing some preferences:
 - removing the custom_* not used by your board
 - removing the boardsmanager.additional.urls parameter
 - setting the update.check to false
