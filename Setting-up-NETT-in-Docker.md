# Welcome!
This purpose of this page is to provide step-by-step instructions on getting a local instance of NETT running on your machine. **This document is intended for NETT employees and is not complete-able by any other persons.** If you have somehow stumbled in here regardless, kindly leave. 

# Prerequisites
- (If on Windows) Install WSL2 Ubuntu. NETT can run on Windows through Docker Desktop, but it is _very slow_ (>30 sec page load times). Using Docker through WSL2 is incomparably faster. 
- Docker. If you are using Windows and have installed Docker desktop already, you may face some compatibility issues. [This article provides a great guide for Windows users getting started with Docker without Docker Desktop.](http://webcache.googleusercontent.com/search?q=cache:https://onlyutkarsh.medium.com/running-docker-in-wsl2-ubuntu-distro-without-docker-desktop-6ec495e8bb4d&strip=0&vwsrc=1&referer=medium-parser). Note that this is a webcache link, since the original article has since been paywalled. If this link becomes dead, please notify one of the Owners of this repository. 
- A NETT ssh configuration file. Throughout this guide, I will be using aliases like `nett-dev`, as defined by NETT's ssh config file. This is not only convenient, but also obfuscates IP addresses. If you are a NETT employee and do not have the appropriate ssh config file, contact a more senior member, or Zach Scott. 
- Sufficient command-line utility skills. All Docker operations will be handled through the command line. There are also some more involved bash commands used. If you are unfamiliar with the command line and how to use it safely, please get assistance. 

# A Quick Warning for WSL Users
I routinely run into issues with WSL's internal clock. It seems that leaving my computer unattended for even short amounts of time results in the WSL clock falling behind my actual computer's system time. This seems to cause some issues when it comes to actually running the NETT compose stack. If you are getting a 500 Internal Server Error, try shutting down WSL and restarting it. Specifically, open a separate terminal and type 
```
wsl --shutdown 
```
... and re-open WSL.

# Steps
1. Clone this repository. If you are using WSL, make sure you clone to the Linux filesystem, and not the Windows one. If you are a collaborator on the Servant-Heart GitHub organization, you may be able to do this as normal, without trouble.  

    ```bash
    git clone https://github.com/Servant-Heart/docker-nett.git
    ```

    If you are receiving authentication errors (403), you may need to create a fine-grained personal access token for this organization. It is currently configured to allow members to create these PATs without approval. If necessary, go to your setting, scroll to the bottom, and click "Developers". Then create a fine-grained personal access token, and **ensure that you change the _Resource Owner_ to the Servant-Heart organization.** Give this token the required permissions (more info available on GitHub docs) and enter it into the Git CLI if/when it asks for password. 

2. Copy the moodle code repository to the appropriate Docker Volume. Navigate into the `docker-nett` project that you just cloned, then to `moodle`, and finally to `code`.  

    ```bash
    cd docker-nett/moodle/code  
    ```

    Now we need to copy the Moodle code to this Docker Volume. Assuming that you have the NETT ssh configuration file, we can handle this with the following command. `/var/www/html/temp` is the webroot on the development instance, currently.  

    ```bash
    ssh nett-dev 'cd /var/www/html/temp && sudo zip -r - ./' > code.zip
    ```

    If you do not have permission to create `code.zip`, make yourself the owner of the appropriate directories with `chown`.  
    This transfer may take a minute or two. Once it finishes, we have to unzip it, which is pretty simple:  
    ```bash
    unzip code.zip  
    ```
    Afterwards, we should remove the leftover zip file to save space. 

    ```bash
    rm code.zip
    ```

    The configuration file for the Docker container must be somewhat different from the development site. We've included this file for convenience in the `moodle` directory, so now we should navigate to the parent of `.../docker-nett/moodle/code` and copy the `config.php` in there into the `code` directory.  
    ```bash
    cd ..  # back to docker-nett/moodle
    cp config.php code
    ```

3. Now, we need to copy over the `moodledata` directory to the appropriate Docker volume. Navigate to into the `docker-nett` project, then to `data`. If you're still in the `moodle` directory from the last step, all you have to do is: 

    ```bash
    cd data # into docker-nett/moodle/data 
    ``` 

    Similarly to the last step, we need to copy the files from the development instance (at `/var/www/html/moodledata`) using a command, then unzip the compressed directory. Once again, we'll remove the used zip file and return to the parent directory.
    ```bash
    ssh nett-dev 'cd /var/www/html/moodledata && sudo zip -r - ./' > data.zip  
    unzip data.zip  
    rm data.zip
    cd .. # back to docker-nett/moodle
    ```

4. The last thing we need to copy over from the development instance is the database. We can use `mysqldump` for this. We're going to put the SQL dump into the `code` repository for easy access. Once we start the containers, we'll have to restore the database. 
    ```bash
    ssh nett-dev 'mysqldump -u root -p moodle' > code/database.sql
    ```
    At this point, you'll be prompted to enter a password for the development site's database. If you're a NETT employee, there's a good chance you already know this password. Otherwise, ask a senior member or Zach Scott. 

5. Now, we're ready to start the containers. It shouldn't matter which repository you're in, as long as you're still in `docker-nett`. Run the following command. 
    ```bash
    docker compose up -d
    ```

    If this is you're first time setting this, it will probably take a minute to build the containers. Then, it will start the containers. You can check to see if they're running with `docker ps`. Note the `-d` flag in the initial command. This runs the containers in detached mode, so that you can still access your command line.  

6. Now that the containers are running, we need to restore the NETT database. In order to do this, we need to spawn a shell inside the `nett` container. Here's how we do that: 
    ```bash
    docker exec -it nett bash
    ```

    You will be greeted with a new command line as user `root`. If you `ls`, you'll see the familiar sight of the Moodle code we copied over in step 2. This is where we just put `database.sql` in step 4. So, we should be able to run the following command to load the database into the `mariadb` container. 
    ```bash
    mariadb -h mariadb -u root -proot_password moodle < database.sql
    ```

    While we're here, we can remove the database backup, since its a fairly hefty file.  
    ```bash
    rm database.sql
    ```

    Note that these passwords are not secure and not reflective of what is actually used on our production and development instances. They only exist on your local version of the site. Also note that this operation is only possible due to the existence of an automagically created Docker virtual network between the container for NETT (called nett) and the container for the database (nett_db). You can exit this shell and return to your normal command line just by entering the command:
    ```bash
    exit
    ```

7. With that handled, we are done. Quickly confirm that the containers are indeed running with `docker ps`, then open your favorite web browser and navigate to `localhost:8080`. With any luck, you should see the NETT landing page. 