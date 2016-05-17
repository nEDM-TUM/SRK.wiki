After tracking spin precession with commands such as `trackSpins` or `trackSpinsDeltaOmega`, a ROOT file will be created.  The ROOT files contains a single TTree, "hitTree" and.  Each element of a branch corresponds to an event.  The branches are as follows:  


* trackID = The track or event number (typically will start at 0 and increment)
Initial values
* time0 = Initial time for tracking in seconds(typically 0)
* pos0 = Initial position in meters of the tracks initial position
* vel0 = Initial velocity in meters per second for the track
* phi0 = Initial phi angle relative to Z direction in radians
* theta0 = Initial theta angle relative to XY plane in radians
Final Values
* time = Final time when tracking was halted in seconds
* pos = Final position in meters when tracking was halted
* vel = Final velocity in meters per second when tracking was halted
* phi = Final phi angle relative to Z direction in radians
* theta = Final phi angle relative to XY plane in radians

In addition the TTree's UserInfo contains a list of TString values which contain all commands used on the run.