### Install [Hugo](https://gohugo.io/) using homebrew

If you are on macOS and using Homebrew, you can install Hugo with the following one-liner:

```
brew install hugo
```

In order to upgrade Hugo to the latest version you can users

```
brew upgrade hugo
```

Verify your install

```
hugo version
```

### Add the [Academic](https://sourcethemes.com/academic/) theme

Fork the [Academic kickstart repository](https://github.com/sourcethemes/academic-kickstart) to create a new website.

Clone your fork to your computer with Git.
```
git clone https://github.com/delCampoLab/academic-kickstart.git delcampolab
```
### Initialize the theme
```
cd delcampolab
```
```
git submodule update --init --recursive
```

### Start Hugo Server
```
hugo server -D
```
Navigate to your new site at [http://localhost:1313/](http://localhost:1313/)


--- STOP ----

# Not sure whats what we have here below

rm
cd delcampolab
git submodule update --init --recursive

git submodule add -f -b master https://github.com/delcampolab/delcampolab.github.io.git public

git add .
git commit -m "Initial commit"
git push -u origin master

hugo
cd public
git add .
git commit -m "Build website"
git push origin master
cd ..
