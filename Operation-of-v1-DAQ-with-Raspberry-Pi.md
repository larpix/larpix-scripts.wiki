# Standard procedure for data collection
1. Log onto R-Pi using Larpix-Kohn network, note that each R-Pi has a different IP address.
```
ssh pi@10.0.1.11
source setup.sh
cd larpix/larpix-scripts
```
2. Insure you are using up-to-date scripts.
```
git pull
```
3. Setup environment for operation.
```
source setup-larpix-scripts.sh <board info file for sensor>.json
```
3. Standard noise and chip functionality tests (takes 1-2min/chip).
- `larpix-check-pedestal` performs a pedestal scan using the low-threshold method. Use option `-c` followed by chip ids to perform scan on subset of daisy chain. Good noise performance if ADC width is at <2ADC level (assuming VREF-VCM = 0.250V). If mean ADC value is 0, 126, or 255ADC and ADC width is 0ADC, VREF and VCM need to be adjusted.
- `larpix-check-leakage` performs a test of the front end leakage current. Disables periodic reset and sets global threshold to specified value (125 default). Scans channel-by-channel counting triggers. Leakage is reported in units of triggers/second. The typical rate at cold (warm) is ~0.01Hz (4Hz). If warm testing and rate is greater than ~10-50Hz, this may begin to impact performance at cold. A thorough cleaning with isopropanol can often improve performance. Conversion to mV/second can be performed via `mV_per_s = trig_per_s * (global_threshold * VDDA_mV / 256 - channel_pedestal_mV)`. Conversion to e/second requires a calibrated channel gain, but the nominal gain is 250e/mV.
4. Configure chip thresholds for run (takes ~45sec/chip). Typical good thresholds are less than 33DAC. Data rate from spurious triggers only should be <1Hz/channel. This should be performed with bias grid at nominal voltage and TPC drift voltage at 0V.
```
larpix-configure
```
5. If rate is satisfactory, test sensitivity of configuration (takes ~2min/chip). Use option `--global_threshold_correction` followed by an integer to adjust the global threshold on all chips by a specified amount. Signal sensitivity is roughly 6mV/DAC = 1500e/DAC reported. Good performance is ~100% trigger efficiency for 2-3DAC pulse.
```
larpix-check-sensitivity -s <directory containing chip configurations> -c <chips to test>
```
6. If sensitivity is satisfactory, store configurations as default.
```
cp <directory containing chip configurations>/*.json data/<date>/default_config/
```
7. Test rate using configurations and modify as needed. Use option `-s` followed by a directory containing chip configurations to specify non-default configurations.
```
larpix-run -i -t <run time of test> -v
```
This command will configure chips and then collect data for the specified time. After data collection, you will be placed into an interactive python session with access to the `controller` variable which contains all chip configurations. From here, you can alter chip configurations using
```
chip = controller.get_chip(chip_id, io_chain) # get a particular chip
chip.config.<config field> = <new value> # set a configuration field
controller.write_configuration(chip) # write new configuration to chip
```
To ease testing of configurations, you can use the `pixel_report` function.
```
controller.run(1,'test configuration') # collect 1 second of data
results = pixel_report(controller.reads[-1]) # extract useful information from previous read and print
```
To save the configurations, use the `store_chip_configurations` function.
```
store_chip_configurations(controller, board_info, <output directory>) # use force=True if you want to overwrite existing configurations
```
8. Collect data. Use option `-c` followed by a directory containing chip configurations to use non-default configurations. Use option `--global_threshold_correction` followed by an integer to adjust the global threshold on all chips by a specified amount. Default live time is 60 seconds and default number of collection periods is 1. Rate should be `n_enabled_channels * signal_trig_rate_Hz_per_channel + n_channels_with_ext_trig_enabled * ext_trig_rate_Hz` in Hz with excess rate caused by spurious triggers. For a 10cm TPC, the expected cosmic ray rate is approx 0.05Hz/channel assuming 100% efficiency.
```
larpix-run -t <live time of each subrun> -n <number of data collection periods>
```

Note: All commands have a description of arguments that can be access with a `-h` flag.