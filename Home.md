# Description
`Semi-ATE` is a tester-, instrument- and handler **AGNOSTIC** framework for **ATE** (<ins>**A**</ins>utomatic <ins>**T**</ins>est <ins>**E**</ins>quipment) **ASIC** (<ins>**A**</ins>pplication <ins>**S**</ins>pecific <ins>**I**</ins>ntegrated <ins>**C**</ins>ircuit) **testing** projects. This means that the system is **not** build around a specific instrument (let's consider an ATE tester for a moment as a super instrument😋), it rather focuses on 
organizing semiconductor ATE testing (hence the project name: `Semi-ATE`) in such a way that **all** use- (and special) corner cases have their well known place. This enables the users (read: TE's & PE's) to focus on the **REAL** work (respectively: writing tests & organizing the tests into test programs).  

The code for the individual tests is the **ONLY** code that needs writing, all the rest is `defining` and `configuring` by means of `wizards`! The moto behind this is "code is our enemy", meaning the less code you need to write, the faster you have results and the fewer bugs you end up with. The added benefit is that everything has his 'well known place' which in turn enables us to have beautifull auditing tools running over the project that generate power point presentations, excel books and pdf's 😈 

The `automotive` semiconductor `sensor` industry has arguably the toughest demands when it comes to use- and corner-cases. That's why `Semi-ATE` is set up to fully support this industry from the beginning. The intend is that there will be only a few use- and corner-cases not covered initially, and of course we will also give those a place in `Semi-ATE`!

`Semi-ATE` support the following 'electronic grades':

| Grade        | Standards           | Temp range |
| ------------- |:-------------:| -----:|
| [Consumer](https://en.wikipedia.org/wiki/Consumer_electronics)       | [CEA](https://ihsmarkit.com/products/cea-standards.html) | 0..70 °C |
| [Industrial](http://www.industrial101.com/electronics/)     |       | −40..85 °C|
| [Automotive](https://en.wikipedia.org/wiki/Automotive_electronics) | [AEC](http://www.aecouncil.com/AECDocuments.html)      | −40..150 °C |
| [Medical](https://en.wikipedia.org/wiki/Medical_device)| [IEC](https://www.tuvsud.com/en/industries/healthcare-and-medical-devices/medical-devices-and-ivd/medical-device-testing/physical-testing-of-medical-devices/iec-60601-1) | 0..85 °C|
| [Military](https://www.quora.com/What-is-the-difference-between-consumer-grade-transistors-and-military-grade-ones) | [MIL](https://en.wikipedia.org/wiki/United_States_Military_Standard)| -55..125 °C|

Notes: 
 1. The temperature ranges are case/manufacturer dependent and might change.
 2. Additional standards might apply based on use-case.

`Semi-ATE` implements:

1. A **set of libraries**
2. A plug-in system **to** the [Spyder](https://github.com/spyder-ide/spyder)-IDE **AND** also a plug-in system **for** the non-agnostic stuff (like: equipment, actuators, testers, instrumnets, ...).
3. The **T**est **E**xecution **S**oftware ([TES](https://github.com/Semi-ATE/Semi-ATE/wiki/Test-Exectution-Software-(TES)))
4. The **T**est **C**ell **C**ontroller ([TCC](https://github.com/Semi-ATE/Semi-ATE/wiki/Test-Cell-Controller-(TCC)))

# Set of libraries

The most notable libraries are:
 - [STDF](https://github.com/ate-org/ATE.org/blob/master/src/ATE/data/STDF/README.md): **S**tandard **T**est **D**ata **F**ormat
 - [SEDF](/src/ATE/data/SEDF/README.md): **S**tandard **E**prom **D**ata **F**ormat
 - [RegMap](/src/ATE/data/RegMap/README.md): **Reg**ister **Map**
 - [Measurements](/src/ATE/data/Measurements/README.md)
 - [Metis](/src/ATE/data/Metis/README.md): 🧙

# Plug-in system

<p align="left">
  <img src="https://github.com/ate-org/Semi-ATE/blob/master/ATE/doc/plugin-system.png" width="500">
</p>

Notes: 
- `Semi-ATE` adds the **ATE-test project** type to Spyder, with which one can organize ATE tests, test-programs, test-flows ... in a structured -and equipment agnostic- way.
- `Semi-ATE` adds the **ATE-plugin project** type to Spyder, with which one can start a new plugin to `Semi-ATE`, making a series of equipment/instruments/actuators/testers available for `Semi-ATE`.
- It is very well possible to make a `test program` without a physical instrument! (Think: Part Averaging Test - `PAT`)

# Test Execution Software 

# Test Cell Controller

In `non-sensor ASIC testing`, the situation is simple, you have a handler/prober from one side and a tester (aka: ATE) from the other side. Both pretend (from software perspective) to be 'master' anyway, they 'fight' a bit and sooner or later they communicate with each other. 

The ASIC in such case only need the `Temperature` actuator, and that one is usually build-in to the handler/prober.

For `sensor ASIC testing`, we need an `actuator` to 'actuate' our sensor. (eg: magnetic-field, light, acceleration, position, pressure, ...) We thus no longer have 2 partners in our Test-Cell that need to work together, but at least 3! For sure, commercial handlers/probers don't have the above mentioned `actuators` as an 'option', so one ends up controlling the extra `actuator` from the ATE (tester) ... this is very tempting, as measuring something and reacting to measurements is the 'bread-and-butter' of any good ATE ... the problem is however that this way one creates a 'non-portable system' which in turn gives birth to a whole series of other problems. The `Test Cell Controller` (aka: **TCC**) solves these problems in an elegant way. (see [here]() for a more detailed description) 









