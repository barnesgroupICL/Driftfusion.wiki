## ElectroAbsorbance and EIS applying an oscillating voltage, Step-Dwell-Probe apllying transients, on heterojunction model

This page refers to the simulations performed for the paper [uploaded on arXiv on January 2022](https://arxiv.org/abs/2201.02175)

For general information on DriftFusion simulation software refer to the readme in this repository or to the main publication describing the software (up to now available only [on arXiv here](https://arxiv.org/abs/2009.04384)).

If you want to see the code in the browser, [follow this link](https://github.com/barnesgroupICL/Driftfusion/tree/2022-EA_SDP_EIS).

### Reproducing the simulations contained in the paper

Check out the `2022-EA_SDP_EIS` branch of this repository or [download directly just this branch](https://github.com/barnesgroupICL/Driftfusion/archive/2022-EA_SDP_EIS.zip).

```
git checkout 2022-EA_SDP_EIS
```

Open MATLAB and set this as the working directory.

In MATLAB, initialize this location (which means adding all the subfolders to the path):

```
>> initialise_df
```

Set the name of the output directory and the prefix you'll use for saving graphics:

```
>> Path = '20220111-test/test';
```

Set the input file to use, containing the characteristics of the device to simulate:

```
>> input_csv = 'Input_files/spiro_mapi_tio2_2022_EA_SDP_EIS.csv';
```

Generate a structure containing all the static values calculated from these characteristics:

```
>> par = pc(input_csv);
```

Generate stabilised solutions (with and without mobile ions) with equilibrate:

```
>> soleq = equilibrate(par);
```

Take the solution with mobile ions and ensure that it reached stability:

```
>> soleqi = stabilize(soleq.ion);
```

Generate a cell with solutions at various illuminations at short circuit with `genIntStructs` and at open circuit conditions with `genIntStructsVoc` to be used for EA and EIS simulations:

```
>> structs_SC = genIntStructs(soleqi, 1, 1e-1, 2, true);
>> structs_OC = genIntStructsVoc(soleqi, 1, 1e-1, 2, true);
```

***Step-Dwell-Probe***

Run the Step-Dwell-Probe (SDP) simulation:

```
>> sdpsol_dark = SDP_script(soleqi, logspace(-8,3,56), 0.6, 1, 0, 'unique', 2, 5.12, 1e-6, false);
>> sdpsol_0p1sun = SDP_script(soleqi, logspace(-8,3,56), 0.6, 1, 0.1, 'unique', 2, 5.12, 1e-6, false);
>> sdpsol_1sun = SDP_script(soleqi, logspace(-8,3,56), 0.6, 1, 1, 'unique', 2, 5.12, 1e-6, false);
```

Plot with default line style:

```
>> anasdp(sdpsol_1sun)
```

Generate and save to file the graphics for the SDP simulations:

```
>> SDP_list_plot(1e-7, Path,...
    sdpsol_dark, 'dark', {'+:k','LineWidth',3},...
    sdpsol_0p1sun, '0.1sun', {'+:b','LineWidth',3},...
    sdpsol_1sun, '1sun', {'+:r','LineWidth',3})
```

Export the data points to a text file for plotting using other software:

```
>> SDP_script_exporter(1e-7, Path, sdpsol_dark, sdpsol_0p1sun, sdpsol_1sun)
```

***Impedance Spectroscopy***


Simulate the electrochemical impedance spectroscopy (EIS) with oscillating voltage on a single solution at short circuit:

```
>> is_ea_sc_1mHz_20mV = doIS_EA(soleqi, 2e-2, 1e-3, 20, 40, 0.5, 1e-4)
```

or at open circuit:

```
>> is_ea_oc_1mHz_20mV = doIS_EA(structs_OC{1,1}, 2e-2, 1e-3, 20, 40, 0.5, 1e-4)
```

Plot the EIS data for the single simulation:

```
>> IS_ana_plot(is_ea_sc_1mHz_20mV, true, true)
```

Export the single simulation data to a text file for plotting with other software:

```
>> IS_EA_struct_exporter('is_ea_sc_1mHz_20mV', is_ea_sc_1mHz_20mV)
```

Simulate the electrochemical impedance spectroscopy with oscillating voltage on a cell containing various (at different illuminations) open circuit structures and scanning a range of frequencies:

```
>> IS_oc_20mV = IS_script(structs_OC, 1e9, 1e-3, 61, 2e-2, false, true, false);
```

Plot the results with default line style:

```
>> IS_script_plot_impedance(IS_oc_20mV)
>> IS_script_plot_nyquist(IS_oc_20mV)
>> IS_script_plot_phase(IS_oc_20mV)
```

Unpack the results structure in smaller structures so that it's easy to plot with `IS_list_plot`:

```
>> EA_IS_struct_split(IS_oc_20mV);
```

Plot the capacitance using a custom line style for each illumination condition using `IS_list_plot`:

```
>> IS_script_plot('capacitance', Path,...
    IS_oc_20mV_dark, 'dark', {':k','LineWidth',3},...
    IS_oc_20mV_sun1, '1 sun', {':r','LineWidth',3})
```

Export the data points to a text file for plotting using other software:

```
>> IS_script_exporter(Path, IS_oc_20mV)
```

***ElectroAbsorbance***

Simulate the ElectroAbsorbance (EA, also known as Stark spectroscopy) with oscillating voltage on a single solution:

```
>> is_ea_100mHz_800mV = doIS_EA(soleqi, 0.8, 0.1, 20, 40, 0.5, 1e-4)
```

Plot the EA data for the single simulation:

```
>> EA_ana_plot(is_ea_100mHz_800mV, true, true, true, missing)
```

Export the single simulation data to a text file for plotting with other software:

```
>> IS_EA_struct_exporter('is_ea_100mHz_800mV', is_ea_100mHz_800mV)
```

Simulate the ElectroAbsorbance (EA, also known as Stark spectroscopy) with oscillating voltage on a cell containing various (at different illuminations) short circuit structures and scanning a range of frequencies:

```
>> EA_sc_800mV = EA_script(structs_SC, 1e7, 1e-1, 17, 0.8, false, false);
```

Plot the results with default line style:

```
>> EA_script_plot_Efield(EA_sc_800mV)
>> EA_script_plot_phase(EA_sc_800mV)
```

Unpack the results structure in smaller structures so that it's easy to plot with `EA_list_plot`:

```
>> EA_IS_struct_split(EA_sc_800mV);
```

Plot the capacitance using a custom line style for each illumination condition using `EA_list_plot`:

```
>> EA_list_plot('2h', Path,...
    EA_sc_800mV_dark, 'dark',{':k','LineWidth',3},...
    EA_sc_800mV_sun1, '1 sun',{':r','LineWidth',3})
```

Export the data points to a text file for plotting using other software:

```
>> EA_script_exporter(Path, EA_sc_800mV)
```

***Saving the results***

To save the workspace to a file:

```
>> save('20220111_EA_SDP_EIS')
```

To load the workspace from a file:

```
>> load('20220111_EA_SDP_EIS')
```

Complete documentation for each function is in the header of the relative file, which [can be found here](https://github.com/barnesgroupICL/Driftfusion/tree/2022-EA_SDP_EIS).

***Unit testing***

```
>> runtests('unit_test')
```