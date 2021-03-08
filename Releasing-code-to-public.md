# Releasing the code to GitHub public repository
[![public repo](https://img.shields.io/badge/repo-public-brightgreen.svg)](https://github.com/glygener/glygen-frontend)
[![private repo](https://img.shields.io/badge/repo-private-yellowgreen.svg)](https://github.com/GW-HIVE/glygen-frontend/tree/master/Front-End)
## Public GitHub repository credentials
* URL - https://github.com/glygener
* Username - glygener
* Email - myglygen@gmail.com
* Password (Jan 2020) - **glygenu01** (zero 1) all in small case

## Moving the code to the public repository
* Checkout the branch: On the `GW-HIVE/glygen-frontend` (private) repository switch to the branch you wish to release.
  ```bash
  # if using terminal then use the below command
  git checkout ver_1.1
  ```
* Open new terminal in the `glygener/glygen-frontend/` directory and pull changes:
  ```bash
  git pull
  ```
* copy the 'src' folder in the `glygen-frontend/Front-End/` to `glygener/glygen-frontend/`.

* commit the changes as "added ver x.x" to this `glygener` public repository.
  ```bash
  git add .
  git commit -m "added ver_1.1"
  git push
  git status
  ```

## To set repository-specific username/email configuration
* From the command line, change into the repository directory.
* Set your username:
  ```bash
  git config user.name "glygener"
  ```
* Set your email address:
  ```bash
  git config user.email "myglygen@gmail.com"
  ```
* Verify your configuration by displaying your configuration file:
  ```bash
  cat .git/config
  ```

## Updating release notes
* Just copy the release notes in `https://github.com/glygener/glygen-frontend/wiki/Release-notes` from our private repository wiki to that of the [public repository](https://github.com/glygener/glygen-frontend/wiki/Release-notes).
* Also create and/or update the version wiki page. (for ex.: `https://github.com/glygener/glygen-frontend/wiki/Version-1.1`)

## Release tag creation
* Make sure to do this at the last step.
* Under `https://github.com/GW-HIVE/glygen-frontend/releases`, click on "Draft a new release".
* Select the appropriate target branch for tag creation.
* Keep the same name for the tag version and release the title. (for ex.: `v1.1.1`)
* Similarly create release tag in the public repository `https://github.com/glygener/glygen-frontend/releases`.

{Note: **important** - do not keep tag name same as the branch name}

## Release notes updates
The release notes updates for related version have to be done in these places:

https://github.com/glygener/glygen-frontend/wiki/Release-notes

https://github.com/glygener/glygen-frontend/wiki/Version-1.8

https://github.com/GW-HIVE/glygen-frontend/wiki/Release-notes

https://github.com/GW-HIVE/glygen-frontend/wiki/Version-1.8

https://github.com/GW-HIVE/glygen-frontend/wiki/Version-1.8-milestones

https://wiki.glygen.org/index.php/Portal_release_notes

https://wiki.glygen.org/index.php/Portal_release_notes/1.8


