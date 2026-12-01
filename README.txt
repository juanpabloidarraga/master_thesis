##### Lithium rich stars from an asteroseismic perspective #####

This repository stores the code, data and other files used during my Master's thesis at University of Bologna.

Author: Juan Pablo Castro Idarraga
Supervisors: Andrea Miglio and Alessio Mucciarelli
Abstract:
Lithium plays a crucial role in understanding the stellar evolution, galactic history, and primordial
nucleosynthesis providing a link between these different areas of astrophysics. However, multiple
production, destruction, and transport processes make lithium a difficult element to interpret across
stellar evolution. Although lithium is expected to be depleted as low-mass stars evolve, a few percent of
giant stars exhibit surface lithium abundances significantly higher than expected for their evolutionary
state. The origin of these Lithium-rich stars remains an open question with proposed explanations
ranging from internal lithium production to external enrichment. Internal production may require
mixing processes beyond those predicted by canonical stellar evolution models potentially providing
new insights in the physics of stellar interiors. In this project, we combine high- and medium-resolution
spectroscopic data from GALAH and LAMOST surveys with asteroseismic data from observations
from Kepler, K2, and TESS to investigate properties of Lithium-rich giants. We leverage the accurate
asteroseismic properties to constrain the stellar structure and evolutionary state in addition to
investigate how their lithium abundances relate to stellar mass, age, and metallicity.


Some idications to read this code. 

The code is divided in four main jupiter notebooks: 

Offset_galah_and_lamost: Here we study the offset between the lithium 
abundances of GALAH and LAMOST 

Final_catalog.ipynb: In this jupiter we study the population in the catalog, 
we apply some filters to the data. 

Isocrhone_analysis: In this jupiter we analyze the populations using PADOVA 
isochrones and we classify the stars in CHeB and RGB stars.

Study_abundances: In this jupiter, we study the abundances of lithium with 
respect to different parameters 

# Specifications about the code:

There are some reusable variables that I overwrite over and over usually with
the aim of plotting or related, for example: mask, plot_data.
