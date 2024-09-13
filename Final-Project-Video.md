# Overview
This page provide's an overview of vilmursss contribution to the AESD Final Project

## Video Outline
See: https://github.com/cu-ecen-aeld/final-project-vilmursss/blob/main/final_project.mp4

## The video demonstrates:
- How Yocto build allows user to connect to raspberry using SSH: https://github.com/vilmursss/yocto-raspi3-project
- How to set LEDs on/off/blink through the user space script
- How Kernel device driver writes to correct registers so that GPIOs are set to outputs, thus LEds can be controlled, see: https://github.com/vilmursss/led-control-device-driver

## Lessons Learned
The most important topics I learned from this project were:
- How to create Linux device drivers / do Kernel programming in general
- Building custom images using Buildroot & Yocto
- More C programming