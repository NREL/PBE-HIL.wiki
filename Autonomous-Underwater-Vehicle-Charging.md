## AUV charging Schematic Editor

### Typhoon HIL

#### Charging Strategy

A typical charging control strategy for a battery energy storage system is shown in Figure 1. For this control strategy there are four charging stages:
1. **Trickle-charge (TC)**:
If the AUV’s battery voltage is too low when connected to the AUV charging station, trickle-charge is implemented.
The battery is slowly charged using a very small constant current that is either user defined or
manufacturer specified. Thus, the charging process will start and continue until the battery voltage exceeds a
certain predefined voltage level, V\_cc.
2. **Constant current (CC)**:
Here, the battery is charged using a specified current. As shown in Figure 1, once the battery voltage exceeds
V\_cc, constant current control is implemented. The bulk of the AUV battery’s charging time will be in constant
current mode, and this will continue until the battery voltage reaches another specified maximum voltage. This
specified voltage is set where the battery is almost fully charged (SOC≈ 0.95).
3. **Constant voltage (CV)**:
After constant current control, constant voltage control is implemented. The charging voltage is kept constant
while the charging current starts to drop off as the battery becomes fully charged. After an indeterminate
charging time, the current will go to zero.
4. **Fully charged**:
Once the charging current has reached zero, the battery is fully charged and the voltage across the battery
terminals is no longer controlled. At this stage, the AUV is able to disconnect from the AUV charging station.

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/AUV_VI_control-1.png" width="500">
</p>
<p align="center">
<em>Figure 1: Battery charging curve showing the voltage- and current control strategy.</em>
</p>

#### AUV charging model

The generic AUV charging HIL model in the Typhoon software’s Schematic Editor is shown in Figure 2. 

The charging station’s hardware architecture shows the power source, the Buck-Boost converter and the connected AUV battery. In Figure 2, the input to the Buck-Boost converter is connected to the power source for charging. For this model, a standard dc voltage source is used, seeing that for most architectures this component will be a fixed dc bus. For the Buck-Boost Converter, the standard Typhoon library component is used. Also shown are the _L_ and _C_ components of the Buck-Boost converter’s low-pass filter (note the negative polarity at the Buck-Boost converter’s output terminals). The standard Typhoon library component is also used to model the AUV battery. This is a useful library component for any application, as it allows the user to easily define battery parameters with the Python API variables or even selecting from existing models.

Also indicated in Figure 2 are the control logic used to implement the charging strategy described in the previous section, as well as the _PI_ control and the error signals. The control logic is done by comparing the simulated output signals of the battery with the predefined control parameters to determine the required control mode. The output of the control logic is an integer command that is fed to a multi port signal switch which then selects the relevant error signal for the input to the _PI_ control.

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/AUV_ScematicEditor_Example-1.png" width="800">
</p>
<p align="center">
<em>Figure 2: Typhoon HIL model of the AUV charging system in the Schematic Editor user interface.</em>
</p>

## AUV charging SCADA Panel

### Typhoon HIL

The SCADA panel in Figure 3 allows the user to control the simulation charging parameters. As shown, the user can overwrite any of the charge control
parameters in the "AUV - Charge Settings" sub-panel. The user then starts the simulation by enabling charging in the "Charging Strategy" sub-panel.

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/AUV_SCADA_UserControl.PNG" width="500">
</p>
<p align="center">
<em>Figure 3: Panels in Typhoon’s SCADA that is used to control and change the AUV charging model.</em>
</p>


## AUV charging - Python Modules

The python script developed for the AUV charging model is:
* LC\_filter.py

### LC\_filter.py

The functions in this script are used to calculate the LC-filter values for the Buck-Boost converter that is used in the model.

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/BuckBoost_Filter-1.png" width="300">
</p>
<p align="center">
<em>Figure 4: Circuit diagram for the Buck-Boost Converter and LC filter definitions.</em>
</p>

| Class | Description |
| ------------- | ------------- |
| `BuckBoost_Converter_Specifications` | Input values for the Buck-Boost Converter and LC-filter values. |


```python
class BuckBoost_Converter_Specifications:
    """Input values for the Buck-Boost Converter 
    and LC-filter values"""

    def __init__(self, V_in, V_cv, V_cc, I_cc, I_trickle, f_s, Delta_V ):
        """Initialize Buck-Boost Converter values
        
        : V_in        : (V)    : The voltage of the source that is charging the AUV
        : V_cv        : (V)    : The maximum battery voltage, specified for constant voltage control
        : V_cc        : (V)    : The battery voltage when changing to constant current control
        : I_cc        : (A)    : The battery charging current during constant current control
        : I_trickle   : (A)    : The battery charging current during trickle-charge control
        : f_s         : (Hz)   : The switching frequency of the Buck-Boost Converter
        : Delta_V     : (V)    : User specified delta for the output voltage
        """
```

| Function| Description |
| ------------- | ------------- |
| `LC_filter_L_BuckBoost` | Determines the minimum L for continuous conduction using a Buck-Boost Converter. |
| `LC_filter_C_BuckBoost` | Determines minimum C for continuous conduction. |

