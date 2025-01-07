## OOB Schematic Editor
### Typhoon HIL

The generic OOB model developed in the Typhoon HIL Schematic Editor is shown in Figure 1. The model has three Buck converters that regulate the voltage and power to the _sea-surface_ loads, and similarly, has three Buck converters that regulate the voltage and power to the _seafloor_ loads. The sensors and equipment are modeled using a resistor component; in the model, an equivalent load is assigned for each respective dc bus. Also shown in Figure 1, is a Boost converter that steps up the voltage from the power supply for dc transmission between the sea-surface and the seafloor. Each converter in the model has its own dedicated _PI_ control.

All the abovementioned components are from the Typhoon HIL component library and their values must be assigned in the Schematic Editor. For each component in the OOB model the values are assigned using Python variables that are declared and calculated using the Python API. This includes the _LC_-filter for each converter (these passive components must be designed for each converter using the provided Python module or manually assigned by the user).

To use the OOB model, the user must copy the provided initialization script into the Schematic Editor's Python API. The user must then change the OOB's specifications and variables to replicate their design. An example of how to use this model is given below.

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/OOB_Schematic_Editor_GitHub-1.png" width="800">
</p>
<p align="center">
<em>Figure 1: Generic OOB model developed in the Typhoon Schematic Editor.</em>
</p>

## OOB SCADA Panel
### Typhoon HIL

The SCADA panel developed for the OOB model is shown in Figure 2. The SCADA panel consists of two sub-panels: 

1.  "OOB - Control" for turning on contactors and specifying/changing voltages of the dc busses. 
2.  "Load & Power" for monitoring the the dc bus voltages, the current to the sensor loads and the power dissipated for each load (cluster of OOB sensors).

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/GitHub_SCADA_init.PNG" width="600">
</p>
<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/GitHub_SCADA_monitor.PNG" width="600">
</p>
<p align="center">
<em>Figure 2: SCADA panel developed for the generic OOB model in Typhoon HIL.</em>
</p>

## OOB - Python modules

The following Python modules are provided for the generic OOB HIL model:
* sensor\_ data.py
* load\_ calculations.py
* LC\_ filter.py

These modules are provided as tools that so that the user can readily adapt the OOB model to their specifications. The OOB model is already configured assign the component variables using these scripts, however, the user can also manually assign component values or alter these modules in the local folder directory where the model is saved.

### sensor\_ data.py

Script containing the generic load and power data for typical OOB sensors. When using the OOB model, the user can specify these generic sensors. This module also allows for the user to specify their own custom sensors, where the user provides typical power draw, input voltage, position or placement in the buoy, and the number of sensors.

| Class | Description |
| ------------- | ------------- |
| `Trans_Cable` | RL model of transmission cable |
| `Custom_User_Sensor` | Custom sensor/component with user specified data. |
| `Anemometer` | Predefined sensor load. |
| `...` | Predefined sensor loads. |


```python
class Trans_Cable:
    """RL model of transmission cable"""
    
    def __init__(self, R, L):
        """Initialize resistance inductor values
        
        : R     : (Ohm) : Transmission cable's resistance
        : L     : (H)   : Transmission cable's inductance
        """
```

```python
class Custom_User_Sensor:
    """Custom sensor/component with user specified data."""

    def __init__(self, Power, Number, Position, Voltage, Type):
        """Initialize sensor/component data.
        
        : Power     : (W)   : Power usage of sensor or component
        : Number    : (-)   : Number of sensors used in the model
        : Position  : (-)   : Position of the sensor in the OOB, i.e., 'Surface' or 'Floor'
        : Voltage   : (V)   : Input voltage to power sensor or component
        : Type      : (-)   : Type of sensor; '0' is always custom specified, '1,2,...' preprogrammed
        """

        self.Power = Power*Number
        self.Number = Number 
        self.Position = Position
        self.Voltage = Voltage
        self.Type = Type
```

