---
title: Resources beyond this semester
---

### [PDF version {{< fa l file-pdf >}}](/files/resources/resources.pdf)

## Introduction

In this semester, I have focused on teaching you the basics of designing agent-based models, planning computational experiments to test hypotheses and learn about
the behavior of a complex system of interacting agents, and analyzing the results of those experiments. To allow us to focus on the higher-level aspects of 
designing and using agent-based models, I have used the NetLogo platform because it's simple and easy to learn, especially for beginners. 

As you go forward, if you continue to use agent-based modeling in your work or research, there are tools in NetLogo that we didn't have time to study and there
are also other powerful platforms and programming frameworks for agent-based modeling that may be useful if you start developing large and complicated models
and conducting experiments that are too computationally intensive or demanding for NetLogo on your laptop or desktop computer. 

## Additional Tools for NetLogo

### BehaviorSearch: Optimize parameters in a NetLogo model

In NetLogo, we used the BehaviorSpace tool to run experiments by varying the values of parameters in a regular way, such as stepping a parameter from 0 to 100 in steps of 10.
Another tool that comes with NetLogo is BehaviorSearch, which uses sophisticated optimization algorithms to search for parameter values that optimize the model for a desired
outcome, such as maximizing the average wealth of agents, minimizing the time for agents to achieve an objective, or eliminating an infectious disease that spreads through a
population of agents.

BehaviorSearch is not built into NetLogo  but is a separate program. You open BehaviorSearch from your computer's application menu and tell it what NetLogo model you want
to optimize, what parameters it should vary, and what outcome you want it to optimize. BehaviorSearch will then run the model many times, while varying the parameters until
it achieves the best outcome. You can learn more about BehaviorSearch from the help menu in the BehaviorSearch program or from <https://www.behaviorsearch.org/>

### NetLogo Extensions

NetLogo comes with a number of extensions, which provide additional primitives and capabilities. You can activate an extension using the `extensions` primitive 
at the top of your NetLogo code. For example, to use the GIS extension and the LevelSpace extension, you would write:

```
extensions [gis ls]
```

Some of the extensions that are built into NetLogo and which may be most interesting and useful to you are:

