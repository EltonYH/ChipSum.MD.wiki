Welcome to the ChipSum.MD wiki!
ChipSum's toolkits serve computational chemistry applications in CDCS, including molecular dynamics simulation and the calculation of the physical and chemical properities. It contains many scripts to achieve a certain function during the post-processes of the molecular dynamics simulation by VASP and QE.

Usage: `python3 xxx.py`

MSDVASP.py: Calculate Mean Squared Displacement from VASP molecular dynamic simulation output file XDATCAR.

MSDQE.py: Calculate Mean Squared Displacement from QE molecular dynamic simulation output file .pos.

bondVASP.py: Calculate and analyze bond length from VASP molecular dynamic simulation output file XDATCAR.

FFT.py: Make FFT(Fast Fourier Transform) of atom position from MSDVASP.py and MSDQE.py output file .pos.

RDFVASP.py: Calculate RDF(Radial distribution function) of pair atoms from MSDVASP.py and MSDQE.py output file .pos.

plot_trajectory.py: Plot motion trajectory graphs of atoms from MSDVASP.py and MSDQE.py output file .pos.