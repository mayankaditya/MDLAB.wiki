One can obtain the phonon spectra using lattice dynamical theory based on harmonic approximation, where one assumes that the phonon vibrations are harmonic. However, phonon vibrations in real materials are anharmonic, and thus, investigating the true anharmonic behavior of phonons and their effects on thermal and transport properties from molecular dynamics is very useful. One can obtain the phonon spectra using atomic velocity obtained from molecular dynamics simulation. The partial phonon density of states of jth species (gj(E)) can be obtained from the Fourier transform of the velocity auto-correlation function as given below27:
g_j (E)=∫▒〖e^(iEt/ℏ) ⟨v_j (t)│v_j (0) ⟩ 〗 dt                                                                                  (3)

and the total density of states is sum over all the partial density of states
g(E)=∑_j▒〖g_j (E) 〗                                                                                                           (4)

where vj(t) is the instantaneous atomic velocity of element j at time t, and ⟨…⟩ indicates an ensemble average over atoms. 
The neutron-weighted PDOS gn(E) can be obtained as
g^((n)) (E)=∑_k▒〖〖σ_k/M_k   g〗_k (E) 〗.                                                                                                (5)

σk, and Mk, are the total neutron scattering cross-section, and mass of kth species.
![image](https://github.com/user-attachments/assets/5522a8cd-d8b0-4e8d-92e1-a91aa4d7540b)

Figure (a,d) The calculated partial and total phonon density of states using molecular dynamics trajectories in Na3PS4 14. (e) The neutron-weighted phonon density of states was obtained using the calculated partial density of states using equation (5). (f) The measured phonon density of states using neutron inelastic scattering experiments14.