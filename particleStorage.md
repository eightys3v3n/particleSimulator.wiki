>std::map< std::string, [[Particle|particle-structure]] > particles;
[source](../blob/master/main.hpp#L44)

the particles array contains all the particles in the simulation. particles are identified using a string of the length [idLength](../blob/master/main.hpp#L33) as defined in [[main.hpp|main-file]].
to loop through all the particles in the simulation, a range loop can be used.
```c++
// a single particle's mass with id "hello"
particles["hello"].mass

// range loop
for ( auto& particle : particles )
{
  // the particles id is now particle.first
  // and the actual particle is particle.second
}
```