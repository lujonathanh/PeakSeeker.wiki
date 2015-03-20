Welcome to the PeakSeeker wiki!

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