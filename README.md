# mdlib
A platform independed motor drive library for fun, teaching, and experimentation. The goal is to create a completely platform independed library which can be easily integrated in to any embedded project which supports a standard C compiler.

Normally a hardware timer should be configured to generate interrupts at fixed intervals, and the ISR should perform all the computation of the control loop. Functions in the library expect the application to provide measurements such as the motor current from the ADC, and the application should pass on outputs from the library, such as PWM timer compare values to the hardware timer in question. It is the user applications job to configure all the hardware components.


## (planned) Features

* Pure fixed point implementation.
* Physical quantities scaled to per-unit values internally.
* Easy access to internal variables for experimentation with new features
* SPWM, SVPWM and square wave modulation.
* Support for induction motors, PMSM, and reluctance motors.
* FOC.
* DTC.
* Motor parameter identification.
* Rotor position and speed estimation.
* Hardware spesific examples running on STM32.


## Rationale

There are already many motor control libraries out there. Some of my favourite (libre, and open source) libraries/projects include:

https://github.com/simplefoc/Arduino-FOC/
https://github.com/vedderb/bldc

The way I see it these libraries are intended for end users and have a goal of being easy to get running in real applications. The main motivation for developing yet another motor control library is thus to have someting which requires somewhat more knowledge from the user, which is not ready to run in 5 minues, but which is flexible for adaption to whatever application or experiment one has in mind. Antoher important reason is that I personally have some experiments in mind.

## Per unit system and fixed point numbers

The per-unit system (as used in electrical engineering) scales the physical quantites of a system by defined base quantities. The base quantities could be selected arbitrarily, but normally they are selected based on the nominal values of the electrical system in question (e.g. the rated voltage, and current of motor). One advantage of this is that we can expect approximately the same resolution of our variables regardless of whether we are dealing with say a motor with rated current of 1A, or 1000A.
