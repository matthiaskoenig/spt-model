[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.10590204.svg)](https://doi.org/10.5281/zenodo.10590204)

# SPT model
This repository provides the SPT model.

The models are distributed as [SBML](http://sbml.org) and as the COMBINE archive [`spt_model.omex`](./models/spt_model.omex).

The liver model is available from [`spt_liver.xml`](./models/spt_liver.xml) with the SBML4humans report at
[https://sbml4humans.de/model_url?url=https://raw.githubusercontent.com/matthiaskoenig/spt-model/main/models/spt_liver.xml](https://sbml4humans.de/model_url?url=https://raw.githubusercontent.com/matthiaskoenig/spt-model/main/models/spt_liver.xml) and the equations from [`spt_liver.md`](./models/spt_liver.md).

The cell variant of the liver model, without the `comp` and `distrib` packages, which is the model used in the coupled multiscale simulations, is available from [`spt_liver_cell.xml`](./models/spt_liver_cell.xml) with the SBML4humans report at
[https://sbml4humans.de/model_url?url=https://raw.githubusercontent.com/matthiaskoenig/spt-model/main/models/spt_liver_cell.xml](https://sbml4humans.de/model_url?url=https://raw.githubusercontent.com/matthiaskoenig/spt-model/main/models/spt_liver_cell.xml) and the equations from [`spt_liver_cell.md`](./models/spt_liver_cell.md).

The liver model merged with the perfusion is available from [`spt_liver_perfusion.xml`](./models/spt_liver_perfusion.xml) with the SBML4humans report at
[https://sbml4humans.de/model_url?url=https://raw.githubusercontent.com/matthiaskoenig/spt-model/main/models/spt_liver_perfusion.xml](https://sbml4humans.de/model_url?url=https://raw.githubusercontent.com/matthiaskoenig/spt-model/main/models/spt_liver_perfusion.xml) and the equations from [`spt_liver_perfusion.md`](./models/spt_liver_perfusion.md).

The liver tumor model is available from [`spt_liver_tumor.xml`](./models/spt_liver_tumor.xml) with the SBML4humans report at
[https://sbml4humans.de/model_url?url=https://raw.githubusercontent.com/matthiaskoenig/spt-model/main/models/spt_liver_tumor.xml](https://sbml4humans.de/model_url?url=https://raw.githubusercontent.com/matthiaskoenig/spt-model/main/models/spt_liver_tumor.xml) and the equations from [`spt_liver_tumor.md`](./models/spt_liver_tumor.md).

### Deprecated models
The whole-body, kidney and intestine models of the 0.5 line are kept unchanged under [`models/deprecated`](./models/deprecated). They are no longer generated and do not contain the changes since 0.5.4.

## How to cite
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.10590204.svg)](https://doi.org/10.5281/zenodo.10590204)

> König, Matthias. (2024). 
> *SPT model.*   
> Zenodo. [https://doi.org/10.5281/zenodo.10590204](https://doi.org/10.5281/zenodo.10590204)

## License

* Source Code: [LGPLv3](http://opensource.org/licenses/LGPL-3.0)
* Documentation: [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/)
* Models: [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/)

The spt-model source is released under both the GPL and LGPL licenses version 2 or
later. You may choose which license you choose to use the software under.

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License or the GNU Lesser General Public
License as published by the Free Software Foundation, either version 2 of the
License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the GNU General Public License for more details.

Funding
=======
Matthias König was supported by the Federal Ministry of Education and Research (BMBF, Germany) within LiSyM by grant number 031L0054 and ATLAS by grant number 031L0304B and by the German Research Foundation (DFG) within the Research Unit Program FOR 5151 QuaLiPerF (Quantifying Liver Perfusion-Function Relationship in Complex Resection - A Systems Medicine Approach) by grant number 436883643 and by grant number 465194077 (Priority Programme SPP 2311, Subproject SimLivA). This work was supported by the BMBF-funded de.NBI Cloud within the German Network for Bioinformatics Infrastructure (de.NBI) (031A537B, 031A533A, 031A538A, 031A533B, 031A535A, 031A537C, 031A534A, 031A532B). 

© 2021-2026 Matthias König, [Systems Medicine of the Liver](https://livermetabolism.com)
