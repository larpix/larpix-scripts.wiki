0.) See [instructions for collecting data with the LArPix system](https://github.com/samkohn/larpix-scripts/wiki/Operation-of-v1-DAQ-with-Raspberry-Pi), if you need to generate data.
1.) Create a pedestal calibration file containing pedestal data for each channel with
```
python run_calibration.py -c pedestal -i <list of pedestal datalogs> --vcm <VCM in V> --vref <VREF in V> -o <output filename>.json
```
2.) Create gain calibration for specified run with
```
python run_calibration.py -c gain -i <path to run datalog>.dat --vcm <VCM in V> --vref <VREF in V> -p <pedestal calibration file>.json
```
By default this stores the calibration file at `<path to run datalog>_calib.json`. This can be changed with the `-o` option.
3.) Create a root tree or hdf5 file with calibration
```
python dat2h5.py --format <root or h5> -g <board geometry> -c <path to gain calibration file>.json <path to run datalog>.dat
```