# Configuration Parameters
Every title in the documentation makes reference to a section in the main config file: 


## POPULATION
| Parameter| Description|Range of Values|
|:---------:|:-----------|:------------:|
| **size**| Number of individuals of every population |  - |
| **sensors** | TODO | - |
| **sensor_spec** | TODO | - |
| **controls** | TODO | - |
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
|:---------:|:-----------|:------------:|
| **maxdepth** | TODO | - |
| **maxdepthfirst** | TODO | - |
| **mindepth** | TODO | - |
| **mutmindepth** | TODO | - |
| **mutmaxdepth** | TODO | - |
| **mutsubtreemindepth** | TODO | - |
| **generation_method** | TODO | - |
| **gaussigma** | TODO | - |
| **ramp** | TODO | - |
| **maxtries** | TODO | - |
| **mutation_types** | TODO | - |


## OPTIMIZATION
| Parameter| Description|Range of Values|
|:---------:|:-----------|:------------:|
| **elitism** | TODO | - |
| **probrep** | TODO | - |
| **probmut** | TODO | - |
| **probcro** | TODO | - |
| **selectionmethod** | TODO | - |
| **tournamentsize** | TODO | - |
| **lookforduplicates** | TODO | - |
| **simplify** | TODO | - |
| **cascade**  | TODO | - |


## EVALUATOR
| Parameter| Description|Range of Values|
|:---------:|:-----------|:------------:|
| **evaluation_method** | TODO | - |
| **evaluation_function** | TODO | - |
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