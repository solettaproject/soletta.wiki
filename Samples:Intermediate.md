###[src/samples/flow/foosball/](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/foosball)

**Depends on GTK+ 3**

###[foosball.fbp](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/foosball.fbp)

*Diagrams*:

 * Tracker node:
![tracker.svg](http://solettaproject.github.io/docs/svg/src/samples/flow/foosball/tracker.svg "tracker")

 * foosball:
![foosball.svg](http://solettaproject.github.io/docs/svg/src/samples/flow/foosball/foosball.svg "foosball")

*Expected behavior/results*: Shows a GTK-based application which is a score controller for a foosball match. Goals are computed when the pusbuttons are pressed. When any of the scores reach 5, a team is declared the winner (red/yellow_won_output on) and cheer_output turns on. The reset button resets the score and gtk/led states.
