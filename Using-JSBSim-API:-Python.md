> The example code is based on the [snippet of README.md](https://github.com/JSBSim-Team/jsbsim?tab=readme-ov-file#using-the-c-api) from the GitHub [JSBSim-Team/jsbsim](https://github.com/JSBSim-Team/jsbsim) repository.

## 1. Pre-requisites

- You must have Python3 and Python3-Pip installed on your system.
- Then, you must have [JSBSim python package](https://pypi.org/project/JSBSim/) installe on your system.
  - You can install it by following command:

```bash
pip install JSBSim==1.2.0
```

## 2. Running the Script

- Create a new workspace and create run.py with follwing content:

```python
import jsbsim

fdm = jsbsim.FGFDMExec(None)  # Use JSBSim default aircraft data.
fdm.load_script('scripts/c1723.xml')
fdm.run_ic()

while fdm.run():
  # PRINT JSBSIM SIMULATION STEP NUMBER
  print(fdm.get_property_value("simulation/frame"))
  print(1/fdm.get_property_value("simulation/dt"))

  # SET K GAIN TO 0.1
  fdm.set_property_value("fcs/aileron-cmd-norm", 0.1)

  # PRINT JSBSIM SIMULATION VALUES
  print(fdm.get_property_value("simulation/sim-time-sec"))
  print(fdm.get_property_value("velocities/u-fps"), fdm.get_property_value("velocities/v-fps"), fdm.get_property_value("velocities/w-fps"))
  pass
```

- Copy following directories and files from the JSBSim to the directory where `run.exe` is located.
  - `aircraft`
  - `engine`
  - `scripts`
  - `systems`
- Then, run the test script as following:

```bash
python3 ./run.py
```

## 3. API Reference

- About the JSBSim API Reference, please refer to the following documentations:
  - [JSBSim C++ API documentation](https://jsbsim-team.github.io/jsbsim/)
  - [JSBSim Reference Manual (Page 152 - 155)](https://jsbsim.sourceforge.net/JSBSimReferenceManual.pdf#page=152)