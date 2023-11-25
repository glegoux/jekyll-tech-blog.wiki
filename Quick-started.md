Compatible with all operating systems: Linux, macOS, WSL and Windows hosts.

* For Linux, macOS, and WSL hosts:

Required: 
- `bash`: https://www.gnu.org/software/bash/ (often installed by default)
- `make`: https://www.gnu.org/software/make/ (often installed by default)
- `rvm`: https://rvm.io/ (if you don't want to use rvm, see Windows host section)
- `ruby`: https://www.ruby-lang.org/ install it with `rvm` with the version provided in the `.ruby-version` file of the project
- `bundle`: https://bundler.io/ 

Run in your bash terminal:

~~~
git clone git@github.com:glegoux/jekyll-tech-blog.git
cd ./jekyll-blog
source bootstrap.sh
make install
make run-dev
~~~

* For Windows host:

Required:
- `ruby`: https://www.ruby-lang.org/ install it with the version provided in the `.ruby-version` file of the project
- `bundle`: https://bundler.io/ 

Run in your PowerShell terminal:

~~~
git clone git@github.com:glegoux/jekyll-tech-blog.git
cd ./jekyll-blog
bundle update
JEKYLL_ENV=development bundle exec jekyll serve --host localhost --port 4000 --config "src/_core/_config.yml,src/_config.yml,src/_config_dev.yml" --incremental --drafts --unpublished --livereload
~~~