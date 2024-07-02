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

[Fork](https://github.com/sourcethemes/academic-kickstart#fork-destination-box) the [Academic kickstart repository](https://github.com/sourcethemes/academic-kickstart) to create a new website.

Clone (download it to your computer) your fork to your computer with Git.

```
git clone https://github.com/delCampoLab/academic-kickstart.git academic-kickstart
```

### Initialize the theme

```
cd academic-kickstart
```

```
git submodule update --init --recursive
```

### Start Hugo Server

```
hugo server -D
```

Navigate to your new site at [http://localhost:1313/](http://localhost:1313/)

> ctrl + c to stop the server

### Deploying your site in GitHub

To create the delcampolab.github.io repository, click the “+” icon in the top right corner and then choose “New Repository”.

In your config.toml file, set baseurl = "https://delcampolab.github.io/", where delcampolab is your Github username. Stop Hugo if it’s running and delete the public directory if it exists (by typing rm -r public/).

Add your .github.io repository into a submodule in a folder named public

```
git submodule add -f -b master https://github.com/delCampoLab/delcampolab.github.io.git public
```

Add everything to your local git repository and push it up to your remote repository on GitHub:

```
git add .
```

```
git commit -m "Initial commit"
```

```
git push -u origin master
```

Whilst running the above commands you may be prompted for your Github username and password.

Next, regenerate your website’s HTML code by running Hugo and uploading the public submodule to GitHub:

```
hugo
```

```
cd public
```

```
git add .
```

```
git commit -m "Build website"
```

```
git push origin master
```

```
cd ..
```

Once Git has finished uploading your site to Github, you can open your new https://<USERNAME>.github.io website in your browser, substituting with your Github username.

### Using a custom domain

Find the configuration guidelines [here](https://help.github.com/en/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site)

After making all these changes you will need yo pull the repositories changes in public in your local folder

```
cd public
```

```
git pull
```

> To exit and save a file in [vim](https://www.vim.org) you need to type ":x" after modifying the file 

```
cd ..
```


### Import your publications using  [Admin Tool for Academic](https://github.com/sourcethemes/academic-admin)

Open your Terminal or Command Prompt app and install Academic’s admin tool:

```
pip3 install -U academic
```

Use the cd command to navigate to your website folder in the terminal:

```
cd delcampolab
```
```
academic import --bibtex my_publications.bib
```

> Your publication in BibTex format can be downloaded from Google Scholar.

## [Caching your GitHub credentials in Git](https://docs.github.com/en/get-started/getting-started-with-git/caching-your-github-credentials-in-git)

## Detached head

Detached head means you are no longer on a branch, you have checked out a single commit in the history (in this case the commit previous to HEAD, i.e. HEAD^).

If you want to keep your changes associated with the detached HEAD
Run ```git branch tmp``` - this will save your changes in a new branch called tmp.
Run ```git checkout master```
If you would like to incorporate the changes you made into master, run ```git merge tmp``` from the master branch. You should be on the master branch after running ```git checkout master```.
If you want to delete your changes associated with the detached HEAD
You only need to checkout the branch you were on, e.g.
```
git checkout master
```
Next time you have changed a file and want to restore it to the state it is in the index, don't delete the file first, just do
```
git checkout -- path/to/foo
```
This will restore the file foo to the state it is in the index.

## [rejected master -> master (non-fast-forward)](https://stackoverflow.com/questions/11696295/rejected-master-master-non-fast-forward)

```
cd public
```

```
git push -f origin master
```