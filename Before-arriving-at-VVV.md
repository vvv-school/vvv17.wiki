## Create your GitHub account
- If you're not a _GitHubber_ yet, please [**sign up for GitHub**](https://github.com/join) (it's free).
  We're going to use [**GitHub**](https://github.com) and [**GitHub Education**](https://education.github.com) extensively during the school for hosting code and material so as collaborate all together ✨  
- Thus, provide a **complete profile** 📝, detailing your:
   - _Name_
   - _Surname_
   - _Institution_
   - _Email_ (can be kept hidden)
   - _Picture_ (not mandatory, but we appreciate it 😉)
   - _Bio_ (again not mandatory, but appreciated)

**Make sure the email you provide is active**: GitHub will send you notifications 🔔.
All these info will help us find you on GitHub even if your _fancy username_ won't give enough hints 😄.

## Join our School
Once you have a GitHub account, ask us to **join the team** dropping an ✉️ to our [**mailing list**](mailto:vvv-admin@iit.it) or opening a :memo: at our [**Q&A system**](https://github.com/vvv-school/vvv17/issues/1) and providing us with your GitHub _username_.

## Get ready to introduce yourself
Please, **prepare one slide** to introduce yourself during the **Students presentations** on the evening of the first day. Then, **send us the pdf** via [✉️](mailto:vvv-admin@iit.it).

## Prepare your system

Please, **bring your own laptop** 💻 to the school. We will need some code for the _hands-on_ sessions, thus we ask you to prepare your machine (or install our VM) before you come to the school. We will use Linux OS, so if you have Windows or Mac, please use the VM we provide below. If you have a Linux machine, we provide instructions for installing all the software on your own. If this procedure fails (or you simply do not have enough time for it), feel free to use the VM.

* [**Install the code yourself**](#install-the-code-yourself) 
* [**Download our Virtual Machine (VM)**](#download-our-virtual-machine) 

### Install the code yourself
Refer to this [**quick guide**](https://github.com/vvv-school/vvv-school.github.io/blob/master/instructions/how-to-prepare-your-system.md).

### Download our Virtual Machine
We have made available an **Ubuntu 16.04** VM based on **VMWare**.

- Download and install [**VMWare Player**](http://www.vmware.com/products/player/playerpro-evaluation.html).
- Download our **VM** via _FTPS_ (you need a FTP client like [FileZilla](https://filezilla-project.org)):
  - URL: **ftp.iit.it**
  - Port: **990** (default for FTPS)
  - File: **/vvv/iCub_Ubuntu_16.04_x64.zip**
  - Username: **vvv2017**
  - Password: **vvv2017**
- When prompted to choose if the VM has been _moved_ or _copied_, select **copied**.
- Reserve at least **2048 MB** of memory for the VM. 
- VM's **credentials** are:
   - _login_: **icub**.
   - _password_: **icub**.
- Let's configure [**git**](https://git-scm.com) on your machine. If you have already performed the following steps, you can jump over:
```sh
$ git config --global user.name "[firstname lastname]"
$ git config --global user.email "[valid email]"
$ git config --global color.pager true
$ git config --global color.ui auto
$ git config --global push.default upstream
```
- Install NAO components for ROS:
```sh
$ sudo apt-get install ros-kinetic-nao-robot
$ sudo apt-get install ros-kinetic-nao-meshes
$ sudo apt-get install ros-kinetic-naoqi-dcm-driver
$ sudo apt-get install ros-kinetic-naoqi-bridge
```
- Activate the MATLAB installation.
You have to create a Mathwork account and require a trial license of Matlab/Simulink (visit this [**link**](https://it.mathworks.com/programs/trials/trial_request.html?prodcode=SL)).

Once you obtained your trial licence, you can launch the installer already downloaded in the VM:
```sh
sudo ~/Downloads/matlab_R2106b_glnxa64/install
```
and follow the instructions. More details can be found in our [**quick guide**](https://github.com/vvv-school/vvv-school.github.io/blob/master/instructions/how-to-prepare-your-system.md#matlabsimulink).
Open Matlab to check that the license has been correctly activated.

⚠️ Because of the need to activate Matlab on a person-basis, you have to finalize the installation of `codyco-superbuild` now. To do so, open the terminal, move to the `codyco-superbuild` build directory:
```sh
$ cd $ROBOT_CODE/codyco-superbuild/build
```
update the CMake configuration:
```sh
$ cmake . -DCODYCO_USES_MATLAB:BOOL=ON
```
and finally, compile the code:
```sh
$ make
```

## Test your installation
Set your namespace to prevent clash with other students when connected to the same network:
```sh
$ yarp namespace /your-github-username
```
Launch the yarp name server for the first time
```sh
$ yarpserver --write
```
Open up a new console and run the first check:
```sh
$ yarp check
```
expecting as final result the string: "***YARP seems okay!***".

Proceed with a more complete demo:
```sh
$ git clone https://github.com/vvv-school/tutorial_cartesian-interface.git
$ cd tutorial_cartesian-interface/smoke-test
$ ./test.sh
```
getting the outcome below :tada:

![animation](https://github.com/vvv-school/tutorial_cartesian-interface/blob/master/misc/output.gif)

## Problems?
Should you experience any problem, don't hesitate to contact us by posting to our ✉️ [**mailing list**](mailto:vvv17@icub.iit.it) or even better to our 👋 [**Q&A system**](https://github.com/vvv-school/vvv17/issues/1).

## Gear up
In view of attending the school, there might be still some time you want to exploit to gear up, especially if you feel you can improve your pace at the school by taking some refresher training. Don't worry though, we're going to cover most of the following points together (some are considered prerequisites, e.g. Linux, C++):

- [Ubuntu: A beginner's Guide](http://www.makeuseof.com/tag/ubuntu-an-absolute-beginners-guide).
- [Ubuntu: Master the command line](http://ryanstutorials.net/linuxtutorial/commandline.php).
- [Tutorial on C++](http://www.cplusplus.com/doc/tutorial).
- [Guidelines to maintain better code](https://bettercodehub.com).
- [Learning Git](http://learngitbranching.js.org).
- [Try Git](https://try.github.io/levels/1/challenges/1).
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf).
- [Interactive Git Cheat Sheet](http://ndpsoftware.com/git-cheatsheet.html).
- [The complete guide to Git](https://git-scm.com/doc).
- [Hello World in GitHub](https://guides.github.com/activities/hello-world).
- [CMake](https://cgold.readthedocs.io/en/latest/overview.html).
- [Yarp](http://www.yarp.it/tutorials.html).
- [iCub](http://wiki.icub.org/iCub/main/dox/html/icub_tutorials.html).

#### A.O.B.
- How to trim (survive) [GitHub notifications](https://help.github.com/articles/managing-notifications) 🔔. Disabling them all is not an option 😏 In short, you can subscribe/unsubscribe to conversations in multiple ways, the most relevant being [per **repository**](https://help.github.com/articles/unwatching-repositories) or [per **issue**](https://help.github.com/articles/unsubscribing-from-conversations).
- We have also an active community on [![iCub Research](http://ssl.gstatic.com/images/icons/gplus-32.png)](https://plus.google.com/u/0/communities/116897884020660435466?prsrc=3) you might want to subscribe to 😛.