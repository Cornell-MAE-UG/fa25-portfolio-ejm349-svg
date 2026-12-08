---
layout: project
title: Torque Wrench Design
description: Designing Torque Wrench Based on Given Criteria
technologies: Fusion 360, MATLAB, Ansys FEM
image: /assets/images/torque_wrench.png
---

Note: I completed this project on my own without a partner.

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

The MATLAB script used for this is below (baseline values):

```python
    % MAE 3270 Final HW Design Project: Torque Wrench
    % Ethan Moger (ejm349)

    % Input geometric constants, material constants, and other constants
    L=16; % inches
    h=0.45; % inches
    b=0.5; % inches
    E=32*10^6; % psi
    sigma_o=370*10^3; % yield strength (psi)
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
    N_hat=10^5; % cycles

    % Calculate max stress
    sigma_max=T*h/(2*I);

    % Calculate safety factor against yielding
    X_o=sigma_o/sigma_max;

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

A percent difference of ~10% indicates strong agreement between the FEM and hand calculation values. Notice that the FEM value is slightly larger. This is likely due to a few reasons. Firstly, the hand calculation neglects the effect of any shear stresses, while the FEM considers them. This causes the FEM to predict a larger deflection. Secondly, the hand calculations assume the handle is clamped at the end while the FEM was created such that the drive is clamped. These different boundary conditions further contribute to the difference observed, and cause the FEM result to be larger. Nevertheless, the hand calculation is still very accurate as seen through this small percent difference.

#### My Design
##### Results

*<u>Process of Developing my Own Design</u>*

To generate my own design that meets the given criteria, the MATLAB script shown above was iteratively used with different geometries (adjusting moment of inertia accordingly) and different materials. This was continued until a design that was sufficiently strong, could displace enough, was relatively light weight, cheap, environmentally adept, and machinable was created. 

Because I chose a design that has a shaft with circular cross section and then switches to rectangular where the driver is attached, I needed to decide which cross-section to model in the MATLAB script to get an idea of if it meets requirements before proceeding with FEM. Because there are two different cross-sections, I modeled a bar that has the two cross sections over the whole length independently, to confirm both meet all of the requirements. The advantage of then combining them is to reduce weight/cost, increase deflection, improve ergonomics, but maintain strength by getting a mix of the properties of the two cross-sections. After multiple iterations, the final results and dimensions of this are below:

![Shaded rendering of earlier version]({{ "/assets/images/final_design_results.png" | relative_url }}){: style="display:block; margin:0 auto; width:400px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 5: MATLAB Script Output for Final Design Pure Square Cross-Section
</p>

For the following dimensions:

- $L = 20\text{ in}$
- $h = 0.40\text{ in}$
- $b = 0.40\text{ in}$

![Shaded rendering of earlier version]({{ "/assets/images/circular_result.png" | relative_url }}){: style="display:block; margin:0 auto; width:400px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 6: MATLAB Script Output for Final Design Pure Circular Cross-Section
</p>

For the following dimensions:

- $L = 20\text{ in}$
- $r = 0.23\text{ in}$

Note: because a bar of purely one of the two cross-sections meets all requirements in both cases, I expect a combination of the two will as well. The advantage of combining them is it will reduce weight and cost in comparison to the circular cross section as well as increase deflection, while also providing more strength in comparison to purely circular cross-section. It is a favorable average of the two. 

Below I display a CAD model with more in-depth dimensioning, explain how the material was chosen, show the FEM analysis, and provide a summary of performance.

*<u>Images of CAD Model with Dimensions</u>*

Below I have attached multiple figures of my CAD model. The first shows an overall image of the design in 3D. The second is a drawing I created in Fusion with all the relevant dimensions labeled. Most notably, it begins with a circular cross section of radius 0.23in, and then over a 1in length is lofted to a square cross section of length 0.4in. The drive is identical to the baseline design, and its centered distance L is 20in. 

![Shaded rendering of earlier version]({{ "/assets/images/custom_cad_wrench.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 7: Custom Fusion 360 Torque Wrench CAD Model
</p>

![Shaded rendering of earlier version]({{ "/assets/images/custom_cad_wrench_drawing.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 8: Custom Fusion 360 Torque Wrench Dimensioned Drawing
</p>

*<u>Material Used and its Properties</u>*

First, I will describe how I went about choosing my material. In lecture, given our constraints, we found material indices that could help with initial material screening. What was derived is that we want to maximize the following values:

$$M_1 = \frac{\sigma_o}{E}$$

$$M_2 = \frac{K_{IC}}{E}$$

So, I went to Granta and created my own material subset: alloy steels, carbon steels, and tool steels. I then plotted these two values on the X and Y axes to determine which metals maximized them. The plot is shown below: 

![Shaded rendering of earlier version]({{ "/assets/images/two_indicies.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 9: Granta Chart of Two Material Indices
</p>

Then, using the same subset, I plotted the first material index (involving yield) and the cost per unit volume of the material. The plot is shown below: 

![Shaded rendering of earlier version]({{ "/assets/images/index_cost.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 10: Yield Strength Index vs. Cost per Unit Volume
</p>

Lastly, I plotted the same material index (involving yield) and the density of the material. The plot is shown below:

![Shaded rendering of earlier version]({{ "/assets/images/index_density.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 11: Yield Strength Index vs. Density
</p>

From these plots, I narrowed my material options to: Low Alloy Steel, 300M (high carbon), quenched & tempered and Tool steel, AISI A7 (air-hardening cold work). They balance high values for the material indices above (high strength), high ductility, and relatively low cost and weight.

Note: because I am using ductile metals, the yield failure will be considered instead of brittle failure.

I then selected Low Alloy Steel, 300M (high carbon), quenched & tempered as the material I wanted to use. As seen in the plots, it has a slightly larger value for the second index, a lower price, and only a slightly higher density. Furthermore, the tool steel had a bad machinability rating while the alloy steel had a better machinability rating (moderate/good according to Granta). Both are recyclable and have acceptable fresh water corrosion resistance.

The relevant mechanical properties for Low Alloy Steel, 300M (high carbon), quenched & tempered from Granta are:

$$E = 30.5 \times 10^6 \text{ psi}$$

$$\sigma_o = 254 \text{ ksi}$$

$$\nu = 0.333$$

$$K_{IC} = 52 \text{ ksi}\cdot\text{in}^{0.5}$$

$$\sigma_a = 160 \text{ ksi}$$

$$\rho = 0.284 \text{ lb/in}^3$$

$$c = 0.925 \text{ USD/lb}$$

Note: fatigue strength is at $10^5$ cycles; material is recyclable; material has moderate/good machinability; material is fresh water corrosion resistant.

*<u>Diagram of How Loads and Boundary Conditions were Applied in FEM Model</u>*

The boundary conditions applied are very similar to the ones chosen in the baseline design. The displacement condition of the drive is identical -- setting deflection equal to zero in all coordinate directions. The force application (not magnitude) is also identical, applied over the surface and equal to the given torque of 600 lbf(in) divided by the moment arm of 20in. Because the moment arm in this design is longer (20in) the applied force is lower to create the same moment. More specifically, it is 30lbf to still create the same 600 lbf(in) moment. An image is below:

![Shaded rendering of earlier version]({{ "/assets/images/custom_fem_bcs.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 12: Custom Torque Wrench Ansys FEM Boundary Conditions (Yellow, Zero Displacement; Red, 30lbf Force Over Area)
</p>

*<u>Contour Plot of Maximum Normal Stresses from FEM</u>*

A contour plot of the maximum normal stress is shown below. Notice that the maximum normal stress is slightly lower than from the baseline, implying the stress concentrations have been slightly reduced. Further, you can see a probe of a stress within the material at roughly the location of maximum stress (where stress concentrations are not present). It can be seen that this value is very comparable to the ones calculated in my hand calculations (MATLAB) above.

![Shaded rendering of earlier version]({{ "/assets/images/custom_fem_normal.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 13: Custom Torque Wrench Ansys FEM Maximum Normal Stress
</p>

*<u>Summary of Results from FEM Calculation</u>*

Above the contour plot of normal stress in the wrench was provided. Below I have provided the plot of deflection in the wrench as well. 

![Shaded rendering of earlier version]({{ "/assets/images/custom_fem_deflect.png" | relative_url }}){: style="display:block; margin:0 auto; width:600px;"}

<p style="text-align:center; font-style:italic; margin-top:4px;">
Figure 14: Custom Torque Wrench Ansys FEM Maximum Deflection
</p>

Thus, we can see that the maximum values are:

$$\sigma_{\max} = \text{93.367 ksi}$$

$$\delta_p = \text{1.2759 in}$$

The torque wrench sensitivity from FEM is $2.13 \times 10^{-3}\text{ in/(in}\cdot\text{lbf)}$ (or $1.2759\text{ in}$ of deflection at $600\text{ in-lbf}$). This meets the minimum $1\text{ in}$ deflection requirement at rated torque.

Note: just like with the baseline design, the deflection value is very accurate (slightly larger than the MATLAB prediction above for the same reasons mentioned previously) and the normal stress value is far larger than the predicted due to stress concentrations. However, looking at the probed value at the assumed location for maximum normal stress ignoring concentrations, it is very similar to the MATLAB's predicted value.

Because in this design we are ignoring stress concentrations for our analysis (an idealization), the factors of safety from the MATLAB above are accurate, and the design still passes all of the constraints (just like with the baseline design). In a more complete analysis, these stress concentrations would be considered.

*<u>Weight, Cost, and Summary of Environmental Performance of Design</u>*

In the MATLAB calculations above, estimates for the weight and cost were made with the constant cross-section shapes (circular and square). However, a more accurate method is finding the volume and weight of the design from Fusion after assigning the correct material. Doing so yielded the following values:

* **Weight:** $0.995\text{ lbf}$
* **Volume:** $3.504\text{ in}^3$

This yields a total cost of:

$$C = (0.995\text{ lbf})(0.925\text{ USD/lbf}) = \$0.920375 \approx \$0.92$$

Note: these are very similar to the values derived from the MATLAB calculations.

The remaining material properties are all determined from Granta. As mentioned previously, the material is recyclable, has moderate/good machinability, and has 'acceptable' fresh water corrosion resistance. Thus, the material meets all of the environmental constraints of the problem, as well as all factors of safety, deflection, while having low weight and low cost. The results of the MATLAB and FEM agree in this regard. Hence, this design meets all of the defined constraints.

##### Reflection

*<u>What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?</u>*

Beyond raw material cost and recyclability, I would consider the amount of material being wasted in the machining process. Although the geometry here is relatively simple, it is still a prominent factor when scaling production volume. Furthermore, energy consumption and tooling wear from manufacturing would also need to be considered. I would also consider applying surface coating to help with better corrosion protection and increase the quality of the product, while also keeping shipping weight in mind. 

For safety and aesthetics, I would add a slip-resistant handle that is ergonomic for the user, ensure rounded edges to prevent hand lacerations under load, and add clear torque markings on the torque dial for a favorable user experience. Lastly, I would print clearly the maximum rated torque for the wrench on the dial to ensure a user does not attempt to go over that and prevent failure of the device. These are just a few more of the many factors at play.

*<u>What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?</u>*

Further information I would need includes: detailed modeling of the ratchet/drive head, fatigue life under a variety of amplitude loadings, the effect of stress concentrations and how to mitigate them through filleting and geometric changes. Also, I would need to learn more about manufacturing and how to design for manufacturability and assembly. When producing torque wrenches at scale, they need to be optimized for this process while being at a reliably high quality. I would need to create assembly instructions, toolpath planning, and learn more of the business side of operations. Information such as manufacturing cost and speed would be needed and the skills to optimize these are crucial.

*<u>Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?</u>*

I would start by talking to experienced machinists. This could include friends that work in the machine shop at Cornell, the staff in the shop, professors, and people from my hometown that I know have connections to that industry. Beyond leaning on the help of connections I have, primarily through Cornell, I could also reference ASME standards for torque tools, machinery handbooks by going to a library, or vendor tooling catalogs to take inspiration from. Overall, I would focus on trying to gain help from people I know that have experience in the field and learn from them, or reference various handbooks/standards produced by credible organizations.

*<u>As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?</u>*

Not only materials and manufacturing methods, but all subjects in engineering are continuously changing and developing. If an engineer does not have the skill of being a lifelong learner, they are going to fall behind in this regard, limiting their effectiveness as an engineer in the first place. Being an enthusiastic learner is critical in just about every engineering endeavor. Whether it be starting a new job, learning from colleagues, or trying to implement new technology to benefit your product, these all require the ability to adapt and learn. 

Thus, I envision myself approaching continuous learning in the same way I do currently at Cornell: to go into problems with an open mind, try to learn from others, and embrace new changes in the field and understanding how I can use them to my advantage. When a partner on a group project makes a specific design decision or assumption that I find impressive or helpful, instead of taking it at face value, I try to understand where they came to that conclusion so I can learn from them. Practicing this skill now, and others similar to it, will make it far easier to continue implementing in my future career.