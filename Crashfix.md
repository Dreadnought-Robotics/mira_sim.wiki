Often the simulator will crash for no reason, you can help diagnose this by building stonefish in debug mode, That is
```
cmake -DCMAKE_BUILD_TYPE=Debug -B build
cmake --build build
cd build && sudo make install
```

This will compile the simulator with more logging so the issue can be more visibly seen.

## ShaderModel.glsl
If the window pops up, shows some red text then exits with no error message being printed, you'll have to rerun it a few times so you can read the red text, if it says there is some error loading shaders due to a missing function / program ShaderModel.glsl,

What you can do is edit the scenario files in `./src/dnt_simulator/scenarios/`, mainly you'll want to edit `SAUVC.scn`, `TACC.scn` & `TACC_DOCKING.scn`, In them you can edit the `<enviroment>` block -> uncomment the commented one and comment the uncommented one, This can help to resolve the issue

If you can encounter another issue and are able to diagnose it, please add it to the wiki or if you are stuck with it, please make an issue