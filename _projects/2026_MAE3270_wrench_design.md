---
layout: project
title: Torque Wrench Design
description: Designing Torque Wrench Based on Given Criteria
technologies: Fusion 360, MATLAB, Ansys FEM
image: /assets/images/torque_wrench.png
---

#### The Baseline Design
##### Results

*<u>Results from Hand Calculation of Base Design</u>*

The base design is a set of dimensions and material properties given as part of the assignment. Using a MATLAB script I wrote, the performance of this design is calculated via hand calculations. The constraints taken into consideration were: max deflection, factor of safety (for yield, fracture, and fatigue), and environmental factors (cost, machinability, recyclability, etc.). The governing equations used for this analysis are as follows:

* **Area moment of inertia (rectangular cross section):**
  
  $$I = \frac{b h^3}{12}$$

* **Applied load from torque rating:**
  
  $$P = \frac{T}{L}$$

* **Maximum bending normal stress:**
  
  $$\sigma_{\max} = \frac{T h}{2 I}$$

* **Factors of safety (yield, crack growth / fracture, and fatigue):**
  
  $$X_o = \frac{\sigma_o}{\sigma_{\max}}, \qquad K_I = F \sigma_{\max} \sqrt{\pi a}, \qquad X_k = \frac{K_{IC}}{K_I}, \qquad X_s = \frac{\sigma_a}{\sigma_{\max}}$$

* **Maximum deflection:**
 
  $$\delta_p = \frac{P L^3}{3 E I}$$

* **Volume, weight, and material cost:**
  
  $$V = L b h, \qquad W = V \rho, \qquad C_{\text{mat}} = W \cdot c_{\text{lb}}$$

For the baseline design, I have reported the maximum normal stress (ignoring any stress concentrations) and the maximum deflection below:

$$\sigma_{\max} = \text{35.56 ksi}$$

$$\delta_p = \text{0.4214 in}$$

The MATLAB script used for this is below:

```python
    % MAE 3270 Final HW Design Project: Torque Wrench
    % Ethan Moger (ejm349)

    % Input geometric constants, material constants, and other constants
    L=16; % inches
    h=0.45; % inches
    b=0.5; % inches
    E=32*10^6; % psi
    sigma_u=370*10^3; % ultimate strength (psi)
    K_IC=15*10^3; % fracture toughness (psi-in^.5)
    sigma_a=150*10^3; % allowable stress for given N_hat
    material_name='M42 Steel';
    rho=0.29; % density (pounds per cubic inch)
    cost=6; % dollars per pound
    fresh_water_resistance='acceptable';
    machinability='average';
    recyclable='yes';

    % Change formula if needed (different geometric shape)
    I=b*h^3/12; % in^4
    F=1.12; % geometric factor; chosen based on design

    % Given constants (not to be changed)
    a=0.04; % inches; crack length
    T=600; % in-lbf; specific torque rating on torque wrench
    X_o_needed=2; % yield factor of safety
    X_k_needed=2; % safety factor for crack growth
    X_s_needed=1.5; % fatigue stress safety factor
    x_p_needed=1; % inches; max deflection at T=600 in-lbf
    N_hat=10^5; % cyles

    % Calculate max stress
    sigma_max=T*h/(2*I);

    % Calculate safety factor against yielding
    X_o=sigma_u/sigma_max;

    % Calculate safety factor against crack growth
    K_I=F*sigma_max*sqrt(pi*a);
    X_k=K_IC/K_I;

    % Calculate safety factor for fatigue stress
    X_s=sigma_a/sigma_max;

    % Calculate corresponding point load P
    P=T/L;

    % Calculate maximum deflection (deflection in handle)
    x_p=P*L^3/(3*E*I);

    % Calculate volume
    volume = L*b*h; % cubic inches
    weight = volume*rho; % pounds
    material_cost = weight*cost; % dollars

    % Summarize results nicely-------------------------------
    fprintf('\n=== Torque Wrench Design Summary ===\n');
    fprintf('\nStress and deflection analysis');
    fprintf('\nMaterial: %s\n', material_name);

    % Point load P
    fprintf('Point load P: %.2f lbf\n', P);

    % Max bending stress
    fprintf('Max bending stress: %.2f ksi\n', sigma_max/1000);

    % Yield safety factor
    if X_o >= X_o_needed
        fprintf('[PASS] Yield (strength) FOS: %.2f\n', X_o);
    else
        fprintf('[FAIL] Yield (strength) FOS: %.2f\n', X_o);
    end

    % Fracture / crack growth safety factor
    if X_k >= X_k_needed
        fprintf('[PASS] Crack growth FOS: %.2f\n', X_k);
    else
        fprintf('[FAIL] Crack growth FOS: %.2f\n', X_k);
    end

    % Fatigue stress safety factor
    if X_s >= X_s_needed
        fprintf('[PASS] Fatigue stress FOS: %.2f\n', X_s);
    else
        fprintf('[FAIL] Fatigue stress FOS: %.2f\n', X_s);
    end

    % Maximum deflection
    if x_p >= x_p_needed
        fprintf('[PASS] Max deflection: %.4f in\n', x_p);
    else
        fprintf('[FAIL] Max deflection: %.4f in\n', x_p);
    end

    % Overall pass/fail check
    all_passed = (X_o >= X_o_needed) && (X_k >= X_k_needed) && ...
        (X_s >= X_s_needed) && (x_p >= x_p_needed);

    fprintf('\nOverall Design Status: ');
    if all_passed
        fprintf('[PASS] All requirements\n');
    else
        fprintf('[FAIL] One or more requirements\n');
    end

    % Material and manufacturing information
    fprintf('\nMaterial and manufacturing information\n');
    fprintf('Weight: %.4f lb\n', weight);
    fprintf('Material cost: $%.2f\n', material_cost);
    fprintf('Fresh water resistance: %s\n', fresh_water_resistance);
    fprintf('Machinability: %s\n', machinability);
    fprintf('Recyclable: %s\n', recyclable);
```

