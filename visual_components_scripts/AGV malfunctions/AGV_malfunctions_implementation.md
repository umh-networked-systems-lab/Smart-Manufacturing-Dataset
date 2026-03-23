# AGV Operation Malfunctions

This section describes the modelling of AGV malfunctions in the industrial plant. The scripts developed and incorporated into the AGV components in Visual Components are available in this folder: [`AGV malfunctions`](AGV%20malfunctions/).

An AGV malfunction may result from the failure of any of its components or subsystems, including the drive unit, AGV software control system, laser navigation system, safety systems, attachments, battery, brake system, and steering system [1]. The probability of a malfunction occurring within a given time interval Δt follows an exponential distribution, e<sup>−λΔt</sup>, where λ denotes the failure rate. The failure rate λ is equal to 1/MTBF, where MTBF is the mean time between failures. When a malfunction occurs, the AGV halts and remains unavailable until it is repaired. The repair time also follows an exponential distribution, e<sup>−λΔt</sup>, where MTTR is the mean time to repair. Table I summarizes the failure rates for the different AGV subsystems [1].

**Table I. AGV system failures.**

| AGV subsystem | Failure rate (failures/year) | MTBF (years) | MTTR (minutes) |
|---------------|------------------------------|--------------|----------------|
| AGV software control system | 6 | 0.167 | 30 |
| Attachments | 2 | 0.5 | 30 |
| Traction system (battery, brake, steering) | 1.7 | 0.588 | 60 |
| Drive unit | 1.5 | 0.667 | 40 |
| Laser navigation system | 0.875 | 1.143 | 60 |
| Safety system | 0.375 | 2.667 | 40 |

To implement malfunctions, a new script-type behaviour called `failuresScript` and a new property named `Broken` were added to the AGV component in Visual Components. The `failuresScript` models the occurrence of AGV failures according to exponential probability distributions based on the MTBF and MTTR values shown in Table I.

The probability distributions are initialized in the `OnStart()` method of the `failuresScript`. The occurrence of malfunctions is simulated in the `OnRun()` method, which determines the time of occurrence, the type of malfunction, and the corresponding repair time. When a malfunction occurs, the `Broken` property is set to `true`, the execution of the AGV tasks is interrupted, and the AGV remains paused until the repair is completed. Figure 1(a) illustrates the workflow of the `OnRun()` method, where *T<sub>sim</sub>* denotes the simulation time.

The AGV operation and movement are modelled in the `ResourceScript` behaviour. The `OnSimulationUpdate()` method updates the AGV state according to its assigned transport task and continuously checks the value of the `Broken` property. When this property is set to `true`, the AGV is immediately stopped. Figure 1(b) presents a diagram of the overall implementation of AGV malfunctions. Changes done in the `ResourceScript` behaviour are described in the `Changes in ResourceScript` file. 

Malfunctions in AGVs can be enabled or disabled using a new property defined in the AGV component called `FailureSimulationEnabled` ( 1 -> enabled, 0 -> disabled).

<p align="center">
  <img src="figures/FailureScript.png" width="200">
</p>

<p align="center">
  <em>(a) OnRun() method in the FailureScript.</em>
</p>

<p align="center">
  <img src="figures/ResourceScript.png" width="300">
</p>

<p align="center">
  <em>(b) OnSimualtionUpdate() method in the ResourceScript.</em>
</p>

<p align="center">
  <em>Figure 1. Implementation of AGV malfunctions.</em>
</p>


The `failuresScript` behaviour is available in the folder: [`AGV malfunctions`](AGV%20malfunctions/). Instructions on how to modify the `ResourceScript` behaviour are also provided in the same folder.

# References

[1] R. Yan, L. M. Jackson, and S. J. Dunnett, “Automated guided vehicle mission reliability modelling using a combined fault tree and Petri net approach,” *International Journal of Advanced Manufacturing Technology*, vol. 92, pp. 1825–1837, 2017.

