Compatible for all operating system on your workstation.

* For Linux, macOS, and WSL hosts:

Required: 
- bash: https://www.gnu.org/software/bash/ (often installed by default)
- make: https://www.gnu.org/software/make/ (often installed by default)
- rvm: https://rvm.io/ (if you don't want use rvm, see Windows host installation)

Run in your bash terminal:

~~~
git clone git@github.com:glegoux/jekyll-blog.git
cd ./jekyll-blog
source bootsrap.sh
make install
make run-dev
~~~

* For Windows host:

Required:
- ruby: https://www.ruby-lang.org/ (see [.ruby-version](https://github.com/glegoux/glegoux.github.io/blob/master/.ruby-version))
- bundle: https://bundler.io/ 

Run in your PowerShell terminal:

~~~
git clone git@github.com:glegoux/jekyll-blog.git
cd ./jekyll-blog
bundle update
JEKYLL_ENV=development bundle exec jekyll serve --host localhost --port 4000 --config "src/_core/_config.yml,src/_config.yml,src/_config_dev.yml" --incremental --drafts --unpublished --livereload
~~~