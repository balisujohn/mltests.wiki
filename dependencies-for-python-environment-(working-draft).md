# operating System

ubuntu 18.04 bionic beaver


# apt packages to install

python-pip
g++
make
python

# python packages to install
### gym

clone https://github.com/openai/gym.git
cd into local copy of repo
```
sudo pip install -e .
```
you will also need to install pyton graph tool:
https://git.skewed.de/count0/graph-tool/wikis/installation-instructions#debian-ubuntu

you will also need box2d
```
sudo apt-get install swig
sudo pip install box2d-py
```
and for the atari games

```
sudo apt-get install zlib1g-dev
sudo apt-get install cmake
sudo pip install gym[atari]
```
