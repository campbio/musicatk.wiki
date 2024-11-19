Version 2.0.0 of musicatk introduces a new, restructured format for storing data and results. The `musica_result` class no longer exists, and all data is stored within `musica` class objects. This restructure allows for all results derived from the same input data to be stored in one object. 

# The musica object
<img width="1049" alt="image" src="https://github.com/user-attachments/assets/99eebb15-6495-4077-9cbe-b9b99e93b55d">

At the topmost level, the new `musica` object appears similar. Slots for variants (`variants`), count tables (`count_tables`), and sample annotations (`sample_annotations`) still exist. A new slot, called `result_list`, holds all information and data pertaining to any mutational signature discovery or prediction results derived from the given variants or count tables.

## The result list slot
<img width="1046" alt="image" src="https://github.com/user-attachments/assets/070589e0-865b-4554-b7ff-07cd57411b98">

The `result_list` slot is a list type. Each entry in the list is a `result_collection` class object, and each entry has a name associated. Separate entries can be used to store different analyses separately. For example, results from different algorithms or methods could be saved in separate result list entries. The default is to save all results to an entry named "result." To save elsewhere, an alternate name must be specified during the discovery or prediction with the `result_name` parameter. 

# The result_collection class
<img width="1049" alt="image" src="https://github.com/user-attachments/assets/1aa86211-b8d1-4361-8264-0952502d239e">

Each entry in the result list is a `result_collection` object. This object has three slots, for modality (`modality`), parameter (`parameter`), and hyperparameter (`hyperparameter`). The parameter and hyperparameter slots are used to store information about the model used. For example, specific parameters used for predicting signatures with the NMF algorithm. 

## The modality slot
<img width="1047" alt="image" src="https://github.com/user-attachments/assets/93950426-c46a-4b71-b336-74f1d181b87b">

The modality slot is a list type. Each entry specifies a different modality: SBS (single base substitution), DBS (double base substitution), or IND (indel). Each entry is also a list itself. Specifically, a list of `result_model` objects. For example, the third entry in the modality list above is named IND, and contains a list of `result_model` objects, each one detailing a different IND prediction. 

# The result_model object
<img width="1050" alt="image" src="https://github.com/user-attachments/assets/509ae843-ab22-4bfd-b43c-e768a379b75d">

Each entry in the modality list is a list of `result_model` objects. A `result_model` object contains information and data pertaining to a single mutational signature discovery or prediction. This object is most similar to the now deprecated `musica_result` class. It contains slots for signatures (`signatures`), exposures (`exposures`), the number of signatures in the prediction (`num_signatures`), other parameters (`other_parameters`), credible intervals (`credible_intervals`), metrics (`metrics`), an identifying model ID (`model_id`), any umaps generated (`umap`), and the modality of the results (`modality`). 

# Accessing results
<img width="1045" alt="image" src="https://github.com/user-attachments/assets/f2cac67f-d82c-423a-952d-cd2074702ff4">

In order to access the signatures or exposures of a particular model, the name of the result list entry (called `result_name`), the modality, and the identifier for the result_model object (`model_id`) must all be provided to properly access the correct results. In all downstream functions, some or all of these must be provided. The default `result_name` is "result" and the default `modality` is "SBS96" but `model_id` must always be provided.