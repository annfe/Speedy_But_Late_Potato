# Speedy_But_Late_Potato
Code associated with the transcriptomic analysis of diet expression under varying photoperiod in three potato species with differences in circadian clock period and domestication levels

# Associated Citations:
https://www.biorxiv.org/content/10.64898/2026.11.20.767954v1

# List of Jupyter Notebooks and their purpose:
* 3Spec_PhotoperiodViolin_SpecificModPlot_ClockCorrPlot.ipynb
  * Produces Figures 2b, S3b, S6a, S8, S9
* CDF_DEG_plotter.ipynb
  * Produces Figure 7b 
* Clock_Phase_Plotter.ipynb
  * Produces Figure 2a and S3a
* EE_location_Mods136.ipynb
  * Produces S19
* Generate_2spec_PCA_modules.ipynb
  * Generates the co-expression modules based on the high-impact PCA genes
  * Produces figures 1c and 1d
* Grouped_Motif_Logomaker.ipynb
  * Makes the sequence logos found in table S9
* JTK_Analysis_Mapman.ipynb
  * Performs the comparative analysis of JTK results and performs mapman analysis on them.
  * Produces Figures 3a-c, S2, and S6b-d,
* Luciferase_Plotter.ipynb
  * Produces Figures 7c-d
* Mapman_Filter_and_Bubble.ipynb
  * Produces Figure 3d
* Module_Lag_Correlation.ipynb
  * Calculates the average lag correlation between species for genes in modules
  * Produces the data used in Figure 3e and to color code Figure S7 labels
* Module_Mapman-SyntVersion.ipynb
  * Performs the  mapman analysis on the module gene list generated in Generate_2spec_PCA_modules.ipynb
* Module_TF_Network.ipynb
  * Generates the TF network presented in Figure 6
* ModuleMotifs_FisherExact_LocLim.ipynb
  * Identifies which motifs are enriched in the promoters of which modules.
* Most_Enriched_Motif.ipynb
  * Produces Figure 8  
* Motif_Reformatter.ipynb
  * Converts the .meme file produced by PlantTFDB (https://planttfdb.gao-lab.org) to the .motif file required by HOMER (http://homer.ucsd.edu/homer/)
* Motif_Similarity_Calculator.ipynb
  * Determines the sequence correlation between two HOMER-formatted .motif files
* Phenotype_Plotter.ipynb
  * Produces Figures 4, 5a, S10, S11, S12, and S13   
* Selected_Trace_Plotter.ipynb
  * Produces Figures 5b-j, S4, S5, S14, S15, S16, and S17
* ShD_LgD_Mapman_Module_Plot.ipynb
  * Produces Figure S7
* Syntelog Expression Figure.ipynb
  * Produces Figure S1

Note: some post-processing of figures was performed in Inkscape (https://inkscape.org) including alteration of accent colors, changes in opacity, arranging of panels, and addition or changing of labels.  No changes were made that would alter the meaning of the figures.

All scripts are for use with Python 3.9.18
