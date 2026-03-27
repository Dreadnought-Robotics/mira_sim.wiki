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

Fork the repo first, then follow the steps below:
```bash
git clone --recurse-submodules https://github.com/<your-github-username>/mira_sim
cd mira_sim
git checkout -b setup
```

Then install dependencies and build:
```bash
sudo apt install ninja-build lld ros-jazzy-tf-transformations
make install-deps
docker build -t ardupilot-sitl .
```


Similar instructions as the [mira](https://github.com/davidnoronha1/mira) repository (the makefile infra is shared)

## Usage

Follow these steps to get the simulator running:

1. Launch the simulator
```bash
   make simulator-sauvc
```
   Alternatively, you can use `make simulator-tac` or `make simulator-tac-docking` depending on the task at hand.

2. Choose your control method:

   **Option A — Control using QGroundControl:**
   Launch QGroundControl and connect to `127.0.0.1:5760`

   **Option B — Test a controls script:**
   Open a new terminal, activate the virtual environment, and run:
```bash
   source ~/mira/.venv/bin/activate
   ros2 run mira2_control_master alt_master --ros-args -p pixhawk_address:=udp:127.0.0.1:14550
```

3. Launch the Ardupilot SITL
```bash
   make sitl
```
   > [!NOTE]
   > Always run `make sitl` after the `alt_master` command.
   > You need Docker and Docker Compose installed for this step.

4. The simulator also publishes several ROS topics which you can inspect with:
```bash
   ros2 topic list
```


