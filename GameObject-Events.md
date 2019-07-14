A GameObject has multiple events.

* `click(sf::Event::MouseButtonEvent mouseEvent)` fires when a Mouse button is getting released _shortly_ after it got pressed.
* `hoverStart(sf::Vector2i mousePosition)` fires when the Mouse starts hovering the GameObject.
* `hoverEnd(sf::Vector2i mousePosition)` fires when the Mouse ends hovering the GameObject.
* `clickStart(sf::Event::MouseButtonEvent mouseEvent)` fires when a Mouse button is pressed down.
* `clickEnd(sf::Event::MouseButtonEvent mouseEvent)` fires when a Mouse button is released.
* `holdStart(sf::Event::MouseButtonEvent mouseEvent)` fires when a Mouse button is hold down for a short amount of time.
* `holdEnd(sf::Event::MouseButtonEvent mouseEvent)` fires when a Mouse button is released, but only if it was held down.

![Object events case 1](https://raw.githubusercontent.com/cblech/FactoryGame/master/wiki/pics/EventsPic1.png)