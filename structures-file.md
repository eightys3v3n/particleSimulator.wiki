structures.{c,h}pp contains the following functions. contains the structure/class definitions and functions for new data types. CircleShape is part of SFML.

* struct [[Coord|coord-structure]]{} an x and y.
* struct [[Direction|direction-structure]]{} an angle, x and y.
* struct [Displacement](../blob/master/structures.hpp#L20){} a distance and [[Direction|direction-structure]].
* struct [[Velocity|velocity-structure]]{} a speed and [[Direction|direction-structure]].
* struct [[ParticleState|particleState-structure]]{} a particles state at an unspecified time in the universe; which is [[Coord|coord-structure]], [[Direction|direction-structure]], velocity, acceleration, and force.
* struct [[Particle|particle-structure]]{} an entire particle which is composed of; mass, current and future [[ParticleState|particleState-structure]], sf::[[CircleShape|http://www.sfml-dev.org/documentation/2.3/classsf_1_1CircleShape.php]], and the boolean flags: remove, hold, and frozen.