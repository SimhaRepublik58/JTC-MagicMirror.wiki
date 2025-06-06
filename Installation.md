> Install Magic Mirror (clone the repo):
```python
git clone https://github.com/MichMich/MagicMirror
```
> Enter the repo:
```python
cd MagicMirror
```
> Install the npm (**N**ode **P**ackage **M**anager) app:
```python
npm run install-mm
```
> Make a copy of the _config.js_ file:
```python
cp config/config.js.sample config/config.js
```
> To start Magic Mirror:
```python
npm run start
```
***
Magic Mirror has 11 regions:
* top_bar: _full width top area_
* bottom_bar: _full width bottom area_
* top_left: _under the top_bar_
* top_center
* top_right
* bottom_left: _above the bottom_bar_
* bottom_center
* bottom_right
* upper_third: _area in the middle_
* middle_center
* lower_third
***
> [!NOTE]
> To update Raspberry Pi firmware:
```python
sudo rpi-update
```
> [!NOTE]
> To update system package list:
```python
sudo apt-get update
```
> [!NOTE]
> To upgrade all installed packages to the latest versions:
```python
sudo apt-get dist-upgrade
```
> [!NOTE]
> To check npm version, use any 1 of these:
```python
npm -v
npm –version
npm --version
```