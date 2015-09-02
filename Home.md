### What is pySAXS ###
[[See Examples]]

We develop a series of modules entirely written in Python language grouped under the name pySAXS (Python for SAXS), allowing to process the different operations for the SAXS data treatment. pySAXS is open source and based on Numpy and SciPy libraries.

Initially designed for the three homemade LIONS SAXS experiments (USAXS[1], SAXS[2], WAXS), the package is completely independent from experimental details. 

pySAXS contains libraries with basic functions for manipulating  data (merge, subtract, add,…), setting in absolute scale, processing a deconvolution. Uncertainties are carefully propagated at each step of data manipulation. pySAXS also offer the possibility to easily add user defined modules for computing form and structure factors. Researchers write their own models by simply describing the different parameters and the source code. pySAXS already contain numerous rigorous tested and optimized modules for classical shapes and interactions. Fundamental theorems are also available like Guinier, Porod and invariant computation. 

We also added some plugins for using external libraries like xraylib (3) (absorption calculation
 for compounds at different energies) and pyFAI(4) (a fast radial averaging of 2D detectors images).
A graphic user interface (Figure 1) is proposed for manipulating the data and plot them simultaneously with different type of scales (lin-lin, log-log, or even i.qn scale) and a publication-ready display. A generic dialog box is shown when the user want to fit data with a given model. It allows to modify the parameters and proposes the fitting functions.
New functionalities offer to process the complete SAXS data treatment on-line.

References:

[1] Lambard, J.; Lesieur, P.; Zemb, T. Journal De Physique I 1992, 2, 1191–1213.
[2] Zemb, T.; Taché, O.; Ne, F.; Spalla, O. J. of Applied Crystallography 2003, 36, 800–805.
[3] Schoonjans, T.; Brunetti, A.; Golosio, B.; Sanchez del Rio, M.; Solé, V. A.; Ferrero, C.; Vincze, L. Spectrochimica Acta Part B: Atomic Spectroscopy 2011, 66, 776–784.
[4] Kieffer, J.; Wright, J. P. Powder Diffraction 2013, 28, S339–S350.

### How to install ? ###
You can download the source code on github, or simply tape :

pip install pySAXS