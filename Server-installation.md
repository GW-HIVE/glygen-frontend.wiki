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
  git pull
  ```
  you'll be prompted for your GitHub username and password, enter them.

+ Now move to folder "\Front-End"
  ```
  cd Front-End
  ```

+ Deploying code by running maven script
  + If you are on ver_1.0 branch then simply run the below command
    ```
    mvn compile
    ```
  + Otherwise run the following command
    + For Test server:
      ```
      mvn -Ptest compile
      ```
    + For Beta server:
      ```
      mvn -Pbeta compile
      ```
    + For Production server:
      ```
      mvn -Pprod compile
      ```
  You'll receive a long message, with last part stating "BUILD SUCCESS". If this is not the message, please contact your supervisor or Rene.

+ Exit the server
  ```
  exit
  ```

That's it, you are done.