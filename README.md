# SQL Injection Lab Setup Instructions

This document provides step-by-step instructions for setting up a vulnerable PHP/MySQL lab for testing SQL injection on a Windows machine.

## Prerequisites

-   Windows 10/11
-   [Docker Desktop](https://www.docker.com/products/docker-desktop)
-   The lab files provided in a zip archive

---

## Step 1: Install Docker Desktop on Windows

1. Visit the [Docker Desktop download page](https://www.docker.com/products/docker-desktop).
2. Click **Download for Windows**.

3. Once the download is complete, run the installer.

4. During the installation process:

    - **Select "Use WSL 2 instead of Hyper-V"** as this is the recommended backend for Windows.
    - Follow the on-screen instructions to complete the installation.

5. After installation, **restart your computer** if prompted.

6. Launch Docker Desktop and wait for it to start. You should see the Docker icon in your system tray (bottom right of your screen).

7. To verify that Docker is installed correctly:
    - Open **Command Prompt** or **PowerShell** and type:
        ```bash
        docker --version
        ```
    - You should see the Docker version information. If everything is correct, Docker is now ready to use.

---

## Step 2: Extract the Lab Files

1. Download the zip file containing the lab files provided by your instructor.
2. Right-click on the zip file and select **Extract All...**. Choose a location on your computer to extract the files.

3. After extracting, the directory structure should look like this:

```
/your-extracted-folder
│
├── docker-compose.yml
├── html
│   ├── db.php
│   └── index.php
├── php
│   └── Dockerfile
├── README.md
└── sql
    └── init.sql
```

---

## Step 3: Run the Lab with Docker Compose

1. Open **Command Prompt** or **PowerShell** and navigate to the directory where the lab files were extracted using the `cd` command. For example:

    ```bash
    cd path\to\your\extracted\folder
    ```

2. Run the following command to start the lab environment:

    ```bash
    docker-compose up --build
    ```

3. Docker will download the necessary images (PHP and MySQL) and start the containers. This may take a few minutes if this is the first time Docker has run.

4. Once the setup is complete, you should see something like:

    ```
    Creating mysql-db ... done
    Creating php-server ... done
    ```

5. Open your web browser and navigate to `http://localhost:8080`. This will load the SQL injection lab login page.

---

## Step 4: Test the SQL Injection Lab

You can now test SQL injection vulnerabilities on the login page.

### Login Credentials

-   **Username**: `admin`
-   **Password**: `admin`

### SQL Injection Example

To test SQL injection, you can enter the following credentials:

-   **Username**: `admin`
-   **Password**: `' OR '1'='1`

This should bypass the login validation and grant you access to the system, demonstrating a basic SQL injection attack.

---

## Step 5: Shutting Down the Lab

To stop and remove the running containers, press `CTRL + C` in the terminal where Docker is running. Then, to fully clean up the environment, run:

```bash
docker-compose down
```

---

## Troubleshooting

-   **Docker is not starting**: Make sure that Docker Desktop is running by checking the system tray for the Docker icon. If Docker Desktop does not start, try rebooting your computer.
-   **Port conflict on `8080`**: If `localhost:8080` doesn’t load the lab page, another service may be using that port. You can edit the `docker-compose.yml` file to change the port mapping (e.g., `8081:80`), then rerun the lab with the new port (e.g., `http://localhost:8081`).

---

## Additional Resources

-   Docker Desktop installation guide: [https://docs.docker.com/desktop/install/windows-install/](https://docs.docker.com/desktop/install/windows-install/)
-   Docker Compose documentation: [https://docs.docker.com/compose/](https://docs.docker.com/compose/)
