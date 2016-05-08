particle.{c,h}pp contains the following functions. its purpose is to manage all higher level alterations to particles.

* bool [[checkParticle|checkParticleFunction]]( std::string id ) a temporary function to check if particles have any nan values.
* void [[[[setNetMovement|setNetMovementFunction]]|[[setNetMovement|setNetMovementFunction]]Function]]( std::string id ) calculates and sets the acceleration, velocity, and direction of [[particle|particleStorage]][id].
* void [[predictPosition|predictPositionFunction]]( std::string id ) calculates the future position of [[particle|particleStorage]][id] according to the velocity and direction.
* bool [[checkPosition|checkPositionFunction]]( std::string id ) return true if [[particle|particleStorage]][id] is off the screen.
* void [[resetParticle|resetParticleFunction]]( std::string id ) randomly generates new values for velocity, acceleration, and direction for [[particle|particleStorage]][id]
* void [[reflect|reflectFunction]]( std::string id ) was used to reflect [[particle|particleStorage]][id] back onto the screen if it was going to move off in the next [[time|universeTime]]. not used currently.
* std::string [[newParticle|newParticleFunction]]() generates a new particle randomly on the screen.
* std::string [[newParticle|newParticleFunction]](int x, int y) generates a new particle at (x,y).
* void [[holdParticle|holdParticleFunction]]( std::string id ) sets the .freeze and .hold flag of [[particle|particleStorage]][id].
* void [[releaseParticle|releaseParticleFunction]]( std::string id ) unsets the .freeze and .hold flag of [[particle|particleStorage]][id]
* void [[markDeleted|markDeletedFunction]]( std::string id ) sets the .remove flag for [[particle|particleStorage]][id]
* void [[deleteParticles|deleteParticlesFunction]]() actually erases all particles with their .remove flag set.
* void [[resize|resizeFunction]](unsigned int newParticleCount) creates/deletes particles to achieve the newParticleCount.
* void [[scaleSpace|scaleSpaceFunction]](double relativeScale) zooms in/out of space by the relativeScale. relativeScale of 2.0 means zoom in so universe is 2x the size. Will delete particles.
* std::string [[generateID|generateIDFunction]]() generates a unique id for a potential new particle. will never return the same id as another particle.
* std::string [[generateNewID|generateNewIDFunction]]() generates an id for a potential new particle. Could be the same as another particle.