```python
class Anemometer:
    """Anemometer load model"""
    
    def __init__(self, Power, Number, Position, Voltage, Type):
        """Initialize Anemometer data."""
        self.Power = Power
        self.Number = Number
        self.Position = Position
        self.Voltage = Voltage
        self.Type = Type
    
    def set_values(self):
        if self.Type == 1:
            # Gill Windobserver II
            self.Power = 0.48*self.Number
        else:
            # Custom
            self.Power = self.Power*self.Number
```

### load\_calculations.py

Script containing functions that are used to calculate the equivalent load or power requirement values for the respective surface and seafloor sensors with different input voltages.

| Class | Description |
| ------------- | ------------- |
| `OOB_Power` | Equivalent load or power requirement values for the surface and seafloor sensors. |

```python
class OOB_Power:
    """Equivalent load or power requirement values for the surface and seafloor sensors."""

    def __init__(self, user_sensor_specs):
        """Initialize variable containing load data for surface and seafloor sensors
        
        : R_surface_xV    : (Ohm)   : Lumped surface loads
        : P_surface_xV    : (W)     : Lumped surface loads
        : R_seafloor_xV   : (Ohm)   : Lumped seafloor loads
        : P_seafloor_xV   : (W)     : Lumped seafloor loads
        """
```

| Function| Description |
| ------------- | ------------- |
| `sum_loads` | Calculate the lumped resistor-value for each load. |
| `equivalent_loads` | Calculate the lumped load for surface and seafloor sensors according to different input voltage specifications. |
| `Boost_Converter_equivalent_load` | To calculate the Boost Converter's LC-filter, an estimate is needed for the equivalent load. This function is used to calculate that equivalent load value. |


```python
def sum_loads(self, user_sensor_specs):
        """Calculate the lumped load for surface and seafloor sensors 
        according to different input voltage specifications.

        : user_spec : Input is of class 'sensor', according to the load specified by the user. Contains
                      voltage and power data.
        : return    : 'load_x', (W), which is an array containing the equivalent load for the sensors according
                      to the different positions and input voltages (5V, 12V, 24V).
        """
```

```python
def equivalent_loads(self, user_sensor_Pref):
        """Calculate the lumped resistor-value for each load.
        
        : user_spec : Input is an array with the lumped load data.
        : return    : 'R', (Ohm), which is an array containing the equivalent resistance values.
        """
```

```python
def Boost_Converter_equivalent_load(V_boost, user_spec_voltage, user_spec_load):
    """To calculate the Boost Converter's LC-filter, an estimate is needed for the equivalent load.
    This function is used to calculate that equivalent load value.
    
    : user_spec : User input is an array containing the equivalent load resistance values for the 
                 seafloor sensors and equipment.
    : return    : 'eq_resistance', (Ohm)
    """
```


### LC\_filter.py

The functions in this script are used to calculate the LC-filter values for the various converters used in the model, e.g., Buck converter, Boost converter.

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/Buck_Filter-1.png" width="250"> 
&emsp; &emsp; &emsp;
<img src= "https://github.com/NREL/PBE-HIL/blob/main/wiki_images/Boost_Filter-1.png" width="250">
</p>
<p align="center">
<em>Figure 3: Circuit diagram for the Buck and Boost converters and their LC filter definitions.</em>
</p>

| Class | Description |
| ------------- | ------------- |
| `Buck_Converter_Specifications` | Input values for the load and power specs used to determine Buck converter and LC-filter values. |
| `Boost_Converter_Specifications` | Input values for the load and power specs used to determine Boost converter and LC-filter values. |

```python
class Buck_Converter_Specifications:
    """Input values for the load and power specs used to determine 
    Buck converter and LC-filter values"""

    def __init__(self, V_source, V_load, I_out, Ts, Delta_Vc):
        """Initialize Buck Converter- and Battery/Load values

        : V_source  : (V)   : The voltage of the DC-source, supplying power, that must be stepped down.
        : V_load    : (V)   : The load (target) voltage on the load side of the Bick Converter
        : I_out     : (A)   : The trickle charge current of the battery.
        : Ts        : (Hz)  : The switching frequency of the Buck Converter
        : Delta_Vc  : (%)   : The maximum allowed percentage voltage ripple on the output of the Buck Converter.
        """
```