The output is shown below: 

![Shaded rendering of earlier version]({{ "/assets/images/base_output.png" | relative_url }}){: style="display:block; margin:0 auto; width:400px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 1: MATLAB Script Output for Baseline Design
</p>

*<u>Results from FEM Calculation of Base Design</u>*

Utilizing the instructions and CAD file provided of the baseline design, the FEM results are shown below:

![Shaded rendering of earlier version]({{ "/assets/images/stress_out.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 2: Ansys FEM Normal Stress Result for Baseline Design
</p>

![Shaded rendering of earlier version]({{ "/assets/images/stress_in.png" | relative_url }}){: style="display:block; margin:0 auto; width:400px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 3: Ansys FEM High Normal Stress from Concentration Factors
</p>

![Shaded rendering of earlier version]({{ "/assets/images/deflection.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 4: Ansys FEM Deflection Result for Baseline Design
</p>

Thus, as shown above, we can see that:

$$\sigma_{\max} = \text{96.156 ksi}$$

$$\delta_p = \text{0.4667 in}$$

##### Questions

*<u>How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?</u>*

Comparing the value for maximum normal stress between the FEM and hand calculations shows that there is a large difference between the two. More specifically, the percent difference is as follows:

$$\left| \frac{\sigma_{\max,\text{hand}} - \sigma_{\max,\text{FEM}}}{\frac{\sigma_{\max,\text{hand}} + \sigma_{\max,\text{FEM}}}{2}} \right| \times 100\% = \left| \frac{35.56 - 96.156}{\frac{35.56 + 96.156}{2}} \right| \times 100\% = 92.01\%$$

A percent difference of 92.01% indicates essentially no agreement between the two values. The main reason these values differ by so much is due to stress concentrations. The hand calculations model the beam as a uniform rectangular beam under pure bending, ignoring stress concentrations. A real torque wrench model includes geometric discontinuities and sharp corners, such as where the driver meets the main shaft. This leads to extremely large stresses at this corner as shown in Figure 3. This creates the much higher maximum normal stress captured by the FEM but not the hand calculations -- explaining the difference. It is worth noting that using the probe feature in the handle of the wrench around the driver, the stress read is 35.51 ksi, which is much closer to the hand calculation prediction. This further shows that the stress concentrations are the reason why there is such a large percent difference.

*<u>How do the FEM and hand calculated displacements compare? If they differ, why?</u>*

Comparing the displacement values shows that there is a small difference between the two. The percent difference is as follows:

$$\left| \frac{\delta_{p,\text{hand}} - \delta_{p,\text{FEM}}}{\frac{\delta_{p,\text{hand}} + \delta_{p,\text{FEM}}}{2}} \right| \times 100\% = \left| \frac{0.4214 - 0.4667}{\frac{0.4214 + 0.4667}{2}} \right| \times 100\% = 10.20\%$$

A percent difference of ~10% indicates strong agreement between the FEM and hand calculation values. Notice that the FEM value is slightly larger. This is likely due to a few reasons. Firstly, the hand calculation neglects effect of any shear stresses, while the FEM considers them. This causes the FEM to predict a larger deflection. Secondly, the hand calculations assume the handle is clamped at the end while the FEM was created such that the drive is clamped. These different boundary conditions further contribute to the difference observed, and cause the FEM result to be larger. Nevertheless, the hand calculation is still very accurate as seen through this small percent difference.

#### My Design
##### Results

*<u>Process of Developing my Own Design</u>*

To generate my own design that meets the given criteria, the MATLAB script shown above was iteratively used with different geometries (adjusting moment of inertia accordingly) and different materials. This was continued until a design that was sufficiently strong, could displace enough, was relatively light weight, cheap, environmentally adept, and machinable was created. 

Because I chose a design that has a shaft with circular cross section and then switches to rectangular where the driver is attached, I needed to decide which cross-section to model in the MATLAB script to get an idea of if it meets requirements before proceeding with FEM. Because there are two different cross-sections, I modeled a bar that has the two cross sections over the whole length independently, to confirm both meet all of the requirements. The advantage of then combining them is to reduce weight/cost, increase deflection, but maintain strength in comparison to a purely square cross section. After multiple iterations, the final results and dimensions of this are below:

![Shaded rendering of earlier version]({{ "/assets/images/final_design_results.png" | relative_url }}){: style="display:block; margin:0 auto; width:400px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure XX: MATLAB Script Output for Final Design Pure Square Cross-Section
</p>

For the following dimensions:

- $L = 20\text{ in}$
- $h = 0.40\text{ in}$
- $b = 0.40\text{ in}$

![Shaded rendering of earlier version]({{ "/assets/images/circular_results.png" | relative_url }}){: style="display:block; margin:0 auto; width:400px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure XX: MATLAB Script Output for Final Design Pure Circular Cross-Section
</p>

For the following dimensions:

- $L = 20\text{ in}$
- $r = 0.23\text{ in}$

Note: because a bar of purely one of the two cross-sections meets all requirements in both cases, I expect a combination of the two will as well. The advantage of combining them is it will reduce weight and cost in comparison to the square cross section as well as increase deflection, while also providing more strength in comparison to purely circular cross-section. It is a favorable average of the two. 

Below I display a CAD model with more in-depth dimensioning, explain how the material was chosen, show the FEM analysis, and provide a summary of performance.

*<u>Images of CAD Model with Dimensions</u>*

XX

*<u>Material Used and its Properties</u>*

First, I will describe how I went about choosing my material. In lecture, given our constraints, we found material indices that could help with initial material screening. What was derived is that we want to maximize the following values:

$$M_1 = \frac{\sigma_o}{E}$$

$$M_2 = \frac{K_{IC}}{E}$$

So, I went to Granta and created my own material subset: alloy steels, carbon steels, and tool steels. I then plotted these two values on the X and Y axes to determine which metals maximized them. The plot is shown below: 

![Shaded rendering of earlier version]({{ "/assets/images/two_indicies.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure XX: Granta Chart of Two Material Indices
</p>

Then, using the same subset, I plotted the first material index (involving yield) and the cost per unit volume of the material. The plot is shown below: 

![Shaded rendering of earlier version]({{ "/assets/images/index_cost.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure XX: Yield Strength Index vs. Cost per Unit Volume
</p>

Lastly, I plotted the same material index (involving yield) and the density of the material. The plot is shown below:

![Shaded rendering of earlier version]({{ "/assets/images/index_density.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure XX: Yield Strength Index vs. Density
</p>

From these plots, I narrowed my material options to: Low Alloy Steel, 300M (high carbon), quenched & tempered and Tool steel, AISI A7 (air-hardening cold work). They balance high values for the material indices above (high strength), high ductility, and relatively low cost and weight.

Note: because I am using ductile metals, the yield failure will be considered instead of brittle failure.

I then selected Low Alloy Steel, 300M (high carbon), quenched & tempered as the material I wanted to use. As seen in the plots, it has a slightly larger value for the second index, a lower price, and only a slightly higher density. Furthermore, the tool steel had a bad machinability rating while the alloy steel had a good machinability rating. Both are recyclable and have acceptable fresh water corrosion resistance.

The relevant mechanical properties for Low Alloy Steel, 300M (high carbon), quenched & tempered from Granta are:

$$E = 30.5 \times 10^6 \text{ psi}$$

$$\sigma_o = 254 \text{ ksi}$$

$$\nu = 0.333$$

$$K_{IC} = 52 \text{ ksi}\cdot\text{in}^{0.5}$$

$$\sigma_a = 160 \text{ ksi}$$

$$\rho = 0.284 \text{ lb/in}^3$$

$$c = 0.925 \text{ USD/lb}$$

Note: fatigue strength is at $10^5$ cycles; material is recyclable; material has good machinability; material is fresh water corrosion resistant.

*<u>Diagram of How Loads and Boundary Conditions were Applied in FEM Model</u>*

XX

*<u>Contour Plot of Maximum Normal Stresses from FEM</u>*

XX

*<u>Summary of Results from FEM Calculation</u>*

XX

*<u>Weight, Cost, and Summary of Environmental Performance of Design</u>*

XX

##### Reflection

*<u>What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?</u>*

XX

*<u>What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?</u>*

XX

*<u>Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?</u>*

XX

*<u>As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?</u>*

XX