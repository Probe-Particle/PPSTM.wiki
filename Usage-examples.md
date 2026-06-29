# On this page:

[4N-coronene](https://github.com/Probe-Particle/PPSTM/wiki/Examples#4n-coronene)
 - [system](https://github.com/Probe-Particle/PPSTM/wiki/Examples#theoretical-molecule)
     - [HOMO](https://github.com/Probe-Particle/PPSTM/wiki/Examples#lda-predicted-homo-for-this-molecule)
     - [LUMO](https://github.com/Probe-Particle/PPSTM/wiki/Examples#lda-predicted-lumo-for-this-molecule)
 - [outputs](https://github.com/Probe-Particle/PPSTM/wiki/Examples#example-outputs)
     - [HOMO scans](https://github.com/Probe-Particle/PPSTM/wiki/Examples#scans-at-the-energy-of-homo)
     - [LUMO scans](https://github.com/Probe-Particle/PPSTM/wiki/Examples#scans-at-the-energy-of-lumo)

[Si_7x7](https://github.com/Probe-Particle/PPSTM/wiki/Examples#si_7x7)
 - [7×7 model](https://github.com/Probe-Particle/PPSTM/wiki/Examples#si-111-77-model)
 - [parameters](https://github.com/Probe-Particle/PPSTM/wiki/Examples#parameters-for-stm-simulations)
 - [outputs](https://github.com/Probe-Particle/PPSTM/wiki/Examples#example-output)
    - [dIdV](https://github.com/Probe-Particle/PPSTM/wiki/Examples#didv)
    - [STM](https://github.com/Probe-Particle/PPSTM/wiki/Examples#standart-stm)
    - [flat STM](https://github.com/Probe-Particle/PPSTM/wiki/Examples#flat-stm)

[CuPc](https://github.com/Probe-Particle/PPSTM/wiki/Examples#cupc)
 - [CuPc model](https://github.com/Probe-Particle/PPSTM/wiki/Examples#cupc-model)
 - [parameters](https://github.com/Probe-Particle/PPSTM/wiki/Examples#parameters-for-didv-simulations)
 - [outputs](https://github.com/Probe-Particle/PPSTM/wiki/Examples#example-output)

[FePc_Au](https://github.com/Probe-Particle/PPSTM/wiki/Examples#fepc_au)
 - [FePc/Au(111) model](https://github.com/Probe-Particle/PPSTM/wiki/Examples#fepcau111)
 - [output](https://github.com/Probe-Particle/PPSTM/wiki/Examples#example-all_00_fermi_none_006png)

# 4N-coronene

## Theoretical molecule

Theoretical prediction for Coronene molecule modified with with four nitrogen atoms (here called as 4n-coronene). The files containing information about its geometry, how it was calculated and how the LCAO coefficients were taken are in the folder [_examples/4N-coronene_](). Her you can see the geometry of the molecule:

 ![](IMG/4n-coronene.png)

### LDA predicted HOMO for this molecule:

 ![](IMG/4n-corornene_homo.png)

### LDA predicted LUMO for this molecule:

 ![](IMG/4n-coronene_lumo.png)

## Example outputs

Example of scans over this molecule, with different probing orbitals and different scanning modes (AFM, STM, dI/dV ... ).

### Scans at the energy of HOMO:

 ![](IMG/homo_energy_far.png)
 ![](IMG/homo_energy_close.png)

### Scans at the energy of LUMO:

 ![](IMG/lumo_energy_far.png)
 ![](IMG/lumo_energy_close.png)

# Si_7x7

## Si (111) 7×7 model

Calculated with **FireballTG**,McWEDA-LDA functional. The slab has 6 Si layers + 1 hydrogen passivating layer. Only Γ k-point was used

## Parameters for STM simulations 

Simulations were proceed _s_,_p_ and _d_ valence electrons on the sample and _s_ orbital on the last atom of the rigid tip apex. All the showed images are constant height scans taken 5Â above the highest adatom of the sample.
Three types of simulations were performed - dI/dV simulation, standard STM (when the tunnelling barrier is changing in one to one correspondence with the applied sample bias) and flat STM (when the barrier was not changing with the applied bias).

## Output of the example

### dI/dV:

 ![](IMG/didv-7x7.png)

### Standart STM:

 ![](IMG/stm_7x7.png)

### Flat STM:

![](IMG/stm_flat_7x7.png)

# CuPc

## CuPc model

Calculated with **FHI-AIMS**, PBE+U functional. Cu 3d orbitals had: U = 7eV. `control.in` and `geometry.in` files for the **FHI-AIMS** run are in the directory. 

## Parameters for dI/dV simulations

Simulations were proceed _s_,_p_ and _d_ valence electrons on the sample and _s_ orbital on the last atom of the rigid tip apex. The showed image is a dI/dV scan constant height scans taken 1Â above the molecule.

## Output of the example

 ![](IMG/didv-cupc_spin-polerized_height_001a.png)

# FePc_Au

## FePc/Au(111)

Created with **FHI-AIMS** hybrid functional B3LYP XC-functional on 1 Au layer. This is an example, how the PP-IETS simulations can be done.

**!!! BEWARE: This is not exactly the same results as in [PRL 119, 166001 (2017)](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.119.166001), since there was used electrostatics for the PP-AFM precalculations and there was a CHANGE in the code, causing 4-times lower signal from Fe _dz2_ orbital, which suppress the bright Fe signal !!!**

## Example: `All_0.0_Fermi_none_0.06.png`

 ![](IMG/all_0.0_fermi_none_006.png?400)