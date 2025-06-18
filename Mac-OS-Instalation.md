# Introduction

This guide provides two different methods to set up and configure the project. You can choose between:

*  **Installation File:** A traditional setup method using installation files.

* **Docker Container:** A modern approach using Docker containers for isolation and ease of deployment.

Choose the method that best suits your environment and workflow.

# I. Ignition Setup

### 1. Installation File Usage

1. Visit the [Ignition download page](https://inductiveautomation.com/downloads/).

2. Select the appropriate version for your Mac OS

3. Download and run the installer: 

   1. Follow the on-screen instructions(till the installation location screen)

   1. Choose a location for Ignition installation or use the default path(**this location will be used in later steps** for folder navigation to download Ignition projects )

   1. Complete the on-screen instructions to finish the installation.

   1. As a result, Ignition Gateway will be installed.

   1. Any other ignition tools(designer, etc) are optional to download.

    The [official guide](https://inductiveuniversity.com/videos/installing-ignition-on-mac/8.1) provided by Inductive University.

### 2. Docker Container Usage
1. **Install Docker on your Mac OS machine**

    1. Visit [Docker’s official website](https://www.docker.com/products/docker-desktop/).

    1. Press the Download Docker Desktop button and select the appropriate version for your Mac OS and chipset version.
        * To find the chip or processor that your Mac uses, do the following:

            1. Click the Apple icon on the menu bar at the top-left corner of your screen, and then select About This Mac.

            1. The Chip/Processor information is displayed on the Overview tab in the **Chip** field.

        For more information about the Apple Chip/Processor, read the [Apple Support Article](https://support.apple.com/en-gb/HT211814).

    1. Download and run the installer. Follow the on-screen instructions to complete the installation.

2. **Pull the Ignition Docker Image**
    1. Open Terminal and run the command to download the Ignition image:
        > Image documentation link [Docker Hub](https://hub.docker.com/r/inductiveautomation/ignition)
        ```
        docker pull inductiveautomation/ignition:8.1.47
        ```

    1. Wait for the end of downloading the image and run this command to run the container:<br/> 
        ```
        docker run -d -p 9088:8088 --name ignition-test inductiveautomation/ignition:8.1.47
        ```
        Explanation of parameters:

        * `docker run`: Runs a new Docker container based on an image.

        * `-d` **(detached mode)**: Runs the container in the background, so it doesn't block your terminal.

        * `-p 9088:8088` **(port mapping)**: Maps port **8088** (inside the container) to port **9088** (on your host machine). This means you can access the Ignition web UI on `http://localhost:9088`.

        * `--name ignition-test`: Assigns the name `ignition-test` to your container. Makes it easier to manage (e.g., `docker stop ignition-test`).

        * `inductiveautomation/ignition:8.1.7`: Specifies the Docker image to use:

            * `inductiveautomation/ignition`: The official Ignition image.

            * `8.1.7`, `latest`, `nightly`: The version of Ignition.

        * Access the Ignition Web Interface Open a browser and go to: http://localhost:9088/

    1. As a result, Ignition Gateway will be installed. Any other ignition tools(designer, etc) are optional to download.

3. **Ignition Designer Installation(Optional)**

    1. Open Ignition Gateway Web GUI 

    1. Navigate to **Home**(Left-hand menu)

    1. Click on the **Download Designer Launcher** button

    1. Download Designer launcher for Mac OS

    1. Run the installer. Follow the on-screen instructions to complete the installation.

# II. Microsoft SQL Server Setup

### 1. Installation File Usage

Mac OS does not natively support Microsoft SQL Server, as SQL Server is primarily designed to run on Windows. You can run SQL Server on a Mac using a Docker Container.

### 1. Docker Container Usage

1. **Install Docker on your Mac OS machine**

    1. Visit [Docker’s official website](https://www.docker.com/products/docker-desktop/).

    1. Press the Download Docker Desktop button and select the appropriate version for your Mac OS and chipset version.

    1. Download and run the installer. Follow the on-screen instructions to complete the installation.

2. **Pull the Microsoft SQL Server Image**
    1. Open Terminal and run the command to download msql-server Image :
        > Image documentation link [Docker Hub](https://hub.docker.com/r/microsoft/mssql-server)
        ```
        docker pull mcr.microsoft.com/mssql/server:2019-CU14-ubuntu-20.04
        ```
    1. Wait for the end of downloading the image and run this command to start the container:
        ```
        docker run --name databaseSQL -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Strongpass1!1010" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2019-CU14-ubuntu-20.04
        ```
        Explanation of parameters:

        * `docker run`: Runs a new Docker container based on an image.

        * `--name databaseSQL` : Assigns the name `databaseSQL` to your container. Makes it easier to manage (e.g., `docker stop ignition-test`).

        * `-e "ACCEPT_EULA=Y"`:

            * `-e` sets an **environment variable** inside the container.

            * `"ACCEPT_EULA=Y"` means you accept Microsoft's End User License Agreement (EULA), which is required to run SQL Server.

        * `-e "MSSQL_SA_PASSWORD=yourStrong(!)Password"`

            * Sets the password for the `sa` (System Administrator) account in SQL Server.

            * **Requirements**:

                * Must be at least 8 characters long.

                * Must include **uppercase, lowercase, numbers, and symbols**.

        * `-p 1433:1433`

            * Maps **port 1433** from the container to **port 1433** on the host machine.

            * **1433** is the default port for Microsoft SQL Server.

        * `-d` **(Detached Mode)**

            * Runs the container in the **background**, so it doesn’t block your terminal.

        * `mcr.microsoft.com/mssql/server:2019-CU14-ubuntu-20.04`

            * **Image name**: `mcr.microsoft.com/mssql/server`

            * **Version**: `2019-CU14` (Cumulative Update 14 for SQL Server 2019)

            * **Base OS**: `ubuntu-20.04` (Ubuntu 20.04 is used as the underlying operating system)

# III. Project Setup
### 1. Local Ignition Projects installation

1. open Terminal in Ignition project folder **…\Inductive Automation\Ignition\data\projects** and clone repositorys from [GIt Repository](https://github.com/OpenHMSHub):
    ```
    git clone https://github.com/OpenHMSHub/(Repository Name).git
    ```

### 2. Docker Container Projects installation

1. Open a terminal and run the following command:
    ```
    docker exec -it (your ignition container name) /bin/bash 
    ```

1. Check if the container has git, if git is installed, skip to step 4
    ```
    git
    ```

1. Open a new terminal and run the following commands:
    ```
    docker exec -it --user root (your ignition container name) /bin/bash
    RUN apt-get update && apt-get install -y git
    ```
1. cd to the projects folder
    ```
    cd data/projects
    ```

1. Download projects repositories
    ```
    git clone https://github.com/OpenHMSHub/(Repository Name).git
    ```

1. Exit the container and restart it to apply changes:

    ```
    docker restart (your ignition container name)
    ```

# IV. Database Setup

### 1. SQL Server Connection

1. **Install SQL Server Management Tools**

    Ensure that SQL Server Management Studio (SSMS) or an equivalent tool(DBeaver, etc) is installed on the machine you are using to connect to the SQL Server instance.

1. **Verify SQL Server Configuration**

    * Open SQL Server Configuration Manager on the server.

    * Under "SQL Server Network Configuration," ensure TCP/IP is enabled.

    * Check the port number that SQL Server is listening on (default is 1433).

1. **Allow Remote Connections (Optional)**

    If connecting remotely, ensure that the SQL Server instance allows remote connections:

    * Open SQL Server Management Studio.

    * Right-click the server and select **Properties**.

    * Under **Connections**, check the box to allow remote connections.

1. **Verify Firewall Settings (Optional)**

    Make sure that the firewall on the SQL Server machine allows traffic on the SQL Server port (default 1433).

1. **Test the Connection**

    Use the SQL Server Management Studio or a script in your application to test the connection to the server. For example, run the following query to confirm the connection is successful:
    ```
    SELECT GETDATE();
    ```

### 2. Database Setup

1. Download DB backup scripts from [GIt Repository](https://github.com/OpenHMSHub/Gateway/tree/main/Database)(Discovery_Master_Data.sql, Discovery_Schema.sql)

1. Create a DB instance and apply backup scripts:

    1. **Local DB setup**:

        1. Create a new database instance in SQL Server.

        1. Run Discovery_Schema.sql to create the required tables and views.

        1. Then run Discovery_Master_Data.sql to import data into the database.

    1. **Docker DB setup**:

        1. Open Terminal and run to create a DataBase in your SQL server running as a container:
            ```
            docker exec -it databaseSQL /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P 'Strongpass1!1010' -Q "CREATE DATABASE DiscoveryQA_Updated(or your DB name)"
            ```
        1. Copy your downloaded Discovery_Schema.sql and Discovery_Master_Data.sql files into the container:
            ```
            docker cp "path to Discovery_Master_Data.sql" databaseSQL:/tmp/
            docker cp "path to Discovery_Schema.sql" databaseSQL:/tmp/
            ```
            Explanation of parameters:

            * `"path to Discovery_Schema.sql"`: This is the **absolute path** to the **Discovery_Schema.sql** file on your local machine. For example, it could be `"C:\Users\yourUser\Documents\Discovery_Schema.sql"` or `/home/user/Downloads/Discovery_Schema.sql`: depending on your operating system.

            * `databaseSQL`: This is the **name of the running Docker container** where the file will be copied.

            * `:/tmp/Discovery_Schema.sql`: This is the **destination path** where the file will be copied inside the container.

        1. Command to run copied files:
            ```
             docker exec -it databaseSQL /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P 'YourPassword123' -d DiscoveryQA_Updated -i /tmp/Discovery_Schema.sql
             docker exec -it databaseSQL /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P 'YourPassword123' -d DiscoveryQA_Updated -i /tmp/Discovery_Master_Data.sql
            ```
            Explanation of parameters:

            * `docker exec -it databaseSQL` → Runs a command inside the container with name “`databaseSQL`“.

            * `/opt/mssql-tools/bin/sqlcmd` → Calls the `sqlcmd` tool.

            * `-S localhost` → Connects to SQL Server.

            * `-U SA -P 'YourPassword123'` → Authenticates as the `SA` user.

            * `-d DiscoveryQA_Updated` → Runs the script on the `“DiscoveryQA_Updated"` database.

            * `-i /tmp/Discovery_Schema.sql` → Specifies the input SQL file.

        1. After execution, you can check if the tables were created:
            ```
            docker exec -it databaseSQL /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P 'YourPassword123' -d DiscoveryQA_Updated -Q "SELECT name FROM sys.tables" 
            ```
            If the script was successful, this command will list all created tables.

        1. Create a network(only if Ignition and DB are running on Docker containers)

            1. Check available networks using:
                ```
                docker network ls 
                ```
            1. If you don’t have a custom network, create one:
                ```
                docker network create my_network(network name) 
                ```
            1. Assume your **Ignition container** is named `ignition_container` and your **SQL Server container** is named `mssql_container`.<br/>
            Connect them to `my_network`:
                ```
                docker network connect my_network ignition_container 
                docker network connect my_network mssql_container 
                ```
            1. Check which containers are connected to the network:
                ```
                docker network inspect my_network 
                ```
                This will show a list of containers attached to `my_network`.

### 3. Database Connection Configuration in Ignition Gateway

1. Open Ignition Gateway web GUI and go to **Config(left-hand menu)** → **Databases** →  **Connections**

1. Create a new Database Connection(skip if you have one)

    1. Click on the Create **new Database Connection...** button

    1. Select the correct **JDBC Driver** for the type of database you wish to connect to and press the next button

    1. Fill out next form values, then press the Save Changes button:

        * **Name**: name of connection

        * **Description(optional)**: description of connection

        * **Connect URL**: `jdbc:sqlserver://host\instanceName[:port]`

            * **host**: The host name or IP address of the database server. If SQL Server runs in a container, use the container’s name instead.

            * **instanceName**: (optional) the instance to connect to on the host. If not specified, a connection to the default instance is made.

            * **port**: (optional) the port to connect to. The default is **1433**. If you are using the default, you can omit the port and the preceding ':'.

        * **Username**: name of user using **SA**

        * **Password**: password of the user, also retype the password in the password form below

        * **Extra Connection Properties**: additional properties that will be used in the connection string, on start `databaseName=(name of DB that was created before);` will be enough

    1. If everything was set up correctly **Status** of the connection will be **Valid**

# V. Email Profile Setup

1. Turn on two-factor authentication (2FA) in your email provider's settings and generate an app password for Ignition. [Google App Passwords](https://myaccount.google.com/apppasswords)

1. In the Ignition Gateway, navigate to Config → Networking → Email Settings

1. create new email profile(skip if have one)

    1. Click on the [Create new Email Profile..](http://localhost:9088/web/config/network.email). button

    1. Select **Classic SMTP** type and press the next button

    1. Fill out next form values, then press the Create New Email Profile button:

        * **Name**: Name of Email Profile

        * **Description(optional)**: Description of Email Profile

        * **Hostname**: Hostname of the SMTP server to send email through. put [smtp.gmail.com](http://smtp.gmail.com/)

        * **Port**: The port number where the SMTP service is running. put 465

        * **Use SSL/TLS port**: check

        * **Username**: email address from which **App Password** was created

        * **Password**: App Password that was generated in Google Service on step 1

# VI. Update Custom Themes

1. Clone or download the required `com.inductiveautomation.perspective` folder from the GitHub [repository](https://github.com/OpenHMSHub/Gateway/tree/main/Configuration)

2. Replace the files in the correct directory in Ignition:

    * Navigate to the Ignition installation directory. For example, on Mac OS, it’s usually:
    ```
    /usr/local/ignition
    ```

    * Inside the Ignition directory, navigate to:
    ```
    /usr/local/ignition/data/modules
    ```

    * Replace all files in `com.inductiveautomation.perspective` folder.

# VII. Configure User Roles

1. Clone or download the required `config.idb` file from the GitHub [repository](https://github.com/OpenHMSHub/Gateway/tree/main/Configuration)

2. Replace file in the correct directory in Ignition:

    * Navigate to the Ignition installation directory. For example, on Mac OS, it’s usually:
    ```
    /usr/local/ignition
    ```

    * Inside the Ignition directory, navigate to:
    ```
    /usr/local/ignition/data/db
    ```

    * Replace `config.idb` file.
