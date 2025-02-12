Fakequakes is all run through a master script, in this case I'd recommend just using ./examples/fakequakes/3D/hikurangi_3D.fq.py

Set home to be the processing directory.
Project name can be anything really.
Run base name you should set to tell you the locking model that you are using.

There are loads of parameters - most you can ignore (you can change them if you want, but as we're not using those functions it'll do nothing...)
I'll explain the ones you need to have set up here.

init: The first time that you run this, set init to 1 - this will create the directory structure that you need. After that, keep it as 0.

Once you have run this, you shall have to add your data to the right folders (there will be more folders than this, but you don't need them)

>-project_name/ 
>>-data/ 
>>>-distances/  
>>>>unzip hk.fault.dists.zip here
>>>-model_info/ 
>>>>fault_name.fault  
>>>>mean_slip_name.slip 

>>-structure/ 
>>>velmod.mod 


load_distances: Make sure that is is 1 - I have provided you with the distance files. If this is set to 0, then it will try and recaluclate these, but it won't do a particularly good job

make_ruptures: Set this to 1

ncpus: This process can run in parallel - use the ncpus flag to decide how many jobs you want to run at once (don't set it too high or nothing will happen). HOwever, if mpiexec isn't installed, you're going to have to just set this to 1 and not run in parallel
model_name: velocity model that will be used to work out the rigidity of the crust, and therefore the magnitude of the earthquake (Mo = uAS).
fault_name: name of the file that contains the geometry of all of the fault patches

Nrealizations: You decide this. This is the number of ruptures that you are going to generate per magnitude bin.
target_Mw: These are the magnitude bins that you are going to produce. In this, np.arange(min_mw, max_mw, mw_bin_width)
max_slip: Keep as 100. Pretty self explanatory
max_slip_rule: Sets another upper limit on the maximum slip allowed. Keep as True

NZNSHM_scaling: Can set this to either True or False. If false, then the size of the rupture is constrained by length and width scaling laws. The NZNSHM, however, doesn't use these. Rather, it uses a area-scaling law. If set to true, then this will use the NZNSHM scaling law. This can take longer to run, and is quite an esoteric toggle so you don't have to use it if you don't want to.

mean_slip_name: This is the file that is going to contain your locking model. If you set to None, then it will just apply noise randomly
uniform_slip: Keep this as false, or you will just end up with uniform slip models

force_magnitude: can keep as True or False - doesn't matter too much. I keep it as true as it makes it easier to ensure I have the rupture magnitudes that I expect in my inversion dataset.

Nothing else should have to be changed - just run this script and it'll start creating your ruptures.