* **[GIS:](https://docs.netlogo.org/gis)** The GIS extension allows you to import and use spatial features or geographic data in your NetLogo models. 
  You can use shapefiles, raster data, and other geographic formats, including those exported by ArcGIS.

* **[Array:](https://docs.netlogo.org/array)** The Array extension works similarly to NetLogo's native `list` objects, but is a lot faster than `list` and 
  more efficient with memory for large arrays of data.

* **[Matrix:](https://docs.netlogo.org/matrix)** Arrays and lists are one-dimensional. The Matrix extension lets you work with two-dimensional structures 
  of numerical data: arrays of arrays of numbers. 

* **[LevelSpace:](https://docs.netlogo.org/ls)** The LevelSpace extension lets you create NetLogo models that contain other models, and includes tools 
  for different models to communicate and interact with one another. This can be useful for keeping your model code manageable if you are writing large 
  and complex models, because you can break each model up into sub-models. It can also be useful for multi-scale modeling in which small-scale models 
  can be embedded inside larger-scale models.

* **[Networks:](https://docs.netlogo.org/nw)** The Networks extension provides tools for creating and analyzing networks of agents, including social networks, 
  communications networks, electrical transmission networks, and other types of connected systems. It builds upon the built-in `link` objects in NetLogo and 
  lets you create networks of links connecting agents and analyze the structures and properties of those networks.

* **[Python:](https://docs.netlogo.org/py)** The Python extension allows you to call python code from inside your NetLogo model. 
  There is also a Python package [`netlogopy`](https://pypi.org/project/netlogopy/) that allows you to run and control NetLogo models from inside Python.

* **[SimpleR:](https://docs.netlogo.org/sr)** The SimpleR extension allows you to call R code from inside your NetLogo model. 
  There is also an [`nlrx`](https://docs.ropensci.org/nlrx/) package for R that allows you to run and control NetLogo models from inside R.

You can look up other extensions and instructions on how to use them at <https://docs.netlogo.org/extensions> and <https://docs.netlogo.org/extension-manager>

Two new interesting extensions are **LLM** and **LLM-Chat**, which allow your agents to interact with generative AI large language models (LLMs), such as 
Claude and ChatGPT. Researchers are experimenting with this extension to see whether LLMs can help agents behave more like real people. 
These extensions are installed with NetLogo, but are not available until you enable them in the Extension Manager.

### HubNet

The HubNet tool allows you to write models where lots of people can simultaneously interact with the model via their own computers or devices, such as 
smartphones or tablets. One use of HubNet is to allow each participant to control one turtle in a large model, with other turtles behaving autonomously,
like non-player characters (NPCs) in a video game. Another use of HubNet is to allow each participant to control parameters of their agent (turtle), 
thus controlling its behavior more indirectly than if they directly move the turtle around the world.
HubNet is widely used in educational settings, to help students understand how their individual behaviors and decisions can play out in a large system
of interacting agents. HubNet is also used for research, where it allows researchers to study human behavior in the context of interactions in systems
with different rules. Researchers have used HubNet to study how different kinds of rules for useing shared resources, such as water from a limited
aquifer or river, can affect whether people use the resource in a sustainable manner, or if they become greedy and deplete it, so that there is little
or none left after some time. This is similar to the problem of the "tragedy of the commons," which we studied during the semester.

Like BehaviorSearch, Hubnet is not built into NetLogo, but is a separate tool that is installed alongside NetLogo and which you can access from your 
computer's applications menu.

## Beyond NetLogo

NetLogo is a powerful tool, but sometimes it is not the right tool for large and demanding modeling projects. There are a number of programming
frameworks that have been designed for very large and computationally demanding model projects:

* **[Repast](https://repast.github.io/)** is a suite of different, but related, programming tools for agent-based modeling that is widely used in research and industry. 
  These tools include Repast Simphony, which is a full-featured modeling environment based on the Java programming language, 
  Repast HPC, a C++ frameoprk designed for high-performance computing on clusters and supercomputers, and Repast for Python, which brings the Repast framework into
  Python. Repast for Python is usually a good starting point for modeling, and projects can be straightforwardly migrated to the more powerful versions when those
  are needed. Alternately, the Java-based Repast Simphony framework includes ReLogo, a NetLogo-like environment for programming Repast in Java.

  Repast was primarily developed by researchers at Argonne National Laboratory
  There is extensive documentation for Repast at <https://repast.github.io/documentation.html> and a number of tutorials at <https://repast.github.io/tutorials.html>.
  You can find the source code for Repast on GitHub at <https://github.com/repast>

* **[MASON](https://people.cs.gmu.edu/~eclab/projects/mason/)** is a Java-based agent-based modeling framework that is designed for speed and efficiency. 
  There is extensive documentation for MASON at <https://people.cs.gmu.edu/~eclab/projects/mason/manual.pdf> and a number of tutorials at 
  <https://people.cs.gmu.edu/~eclab/projects/mason/tutorials.html>. You can find the source code for MASON on GitHub at <https://github.com/eclab/mason>.
  MASON was developed primarily by researchers at George Mason University.

* **[Mesa](https://mesa.readthedocs.io/)** is a Python-based agent-based modeling framework that is designed for flexibility and ease of use. 
  Mesa is widely used in research and education, and has been used to model everything from simple agent interactions to complex social systems. 
  There is extensive documentation for Mesa at <https://mesa.readthedocs.io/> and a number of tutorials at 
  <https://mesa.readthedocs.io/en/latest/tutorials.html>. You can find the source code for Mesa on GitHub at <https://github.com/projectmesa/mesa>.
  Mesa is powerful and flexible, but it is not as fast as MASON or Repast, so it may not be suitable for very large or computationally demanding models, 
  but it is much easier to get started with and use for medium-sized modeling gprojects.
  Mesa was originally developed by David Masad and Jacqueline Kazil at George Mason University, and is now maintained by an international team.

* **[Agents.jl](https://juliadynamics.github.io/Agents.jl/stable/)** is an agent-based modeling framework for the Julia programming languate. 
  It is designed for speed and efficiency. 
  There is extensive documentation for Agents.jl at <https://juliadynamics.github.io/Agents.jl/stable/> and a number of tutorials at 
  <https://juliadynamics.github.io/Agents.jl/stable/tutorials.html>. 
  You can find the source code for Agents.jl on GitHub at <https://github.com/JuliaDynamics/Agents.jl>.
  Agents.jl was developed by an international team of researchers at several universities, mostly in Europe.

* **[KrABMaga](https://krabmaga.github.io/)** is an agent-based modeleing framework written in the Rust programming language. 
  Its design was based closely on MASON, but adapted to the Rust programming language, and adapted to the indiosyncracies of Rust.
  One design concept that the programming team emphasized was keeping the simulation aspects and the visualization aspects well 
  separated so they can work independently without slowing down the simulation to allow the visualization to keep up.
  KrABMaga was developed by a team at the University of Salerno in Italy. It is a very new modeling framework, and may not
  be as well documented or stable as the other frameworks listed above.
