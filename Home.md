**Welcome to the Middleware for Data-intensive Analysis and Science (MIDAS) tutorial!**

Ioannis Paraskevakos, Andre Luckow, Oliver Beckstein and Shantenu Jha

You have learnt about the high-performance libraries for data analysis (SPIDAL). MIDAS is the middleware to support these analytical libraries. It does so by enabling  ABDS frameworks to execute on HPC. Specifically, it supports:

1. Resource management capabilities via Pilot-Hadoop 
2. Coordination and communication   via Pilot-Spark 

Pilot-Hadoop is used for... Pilot-Spark is used to... 

There are two components of the MIDAS tutorial: 
* Infrastructure
* Applications/libraries.

The first component focusses on infrastructure, viz., how to run ABDS capabilities on existing HPC resources.  We will introduce the concept a "Pilot Job" as an effective resource management capability and will discuss use of RADICAL-Pilot, Pilot-YARN and Pilot-Spark on data-intensive applications.

The second component of the tutorial will discuss how [MDAnalysis](http://www.mdanalysis.org/), a python Molecular Dynamics Analysis tool can use MIDAS for new functionality and higher peformance.

At the end of this tutorial, we expect you will be able to:
  * Fire-up a Spark or Hadoop cluster on your favorite HPC machine.
  * Understand the basic concepts of task-parallel execution and be able to use RADICAL-Pilot to run task parallel applications 
  * Perform scalable data-intensive analysis of biomolecular trajectories using MDAnalysis enhanced by MIDAS.

An overview of RADICAL-Pilot:
We will discuss how to get started with RADICAL-Pilot, followed by simple examples for RADICAL-Pilot and Pilot-Spark, first "locally" and then "remotely" on XSEDE supercomputers.

Click [here](https://docs.google.com/presentation/d/1XV63QvOsl7rSpBlVvCwDTH6zxZ85RG-UBtaUMN0CbyU/edit#slide=id.p23) to get a link to the slides  
Click here to get started and for [tutorial exercises](https://github.com/radical-cybertools/BioSimTutorial/blob/master/TutorialOverview.ipynb).

MDAnalysis with MIDAS/RADICAL-Pilot:

* Click here to get a link to the slides for MDAnalysis.

* Click here to [get started](https://becksteinlab.github.io/SPIDAL-MDAnalysis-Midas-tutorial/index.html) and for [tutorial exercises](https://becksteinlab.github.io/SPIDAL-MDAnalysis-Midas-tutorial/tutorial.html)