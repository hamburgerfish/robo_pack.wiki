DataProcessor.**process_list**(**save_path**, **dec_data**, **dec_max_block_size**=None, **dec_create_masks**=True, **dec_block_size_exceeded_policy**=None, **enc_data**=None, **enc_max_block_size**=None, **enc_create_masks**=True, **enc_block_size_exceeded_policy**=None)  
  
This method uses the `DataProcessor`'s specified tokenizer(s) and their attributes, along with the `process_list` arguments to generate and save tensors that can be used by the transformer for training. dec_data can be in the form of a single string or a list of strings of training data while enc_data can only be in the form of a list of strings. If both dec_data and enc_data are specified, they must be of the same length and for each string dec_data[n], the corresponding encoder data must exist at enc_data[n] for all values of n. If block_size arguments are specified, the block_size_exceeded_policy can be used to specify the procedure if the DataProcessor encounters a piece of data larger than the respective block_size.  
  
## Parameters
**save_path** : str  
The path and prefix of .pt tensor files used for training transformers. The processed dec_data will be saved as (save_path)_decoder_data.pt, and decoder mask data will be saved as (save_path)_decoder_mask_data.pt. The processed enc_data will be saved as (save_path)_encoder_data.pt, and encoder mask data will be saved as (save_path)_encoder_mask_data.pt.  
&nbsp;  
&nbsp;  
**dec_data** : list[str], str  
The raw decoder data to be processed, in the form of a list of strings or a single string.  
&nbsp;  
&nbsp;  
**dec_max_block_size** : int  
The length of each piece of decoder processed data. Any piece of data shorter than the specified dec_max_block_size will be padded to match the length. Any piece of data longer than dec_max_block_size will be treated depending on the value specified in dec_block_size_exceeded_policy. If dec_max_block_size is None, the dec_data will be scanned and the maximum length of data in dec_data will be used as the dec_max_block_size. Default is None.  
&nbsp;  
&nbsp;  
**dec_create_mask** : bool  
If true, a tensor for decoder data masks will be created. The masks tensor will allow the transformer to ignore any padding tokens while training. Default is True.  
&nbsp;  
&nbsp;  
**dec_block_size_exceeded_policy** : str (None, "skip", "trim")  
Specifies the procedure to take if a piece of data larger than the specified dec_max_block_size is encountered. If None, an exception is raised. If "skip", that piece of data will be skipped for both dec_data and enc_data. If "trim", the data is truncated to length dec_max_block_size. Default is None.
&nbsp;  
&nbsp;  


**enc_data** : list[str]  
The raw encoder data to be processed, in the form of a list of strings. Default is None.  
&nbsp;  
&nbsp;  
**enc_max_block_size** : int  
The length of each piece of encoder processed data. Any piece of data shorter than the specified enc_max_block_size will be padded to match the length. Any piece of data longer than enc_max_block_size will be treated depending on the value specified in enc_block_size_exceeded_policy. If enc_max_block_size is None, the enc_data will be scanned and the maximum length of data in enc_data will be used as the enc_max_block_size. Default is None.  
&nbsp;  
&nbsp;  
**enc_create_mask** : bool  
If true, a tensor for encoder data masks will be created. The masks tensor will allow the transformer to ignore any padding tokens while training. Default is True.  
&nbsp;  
&nbsp;  
**enc_block_size_exceeded_policy** : str (None, "skip", "trim")  
Specifies the procedure to take if a piece of data larger than the specified enc_max_block_size is encountered. If None, an exception is raised. If "skip", that piece of data will be skipped for both dec_data and enc_data. If "trim", the data is truncated to length enc_max_block_size. Default is None.  
  
## Returns
None