```python
def LC_filter_L_BuckBoost (user_specs):
    """Determine the minimum L for continuous conduction using a Buck-Boost Converter.
    
    : user_spec : Input is of class "BuckBoost_Converter_Specifications" and contains user specifications.
    : return    : L, (H) 
    """
```

```python
def LC_filter_C_BuckBoost (user_specs):
    """Determine minimum C for continuous conduction
    
    : user_spec : Input is of class "BuckBoost_Converter_Specifications" and contains user specifications.
    : return    : C, (F)
    """
```

## AUV Charging Example

The following OOB example is provided to demonstrate the functionality of the generic AUV charger model and as an instructional guide on how to use the provided Typhoon HIL model and Python API.

### Specifications

For this example, an AUV battery is charged using the TC/CC/CV charge strategy. A summary of the control strategy and the AUV battery parameters are given in Table 1. The control parameters must be specified by the user in the SCADA panel, and the AUV battery parameters must be set in the model using
the Schematic Editor and Typhoon user interface.

<em>Table 1: Summary of the parameters for the control strategy and the AUV battery.</em>

| **Control** |  | **AUV Battery** | |
| :------------- | -------------: | :------------- | -------------: |
| **Parameter** | **Value** | **Parameter** | **Value** |
| Trickle-charge | 2.0 A | Nominal bat voltage | 48 V |
| Constant current | 12.0 A | Initial SOC | 65 % |
| Constant voltage | 56.0 V | Battery capacity | 2.0 Ah |
| V\_cc | 45.0 V |  |  |

### Typhoon HIL



#### Model Initialization

The first part of the "initialisation_script.py" is shown below. First, the import statement to include the module "LC_filter.py", which is used to determine the LC filter values of the Buck-Boost converter. Thereafter, it is mostly variable assignment for the AUV battery and the charging control strategy. The power source’s voltage and the converter frequency must also be specified.

```python
# Import statements
import LC_filter

# ENERGY STORAGE / BATTERY VALUES / SOURCE

# Custom AUV Battery
AUV_Voltage = 48.0      # V, nominal battery voltage
AUV_SOC = 65.0          # %, initial state of charge
AUV_Ah = 2.0            # Ah

# Charging control strategy
V_cc = 40.0             # Constant Current
I_cc = 12.0
V_cv = 56.0             # Constant Voltage
I_trickle = 2.0         # Trickle-charge

Delta_V = 0.5           # Delta for output voltage

# AUV Charger Source
V_source = 48.0         # V, voltage of the dc bus

f_s = 20000.0           # Converter frequency
```

#### _LC_ filter design

After assigning the aforementioned variables, the _LC_-filter values are determined and assigned to the passive components _L_ and _C_ in Figure 2. Also shown in the initialization script are the _PI_ gains. These must be tuned by the user after changing the input parameters.

```python
# BUCK-BOOST CONVERTER

converter = LC_filter.BuckBoost_Converter_Specifications(V_source, V_cv, V_cc, I_cc, I_trickle,
                                                         f_s, Delta_V)

L_BuckBoost = LC_filter.LC_filter_L_BuckBoost(converter)
C_BuckBoost = LC_filter.LC_filter_C_BuckBoost(converter)

# Determine and assign PI control values

P = 0.0015 
I = 5.0 
```

### Simulation Results

The AUV model is now run using the Typhoon HIL simulation software.

With the parameters for the control strategy in Table 1 given as input to the SCADA panel, the AUV battery is charged from 65% SOC to 100% SOC. The simulated AUV battery charging curves are shown in Fig. 18. The transition from TC to CC to CV is clearly shown with the voltage and current plots in Figure 5. Also note the SOC plot for AUV’s battery in Figure 5. The simulated results in Figure 5 shows that the AUV charging model is working
as intended.


<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/AUV_charge_I_V_small-1.png" width="550">
</p>
<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/AUV_charge_SOC_small-1.png" width="550"">
</p>

<p align="center">
<em>Figure 5: Typhoon HIL model of the ocean observation buoy in the Schematic Editor user interface. </em>
</p>

The SCADA panels in Figure 6 show the instantaneous SOC, the charge current, battery voltage, and the current and voltage versus time plots. Note that the control strategy at each instance is indicated in the "Charging Strategy" panel using an LED component, which is a useful functionality for monitoring and troubleshooting purposes. It is shown in Figure 6, that while the control strategy is in constant current mode, the charging current is
equal to the specified 12 A. In Figure 6, we see that the battery is nearly fully charged and that constant voltage is being implemented. Here, the charge current is dropping off to zero while the maximum battery charging voltage is being maintained through the final stages of charging.

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/SCADA_CC_mode.PNG" width="750">
</p>
<p align="center">
(a)
</p>


<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/SCADA_CV_mode.PNG" width="750"">
</p>
<p align="center">
(b)
</p>

<p align="center">
<em>Figure 6: SCADA panel showing AUV battery charging in (a) CC-mode and (b) CV-mode. </em>
</p>






