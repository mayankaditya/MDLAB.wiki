In MD simulations, the atomic positions of different species as a function of time are directly used to compute the MSD and account for the complete anharmonicity of the system. The MSD of jth species (<uj2(τ) > is at time τ is estimated as27:

〈u_j^2 (τ)〉  =1/(N_j  N_origin )   ∑_(j=1)^Nj▒∑_(i=1)^Norigin▒〈|r_j (τ+t_i )-r_j (t_i )|^2 〉                                                           (2)                                                               

here rj(τ) is the jth atom position at time τ, and Nj is the total number of atoms of element j in the simulation cell. Norigin is the number of time origins used for the calculation of MSD, and the symbol <  > represents the ensemble average.
![image](https://github.com/user-attachments/assets/4b69c157-e99b-4382-bfe8-b3d3a56fdb61)

Figure (a) The calculated Na MSD with different numbers of time origins in solid ionic conductor Na3PS414. With a larger number of origins, the MSD becomes smooth due to improved statistics. (b) The calculated Na-MSD is a function of temperature in Na3PS4, and (c) the estimated Na diffusion coefficient is calculated using Stokes Einstein relation1. 