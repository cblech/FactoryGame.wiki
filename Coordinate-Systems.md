There are several Coordinate Systems in the game. First up:
* `ScreenPixelCoor` The Screen Pixel Coordinate describes every pixel on the users Physical Screen, relative to the Game Window. It is a two vector of int.
* `MapPixelCoor` The Map Pixel Coordinate describes every "Pixel" on the Map. When the map is in its default position, `MapPixelCoor` and `ScreenPixelCoor` are the same. But as the map View moves, the `MapPixelCoor` also move. The `MapPixelCoor` is a two vector of float.
* `MapSpaceCoor` TODO