```python
class Boost_Converter_Specifications:
    """Input values for the load and power specs used to determine 
    Boost converter and LC-filter values."""

    def __init__(self, V_out, V_source_min, V_source_max, Delta_V, Ts, resistance, conduction):
        """Initialize Boost Converter values
        
        : V_out         : (V)   : The output voltage required from the Boost Converter.
        : V_source_min  : (V)   : The voltage of the DC-source, supplying power, that must be stepped up.
        : V_source_max  : (V)   : The voltage of the DC-source, supplying power, that must be stepped up.  
        : Delta_V       : (V)   : The expected variation in output voltage that may be commanded.
                                  (Note that for this application this Delta is small, since we only specify a single output voltage level)
        : Ts            : (Hz)  : The switching frequency of the Boost Converter
        : resistance    : (Ohm) : The equivalent resistance of the load.
        : conduction    : (-)   : It may be desired to specify whether "Continuous" or "Discontinuous".
        """
```


| Function| Description |
| ------------- | ------------- |
| `LC_filter_L_Buck` | Determine the minimum L for continuous conduction using a Buck Converter |
| `LC_filter_C_Buck` | Determine minimum C for continuous conduction. |
| `LC_filter_L_Boost` | Determines L for the Boost Converter's LC filter, where the user can specify either continuous/discontinuous conduction mode. The default for this functions is discontinuous conduction mode. |
| `LC_filter_C_Boost` | Determines C for the Boost Converter's LC filter, where the user specifies the allowed ripple for the output voltage. |
| `Boundary_Continuous_Discontinuous` | Function used to determine whether the lower or upper voltage specification for the Boost converter should be used when determining L (Default return value is for discontinuous conduction mode.) |

```python
def LC_filter_L_Buck (user_specs):
    Determine the minimum L for continuous conduction using a Buck Converter.
    
    : user_spec : Input is of class "Buck_Converter_Specifications" and contains user specifications.
    : return    : L, (H) 
    """
```

```python
def LC_filter_C_Buck (user_specs, L):
    """Determine minimum C for continuous conduction
    
    : user_spec : Input is of class "Buck_Converter_Specifications" and contains user specifications.
    : return    : C, (F)
    """
```

```python
def LC_filter_L_Boost (user_specs):
    """Function determines L for the Boost Converter's LC filter, where the user can  
    specify either continuous/discontinuous conduction mode. The default for this 
    functions is discontinuous conduction mode.
    
    : user_specs : Input is of class "Boost_Converter_Specifications" and contains user specifications.
    : return     : L, (H)
    """
```

```python
def LC_filter_C_Boost (user_specs):
    """Function determines C for the Boost Converter's LC filter, where the user
    specifies the allowed ripple for the output voltage.

    : user_specs : Input is of class "Boost_Converter_Specifications" and contains user specifications.
    : return     : C, (F)
    """
```

```python
def Boundary_Continuous_Discontinuous (user_specs):
    """Function used to determine whether the lower or upper voltage 
    specificattion for the boost converter should be used when determining L
    (Default return value is for discontinuous conduction mode.)
    
    : user_specs : Input is of class "Boost_Converter_Specifications" and contains user specifications.
    : return     : Returns "V", the voltage value that is used for the LC filter's calculations.
    """
```

## OOB Example

The following OOB example is provided to demonstrate the functionality of the generic model and as an instructional guide on how to use the provided Typhoon HIL model and Python API.

### OOB Specifications

The example OOB is shown in Figure 4. Also shown in Figure 4 is the high-level architecture of the WEC power supply and the equivalent loads. A summary of the load and power requirements data is given in Table 1. Table 1 then contains the list of components and sensors for the OOB and are first divided according to their position (placement) in the OOB, i.e., either sea-surface or seafloor. Also given are the input voltage and power usage specifications for the various sensors and the number of each sensor used in the OOB's architecture.

