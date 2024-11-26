Version 2.0.0 of musicatk introduces a new, restructured format for storing data and results. The `musica_result` class no longer exists, and all data is stored within `musica` class objects. This restructure allows for all results derived from the same input data to be stored in one object. 

# The musica object
<img width="1057" alt="image" src="https://github.com/user-attachments/assets/66aebf74-b5e3-442b-9593-29cab6bc6b15">

At the topmost level, the new `musica` object appears similar. Slots for variants, count tables, and sample annotations still exist. A new slot, called `result_list`, holds all information and data pertaining to any mutational signature discovery or prediction results derived from the given variants or count tables.

## The result list slot
<img width="1060" alt="image" src="https://github.com/user-attachments/assets/ec551d9a-d41e-434b-a8a6-c232657bb517">

The `result_list` slot is a list type. Each entry in the list is a `result_collection` class object, and each entry has a name associated. Separate entries can be used to store different analyses separately. For example, results from different algorithms or methods could be saved in separate result list entries. The default is to save all results to an entry named "result." To save elsewhere, an alternate name must be specified during the discovery or prediction with the `result_name` parameter. 

# The result_collection class
<img width="1058" alt="image" src="https://github.com/user-attachments/assets/d44034c2-5b1c-4d54-aa9e-c44ec7caa949">

Each entry in the result list is a `result_collection` object. This object has three slots, for modality, parameter, and hyperparameter. The parameter and hyperparameter slots are used to store information about the model used. For example, specific parameters used for predicting signatures with the NMF algorithm. 

## The modality slot
<img width="1059" alt="image" src="https://github.com/user-attachments/assets/4581176a-92f2-433a-9a4d-86498daaf0df">

The modality slot is a list type. Each entry specifies a different modality: SBS (single base substitution), DBS (double base substitution), or IND (indel). Each entry is also a list itself. Specifically, a list of `result_model` objects. For example, the third entry in the modality list above is named IND, and contains a list of `result_model` objects, each one detailing a different IND prediction. 

# The result_model object
<img width="1057" alt="image" src="https://github.com/user-attachments/assets/82a12864-ac1e-433e-a1b5-3f231cae1caa">

Each entry in the modality list is a list of `result_model` objects. A `result_model` object contains information and data pertaining to a single mutational signature discovery or prediction. This object is most similar to the now deprecated `musica_result` class. It contains slots for signatures, exposures, the number of signatures in the prediction, other parameters, credible intervals, metrics, any umaps generated, an identifying model ID, and the modality of the results. 

# Accessing results
<img width="1059" alt="image" src="https://github.com/user-attachments/assets/272124d0-2fb0-4d98-9723-7c547dd26090">

In order to access the signatures or exposures of a particular model, the name of the result list entry (called `result_name`), the modality, and the identifier for the result_model object (`model_id`) must all be provided to properly access the correct results. In all downstream functions, some or all of these must be provided. The default `result_name` is "result" and the default `modality` is "SBS96" but `model_id` must always be provided.

For example, suppose there is a musica object called "ex_musica" containing a SBS model stored in the default result list slot ("result") with a model ID of "ex_model". The `plot_signatures` function can be called with the following code:

    plot_signatures(ex_musica, model_id = ex_model, modality = "SBS96", result_name = "result")`

Since "result" is the default `result_name` and "SBS96" is the default `modality`, the following code produces identical output:

    plot_signatures(ex_musica, ex_model)`

## Using accessors
Accessors are written for all slots of the musica, result_collection, and result_model objects. For the deeper objects (result_collection and result_model, multiple versions of each accessor are created to accommodate multiple input objects. 

Slots in the result_collection object have accessors that can accept either a musica or a result_collection object:

    # Use the parameter accessor with a musica object input. A result name must also be supplied.
    parameter <- parameter(musica, result_name)

    # Use the parameter accessor with a result_collection object input. 
    parameter <- parameter(result_collection)

Slots in the result_model object have accessors that can accept either a musica, a result_collection or a result_model object:

    # Use the signatures accessor with a musica object input. A result name, modality, and model id must also be supplied.
    signatures <- signatures(musica, result_name, modality, model_id)

    # Use the signatures accessor with a result_collection object input. A modality and model id must be supplied.
    signatures <- signatures(result_collection, modality, model_id)

    # Use the signatures accessor with a result_model object input. No additional information is needed.
    signatures <- signatures(result_model)
    
