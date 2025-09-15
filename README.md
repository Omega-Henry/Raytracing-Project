# Raytracing Project (C++)

Small educational **CPU ray tracer** written in **C++**. Renders simple scenes (spheres/planes), basic materials, and outputs an image file.

> If you see a sample image in this repo (e.g., `eww.png`), it was rendered by this project.

---

## Features (current & minimal)
- Camera, rays, basic geometry (e.g., spheres/planes)
- Simple materials (Lambertian/diffuse, reflective metal)
- Recursive ray bounces (limited depth)
- Image output (PPM/PNG depending on your code)

> You can extend this with dielectric/glass, BVH, textures, etc., later.

---

## Tech Stack
- **C++17** (or newer)
- Optional: **CMake** or **Makefile** for builds
- Standard Library (`<thread>` etc.) if you add multithreading

---

## Build & Run

> Use **one** of the options below, depending on what’s in your repo.

### Option A — CMake (recommended if `CMakeLists.txt` exists)
```bash
# from repo root
mkdir build
cmake -S . -B build
cmake --build build --config Release
./build/raytracer   # Windows: .\build\Release\raytracer.exe
