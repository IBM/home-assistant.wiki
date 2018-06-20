# Short Name

Connect your Home Automation system to Watson IoT Platform

# Short Description

Connect your Home Automation system using Home Assistant to the Watson IoT Platform.

# Offering Type

Cloud | Emerging Tech

# Introduction

People often have a variety of connected or smart different devices in their homes that don't always share common protocols or interfaces. The open souce home-assistant project enables users to have a single set of interface for those devices, and by pairing that with the Watson IoT Platform users can benefit from still using that single interface but have all the features the Watson platform provides.

# Author

By Matthew Treinish

# Code

* https://github.com/IBM/home-assistant
* https://github.com/home-assistant/home-assistant

# Demo

* link to demo video

# Video
,
* link to youtube video

# Overview

The pattern demonstrates how to take a running instance of Home Assistant and pair it with the Watson IoT platform. It will show the basic setup and configuration steps for interacting with Home Assistant, including adding a device. Then it will walk through the necessary steps for setting up an instance of the Watson IoT Platform on IBM cloud and preparing that instance to receive device metrics from Home Assistant. Finally it will demonstrate how to configure Home Assistant to send it's device data to the instance of the Watson IoT Platform.

When the reader has completed this Code Pattern, they will understand how to:

* Setup and Run Home Assistant
* Create an instance of the Watson IoT platform
* Add devices to the Watson IoT Platform
* Have Home Assistant report device metrics to the Watson IoT Platform

# Flow

![](doc/source/images/architecture.png)

1. Setting up a home-assistant instance
2. Adding Devices to your home-assistant instance
3. Create a Watson IoT Platform instance
4. Add a Device Type and Device for Home-Assistant to your Watson IoT Platform
   Instance
5. Configure Home-Assistant to report device metrics to your Watson IoT Platform
   instance

# Included components

* [Watson IoT Platform](https://www.ibm.com/internet-of-things/spotlight/watson-iot-platform):
  enables organizations to transform with IoT with
  built-in security, and cognitive and industry expertise
* [Home Assistant](https://www.home-assistant.io/): an open-source home
  automation platform running on Python 3. Track and control all devices at
  home and automate control. Perfect to run on a Raspberry Pi.

# Featured technologies

* [IoT](https://www.ibm.com/cloud-computing/bluemix/internet-of-things): The
  inter-networking of large volumes of physical devices, enabling them to
  collect and exchange data.
* [Python](https://www.python.org/): Python is a programming language that lets
  you work more quickly and integrate your systems more effectively.

# Blog

## Blog Title

## Blog Author

## Blog Content

# Links

* [Home Assistant Documentation](https://www.home-assistant.io/docs/)
* [Watson IoT Platform](https://www.ibm.com/internet-of-things/spotlight/watson-iot-platform)