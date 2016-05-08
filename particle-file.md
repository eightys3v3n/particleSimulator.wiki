particle.{c,h}pp contains the following functions. its purpose is to manage all higher level alterations to particles.

* bool [[checkParticle|checkParticle-function]]( std::string id ) a temporary function to check if particles have any nan values.
* void [[[[setNetMovement|setNetMovementFunction]]|[[setNetMovement|setNetMovementFunction]]-function]]( std::string id ) calculates and sets the acceleration, velocity, and direction of [[particle|particleStorage]][id].
* void [[predictPosition|predictPosition-function]]( std::string id ) calculates the future position of [[particle|particleStorage]][id] according to the velocity and direction.
* bool [[checkPosition|checkPosition-function]]( std::string id ) return true if [[particle|particleStorage]][id] is off the screen.
* void [[resetParticle|resetParticle-function]]( std::string id ) randomly generates new values for velocity, acceleration, and direction for [[particle|particleStorage]][id]
* void [[reflect|reflect-function]]( std::string id ) was used to reflect [[particle|particleStorage]][id] back onto the screen if it was going to move off in the next [[time|universeTime]]. not used currently.
* std::string [[newParticle|newParticle-function]]() generates a new particle randomly on the screen.
* std::string [[newParticle|newParticle-function]](int x, int y) generates a new particle at (x,y).
* void [[holdParticle|holdParticle-function]]( std::string id ) sets the .frozen and .hold flag of [[particle|particleStorage]][id].
* void [[releaseParticle|releaseParticle-function]]( std::string id ) unsets the .frozen and .hold flag of [[particle|particleStorage]][id]
* void [[markDeleted|markDeleted-function]]( std::string id ) sets the .remove flag for [[particle|particleStorage]][id]
* void [[deleteParticles|deleteParticles-function]]() actually erases all particles with their .remove flag set.
* void [[resize|resize-function]](unsigned int newParticleCount) creates/deletes particles to achieve the newParticleCount.
* void [[scaleSpace|scaleSpace-function]](double relativeScale) zooms in/out of space by the relativeScale. relativeScale of 2.0 means zoom in so universe is 2x the size. Will delete particles.
* std::string [[generateID|generateID-function]]() generates a unique id for a potential new particle. will never return the same id as another particle.
* std::string [[generateNewID|generateNewID-function]]() generates an id for a potential new particle. Could be the same as another particle.