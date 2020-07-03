# Definition

An operation summarizes all parameters necessary to perform an acquisition. This includes system parameters like the transmit frequency, the transmit attenuation, the sample time or the gradient shim values for instance. Operation objects also contain information about the pulse sequence or the gradient waveform.
There are (or will be) different kinds of operation objects available, representing different acquisition types, that may be extended in future updates.
So far there are three different acquisition types:
* Spectrum
* Projection
* k-Space

# Usage of Operation Objects

Each operation object has attributes, that store discrete values. Those are assigned initially with the inheritance. These attributes are structured in dictionaries wich can be accessed through object properties. The dictionary keys are the labels for the parameters. Each entry of a dictionary key contains the parameter value (the associated object attribute) and a string that references this attribute. This allows using the `setattr(class, 'attribute', value)` method to change parameters inside an operation.

***

## Spectrum

To get an idea of how an operation object looks like, the following shows an exemplary spectrum operator, that is structured as follows:

* operation.systemproperties:
  * 'Frequency': [20.0971, '_frequency']
  * 'Attenuation': [10, '_attenuation']
  * 'Sample Time': [7.5, '_sampletime']

* operation.gradientshims:
  * 'X Gradient': [0, '_shim_x']
  * 'Y Gradient': [0, '_shim_y']
  * 'Z Gradient': [0, '_shim_z']
  * 'Z² Gradient': [0, '_shim_z2']

* operation.pulsesequence:
  * 'Acquisition Type': 'Spectrum'
  * 'sequence': <globalvars.SqncObject object at 0x102482b70>



