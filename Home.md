Welcome to the PeakSeeker wiki!

5/30/15 Update:
- Added an option to allow you to restrict to one width when fitting to the peak range.
- This is represented by the ForceWidth option, which can be true or false, and the ForcedWidth.
- Added the MultiEnvelopes option which allows peaks to belong to multiple envelopes.
- Added the underlying peaks shown in the deconvoluted mass peak display

3/19/15 Update:
- Fixed error in setting “NeedCrossing” to 0
- Added automatic output display saving option. See the "SAVING DISPLAYED OUTPUT" section of the OPTIONS.txt
- Added command line option to read in OPTIONS file name. The filename can be passed as the first command line argument. If no argument is passed, the program will read in the hardcoded options file name.
- Moved JustPeaks, AttemptLim, MaxSimulations, and RepeatSearch higher up in the OPTIONS file, adjusted comments.
- Added exception handling to validate initial parameters.
- Found the solution to the BigDisplay problem. If the BigDisplay option doesn't work, users need to change the default backend parameter of matplotlib by doing the following:
  -  Get your matplotlibrc file path by adding the line "print matplotlib.matplotlib_fname()" after the line "import matplotlib" in any Python program.
  -  Open the matplotlibrc file.
  -  Find the line that says "backend : MacOSX" and change it to "backend : Qt4Agg"