Note that here the input voltage refers to the voltage required to power the sensor, and that for most sensors this voltage is specified by the manufacturer to be within a certain voltage range. For this example, dc bus voltages of 5 V, 12 V and 24 V were chosen and the sensors in Table 1 are then grouped according to the manufacturer's specified input voltage range and the chosen dc bus voltages. For instance, in this example there are three _Acoustic Doppler Current Profiler_ sensors that are positioned on the sea-surface of the OOB. Each sensor drawing 20.0 W of power from the 12 V bus.

In terms of the high-level architecture shown in Figure 4 and how it relates to the OOB model shown in Figure 1: 

The WEC’s power input, which would be the input from the test article when using P-HIL, is shown in the sea-surface block and feeds into a 48 V dc bus. Four DC-DC converters are then connected to the 48 V bus. As shown, three of these DC-DC converters are used to step down the voltage and power the sea-surface sensor and component loads specified in Table 1. The fourth DC-DC converter is a Boost converter, which is used to step up the voltage to the transmission cable that then provides power to the seafloor sensors. Similar to the sea-surface architecture, various Buck converters are then used to power the sensors positioned at the seafloor.

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/Illustration_Buoy_Sensors.png" width="250"> 
&emsp; &emsp; &emsp;
<img src= "https://github.com/NREL/PBE-HIL/blob/main/wiki_images/OOB_SingleLineDiagram-1.png" width="250">
</p>
<p align="center">
<em>Figure 4: Conceptual illustration of the example-Buoy's design and the high-level architecture of the power supply system and equivalent loads.</em>
</p>

<em>Table 1: Summary of load and power requirement data for the OOB example.</em>


| Component or Sensor  | Input Voltage | Power Usage | No. of Sensors |
| ------------- | -------------: | -------------: | -------------: |
| **Sea-surface:**   |
| Central Processing Unit  | 5 V | 1.0 W | 1 |
| Global Positioning System | 5 V | 0.7 W | 1 |
| Data Logger & Communications | 5 V | 6.0 W | 3 |
| Pyranometer | 5 V | 0.1 W | 3 |
| Acoustic Doppler Current Profiler | 12 V | 36.0 W | 1 |
| Echosounder | 12 V | 93.0 W | 1 |
| Electrode pH sensor | 12 V | 1.0 W | 1 |
| Fluorometer | 12 V | 3.0 W | 2 |
| Ion-sensitive field effect transistor | 12 V | 3.0 W | 2 |
| Meteorological Probe | 12 V | 0.18 W | 2 |
| Motion Sensor | 12 V | 4.5 W | 1 |
| Wave Sensor | 12 V | 69.0 W | 1 |
| Optical Sensor | 12 V | 4.44 W | 3 |
| CO2 Sensor | 12 V | 4.0 W | 2 |
| Anemometer | 24 V | 72.48 W | 3 |
| **Seafloor:**   |
| Data Logger & Communications | 5 V | 6.0 W | 3 |
| Conductivity, Temperature, Depth | 12 V | 36.0 W | 1 |
| Camera | 12 V | 10.8 W | 1 |
| LED lighting | 24 V | 150.0 W | 1 | 


### Typhoon HIL

The generic OOB HIL model in the Typhoon software’s Schematic Editor is shown in Figure 5. It is shown that the architecture of the OOB Typhoon model is the same as that given in Figure 4, with the respective DC-DC converters and the various voltage levels for each section of the circuit corresponding to the high-level architecture.

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/OOB_example-1.png" width="800">
</p>
<p align="center">
<em>Figure 5: Typhoon HIL model of the ocean observation buoy in the Schematic Editor user interface. </em>
</p>

Next, component values etc. are assigned through the Python API. To do this, the example script "initialisation\_script.py" must be copied into the Python API. The different sections of this code and its purpose are given and discussed in the following subsections.

#### Model Initialization

The first part of the "initialisation\_script.py" is shown below. Here, the PBE-HIL modules are first imported to the Python API. The user then needs to specify the expected input parameters from the WEC; this will likely be battery energy storage as in this example. As shown, the user then also needs to specify certain values such as the converter frequency _f\_s_, the transmission cable values and the dc output voltages for the Buck and Boost converters.

