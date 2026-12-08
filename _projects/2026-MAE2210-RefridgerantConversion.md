---
layout: project
title: Air Conditioning Refrigerant Conversion
description: Thermodynamic analysis and redesign of an automotive air conditioning system using R-1234yf refrigerant.
technologies:
  - Engineering Thermodynamics
  - Microsoft Excel
  - Thermodynamic Property Tables
featured: true   # change to true to always show this project on your home page
image: /assets/images/acsystem.jpg
imagealt: Diagram of an automotive vapor-compression refrigeration cycle showing the compressor, condenser, expansion valve, and evaporator.
---

## Project Overview

As part of MAE 2210: Thermodynamics, I was tasked with analyzing the conversion of an automobile air conditioning system from R-134a to R-1234yf refrigerant. The objective was to determine how changing the refrigerant affects system performance and component design while maintaining the same cooling capacity and operating temperatures.

This project applied thermodynamic principles to a real world automotive engineering problem, which highlighted concepts such as energy efficiency, system performance, and mechanical design considerations.

## Design Requirements

Both of the refrigeration systems were evaluated under the exact same operating conditions to isolate the effects of changing refrigerants. These operating conditions are as follows:

- Evaporator cooling capacity: 6.50 kW 
- Evaporator temperature: 5°C 
- Condenser temperature: 50°C 
- Compressor isentropic efficiency: 75% 
- Compressor inlet superheat: 0 K 
- Condenser outlet subcooling: 0 K 
- Isenthalpic expansion valve 
- Steady-state operation

The system that we analyzed this conversion on operates using a conventional refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator.

## Part A: Determine the R-1234yf operating pressures 

Using the R-1234yf saturated-temperature property tables, I determined the evaporator and condenser operating pressures. I then calculated the compressor pressure ratio and compared it with the original R-134a system.

![Part A operating pressure calculations]({{ "/assets/images/PartA.jpeg" | relative_url }})

The conversion resulted in a higher evaporator pressure and a lower condenser pressure, which reduced the compressor pressure ratio by about 4.09%.

## Part B: Determine the four thermodynamic states

For this part, I determined the enthalpy, entropy, specific volume, and phase of the refrigerant at each of the thermodynamic states that the refridgeration cycle goes through.

An important finding I had during this part was that the theoretcial isentropic compressor outlet fell in the two-phase region. This was different from the actual compressor outlet which was a superheated vapor. Finding this required me to apply the refridgerant quality relationships and compressor isentropic efficiency to fully determine the actual discharge enthalpy.

 ![Part B thermodynamic state calculations and temperature-entropy diagram]({{ "/assets/images/PartB.jpeg" | relative_url }})

## R-1234yf State Table

The calculated thermodynamic properties solved for in Part B are displayed in the state table below. These properties are organized into the table to be used in later performance calculations. 

![R-1234yf thermodynamic state table and additional refrigerant properties]({{ "/assets/images/StateTable.jpeg" | relative_url }})

## Part C: R-1234yf system performance

Using the therodynamic properties and steady-state energy balances I calculated in previous parts, I determined the performance of the new refridgeration system involving R-1234yf.

These performance qualities included the refridgeration effect, required refridgerant mass flow rate, compressor power, cooling coefficient of performance (COP), condensor heat rejection, compressor inlet volumetric flow rate.

![Part C refrigeration system performance calculations]({{ "/assets/images/PartC.jpeg" | relative_url }})

The redesigned system was able to maintain the required cooling capacity of 6.50 kW while requiring about 1.978 kW of compressor power and achieving a cooling COP of 3.286.

## Part D: Evaluation of the Conversion

After calculation the performance qualities of the R-1234yf system, I compared the results with the R-134a baseline quantities. This allowed the calculate the changes in operation conditions and energy consumption.

![Part D percentage changes and compressor displacement calculations]({{ "/assets/images/PartD.jpeg" | relative_url }})

## Performance Comparison

The table below compares the performance of both the original and redesigned cooling system.

![R-134a versus R-1234yf performance comparison table]({{ "/assets/images/Comparison Table.jpeg" | relative_url }})

## Engineering Discussion

Although, during the redesign, the cooling capacity and operating temperatures remain the same, converting the air-conditioning system from R-134a to R-1234yf requires many more considerations to the system setup and parts due to the different thermodynamic properties of the refridgerants.

Since R-1234yf has a lower refridgeration effect per unit mass, it requires a 33.65% increase in refrigerant mass flow rate to maintain the same cooling capacity. This then results in a 14.62% increase in the required compressor displacement, if we continue to assume the compressor speed and volumetric efficiency remain constant. This change would likely lead to a need for a change in the expansion valves size or calibration due to increased mass flow and different operation pressures

Additionally, the compressor of the redesigned system requires about 10.50% more power, resulting in a 9.48% reduction in cooling COP. Also, the condenser must reject 2.27% more heat, which would require changes to its heat-transfer capacity. These results demonstrate that replacing a refridgerant of a cooling system will likely require many more modifications even if some components stay the same.

## Conclusion

My analysis of this problem deemed that replacing a refridgeration typically cannot be a direct substitution. Although quantities like the cooling capacity and operation temperatures can remain constant, differences in the refridgerant properties can result in changes to compressor displacement, power consumption, and mass flow rate. These differences would be cause more further system changes to its components and settings, not just a simple substitution.

Through this project I was able to develop a better understanding of how thermodynamic properties can influence the mechanical components chosen for specific designs, and how substitutions of those components may alter a significant portion of the system. I also gained experience in applying the theoretcial thermodynamic pricnipals we learned in class to a real life engineering problem.