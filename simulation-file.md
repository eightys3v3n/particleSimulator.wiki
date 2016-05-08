simulation.{c,h}pp contains the following functions. its a confusing file that contains calculation functions because i didn't want them in calculate.{c,h}pp.

* void [[simulateParticle|simulateParticle-function]]( std::string id ) calculates the velocity, acceleration, and direction [[particles|particlesStorage]][id] should have based on the gravity of all the other particles and its previous momentum.
* void [[calculate|calculate-function]]() calculates the future velocity, acceleration, and direction of every particle.