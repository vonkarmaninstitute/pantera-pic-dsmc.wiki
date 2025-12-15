This tutorial example consists of a 1D simulation of a micro-arc discharge sustained by thermionic emission, originally inspired by [Y. Zhong 2022](https://iopscience.iop.org/article/10.1088/1361-6463/ac4fd4), showcasing the usage of PIC method with MCC collisions and the inclusion of external circuit solver (ngspice)

Suppose a confined 1D region between two electrodes filled with argon gas at 1 bar pressure. The electrodes are connected to the external voltage source U0 through RC circuit. The RC elements of the circuit will serve as external ballast and will stabilize the micro-arc discharge.



| Boundary conditions| |
| --- | --- |
| $\mathrm{Kn}_\infty$ | 0.25 |
| $n_{\mathrm{g}}$ | 1.699e19 m<sup>-3</sup> |
| $`M_\infty`$ | 25 |
| $`U_\infty`$ | 6585 m/s |
| $`T_\infty`$ | 200 K |
| $`T_w`$ | 1500 K |