```python
# Import statements
import sensor_data
import LC_filter
import SCADA_load_calculations as load

# ENERGY STORAGE / BATTERY VALUES / SOURCE

# Custom Voltage Source
V_source = 48.0                 # Source or battery voltage
Ah_bat_source = 20.0            # Ah value for battery source

# Battery min and max voltages; values necessary for Boost Converter
V_bat_min = 36.0                # Lowest battery voltage during operation
V_bat_max = 54.0                # Highers battery voltage during operation

f_s = 20000.0                   # Converter frequency; seperated converter frequencies can be assigned if necessary

# Define RL values for the subsea cable: Trans_Cable(R (Ohm), L (mH))
cable_resistance = 0.020
cable_inductance = 0.001
RL_surf2sea_cable = sensor_data.Trans_Cable(cable_resistance, cable_inductance)

V_SurfaceLoad = (5.0, 12.0, 24.0)            # Voltage level for the OOB's sensor load part of the seasurface circuitry
V_SeafloorLoad = (5.0, 12.0, 24.0)           # Voltage level for the OOB's sensor load part of the seafloor circuitry
V_out_Boost = 120.0                          # Voltage level that needs to be stepped up by Boost converter to reduce transmission losses
```

#### Equivalent Sensor Loads

Next, the sensor data from Table 1 are assigned by the user. For this example, only custom sensors were used, but predefined generic sensors from the "sensor\_data.py" module can also be specified.

```python
# SPECIFY SENSORS & SENSOR DATA
sensor_load = {}
sensor_load['CPU'] = sensor_data.Custom_User_Sensor(1, 1, 'Surface', '5V', 0)
sensor_load['GPS'] = sensor_data.Custom_User_Sensor(0.7, 1, 'Surface', '5V', 0)
sensor_load['dataLogger_communications_surface'] = sensor_data.Custom_User_Sensor(6.0, 3, 'Surface', '5V', 0)
sensor_load['pyranometer'] = sensor_data.Custom_User_Sensor(0.1, 1, 'Surface', '5V', 0)
sensor_load['ADCP'] = sensor_data.Custom_User_Sensor(20, 3, 'Surface', '12V', 0)
sensor_load['catalytic'] = sensor_data.Custom_User_Sensor(6.0, 1, 'Surface', '12V', 0)
sensor_load['ctd_surface'] = sensor_data.Custom_User_Sensor(36, 1, 'Surface', '12V', 0)
sensor_load['echosounder'] = sensor_data.Custom_User_Sensor(6.0, 1, 'Surface', '12V', 0)
sensor_load['electrode_ph'] = sensor_data.Custom_User_Sensor(1.0, 1, 'Surface', '12V', 0)
sensor_load['flourometer'] = sensor_data.Custom_User_Sensor(3.0, 1, 'Surface', '12V', 0)
sensor_load['isfet'] = sensor_data.Custom_User_Sensor(0.4, 2, 'Surface', '12V', 0)
sensor_load['meteorological_probe'] = sensor_data.Custom_User_Sensor(0.18, 2, 'Surface', '12V', 0)
sensor_load['motion_sensor'] = sensor_data.Custom_User_Sensor(4.5, 1, 'Surface', '12V', 0)
sensor_load['wave_sensor'] = sensor_data.Custom_User_Sensor(69.0, 1, 'Surface', '12V', 0)
sensor_load['optical_sensor'] = sensor_data.Custom_User_Sensor(4.44, 3, 'Surface', '12V', 0)
sensor_load['pco2'] = sensor_data.Custom_User_Sensor(4.0, 2, 'Surface', '12V', 0)
sensor_load['anemometer'] = sensor_data.Custom_User_Sensor(72.48, 3, 'Surface', '24V', 0)

sensor_load['dataLogger_communications_floor'] = sensor_data.Custom_User_Sensor(6.0, 3, 'Floor', '5V', 0)
sensor_load['camera'] = sensor_data.Custom_User_Sensor(10.8, 1, 'Floor', '12V', 0)
sensor_load['ctd_floor'] = sensor_data.Custom_User_Sensor(36, 1, 'Floor', '12V', 0)
sensor_load['LED'] = sensor_data.Custom_User_Sensor(150, 1, 'Floor', '24V', 0)
```

