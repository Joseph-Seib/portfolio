---
layout: project
title: Car Air Conditioning Change from Refrigerant R-134a to R-1234yf
description: Class project with Thermodynamic Analysis
technologies:
  - Thermodynamics
  - Excel
  - Refrigerant Property Tables
  - Heating/Cooling Cycles
featured: false   # change to true to always show this project on your home page
image: /assets/images/Thermo_coverpic.jpg
imagealt: Pressure-Enthalpy Diagram for Refrigerant Cycle
---

As part of a class project for thermodynamics, I redesigned an automobile air-conditioning system to use R-1234yf instead of R-134a. I demonstrated my knowledge of thermodynamic refrigeration cycles and also the use of Excel spreadsheets for creating data tables. I solved this problem with a given-find-analyze format, ensuring a seamless flow to investigate all parts of the task.

This is how I solved the problem step by step.
**The project description, my assumptions, and the given data for refrigerant R-134a:**
![Requirements, descriptions, assumptions, data]({{ '/assets/images/thermo_givens.jpg' | relative_url }})


**Handwritten calculations for refrigerant R-1234yf states and processes:**
![Handwritten Calculations for the Problem]({{ '/assets/images/My_Analysis.jpg' | relative_url }})


**Refrigerant R-1234yf State Data Table:**
![R-1234yf Data Table]({{ '/assets/images/refrig_data.jpg' | relative_url }})


**Comparing R-134a with R-1234yf:**
![Comparison Table]({{ '/assets/images/actual_comp_table.jpg' | relative_url }})


It is important to note that changing refrigerant may require changes to the compressor and expansion valve even when the cooling capacity and evaporator temperature are unchanged. This is caused by R-1234yf's different thermodynamic properties, requiring it to have a much larger mass flow rate and compressor inlet volumetric flow rate, up 33.6% and 14.5% respectively. Because the evaporator has 33.6% more mass flow, the internal pressure of the evaporator must increase, and in this case did by 2.9%. On the other hand, the compressor displacement also increased by 14.5%, causing the condenser pressure to decrease by 1.3%, since the displacement offset the volumetric flow rate.

**Discussing the changes required to convert the system**
In the compressor, the mass flow increased by more than the inlet volumetric flow rate, so the compressor has to process more refrigerant than before and also requires more input power just to have a lower coefficient of performance.
The expansion valve has a 33.6% in mass flow as well.
The conndenser is rather unchanged in terms of heat rejection, as it only increased by 2.3%
As a result, the air conditioning unit with the new refrigerant (R-1234yf) has a lower coefficient of performance and requires a larger mass flow rate and volumetric flow rate to maintain the same evaporator cooling capacity and evaporatore temperature.
With that said, my redesign using R-1234yf is a much better choice than the original which used R-134a. Yes, there is a -9.4% toll on the performance, but that comes with a Global Warminjg Potential that is 357.5 times lower than the original design. Therefore, R-1234yf is a much butter option as it is hundreds of times more environmentally friendly.