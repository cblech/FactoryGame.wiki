A GameObject has multiple events.

* `click(sf::Vector2i mousePosition)` fires when the left Mouse button is getting released _shortly_ after it got pressed.
* `hoverStart(sf::Vector2i mousePosition)` fires when the Mouse starts hovering the GameObject.
* `hoverEnd(sf::Vector2i mousePosition)` fires when the Mouse ends hovering the GameObject.
* `clickStart(sf::Vector2i mousePosition)` fires when the left Mouse button is pressed.
* `clickEnd(sf::Vector2i mousePosition)` fires when the left Mouse button is released.
* `holdStart(sf::Vector2i mousePosition)` fires when the left Mouse button is hold down for a short amount of time.
* `holdEnd(sf::Vector2i mousePosition)` fires when the left Mouse button is released, _but only_ if it was held down.

![Object events case 1](https://raw.githubusercontent.com/cblech/FactoryGame/master/wiki/pics/EventsPic1.png)
