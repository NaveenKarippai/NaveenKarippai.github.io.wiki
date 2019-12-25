Welcome to the NaveenKarippai.github.io wiki!

### Local Dev Env

 1. `git clone` the repo
 2. cd repo
 3. `git submodule init`
 4. `git submodule update`

### Pelican Docs

[getpelican](http://docs.getpelican.com/en/stable/)

### Theme Docs

[minimalx-article-format](https://fabianbloggt.de/minimalx-article-format.html)

### Start local server ([pelican-quickstart](http://docs.getpelican.com/en/stable/quickstart.html))

* Compile files - under the root directory, run `pelican content`
* Preview site locally - 
    `cd ~/projects/yoursite/output`
    `python -m pelican.server`
    visit: http://localhost:8000/ on web browser

## Start the local server with make (recompile changes)

1. make regenerate 
2. make serve
* use tmux 

### CI/CD server

[travis-ci](https://travis-ci.org/) is used to compile, check for errors and deploy the site. In case, a build fails, the site is not deployed and previous version continues to stay alive.

### Release 

git-branch named `develop` is used for source file changes. The travis server deploys the compiled site on git-branch named `master`. The master branch is protected (cannot force push) and site is hosted on it.


