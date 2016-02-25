# Configuration Parameters
Every title in the documentation makes reference to a section in the main config file: 


## POPULATION
| Parameter| Description|Range of Values|
|:---------:|:-------------------------|:--------------------:|
| **size**| Number of individuals of every population | integer |
| **sensors** | Number of inputs for control laws | integer |
| **sensor_spec** | TODO | - |
| **controls** | Number of control laws | integer |
| **sensor_prob** | TODO | - |
| **leaf_prob** | TODO | - |
| **range**|  TODO | - |
| **precision** | TODO | - |
| **opsetrange** | TODO | - |
| **formal** | TODO | - |
| **end_character** | TODO | - |
| **individual_type** | TODO | - |


## GP
| Parameter| Description|Range of Values|
|:---------:|:---------------------------|:------------------------------:|
| **maxdepth** | Maximum depth of all individuals | integer |
| **maxdepthfirst** | Maximum depth of individuals in first generation | integer |
| **mindepth** | Minimum depth of individuals before simplification | integer |
| **mutmindepth** | Minimum depth at which a node is selected for mutation or crossover | integer |
| **mutmaxdepth** | Maximum depth at which a mode is selected for mutation or crossover | integer |
| **mutsubtreemindepth** | Minimum depth of a subtree for crossover | integer |
| **generation_method** | Choose the way the individuals will be created | fixed_maxdepthfirst, mixed_ramped_gauss, random_maxdepthfirst, full_maxdepthfirst, mixed_maxdepthfirst, mixed_ramped_even |
| **gaussigma** | Standard deviaton for the gaussian distribution (if mixed_ramped_gauss is used) | float |
| **ramp** | Range of tree depth to be sued in ramped generation methods | array |
| **maxtries** | TODO | - |
| **mutation_types** | TODO | - |


## OPTIMIZATION
| Parameter| Description|Range of Values|
|:---------:|:-----------|:------------:|
| **elitism** | Number of individuals selected by elitism  | integer |
| **probrep** | Replication probability | float |
| **probmut** | Mutation probability | float |
| **probcro** | Crossover probability | float |
| **selectionmethod** | Method by which the individuals are selected | tournament, fitness_proportional, pareto |
| **tournamentsize** | Number of individuals that enter each tournament | integer |
| **lookforduplicates** | Boolean value that remove duplicates in the same generation | 0, 1 |
| **simplify** | Boolean value that simplify LISP expressions using rules and actions coded in opset | 0, 1 |
| **cascade**  | TODO | - |


## EVALUATOR
| Parameter| Description|Range of Values|
|:---------:|:-----------|:------------:|
| **evaluation_method** | Dictates the way the evaluation of the individuals will be made | test, mfile_multi, mfile_standalone |
| **evaluation_function** | Dynamically choose the function of evaluation to be used | arduino, toy_problem (for the moment) |
| **indfile** | TODO | - |
| **Jfile** | TODO | - |
| **exchangedir** | TODO | - |
| **evaluate_all** | TODO | - |
| **ev_again_best** | Boolean value which indicates if a population has to be reevaluated before evolve it. | true, false | 
| **ev_again_nb** | TODO (I don't really know what this param does :() | - |
| **ev_again_times** | Number of times a population will be evaluated if *ev_again_best* is true. | Integer |
| **artificialnoise** | Noise added to the function to the problem to be solved | 0,1 |
| **execute_before_evaluation** | TODO | - |
| **badvalue** | Threshold that indicates when an individual has to be eliminated. This value can be expressed in scientific notation (e.g. 1e36) | double |
| **badvalues_elim** | Tell in which populations the app must eliminate bad values.  | first, all |
| **preevaluation** | TODO | - |
| **preev_function** | TODO | - |
| **problem_variables.gamma** | TODO

## BEHAVIOUR
| Parameter| Description|Range of Values|
|:---------:|:-----------|:------------:|
| **save** | TODO | - |
| **saveincomplete** | TODO
| **verbose** | TODO | - |
| **fgen** | TODO | - |
| **savedir** | TODO | - |


## ARDUINO
| Parameter| Description|Range of Values|
|:---------:|:-----------|:------------:|
| **baudrate** | TODO | - |
| **port** | TODO | - |
| **command_opcode** | TODO | - |
| **wait_period** | TODO | - |
| **read_timeout** | TODO | - |
| **read_retries** | TODO | - |