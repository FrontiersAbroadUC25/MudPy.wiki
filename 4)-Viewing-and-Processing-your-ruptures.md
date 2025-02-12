Use ./scripts/make_rupture_csv_parallel.py to basically make a giant csv file containing the information about all of your ruptures.
It's a lot quicker in the long run to load this file than to constantly have to load each rupture individually.

./scripts/plot_mw_stats.py will create plots to show you how many ruptures that you have made.

./scripts/rupture2png.py will plot your ruptures as .png images (will require me to send provide you with an additional script from RSQSim) //
./scripts/rupture2vtk.py will convert your ruptures to a .vtk file (3D mesh file) or a geojson (which can be viewed in GIS software such as QGIS or ARC)