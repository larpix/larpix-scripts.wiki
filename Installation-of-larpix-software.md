1. Make a new directory for larpix software
```
mkdir larpix
cd larpix
```
2. Clone larpix-control repository and install
```
git clone --branch dans-changes https://github.com/samkohn/larpix-control
cd larpix-control
pip install -e .
cd ..
```
3. Clone larpix-scripts repository
```
git clone https://github.com/samkohn/larpix-scripts
```
4. Clone larpix-geometry repository and install
```
git clone https://github.com/samkohn/larpix-geometry
cd larpix-geometry
pip install -e .
cd ..
```
5. Clone larpix-backup repository (only necessary if you want to backup files to another location)
```
git clone https://github.com/samkohn/larpix-backup
```
