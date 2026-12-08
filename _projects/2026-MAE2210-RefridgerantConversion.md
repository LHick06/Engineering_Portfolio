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

As part of MAE 2210: Thermodynamics at Cornell University, I analyzed the conversion of an automobile air conditioning system from R-134a to R-1234yf refrigerant. The objective was to determine how changing the refrigerant affects system performance and component design while maintaining the same cooling capacity and operating temperatures.

This project applied thermodynamic principles to a practical automotive engineering problem, emphasizing energy efficiency, system performance, and mechanical design considerations.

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
Nulla et magna urna. Morbi a ipsum sollicitudin, rhoncus risus volutpat, ultricies nunc. Quisque mollis finibus ante id imperdiet. Quisque vehicula elit sit amet felis facilisis fermentum.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

I was inspired by this old radio when I made this rendering:

![Photo of old radio]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.
