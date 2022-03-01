## **ABSTRACT**
Digital to Analog Converter(DAC) is an electronic device, often an integrated circuit, that converts a digital number into a corresponding analog voltage or current. In this project I have used bottom-up approach, viz, for designing n-bit DAC we need 2 sub-circuits of the (n-1)-bit DAC and a sub-circuit of switch. They are connected in such a manner that the low reference voltage of first (n-1)-bit DAC is connected to the high reference voltage of the second (n-1)-bit DAC. Output of both the DACs are given to the switch circuit such that output of first DAC is the input to the high reference voltage of the switch and output of the second DAC is the input to the low reference voltage of the switch. Output of the switch is the final analog output of the DAC.

## **INTRODUCTION**
In real world, most of the signals are analog in nature while the digital systems can understand only digital signals. Hence it becomes essential to convert real world analog signals into digital signals. This can be done using digital to analog converters(DACs). A digital to analog converter takes in digital bits as input and converts it into corresponding analog voltage.

An n-bit Digital to Analog Converter (DAC) takes in n-bit digital input and converts it into corresponding analog voltage level with respect to the reference voltage. The potentiometric DAC used in the design uses the concept of Voltage Divider. It consists of 2^N equal resistors connencted in series. The basic architecture of an N-bit potentiometric DAC is shown in the figure below.

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/N-bit-DAC.png)

## **TOOLS USED**
* Synopsys Custom Compiler:  The Synopsys Custom Compiler™ design environment is a modern solution for full-custom analog, custom digital, and mixed-signal IC design. As the heart of the Synopsys Custom Design Platform, Custom Compiler provides design entry, simulation management and analysis, and custom layout editing features. This tool was used to design the circuit on a transistor level.
* Synopsys Symbol Editor : This tool was used to get a symbolic representation of the design directly from the schematic.
* Synopsys Primewave:  PrimeWave™ Design Environment is a comprehensive and flexible environment for simulation setup and analysis of analog, RF, mixed-signal design, custom-digital and memory designs within the Synopsys Custom Design Platform. This tool helped in various types of simulations of the above designed circuit.
* Synopsys 28nm PDK:  The Synopsys 28nm Process Design Kit(PDK) was used in creation and simulation of the above designed circuit.

## **PRE-LAYOUT SIMULATIONS**
# **Switch**
The schematic of the switch circuit designed in the Synopsys Custom Compiler is shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/Switch%20schematic.png)

The symbol of the switch generated using Symbol Editor is shown below
![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/Switch%20Symbol.png)

The test bench of the switch is shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/Switch%20test%20bench.png)

The output waveform of the switch circuit is also shown below
![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/Switch%20waveform.png)

# **2-bit DAC**
2-bit DAC is designed using 3 switch circuits
The schematic of the 2-bit DAC is shown below
![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/2-bit%20DAC%20schematic.png)

The symbolic representation of the 2-bit DAC is as shown below
![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/2-bit%20DAC%20symbol.png)

The test bench of the 2-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/2-bit%20DAC%20test%20bench.png)

The output waveform of the 2-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/2-bit%20DAC%20waveform.png)

# **3-bit DAC**
3-bit DAC is designed using two units of 2-bit DAC and one unit of switch as sub-circuit
The schematic of the 3-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/3-bit%20DAC%20schematic.png)

The symbolic representation of the 3-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/3-bit%20DAC%20symbol.png)

The test bench of the 3-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/3-bit%20DAC%20test%20bench.png)

The output waveform of the 3-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/3-bit%20DAC%20waveform.png)

# **4-bit DAC**
4-bit DAC is designed using two units of 3-bit DAC and one unit of switch as sub-circuit
The schematic of the 4-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/4-bit%20DAC%20schematic.png)

The symbolic representation of the 4-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/4-bit%20DAC%20symbol.png)

The test bench of the 4-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/4-bit%20DAC%20test%20bench.png)

The output waveform of the 4-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/4-bit%20DAC%20waveform.png)

# **5-bit DAC**
5-bit DAC is designed using two units of 4-bit DAC and one unit of switch as sub-circuit
The schematic of the 5-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/5-bit%20DAC%20schematic.png)

The symbolic representation of the 5-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/5-bit%20DAC%20symbol.png)

The test bench of the 5-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/5-bit%20DAC%20test%20bench.png)

The output waveform of the 5-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/5-bit%20DAC%20waveform.png)

# **6-bit DAC**
6-bit DAC is designed using two units of 5-bit DAC and one unit of switch as sub-circuit
The schematic of the 6-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/6-bit%20DAC%20schematic.png)

The symbolic representation of the 6-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/6-bit%20DAC%20symbol.png)

The test bench of the 6-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/6-bit%20DAC%20test%20bench.png)

The output waveform of the 6-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/6-bit%20DAC%20waveform.png)

# **7-bit DAC**
7-bit DAC is designed using two units of 6-bit DAC and one unit of switch as sub-circuit
The schematic of the 7-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/7-bit%20DAC%20schematic.png)

The symbolic representation of the 7-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/7-bit%20DAC%20symbol.png)

The test bench of the 7-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/7-bit%20DAC%20test%20bench.png)

The output waveform of the 7-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/7-bit%20DAC%20waveform.png)

# **8-bit DAC**
8-bit DAC is designed using two units of 7-bit DAC and one unit of switch as sub-circuit
The schematic of the 8-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/8-bit%20DAC%20schematic.png)

The symbolic representation of the 8-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/8-bit%20DAC%20symbol.png)

The test bench of the 8-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/8-bit%20DAC%20test%20bench.png)

The output waveform of the 8-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/8-bit%20DAC%20waveform.png)

# **9-bit DAC**
9-bit DAC is designed using two units of 8-bit DAC and one unit of switch as sub-circuit
The schematic of the 9-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/9-bit%20DAC%20schematic.png)

The symbolic representation of the 9-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/9-bit%20DAC%20symbol.png)

The test bench of the 9-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/9-bit%20DAC%20test%20bench.png)

The output waveform of the 9-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/9-bit%20DAC%20waveform.png)

# **10-bit DAC**
10-bit DAC is designed using two units of 9-bit DAC and one unit of switch as sub-circuit
The schematic of the 10-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/10-bit%20DAC%20schematic.png)

The symbolic representation of the 10-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/10-bit%20DAC%20symbol.png)

The test bench of the 10-bit DAC is as shown below

![](https://github.com/shashank2210/10-bit-DAC-using-Synopsys-Custom-Compiler/blob/main/10-bit%20DAC%20test%20bench.png)

The output waveform of the 10-bit DAC is as shown below

![](