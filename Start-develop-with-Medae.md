# Getting Started with Medae Development

Until the engine's foundation is written, this page will be empty. Seriously: most of what should be here — building, the first WASM module, connecting to the server, working with the scene — we have almost nothing for, so wait for an update.

Once the foundation (networking, rendering, WASM API, ECS) settles down, proper guides will appear here:

- [ ] 📦 Requirements and dependencies
- [ ] 🔨 Building from source (Linux)
- [ ] 🧪 First client launch
- [ ] 🧩 Writing your first WASM module
- [ ] 🌐 Connecting to the server and working with networking
- [ ] 🎞️ Working with the scene and objects
- [ ] 📄 Loading assets (see [File formats](Medae-file-formats))

## For now — what already exists

Manual building already works. If you want to poke around right now (Arch Linux):

```bash
git clone https://github.com/theevgeny/Medae.git
cd Medae

yay -S entt
sudo pacman -S cmake git boost glfw openal glm spdlog zstd tomlplusplus

make build          # or
# make buildmt THREADS=N
```

**Requirements:**

- CMake **3.20+**
- A compiler with **C++20** support (GCC 11+, Clang 13+, MSVC 2019 v14.28+)

The full list of dependencies is in the [repository README](https://github.com/theevgeny/Medae#-dependencies).

## What's next?

While this page is being filled in, refer to the [Road Map](https://github.com/theevgeny/Medae#%EF%B8%8F-road-map) in the README — there you can see which engine layers are already ready and which are in progress.