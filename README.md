# Rumor Spread Simulation – MATLAB App Designer

## Project Overview

An interactive simulation application developed using MATLAB and MATLAB App Designer to model, analyze, and visualize rumor propagation within large populations.

The project applies stochastic simulation and probabilistic modeling to investigate how population size, random interactions, transmission probability, and stopping conditions influence information dissemination over time.

## Project Objectives

- Simulate rumor propagation across populations of 1,000 and 10,000 participants.
- Model probabilistic information transmission within four randomly generated groups.
- Analyze the impact of population size and group distribution.
- Identify the time required to reach 10% and 50% population awareness.
- Visualize rumor propagation through an interactive graphical user interface.

## Technologies Used

| Technology | Purpose |
|---|---|
| MATLAB | Simulation and algorithm implementation |
| MATLAB App Designer | Graphical user interface development |
| Stochastic Simulation | Probabilistic modeling |
| Random Sampling | Participant distribution and interaction modeling |
| MATLAB Plotting | Data visualization and performance analysis |

## Simulation Methodology

1. Accept the population size and simulation duration through the graphical user interface.
2. Randomly distribute participants into four groups.
3. Assign one initial rumor spreader to each group.
4. Simulate random interactions within each group at one-minute intervals.
5. Apply a 50% probability of rumor transmission.
6. Track participants who receive the rumor.
7. Apply a stopping rule when participants receive the rumor twice.
8. Record group-level and population-level statistics.
9. Visualize rumor propagation and participants who stop spreading the rumor.

## Application Features

- Interactive graphical user interface
- Configurable population size
- Configurable simulation duration
- Randomized participant grouping
- Probability-based rumor transmission
- Group-level statistical analysis
- Population-level statistical analysis
- Awareness threshold tracking
- Graphical visualization of rumor propagation
- Identification of participants who remain unaware of the rumor

## Experimental Results

The simulation was evaluated using populations of 1,000 and 10,000 participants.

The following values are representative results reported in the academic project report.

| Evaluation Metric | 1,000 Participants | 10,000 Participants |
|---|---:|---:|
| Awareness at 10 minutes | 9% | 1.21% |
| Awareness at 30 minutes | 94.7% | 92.59% |
| Awareness at 60 minutes | 98.5% | 99.19% |
| Time to reach 10% awareness | 11 min | 16 min |
| Time to reach 50% awareness | 18 min | 22 min |

Results may vary between simulation runs because participant distribution and interactions are randomized.

## Key Findings

- Rumor propagation initially increases slowly before entering a rapid growth phase.
- Population size and group distribution influence the speed of information dissemination.
- The stopping rule limits continued rumor transmission.
- Both reported population scenarios reached more than 98% awareness within 60 minutes.

## Repository Structure

```text
Rumor-Spread-Simulation-MATLAB-App-Designer/
│
├── 00.Finalproject_Simulatio_Priyanka.mlappinstall
├── Rumor_Spread_Simulation_Project_Report.pdf
├── .gitignore
└── README.md
```

## System Requirements

- MATLAB
- MATLAB App Designer environment
- Statistics and Machine Learning Toolbox (for random sampling functions)
- Compatible MATLAB installation and license

## Installation and Usage

1. Download or clone this repository.
2. Open MATLAB.
3. Locate the following application installer:

   `00.Finalproject_Simulatio_Priyanka.mlappinstall`

4. Open the installer and follow the MATLAB installation instructions.
5. Navigate to the Apps tab in MATLAB.
6. Launch the installed simulation application.
7. Enter the desired number of participants.
8. Enter the simulation duration in minutes.
9. Click **Press to Start**.
10. Review the generated statistics and simulation graph.

### Example Simulation Parameters

| Parameter | Example Value |
|---|---:|
| Number of participants | 10,000 |
| Simulation duration | 100 minutes |
| Number of groups | 4 |
| Rumor transmission probability | 50% |

## Project Documentation

The complete academic project report includes:

- Problem statement and objectives
- Simulation assumptions
- Algorithm design and methodology
- Experimental results
- MATLAB source code listing
- Graphical user interface screenshots
- Results analysis
- Conclusion and future improvements

[View Project Report](./Rumor_Spread_Simulation_Project_Report.pdf)

## Limitations

- Random interactions simplify real-world social behavior.
- The rumor transmission probability is fixed.
- The stopping rule represents a simplified behavioral assumption.
- The repository currently contains the packaged MATLAB application rather than a separate editable App Designer source file.
- Installation compatibility and numerical consistency require further verification.

## Future Enhancements

- Configurable rumor transmission probability
- Realistic social network modeling
- Multiple initial rumor sources
- Repeated simulation trials and statistical analysis
- Improved input validation
- Verification of aggregate population statistics
- Export of simulation results
- Enhanced interactive visualizations

## Skills Demonstrated

- MATLAB Programming
- Graphical User Interface Development
- Discrete System Simulation
- Probabilistic Modeling
- Algorithm Development
- Statistical Analysis
- Data Visualization
- Technical Documentation
- Analytical Problem-Solving

## Academic Information

- **Course:** Simulations & Modeling of Discrete Systems
- **University:** University of Louisville
- **Project Completion:** April 2025

## Author

**Priyanka Sharadchandra More**

Master of Science in Computer Science  
University of Louisville

GitHub: [priyankamore02](https://github.com/priyankamore02)
