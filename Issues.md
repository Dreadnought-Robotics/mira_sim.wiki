> [!IMPORTANT]
> Often the simulator will crash for no reason, you can help diagnose this by building stonefish in debug mode, That is
> ```
> cmake -DCMAKE_BUILD_TYPE=Debug -B build
> cmake --build build
> cd build && sudo make install
> ```

This will compile the simulator with more logging so the issue can be more visibly seen.
Please file an issue in this repository for an issues related to the simulator!

## ShaderModel.glsl
If the window pops up, shows some red text then exits with no error message being printed, you'll have to rerun it a few times so you can read the red text, if it says there is some error loading shaders due to a missing function / program ShaderModel.glsl,

What you can do is edit the scenario files in `./src/dnt_simulator/scenarios/`, mainly you'll want to edit `SAUVC.scn`, `TACC.scn` & `TACC_DOCKING.scn`, In them you can edit the `<enviroment>` block -> uncomment the commented one and comment the uncommented one, This can help to resolve the issue

If you can encounter another issue and are able to diagnose it, please add it to the wiki or if you are stuck with it, please make an issue

## SITL
During the first use - you might need it to compile, so remove the `-N` flag from `docker-compose.yml`, and run `make sitl`, after the first run, you can add it again to prevent unneccessary rebuilding each time

## stonefish_ros2
Package is not found or not built, this is usually because of a mismatching stonefish version, make sure to use the latest master version of the stonefish repository or because the package has not been cloned, to clone it

```
git submodule update --init --recursive
```
will download the package, then you can try rebuilding

## tf_transformations
Import not found ->
This is seen when launching the simulator from ardusub_patch.py, This is caused when `ros-jazzy-tf-transformations` is not installed

## Docker missing / first time docker installation:
```
sudo apt install docker.io docker-buildx docker-compose
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

## Missing / bad textures or materials when loading simulator
This usually means the required assets havent been cloned with git lfs, You can do this by following the installation instructions on how to install git lfs then running `git lfs pull`

## Bad performance
You can slightly remedy this by reducing rendering quality in the simulator by modifying the launch files and setting rendering quality to `low` or `medium` (see [SAUVC launch file](https://github.com/Dreadnought-Robotics/mira_sim/blob/master/src/dnt_simulator/launch/sauvc.launch.py) for reference)