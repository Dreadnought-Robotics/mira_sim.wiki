## Installation

[Showcase and basic installation instructions video](https://drive.google.com/file/d/1QIzgG1F5EJr21YtddQ0EiWmDpCc0zWec/view?usp=sharing)

### Git LFS
```
sudo apt install git-lfs
git lfs install
```
^^ do this before cloning the repository 

[Video Guide](https://drive.google.com/file/d/1QIzgG1F5EJr21YtddQ0EiWmDpCc0zWec/view?usp=sharing)

### Stonefish
```
sudo apt install libglm-dev libsdl2-dev libfreetype6-dev cmake build-essential
git clone https://github.com/patrykcieslak/stonefish
cd stonefish
cmake -DCMAKE_BUILD_TYPE=Debug -B build
cmake --build build
cd build && sudo make install
```

### Simulator & SITL
```
sudo apt install ninja-build lld ros-jazzy-tf-transformations
git clone --recurse-submodules https://github.com/davidnoronha1/mira_sim
cd mira_sim
make install-deps
docker build -t ardupilot-sitl .
```

Similar instructions as the [mira](https://github.com/davidnoronha1/mira) repository (the makefile infra is shared)

## Usage

1) Launch the simulator
```
make simulator-sauvc
```
Alternativley you can use `make simulator-tac` and `make simulator-tac-docking` depending on the task at hand


2) Launch the arudpilot SITL
```
make sitl
```

* You need Docker & Docker compose for this

3) Launch QGroundControl
& Connect to 127.0.0.1:5760

4) The simulator also publishes several ros topics which you can inspect with `ros2 topic list`