The equivalent loads are then calculated using functions provided in the "load\_calculations.py" module. Note that the equivalent load as seen by the Boost converter must also be calculated. This equivalent load is used to specify the _LC_-filter for the Boost converter, and is discussed later in this chapter.

```python
# DETERMINE EQUIVALENT LOADS FOR SEA SURFACE AND SEAFLOOR SENSORS
Pref_user = load.sum_loads(sensor_load)
R_sensors = load.equivalent_loads(Pref_user)

equivalent_load_data = load.OOB_Power(sensor_load)
```

#### _LC_ filter design

After the loads have been calculated, the _LC_-filter values for the Buck and Boost converters are determined using the functions from the "LC_filter.py" module. Below is just the Python code for the sea-surface sensors in Figure 5. Also shown below is the assignment of the _P_ and _I_ gains for the converter’s control. These gains should be assigned and tuned by the user during initial stages when confirming their model.

```python
# SEA-SURFACE BUCK CONVERTER DESIGN
# Specify Buck converter and determine LC-filter values

Buck_SeaSurface = {}
# Set values for Buck Converter Surface Loads
Buck_SeaSurface['Surface_5V'] = LC_filter.Buck_Converter_Specifications(V_source, V_SurfaceLoad[0], 5, 1/f_s, 0.05)
Buck_SeaSurface['Surface_12V'] = LC_filter.Buck_Converter_Specifications(V_source, V_SurfaceLoad[1], 5, 1/f_s, 0.05)
Buck_SeaSurface['Surface_24V'] = LC_filter.Buck_Converter_Specifications(V_source, V_SurfaceLoad[2], 5, 1/f_s, 0.05)

# Determine LC filter components
L_Buck_SeaSurface = LC_filter.LC_filter_L_Buck(Buck_SeaSurface)
C_Buck_SeaSurface = LC_filter.LC_filter_C_Buck(Buck_SeaSurface, L_Buck_SeaSurface)

# Determine PI control values
P_surface_5V = L_Buck_SeaSurface[0]/equivalent_load_data.R_surface_5V
P_surface_12V = L_Buck_SeaSurface[1]/equivalent_load_data.R_surface_12V
P_surface_24V = L_Buck_SeaSurface[2]/equivalent_load_data.R_surface_24V
I_surface_5V = 50.0
I_surface_12V = 50.0
I_surface_24V = 50.0
```

### Simulation Results

The OOB model is now run using the Typhoon HIL simulation software.

The SCADA panel in Figure 6 is designed so that the user can control the OOB power and loads. As shown, the user can turn on the contactors that will enable the sea-surface load circuitry and seafloor load circuitry respectively. Moreover, the user can change the dc bus’ voltage specification to simulate a disturbance or fault.

The results in the SCADA panel in Figure 6 shows the simulated dc bus voltages, load currents, and power used by each cluster of sensors grouped together in the OOB architecture. The SCADA panel also shows the 120 V output voltage of the Boost converter. Altogether, this is a useful interface to monitor the load and power requirements through real-time simulation. 

Finally, the simulated current and voltage plots for the various loads are shown in Figure 7. These plots are shown to be stable, and along with the simulated values in Figure 7, indicate that the power is regulated by the respective Buck and Boost converters as required. From these simulation results in Figure 6 and Figure 7: _the LC-filter calculations and the OOB model’s design are sufficient, and it is demonstrated that the developed model works for this generic OOB HIL example_.

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/OOB_control.PNG" width="600">
</p>
<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/OOB_measured.PNG" width="600">
</p>
<p align="center">
<em>Figure 6: Simulated OOB load and power values using Typhoon’s SCADA interface. </em>
</p>

<p align="center">
<img src="https://github.com/NREL/PBE-HIL/blob/main/wiki_images/OOB_measured_waveforms.PNG" width="400">
</p>
<p align="center">
<em>Figure 7: Simulated voltage and current plots using Typhoon’s SCADA interface. </em>
</p>