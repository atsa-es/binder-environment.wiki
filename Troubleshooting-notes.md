Though [Jupytext docs](https://jupytext.readthedocs.io/en/latest/) got me started, there was still a full day of suffering to get this to work.

Key Point: **Once you get your image built from the environment repo, do not touch that repo even just the Readme.md. Otherwise Binder will rebuild the whole image and that takes many tries (when it fails inexplicably) and even when all is good it takes 30-40min.** It is pushes that seem to trigger the rebuild, so working on issues or the wiki is ok.

* I didn't understand how `requirements.txt` worked re using the Microsoft R time machine and that the date you used would set the date for all the packages that are downloaded from the archive.
* I thought that I couldn't install R 4.0. That's not true. The hanging was from the atsalibrary packages not R 4.0.
* Some of the atsalibrary packages (e.g. devtools) would not install. That made the image building hand.
* The {repr} package was working with R 4.0 for printing help in Jupyter Notebooks. I needed a patch from mid-November. I tried `remotes::install_github()` but it was trying to update the package dependencies (default behavior). That caused the image building to fail wo saying why. `remotes::install_github(.., updates="never")` fixed that.
* I think maybe my connection keeps going down (unstable internet) and that caused the image building to sometimes not load.
* There is no documentation on how to set the JupyterLab defaults so that double-clicking an Rmd opens it as a Jupyter Notebook. I found an example in another repo but didn't see that I also had to add some code to `postBuild`.
* Spent a lot of time trying the rocker R images to speed things up, but I want more customization and Binder advises against using Docker images. Anyhow by using a separate repo for the environment and using `nbgitpuller` I can make my environment once and use it for lots of content repos.
* It took me awhile to find the link to make the right URL for `nbgitpuller`. I was trying manually and couldn't figure out how to get it to start in JupyterLab and not Jupyter Notebooks (classic).