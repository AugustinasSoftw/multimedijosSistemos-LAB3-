# mediaLab3 - Augmented Reality Application

## Overview
This repository contains my first Augmented Reality (AR) application built for Lab 3. The application utilizes AR.js and A-Frame to project a custom 3D model onto a physical marker using a device's webcam. 

## Chosen Path: Option A
For this lab, I chose **Option A**. 
Instead of a simple cube, I created a **custom complex 3D structure**. The model is an animated, rotating robot built using grouped 3D primitives (boxes, spheres, and cylinders). 

Features of the custom 3D model include:
* A colorful main body and head.
* Spheres mapped to create eyes and pupils.
* Rotated cylinders serving as arms and legs.
* A custom jetpack attached to the back of the robot.
* Continuous 360-degree rotation animation.

The application is programmed to recognize the standard default **'Hiro'** marker.

## Browser Testing Validation
As per the general requirements, this AR application has been successfully tested on the following browsers and devices:
* **Browser 1:** Google Chrome (Version 122.0) on Mobile/Desktop
* **Browser 2:** Safari (iOS 17) on Apple iPhone

## How to Run the Project

### Option 1: Live Demo (GitHub Pages)
The easiest way to view this project is through the live secure deployment:
1. Open this link on your smartphone: `https://AugustinasSoftw.github.io/multimedijosSistemos-LAB3-/src/` *(Update this path to your exact HTML file if needed)*
2. Accept the camera permissions.
3. Point your camera at a printed or digital **Hiro marker**.

### Option 2: Local SSL Server
To run this locally, you must bypass the browser's webcam security restrictions by running a secure HTTPS server:
1. Clone this repository and navigate to the `src` folder.
2. Generate a self-signed SSL certificate using OpenSSL:
   `openssl req -newkey rsa:2048 -new -nodes -x509 -days 365 -keyout key.pem -out cert.pem -subj "/C=US/ST=State/L=City/O=Organization/CN=localhost"`
3. Start a local Node.js server with the generated keys:
   `npx http-server -S -C cert.pem -K key.pem`
4. Access the provided `https://192.168...` IP address on your mobile device connected to the same network.
