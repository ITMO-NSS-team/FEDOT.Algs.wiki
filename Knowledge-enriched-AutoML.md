## Please notice

The main version of the documentation is located in https://itmo-nss-team.github.io/FEDOT.Docs.

## Knowledge enriched AutoML: main ideas and concepts

The automatic machine learning (AutoML) approaches becomes highly demanded in recent years. Nowadays, there are several popular frameworks for AutoML: H2O, TPOT, AutoSklearn, MLBOX, AutoKeras. Although AutoML is mostly focused on relatively simple tasks of hyperparameters optimization, input data preprocessing, selection of single model or models set (this approach also referred to as Combined Algorithm Selection and Hyperparameters optimisation - CASH), since the overall learning and meta-learning process is extremely expensive. 

On the other hand, pure ML-based solutions can not solve (with a satisfactory trade-off between quality and resources consumption) the wide range of real-world problems and mostly focused at specific classes of problems (e.g. image recognition, text mining, etc.). Today, the ML-based solutions often lose to solutions on a base of domain-specific models. For example, a lot of physics-based problems can be solved more efficiently with equation-based models: both data-driven and domain-specific numerical models. Also, the simulation quality can be increased using the hybrid approach  

![](https://i.ibb.co/m8cYRpy/ke.png)

![](https://i.ibb.co/0cp0kd7/concepts.png)

To implement this concepts and make it applicable for real problems problems, we started to develop the toolbox named **FEDOT**.

**F**edot is the **E**xpert-compatitive **D**ata-driven **O**ptimisation **T**oolbox, that allow to solve complex AutoML problems in effective and interpretable way.

This repository contains implementations of various algorithms included in the FEDOT.

At the moment 2 major algorithms are presented:

- Algorithm [E*](https://github.com/ITMO-NSS-team/FEDOT.Algs/tree/master/estar) that allows to construct data-driven models from various elementary functions;
- Algorithm [GPComp](https://github.com/ITMO-NSS-team/FEDOT.Algs/tree/master/gp_comp), which allows to compose chains of ML models by a given requirements;