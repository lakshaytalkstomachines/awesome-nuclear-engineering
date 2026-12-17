# Awesome Nuclear Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for nuclear engineering: reactor physics, thermal hydraulics, simulation codes, nuclear data, the fuel cycle, fusion, safety and regulation, and the people and places to learn from.

Nuclear engineering knowledge is spread across national labs, regulators, journals and university courses. This list gathers the most useful starting points in one place.

## Contents

- [Getting Started](#getting-started)
- [Reactor Physics](#reactor-physics)
- [Thermal Hydraulics](#thermal-hydraulics)
- [Simulation Codes](#simulation-codes)
  - [Monte Carlo Transport](#monte-carlo-transport)
  - [Deterministic Transport](#deterministic-transport)
  - [Multiphysics and Fuel Performance](#multiphysics-and-fuel-performance)
  - [Python Tools](#python-tools)
- [Nuclear Data](#nuclear-data)
- [Fuel Cycle](#fuel-cycle)
- [Fusion](#fusion)
- [Safety and Regulation](#safety-and-regulation)
- [Courses](#courses)
- [Textbooks](#textbooks)
- [Journals](#journals)
- [Organizations](#organizations)
- [Communities](#communities)
- [Contributing](#contributing)

## Getting Started

- [DOE Fundamentals Handbook: Nuclear Physics and Reactor Theory](https://www.energy.gov/node/4857936) - Free two-volume primer written to train reactor operators.
- [World Nuclear Association Information Library](https://world-nuclear.org/information-library/Facts-and-Figures) - Plain-language articles on reactors, the fuel cycle and country programs.
- [IAEA PRIS](https://pris.iaea.org/pris/About.aspx) - Database of every operating, under-construction and shut-down power reactor in the world.

## Reactor Physics

- [MIT 22.05 Neutron Science and Reactor Physics](https://ocw.mit.edu/courses/22-05-neutron-science-and-reactor-physics-fall-2009/) - Undergraduate lecture notes on neutron interactions, diffusion and criticality.
- [Nuclear Reactor Analysis (Duderstadt and Hamilton)](https://deepblue.lib.umich.edu/handle/2027.42/89079) - Classic graduate reactor theory text, catalogued in the University of Michigan library.
- [OpenMC Theory and Methodology](https://docs.openmc.org/) - Well-written explanation of Monte Carlo neutron transport methods, inside the OpenMC docs.
- [Nuclear Reactor Physics (Stacey)](https://wiley-vch.de/en/areas-interest/natural-sciences/nuclear-reactor-physics-978-3-527-41366-9) - Comprehensive graduate reference.

## Thermal Hydraulics

- [MIT 22.06 Engineering of Nuclear Systems](https://ocw.mit.edu/courses/22-06-engineering-of-nuclear-systems-fall-2010/) - Reactor heat transfer, fluid flow and plant design.
- [MIT 22.312 Engineering of Nuclear Reactors](https://ocw.mit.edu/courses/22-312-engineering-of-nuclear-reactors-fall-2015/pages/syllabus) - Graduate course on core thermal hydraulics and two-phase flow.
- [NRC Computer Codes](https://www.nrc.gov/about-nrc/regulatory/research/safetycodes.html) - Overview of the NRC's TRACE, RELAP5, MELCOR and related safety codes.
- [CTF](https://www.ornl.gov/projects/ctf/) - Subchannel thermal hydraulics code derived from COBRA-TF, developed at ORNL and NC State.
- [NekRS](https://github.com/Nek5000/nekRS) - GPU-accelerated spectral element CFD solver used for high-fidelity reactor flows.

## Simulation Codes

### Monte Carlo Transport

- [OpenMC](https://github.com/openmc-dev/openmc) - Open source Monte Carlo neutron and photon transport code with a Python API.
- [MCNP](https://mcnp.lanl.gov/manual.html) - Los Alamos general-purpose Monte Carlo N-Particle code, distributed through [RSICC](https://rsicc-docs.ornl.gov/abstract/M/MCNP--18.html).
- [Serpent](https://serpent.vtt.fi/) - Continuous-energy Monte Carlo code from VTT for reactor physics, burnup and group constant generation.
- [Geant4](https://geant4.web.cern.ch) - CERN toolkit for simulating the passage of particles through matter.

### Deterministic Transport

- [SCALE](https://www.ornl.gov/scale-overview/) - ORNL code system for criticality safety, depletion (ORIGEN), shielding and sensitivity analysis.
- [OpenMOC](https://github.com/mit-crpg/OpenMOC) - Open source 2D/3D method of characteristics solver from MIT ([docs](https://mit-crpg.github.io/OpenMOC/methods/introduction.html)).

### Multiphysics and Fuel Performance

- [MOOSE](https://mooseframework.inl.gov/) - INL's open source finite element multiphysics framework that underpins many reactor codes.
- [BISON](https://bison.inl.gov) - Finite element nuclear fuel performance code built on MOOSE.
- [Cardinal](https://cardinal.cels.anl.gov/) - Couples OpenMC and NekRS into MOOSE for coupled neutronics and thermal-fluids.
- [ARMI](https://github.com/terrapower/armi) - TerraPower's Advanced Reactor Modeling Interface for automating reactor design analysis.
- [RAVEN](https://inl.gov/raven) - INL framework for uncertainty quantification, optimization and probabilistic risk analysis.

### Python Tools

- [PyNE](https://www.github.com/pyne/pyne) - Python toolkit for nuclear engineering: materials, nuclide naming, data and mesh tools.
- [NJOY2016](https://github.com/njoy/NJOY2016) - Standard code for processing evaluated nuclear data into formats transport codes can use.

## Nuclear Data

- [NNDC Databases](https://www.nndc.bnl.gov/databases/) - Brookhaven's portal to ENDF, ENSDF, NuDat and other nuclear data.
- [ENDF/B Library](https://www.nndc.bnl.gov/endf-library/) - The US evaluated nuclear data file used by most American codes.
- [NuDat 3](https://www.nndc.bnl.gov/nudat3/guide/) - Interactive chart of nuclides with decay and structure data.
- [IAEA LiveChart of Nuclides](https://nds.iaea.org/livechart) - IAEA's interactive chart of nuclides with a data download API.
- [JANIS](https://www.oecd-nea.org/jcms/pl_39933/what-is-janis) - OECD NEA tool for browsing and plotting cross sections and decay data.
- [JEFF-4.0](https://databank.io.oecd-nea.org/data/jeff/40/) - The Joint Evaluated Fission and Fusion library from the OECD NEA.
- [JENDL-5](https://wwwndc.jaea.go.jp/jendl/j5/j5.html) - Japan's evaluated nuclear data library from JAEA.
- [TENDL](https://tendl.ic.ac.uk/tendl_2025/tendl2025.html) - TALYS-based library with broad coverage of nuclides and reaction channels.

## Fuel Cycle

- [Cyclus](https://github.com/cyclus/cyclus) - Agent-based nuclear fuel cycle simulator.
- [World Nuclear Association: Nuclear Fuel Cycle](https://world-nuclear.org/information-library/nuclear-fuel-cycle) - Overview of mining, enrichment, fabrication, reprocessing and waste.
- [SCALE ORIGEN](https://scale-manual.ornl.gov/6.3.2/Introduction.html) - Depletion and decay code inside SCALE, the standard tool for spent fuel inventories.

## Fusion

- [ITER](https://www.iter.org/few-lines) - The international tokamak under construction in France.
- [EUROfusion](https://euro-fusion.org/eurofusion/) - European consortium coordinating fusion research, including JET and DEMO.
- [PROCESS](https://github.com/ukaea/PROCESS) - UKAEA systems code for designing fusion power plants.
- [FreeGS](https://github.com/freegs-plasma/freegs) - Free boundary Grad-Shafranov solver for tokamak equilibria, in Python.
- [PlasmaPy](https://github.com/plasmapy/plasmapy) - Community-developed Python package for plasma physics.
- [Paramak](https://paramak.readthedocs.io) - Builds parametric 3D CAD models of fusion reactors for neutronics workflows.

## Safety and Regulation

- [IAEA Safety Standards](https://www.iaea.org/publications/search/topics/nuclear-safety-and-security/type/safety-standards-series?page=1) - International reference standards for nuclear and radiation safety.
- [NRC ADAMS](https://www.nrc.gov/reading-rm/adams) - Public archive of US NRC documents, license applications and safety reports.
- [10 CFR Part 50](https://www.ecfr.gov/current/title-10/chapter-I/part-50) - US regulations for licensing power reactors.
- [MELCOR](https://www.osti.gov/biblio/7242893) - Sandia severe accident code for source term and containment analysis.

## Courses

- [MIT OpenCourseWare](https://ocw.mit.edu) - Free MIT course materials; search for course number 22 to find nuclear science and engineering.
- [NPTEL Introduction to Nuclear Engineering](https://nptel.ac.in/courses/112101007) - Video lectures from IIT Bombay.
- [NPTEL Fundamentals of Nuclear Power Generation](https://onlinecourses.nptel.ac.in/noc25_me32/preview) - Online course on power plant fundamentals.
- [MOOSE Workshop](https://mooseframework.inl.gov/user_workshop/index.html) - Hands-on training for building simulations with MOOSE.
- [Cardinal Tutorials](https://cardinal.cels.anl.gov/tutorials/) - Step-by-step coupled OpenMC, NekRS and MOOSE examples.

## Textbooks

Graduate reactor physics texts are listed under [Reactor Physics](#reactor-physics).

- [Introduction to Nuclear Engineering (Lamarsh and Baratta)](https://www.pearson.com/en-us/subject-catalog/p/introduction-to-nuclear-engineering/P200000003494/9780134570051) - The standard undergraduate introduction.
- [Fundamentals of Nuclear Reactor Physics (Lewis)](https://www.educate.elsevier.com/book/details/9780123706317) - Concise introduction for a first course.
- [Nuclear Systems Volume I (Todreas and Kazimi)](https://www.routledge.com/Nuclear-Systems-Volume-I-Thermal-Hydraulic-Fundamentals-Third-Edition/Todreas-Kazimi/p/book/9781138492448) - The standard thermal hydraulics text.
- [Introductory Nuclear Physics (Krane)](https://www.wiley-vch.de/en/areas-interest/natural-sciences/introductory-nuclear-physics-978-0-471-80553-3) - Nuclear physics foundations for engineers.

## Journals

- [Annals of Nuclear Energy](https://shop.elsevier.com/journals/annals-of-nuclear-energy/0306-4549) - Reactor physics, nuclear data and computational methods.
- [Nuclear Science and Engineering](https://www.tandfonline.com/journals/unse20) - ANS research journal on reactor physics and nuclear methods.
- [Nuclear Engineering and Design](https://shop.elsevier.com/journals/nuclear-engineering-and-design/0029-5493) - Thermal hydraulics, structural mechanics and plant design.
- [Journal of Nuclear Materials](https://shop.elsevier.com/journals/journal-of-nuclear-materials/0022-3115) - Fuels, cladding and materials under irradiation.
- [Nuclear Fusion](https://iopscience.iop.org/0029-5515/page/about) - IAEA journal for fusion research, published by IOP.
- [EPJ Nuclear Sciences & Technologies](https://epjn.epj.org) - Open access journal across nuclear science and engineering.
- [Nuclear Engineering and Technology](https://www.doaj.org/toc/1738-5733) - Open access journal of the Korean Nuclear Society.

## Organizations

- [IAEA](https://www.iaea.org) - International Atomic Energy Agency, the UN body for nuclear safety, safeguards and technology.
- [OECD Nuclear Energy Agency](https://www.oecd-nea.org/) - Intergovernmental agency for nuclear technology, safety and data.
- [OECD NEA Data Bank](https://databank.io.oecd-nea.org/data/overview/) - Nuclear data and computer program services for member countries.
- [US Nuclear Regulatory Commission](https://www.nrc.gov) - US regulator for civilian reactors and nuclear materials.
- [Idaho National Laboratory](https://inl.gov) - US lead lab for nuclear energy research and home of MOOSE.
- [Oak Ridge National Laboratory](https://www.ornl.gov) - US lab behind SCALE, CTF and the High Flux Isotope Reactor.
- [RSICC](https://rsicc.ornl.gov) - ORNL center that distributes MCNP, SCALE and other export-controlled codes.

## Communities

- [American Nuclear Society Student Sections](https://www.ans.org/communities/student) - University chapters of the ANS.
- [European Nuclear Society](https://www.euronuclear.org) - European society with an active Young Generation Network.
- [North American Young Generation in Nuclear](https://naygn.org) - Professional network for early-career nuclear professionals.
- [Women in Nuclear Global](https://win-global.org) - Worldwide network supporting women in nuclear and radiation fields.
- [OpenMC Discourse](https://openmc.discourse.group/) - Forum for OpenMC users and developers.
- [Serpent Forum](https://serpent.vtt.fi/forum) - User discussion board for the Serpent code.
- [r/NuclearEngineering](https://www.reddit.com/r/NuclearEngineering/) - Reddit community for students and practitioners.

## Contributing

Contributions are welcome. Open a pull request that adds one resource per line in the form `- [Name](link) - One-line description.`, placed in the most fitting section. Prefer free and openly accessible resources, and check that the link works.
