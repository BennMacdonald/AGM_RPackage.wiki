# Todo

* Documentation for functions (via Roxygen2)
* Allow for passing in ODE system as function. [DONE]
* Look into zero-mean issue for GP -- does it increase rejections?
* Eventually, latent variables X will flatten out and noise will be large -- for now, suggest fixing the noise rather than inferring it, so need to remove option to infer it.
* Needs to be able to deal with unmeasured variables to be truly useful; implement as latent GP?
* Depends statement in DESCRIPTION should really be Imports, but this requires specification of which functions to import in NAMESPACE.
* Need to add some simple unit tests to make sure the code still works after making changes.
* The code is using global variables (<<-), which is bad practice, needs refactoring.
* On linux, it should be possible to add simple parallel computation for the chains at each step using `mclapply`.
* Define and run tests to make sure missing variable model is working properly.

