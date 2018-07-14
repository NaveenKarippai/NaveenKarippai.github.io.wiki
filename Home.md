Welcome to the NaveenKarippai.github.io wiki!

### Download files locally

 1. `git clone` the repo
 2. cd repo
 3. `git submodule init`
 4. `git submodule update`

### Local Dev Env

* Add `export SITEURL="http://localhost:8000"` on zshrc/bashrc file to set SITEURL for local dev server

### Pelican Docs

[getpelican](http://docs.getpelican.com/en/stable/)

### Start local server ([pelican-quickstart](http://docs.getpelican.com/en/stable/quickstart.html))

* Compile files - under root directory, run `pelican content`
* Preview site locally - 
    `cd ~/projects/yoursite/output`
    `python -m pelican.server`
    visit: http://localhost:8000/ on web browser

### CI server

[travis-ci](https://travis-ci.org/) is used to compile, check for errors and deploy the site. In case, a build fails, the site is not deployed and previous version continues to stay alive.

### Release 

git-branch named `develop` is used for source file changes. The travis server deploys the compiled site on git-branch named `master`. The master branch is protected (cannot force push) and site is hosted on it.


