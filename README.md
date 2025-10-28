# High Speed Acuator Inspired from Chameleon Tongue

This repository hosts material from my team research project for [24-775 Bio-inspired Robot Design and Experimentation](https://www.meche.engineering.cmu.edu/education/courses/24-775%20.html) (aka *BIRD-E*) course taught by [Prof. Victoria 'Vickie' Webster-Wood](https://www.meche.engineering.cmu.edu/directory/bios/webster-wood-victoria.html) (aka *Prof. Vee-Dub-Dub* 🧩) at [Carnegie Mellon University](https://www.cmu.edu) (CMU).


## 🔥 Motivation [[1]](#references)

*Did you know that a Chameleon can shoot out its tongue upto 2-3 times its body length within a few miliseconds?*

Soft robotic actuators have shown great potential for industrial automation contributing to increased safety and reduced weight. Soft actuators inspired from biological systems have been developed with agreeable resemblance to the naturally observed animal performance such as octopi, lizards, starfishes, caterpillars, etc.

However, so far the actuation speed has not evolved as much as to be directly applicable in a fast-paced factory setting, where small delays cost large sums of money. This has been a major hurdle in the way of mainstream acceptance of soft actuators.

To facilitate the applicability of such actuators, we **proposed a high-frequency soft robotic actuator** which is inspired from the structure and working of a Chameleon’s tongue.

> **Note:** It is worth mentioning that due to obvious constraints that come with a course project; we could only go as far as building a **hard** actuator rather than a soft one. Please refer [Future Work](#future-work).

<figure style="text-align: center;">
    <img src="images\compare.png" alt="compare">
        <figcaption>
            Figure 1: Picture of Chameleon shooting it's tongue at a prey (left), our hard actuator prototype picking a plastic orange (right)
        </figcaption>
</figure>

## 🧭 Overview

A Chameleon can discharge its tongue at rates of $300 – 1500 ms^{-2}$, still considered the highest in any animal. Our prototype tests the spring-like energy storing intralingual sheath structure [[2]](#references) (as shown in Fig. 3) and the ballistic projection mechanism found in most Chameleon species and studies the effect of the same on the shooting speed of the soft actuator.

<figure style="text-align: center;">
    <img src="images\velocity.png" alt="velocity">
        <figcaption>
            Figure 2: Study of dynamics of Chameleon's tongue shooting process [3]
        </figcaption>
</figure>

The tissues within the tongue act like naturally loaded springs, which produce accelerations in the order of $500 m/s^2$, as seen in Fig. 2 [[3]](#references).

<figure style="text-align: center;">
    <img src="images\chameleon_sheaths.png" alt="chameleon_sheaths">
        <figcaption style="text-align: center;">
            Figure 3: Schematic of the cross-section of Chameleon tongue tissues
        </figcaption>
</figure>

## 🤝 Teamwork

Working with a team of four individuals from diverse cultural and professional backgrounds, I took the lead on managing controls (actuators) and budget tracking to ensure we stayed aligned with our goals and financial constraints.

This role required me to:
- Learn quick administration and keep track of **order forms** for materials.
- Coordinate closely with each team member, adapting to different communication styles and leveraging their **unique strengths**.
- Through this experience, I developed strong skills in **conflict resolution**, **financial planning**, and **adaptability under pressure**.
- Navigating challenging moments — such as shifting priorities and resource limitations — taught me the value of **clear communication** in driving a project to success.

### 🎛️ Controls

I modeled the tongue’s dynamics as a spring-mass system — two masses, each connected to a spring — with the distal mass representing the end-effector. This end mass varied depending on whether it was grasping and retracting an object. By simulating the telescopic tissue arrangement found in biological tongues, I was able to determine the spring stiffness necessary to project the robotic tongue by 2 feet. For details, refer [source code](#Prototype_Calc.pdf).

<figure style="text-align: center;">
    <img src="images\spring_mass_system.png" alt="spring_mass_system">
        <figcaption style="text-align: center;">
            Figure 4: A representative model from literature [1]
        </figcaption>
</figure>

### 💰 Bill of Materials and Budget Tracking

<figure style="text-align: center;">
    <img src="images\final_budget.png" alt="final_budget">
        <figcaption style="text-align: center;">
            Figure 5: Budget preadsheet at the end of the project
        </figcaption>
</figure>

## 🚀 Future Work

- Developing a soft robotic actuator capable of operating at high frequencies. This technology could enhance factory automation by enabling gentler and precise object handling with minimal impact.
- Designing an effective control system for this actuator presents an equally compelling engineering challenge.

## 📚 References

$[1]$ Zheng, Z., Wang, K., Wu, X., Zhang, Q. and Li, K., 2018, December. Dynamic analysis of elastic projecting robot inspired by chameleon tongue. In 2018 IEEE International Conference on Robotics and Biomimetics (ROBIO) (pp. 2088-2094). IEEE.

$[2]$ Moulton, D.E., Lessinnes, T., O’Keeffe, S., Dorfmann, L. and Goriely, A., 2016. The elastic secrets of the chameleon tongue. Proceedings of the Royal Society A: Mathematical, Physical and Engineering Sciences, 472(2188), p.20160030.

$[3]$ de Groot, J.H. and van Leeuwen, J.L., 2004. Evidence for an elastic projection mechanism in the chameleon tongue. Proceedings of the Royal Society of London. Series B: Biological Sciences, 271(1540), pp.761-770.

$[4]$ Debray, A., 2011. Manipulators inspired by the tongue of the chameleon. Bioinspiration & biomimetics, 6(2), p.026002.