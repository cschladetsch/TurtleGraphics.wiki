This is an interpreter that can deal with continuations, conditionals and loops.

## Keywords
* *move* move forward N units: `move 50`
* *rotate* rotate N degrees: `rotate 45`
* *repeat* start a repeated loop: `repeat 4 { rotate 90 move 100 }`
* *quit* end the application
* *resume* resume previous context
* *suspend* suspend to new context
* *replace* replace current context with another
* *spawn* create a new turtle
* *setColorName* set the color `color red`
* *setColor* set the color `color 100 200 300` # rgb values are in range 0..255
* *penUp* do not trace when moving
* *penDown* trace when moving

## TODO