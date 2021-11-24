<h2>Installing Dependencies on the Desktop for Isaac.</h2>
The script requests your administrator password at points to install certain dependencies. It installs three kinds of dependencies:

- Ubuntu packages from the official Ubuntu repositories via aptitude
- Python packages via pip, for example, TensorFlow and keras
- the build system Bazel, used by Isaac SDK.



1. Input the following commands in your terminal.

`cd ~/issac_sim_unity3d/engine/engine/build/scripts/`

`ls`

`./install_dependencies.sh`

![image](https://user-images.githubusercontent.com/589439/143157449-7a86072c-0dc4-4e49-a1b3-a62c3f88187c.png)

Wait.

![image](https://user-images.githubusercontent.com/589439/143157471-7b9bfc36-d505-4b77-8938-d9387e8280b1.png)

Completed installations.

![image](https://user-images.githubusercontent.com/589439/143157512-a862401e-38f8-4334-90eb-3f597c583a48.png)

(If you cannot find the script... Run these commands to find it)

`cd ~/issac_sim_unity3d`

`grep -ro 'install_dependencies.sh' ./`

![image](https://user-images.githubusercontent.com/589439/143157553-744bfd7e-5b14-4905-bc84-cf01a245d9ff.png)
