This repository contains the following information, with crystal structures in VASP format. Structures at pressure are indicated 'HgNCN_{P}' where P is the pressure in GPa. 
- Relaxed crystal structures under pressure for HgNCN with PBESol + D3, PBESol + D3 + SOC, and R2SCAN.
- Relaxed crystal structures under pressure for Ag2NCN, PbNCN, Zr(NCN)2 and Hf(NCN)2
- Materials data (Chemical hardness, ionic radius, etc.)

A note on the materials data: We pulled all available structures from materials project, and used experimental structures when materials project structures were not available.
We ran single-point DFT calculations on all of these with PBESol and D3 to get Bader volume, cation charge, etc. 
To obtain other characteristic parameters (oxidation state, hardness...) we used the python database package Mendeleev. 
