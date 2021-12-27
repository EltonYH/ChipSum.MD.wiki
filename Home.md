Welcome to the ChipSum.MD wiki!
ChipSum's toolkits serve computational chemistry applications in CDCS, including molecular dynamics simulation and the calculation of the physical and chemical properities. It contains many scripts to achieve a certain function during the post-processes of the molecular dynamics simulation by VASP and QE.

Usage: `python3 xxx.py`

**_MSDVASP.py_**: Calculate Mean Squared Displacement from VASP molecular dynamic simulation output file XDATCAR.

**_MSDQE.py_**: Calculate Mean Squared Displacement from QE molecular dynamic simulation output file .pos.

**_bondVASP.py_**: Calculate and analyze bond length from VASP molecular dynamic simulation output file XDATCAR.

**_FFT.py_**: Make FFT(Fast Fourier Transform) of atom position from MSDVASP.py and MSDQE.py output file .pos.

**_RDFVASP.py_**: Calculate RDF(Radial distribution function) of pair atoms from MSDVASP.py and MSDQE.py output file .pos.

**_plot_trajectory.py_**: Plot motion trajectory graphs of atoms from MSDVASP.py and MSDQE.py output file .pos.

![avatar](D:\My_Documents\Melts\Basalt\md5\pyplot\Figures\Ca_3.jpg)