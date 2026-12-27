# 🌍 WorldForge

WorldForge is a browser-based 3D world generator built using JavaScript and Three.js . It Creates random landscapes featuring mountains, valleys, lakes, forests and snowy peaks.

I strated this project to explore procedural generation and learn how mathematical algorithms can be used to create interactive 3D environments.

## 🎬 Project Preview

![WorldForge Demo](https://github.com/parthcodex-ux/WorldForge/raw/main/src/assets/DEMO.gif)

## ✨ Features

- **Procedural Terrain:** Generates unique landscapes using Simplex Noise.
- **World Seeds:** Recreate the same landscape using a seed.
- **Terrain Colors:** Automatically applies grass, sand, rock and snow based on elevation.
- **Water Bodies:** Generates lakes in lower areas of the terrain.
- **Procedural Forests:** Adds up to 500 trees using instanced meshes.
- **Environment:** Includes sky, fog, sunlight, shadows and atmospheric lighting.
- **Camera Controls:** Rotate, zoom and pan around the world.
- **World Editor:** Adjust mountain height, sunlight, wireframe mode and world seed.

## 🛠️ Built With

- HTML, CSS & Java Script
- Three.js
- Simplex Noise
- Alea
- Vite
- Git & GitHub

## ⚙️ How It Works

The project uses a subdivided 3D plane and multiple layers of Simplex Noise to generate different terrain heights. Based on elevations,it adds terrain colors, water and vegetation to create a natural-lookking environment.

Instanced meshes are used to render trees efficiently and maintain performance.

## 🚧 Current Status

The core terrain generation and interactive 3D environment are implemented. I'm currently debugging and testing the world regeneration controls and improving the overall experience.

## 🎯 About

WorldForge is being developed for Hack Club's PHANTOM program. It's also a hands-on learning project where i'm exploring Three.js, procedural generation, 3D graphics and problem-solving with the help of AI-assisted coding and debugging.

## Developer: PARTH SINGHAL
