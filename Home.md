Welcome to the sat_sim wiki!

1. Dynamics class is `satDynamics.py`. It has 6-DOF nonlinear equations in ECEF. Equations are detailed in documents folder called `equations of motion.pdf` You can create multiple satellite instances using this. 
2. Parameters are in `satParam.py`
3. The main simulation file to run that uses all class files is `satSim1.py`.
4. Relative equations of motion are in `satControl.py` . Example `rel_states=satControl()`.  **We are updating real equations of motion. Currently, they may be inaccurate. **



