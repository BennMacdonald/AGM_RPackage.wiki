# Todo

* Documentation for functions (via Roxygen2) [DONE, for main function.]
* Allow for passing in ODE system as function. [DONE]
* Add vignette to document package usage.
* Look into zero-mean issue for GP -- does it increase rejections?
* We can probably speed up some calculations of `t(X) %*% M %*% X` by using the `crossprod` and `tcrossprod` functions.
* Eventually, latent variables X will flatten out and noise will be large -- for now, suggest fixing the noise rather than inferring it, so need to remove option to infer it.
* Needs to be able to deal with unmeasured variables to be truly useful; implement as latent GP? [DONE]
* Depends statement in DESCRIPTION should really be Imports, but this requires specification of which functions to import in NAMESPACE. [DONE]
* Need to add some simple unit tests to make sure the code still works after making changes. [DONE, but only added a very simple test so far]
* The code is using global variables (<<-), which is bad practice, needs refactoring. [DONE]
* On linux, it should be possible to add simple parallel computation for the chains at each step using `mclapply`.
* Define and run tests to make sure missing variable model is working properly.
* [Longer term] More efficient inference in addition to MCMC would be good. Options could include variational approximation or HMC. Could perhaps tie in with existing auto-diff framework, e.g. STAN or Tensor/GPflow (though the latter would require re-coding in Python).
* Function `agm` should probably return some results, in addition to writing them to disk.
