## Installation of source code on the respective servers
Steps for deploying source code to a server with maven script.

+ VPN to GW server: 

  go.vpn.gwu.edu

+ connect to the GW server (ex.: GW test server)

  Open your terminal and type the following

  ssh <user_name>@glygen-vm-tst.biochemistry.gwu.edu
  ```
  ssh glagarwal@glygen-vm-tst.biochemistry.gwu.edu
  ```
  you'll be prompted for your username and password, enter them.

+ (if you are a new user do this step else skip to next).

  Clone the git repository:
  ```
  git clone https://github.com/GW-HIVE/glygen-frontend.git
  ```

+ Move to folder "\glygen-frontend"
  ```
  cd glygen-frontend
  ```
+ (do this step if you are deploying this branch for the first time else skip to next).

  ```
  git pull
  ```
  Or use 
  ```
  git pull origin ver_??
  ```
  you'll be prompted for your GitHub username and password, enter them.

+ Change to the GitHub branch you wish to update on the server.
  git checkout <branch_name>
  ```
  git checkout ver_1.0
  ```

+ Check whether it's switched to the desired branch
  ```
  git branch
  ```

  The current working branch will be displayed with a "*" before it.
  ```shell
    7fece56
    master
    ver1-simplifyed-search
  * ver_1.0
  ```

+ update this repository, pull the latest GitHub changes
  ```
  git pull origin ver_??
  ```
  you'll be prompted for your GitHub username and password, enter them.

+ Deploying code by running maven script
    + For Dev server:
      ```
      make -f MakeFile dev
      ```
    + For Test server:
      ```
      make -f MakeFile test
      ```
    + For Beta server:
      ```
      make -f MakeFile beta
      ```
    + For Production server:
      ```
      make -f MakeFile prod
      ```
  You'll receive a message, stating "Creating glygen-frontend-dev/glygen-frontend-test/glygen-frontend-beta/glygen-frontend ... done" and a list of deleted dangling images. If this is not the message, please contact your supervisor or Rene.

+ Exit the server
  ```
  exit
  ```

That's it, you are done.

## Installation phases
* **During Development phase:**
  Production and Beta have the code from the last version branch. Test has the code from the master.

* **During Test phase:**
  Production has the code from the last version branch. Test and Beta have the code from the master.

* **Release:**
  A new branch is created. Production and Beta get the code from the branch. Test remains master.