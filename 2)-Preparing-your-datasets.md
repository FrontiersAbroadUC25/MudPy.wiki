Datasets that you will need are in the ./data folder

hk.fault contains the geometry of all of the fault patches. This is used directly by FakeQuakes.
prem.mod contains information on the density, p- and s-wave velocities of the crust according to the PREM 1D model. This is used directly by FakeQuakes.

To generate the mean_slip.slip file (this contains the slip deficit model that you will be using) you need to used the script `./scripts/vtk2mudpy.py`.

The 3 .vtk files each are triangular meshes containing a different coupling model for the Hikurangi.
The .npy file contains information on the patches used to make hk.fault.
`./scripts/vtk2mudpy.py` basically reads in the data from the .vtk files and interpolates it onto the patches that we're going to use to generate our ruptures. 

If you were to decide later that you wanted to try and make your own models and test those, then this is where you would do that (though you'd have to hack around with the code to come up with your own models).

