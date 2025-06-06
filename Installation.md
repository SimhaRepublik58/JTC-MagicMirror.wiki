> Update system package list:
```python
sudo apt-get update
```
> Upgrade all installed packages to the latest versions:
```python
sudo apt-get dist-upgrade
```
> Download the latest **Node.js**:
```python
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
```
> Install **Node.js**:
```python
sudo apt-get install -y nodejs
```
> To check the Node.js:
```python
node -v
```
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
> To check npm version:
```python
npm -v or npm –version or npm --version
```