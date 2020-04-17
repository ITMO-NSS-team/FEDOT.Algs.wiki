## Knowledge enriched AutoML: main ideas and concepts

The automatic machine learning (AutoML) approaches becomes highly demanded in recent years. Nowadays, there are several popular frameworks for AutoML [1]: H2O, TPOT, AutoSklearn, MLBOX, AutoKeras. Although AutoML is mostly focused on relatively simple tasks of hyperparameters optimization, input data preprocessing, selection of single model or models set [2] (this approach also referred to as Combined Algorithm Selection and Hyperparameters optimisation - CASH), since the overall learning and meta-learning process is extremely expensive. 

On the other hand, pure ML-based solutions can not solve (with a satisfactory trade-off between quality and resources consumption) the wide range of real-world problems and mostly focused at specific classes of problems (e.g. image recognition, text mining, etc.). Today, the ML-based solutions often lose to solutions on a base of domain-specific models. For example, a lot of physics-based problems can be solved more efficiently with equation-based models: both data-driven [3] and domain-specific numerical models. Also, the simulation quality can be increased using the hybrid approach [4]. 


To implement this concepts and make it applicable for real problems problems, we developed **FEDOT**.

**F**edot is the **E**xpert-compatitive **D**ata-driven **O**ptimisation **T**oolbox, that allow to solve complex AutoML problems in effective and interpretable way.