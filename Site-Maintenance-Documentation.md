<https://www.openplantpathology.org/> is hosted with [Netlify](https://www.netlify.com/) and built using [Hugo](https://gohugo.io/) on [Travis-ci](https://travis-ci.org/).

## Local Builds for Checking

The website can be built locally using the following steps.

1. Check out the `devel` branch in Git. Strive to keep this branch ahead of or even with `master`. Make any changes here first, then merge with `master`.

2. Check the [DESCRIPTION](https://github.com/openplantpathology/OpenPlantPathology/blob/master/DESCRIPTION) file and make sure that all of the `DEPENDS` libraries are installed on your machine. Check the `REMOTES` field for any that aren't on CRAN, _e.g._ *klippy*.

3. Make sure the Google API key is present in your .Renviron file.

	1. `usethis::edit_r_environ()`

	2. GOOGLE_API_KEY=****************************

	3. Save .Renviron file

4. Knit the directory file locally so you have a .html file in /static/directory for the site to copy to /public when building.

4. Build the site using `blogdown::serve_site()`

## Travis Builds for Checking Changes on Devel

Travis-ci will build the site using the instructions in [.travis.yml](https://github.com/openplantpathology/OpenPlantPathology/blob/master/.travis.yml). It requires the [DESCRIPTION](https://github.com/openplantpathology/OpenPlantPathology/blob/master/DESCRIPTION) file to be up-to-date with libraries for any notes or changes in the directory for building the site.

### Checking new posts or changes using devel

1. Check out the `devel` branch from GitHub.

2. Make any changes needed.

3. Build locally to check, see above.

4. Commit changes to `devel` and push to GitHub.

5. Go to [Travis-ci](https://travis-ci.org/openplantpathology/OpenPlantPathology) and watch the build. If there are missing libraries or other errors, correct and try again.

6. When it is successful, Travis-ci will give you a link. Scroll to the bottom of the logs and click on the `>` to the left of `deploy.sh`. When that expands a preview link will be shown like this:
	> `Live Draft URL: https://5cf2717950bdac6b123abf33--openplantpathology.netlify.com`

	Copy and paste that to view the new changes on Netlify. For an example, visit this previous build, <https://travis-ci.org/openplantpathology/OpenPlantPathology/builds/540079458>.

7. When you are happy with the changes, merge with `master` and push changes.

## Travis Builds for Deploying the Site on Master

1. Check out `master` branch from Git.

2. Merge changes from `devel`, `git merge devel master`

3. Push to GitHub.

4. ????

5. Profit!