## Table of Contents
1. [Installing Matrix Software](#Installing-Matrix-Software)
2. [Installing ODAS](#Installing-ODAS)
3. [Installing Recording System for CSE4223](#Installing-Recording-System-for-CSE4223)

<sup>All installation instructions are credited to IntRoLab and Matrix Lab. Reference: [Direction of Arrival for MATRIX Voice/Creator Using ODAS](https://www.hackster.io/matrix-labs/direction-of-arrival-for-matrix-voice-creator-using-odas-b7a15b) </sup>

---
All programs are running on `Raspbian GNU/Linux 9 (stretch)`.
### Installing Matrix Software

Add Repository & Key

```
curl https://apt.matrix.one/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.matrix.one/raspbian $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/matrixlabs.list
```
Update Packages & Install
```
sudo apt-get update
sudo apt-get upgrade
```
Install MATRIX Dependancies (one at a time)
```
sudo apt install matrixio-creator-init
sudo apt install libmatrixio-creator-hal
sudo apt install libmatrixio-creator-hal-dev
```
Reboot Your Device
```
sudo reboot
```
Install MATRIX Kernel Modules
```
sudo apt install matrixio-kernel-modules
```
Reboot Once More
```
sudo reboot
```
---
### Installing ODAS
Install Required Dependancies (one at a time)
```
sudo apt-get install g++ git cmake
sudo apt-get install libfftw3-dev
sudo apt-get install libconfig-dev
sudo apt-get install libasound2-dev
sudo apt install libjson-c-dev
```
Clone & Build Our ODAS Repository
```
cd ~/
git clone https://github.com/yihanhu97/odas.git
cd odas
git checkout CSE4223
mkdir build
cd build
cmake ..
make
```
This branch of ODAS recorded data from **all eight microphones** and writes them into raw files that can be decoded into eight channel recordings on Audacity. 

---
### Installing Recording System for CSE4223
Clone & Build Recording System Made Specifically for the Lab
```
cd ~/odas
git clone https://github.com/yihanhu97/CSE4223-ODAS.git
git checkout system-install
./build.py
```