A GameObject has multiple events.

* `click(sf::Event::MouseButtonEvent mouseEvent)` fires when a Mousebutton is getting released _shortly_ after it got pressed.
* `hoverStart(sf::Vector2i mousePosition)` fires when the Mouse starts hovering the GameObject.
* `hoverEnd(sf::Vector2i mousePosition)` fires when the Mouse ends hovering the GameObject.