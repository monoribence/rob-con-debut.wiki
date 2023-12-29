# Disclaimer

This wiki page is set to provide further information regarding project installation and setup as well as briefly describing the used software. It is strictly not within the scope of this wiki page to give an in-depth explanation regarding the utilized framework and concepts as profound tutorials do exists and are available.

# Installation
This section contains information regarding the installation of the dependencies required to work on the project. These steps should be compatible with the following setup:
- **Hardware**: PC with CUDA-compatible NVIDIA GPU*
- **OS**: Any Ubuntu version. Preferably Ubuntu 22.04 (LTS) or 20.04 (LTS).
- **IDE**: Visual Studio Code
### CUDA install
CUDA is not necessarily utilized within the current state of the project, however it might prove useful later on and is recommended to install.

First verify if you have a working instance of CUDA already installed on your system:
```bash
nvcc --version
```
```bash
nvidia-smi
```
If a reasonable output is given to these commands, then you already have an access to CUDA as well as the NVIDIA driver and you should ignore the rest of the steps in this section.

To install CUDA follow the installation guide accessible here and preferably *choose dev(local) option*: https://developer.nvidia.com/cuda-downloads 

(For a detailed installation guide refer to: https://docs.nvidia.com/cuda/cuda-installation-guide-linux/)

Finish up the installation by running the following command *with the correct CUDA* version:
```bash
echo "export PATH=/usr/local/cuda-12.0/bin\${PATH:+:\${PATH}}" >> ~/.bashrc
```
Restart your computer and verify the installation by running the first two commands within this section.

### Docker install
You should refrain from installing Docker Desktop as it might not work with your preferred IDE (VS Code). It is advised to uninstall it before further continuing.

A detailed installation is available here: https://docs.docker.com/engine/install/ubuntu/

It is important to do the post-installation steps to resolve issues when trying to run without root permissions. These can be found at the bottom of the page:

```sh
sudo groupadd docker
```

```bash
sudo usermod -aG docker $USER
```
To finish updating the user groups log out and log in again, then verify the installation by running the `hello-world` image from docker:
```bash
sudo docker run hello-world
```
### NVIDIA container-toolkit install
In order to have a better access to GPU within the container it is recommended to install NVIDIA container-toolkit.

The installation steps can be followed from the following link: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker

### Visual Studio Code and necessary extensions
As stated above the preferred Integrated Development Environment (IDE) is Visual Studio Code, which can be downloaded from either the Ubuntu Software store, or by following the installation steps on the official webpage: https://code.visualstudio.com/

After successfully installing and opening VSCode open the Extensions page and install the **Docker** and **Dev Container** extensions.

*It is also recommended to install globally (not within isolated containers) other useful extensions which might assist in coding and development. I personally have C/C++, C/C++ Extension Pack, Jupyter, Python, Pylance extensions installed among several others.* 

### Blender and necessary extensions
The project utilizes Blender 4.0 as a tool to generate synthetic data for image recognition. Blender can be downloaded from the Ubuntu Software Store, or at the following link: https://www.blender.org/download/.

The installation of the Blendit project template is also needed. This will allow for the version tracking of the blender project. The Blendit template can be installed by following the steps in the official GitHub repository: https://github.com/imaginelenses/blendit.

When first starting a project it is recommended you set the rendering to the GPU. First go to edit/preferences/system, and select CUDA rendering; than go to the render tab and change the render engine from EEVEE to Cycles; last change the device from CPU to GPU Compute.

* It is also recommended that you install the Node Wrangler add-on in Blender. This can be done by clicking edit/preferences/Add-ons/Node_Wrangler. This will prove useful in simplifying the process of assigning textures to geometry.

# Useful links
In this section I have collected some useful resources that could explain the used software and framework in sufficient depth.

* Docker:
  * Brief introduction: https://youtu.be/Gjnup-PuquQ?si=RBOaCTC_s2jDuhb-
  * Beginner tutorial on docker containerization: https://youtu.be/gAkwW2tuIqE?si=9faguH6by_vtMIxF
  * Extended ROS setup in docker: https://youtu.be/qWuudNxFGOQ?si=5WYFqceR8rxoQpEl (The Windows part is not relevant within this project)
* ROS:
  * ROS1 Wiki: http://wiki.ros.org (Main source for ROS development)
  * ROS1 Getting started: http://wiki.ros.org/ROS/StartGuide
  * ROS2 Wiki: https://docs.ros.org/en/foxy/Tutorials.html
  * rosserial_arduino library documentation: http://wiki.ros.org/rosserial_arduino
* Technical information and miscellaneous tutorials:
  * Working principle of a servo motor: https://www.youtube.com/watch?v=1WnGv-DPexc

