## Configuration Setup

### Getting Started

To begin, make sure you have the latest version of the repository. You can do this by either downloading the repository or running a `git pull` if you have already cloned it. Then, navigate to the repository folder:

```bash
git clone git@github.com:mcpalumbo/fasttarget.git
cd fasttarget
```

### Conda Environment Setup and Docker Images

To set up the conda environment for this project, follow these steps:

1. **Create the conda environment:**
   ```bash
   conda env create -f requirements.yml
   ```

After successfully creating the environment, activate it:

2. **Activate the conda environment:**
   ```bash
   conda activate fasttarget
   ```

This project requires the use of Docker images to run specific bioinformatics tools. To download these images, execute the following command:

3. **Set up Docker images:**
   ```bash
   bash setup_docker.sh
   ```

**Note:** This pipeline is designed to run Docker commands without `sudo`.
To set up Docker so that `sudo` is not required, follow these steps:

1. **Create the Docker group** (if it doesn't already exist):

   ```bash
   sudo groupadd docker
   ```

2. **Add your user to the Docker group**:
   
   Replace `your-username` with your actual username:

   ```bash
   sudo usermod -aG docker your-username
   ```

3. **Log out and log back in** for the changes to take effect.

After completing these steps, you will be able to run Docker commands without needing to prepend `sudo`.