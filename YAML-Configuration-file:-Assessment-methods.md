# YAML Configuration file
The trustworthiness definition and the assessment method to use are both defined in configuration files in [YAML language](https://yaml.org/spec/1.2.2/).

The configuration file is divided in two sections: one for the metrics to be part of the trustworthiness definition, and another for the assessment method to be used to aggregate the metrics' assessment into the actual trustworthiness assessment.

## Assessment method
The assessment method to use is also specified in the YAML configuration file, under the node `assessment_method`. Note that a YAML configuration file may contain more than one assessment method, but only the first one will be used for the trust assessment.

### Weighted Average
This assessment method performs the trust assessment by multiplying the relative weight of each metric/dimension to its raw assessment and adding those results together.

This assessment method is adequate for scenarios where: 
1) The relations among the trustworthiness metrics and dimensions, and towards the trustworthiness indicator can be quantified with confidence.
2) All the metrics will be able to be computed without errors.
3) The expected trustworthiness indicator is a deterministic percentage.

The hierarchy, along with the weights of each element are defined in the YAML configuration file. The tree may have multiple aggregation levels, with the only constraint being that the sum of weights at each level must add up to 1. Note that all the metrics appearing in the hierarchy should be part of the **metrics** section of the configuration file, to be able to be weighted and aggregated.

Metrics' weights should be specified as values of each metric's name, while aggregations' weights should be specified next to their names, separated by a `-`. An example is provided in the following image:

![yaml weighted average](https://user-images.githubusercontent.com/7520973/216367888-85effa14-b467-4c9e-b29b-bb905e4df858.jpg)

### Bayesian Network
This assessment method performs the trust assessment by using a probabilistic model based on Bayesian networks in Netica DNE's file format.

This assessment method is adequate for scenarios where:
1) There may be uncertainty among the trustworthiness metrics and dimensions, and/or towards the trustworthiness indicator (i.e., weights cannot be defined with enough confidence, presence of unobservable factors affecting the indicator…).
2) There may be lack of some assessed metrics and need to account for the resulting uncertainty.
3) The expected trustworthiness indicator is categorical and probabilistic.

The process relies on the [SSI-Assessment library](https://github.com/martimanzano/SSI-assessment), which should be deployed and listening when using _trustAI_.

The following image shows an example of the required parameters for this assessment method:

![yaml bn](https://user-images.githubusercontent.com/7520973/216391288-f5da01be-0fc9-453c-a453-5a38d9720fb9.jpg)

Parameters:
* **bn_path**: Path to the DNE file containing the Bayesian network to be used to perform the trust assessment. Should be accessible from the _SSI-Assessment_ service.
* **api_url**: Endpoint of the _SSI-Assessment_ service. The post mapping of the assessment functionality is on the `/api/ssi/assessment` path, so it is only required to modify the IP and port.
* **id_trust_node**: Name of the Bayesian network's node that will be assessed. Note that a recursive assessment will be stored, meaning that the assessment of the **id_trust_node**'s parent nodes of the directed acyclic graph will be also stored for traceability purposes.
* **intervals_input_nodes**: Cut points of the discretization intervals for the Bayesian network's input nodes, which in this case correspond to the lower-level trustworthiness elements, i.e., the metrics. As such metrics are computed in the [0,1] continuous interval, the cut points will be of length (number of states of the Bayesian network's node - 1). For example, the metric **ROCSKL** has the states "Low, Medium, High" in the Bayesian network and discretization intervals [0-0.45), [0.45-0.8), [0.8-1], correspondingly. Such intervals are defined in the YAML configuration file simply be specifying the cut points (i.e., [0.45, 0.8]. Note that all the metrics appearing under this element should be part of the **metrics** section of the configuration file, to be able to be discretized and used as input of the Bayesian network.

An example of a Bayesian network to be used along with the parameters specified in the previous image is shown as follows:

![example bn](https://user-images.githubusercontent.com/7520973/216390796-b303c44d-ed79-4098-8084-6c8d08d4b201.jpg)