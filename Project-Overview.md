# Overview

The central goal of our project is to exemplify the integration of AI and computer vision technologies on an embedded system using Docker. To achieve this, we've selected the deepstream-nvdsanalytics-docker repository as our platform for showcasing practical implementations in a compact and cost-efficient manner.

# Project Goals
* Building a custom Linux Tegra image for the NVIDIA JETSON NANO Devkit
* Use a usb camera to capture video on the NVIDIA JETSON NANO
* Use the NVIDIA deepstream sdk for object recognition

# Project Motivation
The motivation of the project is to demonstrate the practical implementation of AI and computer vision technologies on an embedded system using Docker. This showcases how such technologies can be efficiently deployed in real-world scenarios, offering a compact and cost-effective solution.

# Block Diagram
<blockquote class="imgur-embed-pub" lang="en" data-id="a/lEmysu8"  ><a href="//imgur.com/a/lEmysu8"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

# Keywords
* DeepStream - DeepStream is a streaming analytics toolkit designed for constructing AI-powered applications. It ingests streaming data from various sources such as USB/CSI cameras, video files, or RTSP streams, and employs AI and computer vision techniques to extract insights from pixel data, enhancing environmental understanding.

* Docker - Docker is a software platform facilitating rapid building, testing, and deployment of applications. It operates by packaging software into standardized units called containers, containing all necessary components for running the software, including libraries, system tools, code, and runtime environments. Docker enables swift deployment and scaling of applications across diverse environments, ensuring consistent performance across deployments.

* Yocto - Yocto is an open-source project that enables the creation of custom Linux distributions for embedded systems. It provides a set of tools and templates for building lightweight and optimized operating systems tailored to specific hardware platforms. Developers can customize various components such as the Linux kernel, bootloader, libraries, and applications to meet project requirements. Yocto's flexibility and scalability make it a popular choice for developing embedded solutions in industries like automotive, industrial automation, and IoT.

# Target Build System
Yocto is the buildsystem of choice. The image is a custom NVIDIA TEGRA Linux distribution.

# Hardware Platform
* NVIDIA JETSON NANO 4GB Devkit
* USB Web camera
* USB Wifi Antenna

# Previously Discussed Content
Assignment 6 - Creating and using a custom yocto image
Assignment 7 - Setting up a driver on a custom yocto image

# Open Source Projects Used
* [deepstream-nvdsanalytics-docker](https://github.com/cu-ecen-aeld/deepstream-nvdsanalytics-docker) - Demonstrates the use of NVIDIA deepstream nvdsanalytics sample application, modified to build and run via docker.

* [Tegra-Demo-Distro](https://github.com/OE4T/tegra-demo-distro) - Reference to the image to flash into our Jetson-Nano Boards.

* [NVIDIA-DeepStream](https://github.com/NVIDIA-AI-IOT/deepstream_reference_apps) - Reference to the DeepStream SDK used as a base for our project

# New Content 
* New Linux Tegra yocto image
* Addition of DeepStream into the yocto image
* AI and Machine vision

# Source Code Organization
Yocto Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-shna6159

Application code will be hosted at https://github.com/cu-ecen-aeld/final-project-ErickSyndrome

# Group Overview
## Team project members:
* Erick Reyes - Embedded Firmware Engineer - erick.reyes@colorado.edu
* Shreeyash Nadella - Embedded Firmware Engineer - shreeyash.nadella@colorado.edu

# Schedule Page
TBD

# Final Project Video

# Future Work