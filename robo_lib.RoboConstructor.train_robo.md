RoboConstructor.**train_robo**(**max_iters**, **eval_interval**, **batch_size**, **dec_training_path**, **dec_eval_path**=None, **dec_training_masks_path**=None, **dec_eval_masks_path**=None, **enc_training_path**=None, **enc_eval_path**=None, **enc_training_masks_path**=None, **enc_eval_masks_path**=None, **eval_iters**=3, **learning_rate**=1e-4, **pad_token**=None, **dec_tokenizer**=None, **save_path**=None, **label_smoothing**=None)  
  
This method trains the `RoboConstructor` instance on specified data. The training data should be in the form of a tensor of shape (n, dec_block_size) and (n, enc_block_size) for decoder and encoder respectively, where n can be any integer. Additional training parameters can also be specified as arguments to customize training.  
  
## Parameters
**max_iters** : int  
The number of training iterations before training stops.  
&nbsp;  
&nbsp;  
**eval_interval** : int  
Number of training iterations to run before evaluating the model. Model will be evaluated after every eval_intervals training iterations.  
&nbsp;  
&nbsp;  
**batch_size** : int  
Batch size of training iteration. Each training iteration, the model trains on batch_size pieces of data in parallel.  
&nbsp;  
&nbsp;  
**dec_training_path** : str  
Path to .pt tensor file containing processed decoder training data.  
&nbsp;  
&nbsp;  
**dec_eval_path** : str  
Path to .pt tensor file containing processed decoder validation data. Default is None.  
&nbsp;  
&nbsp;  
**dec_training_masks_path** : str  
Path to .pt tensor file containing decoder training mask data. Default is None.  
&nbsp;  
&nbsp;  
**dec_eval_masks_path** : str  
Path to .pt tensor file containing decoder validation mask data. Default is None.  
&nbsp;  
&nbsp;  

**enc_training_path** : str  
Path to .pt tensor file containing processed encoder training data. Default is None.  
&nbsp;  
&nbsp;  
**enc_eval_path** : str  
Path to .pt tensor file containing processed encoder validation data. Default is None.  
&nbsp;  
&nbsp;  
**enc_training_masks_path** : str  
Path to .pt tensor file containing encoder training mask data. Default is None.  
&nbsp;  
&nbsp;  
**enc_eval_masks_path** : str  
Path to .pt tensor file containing encoder validation mask data. Default is None.  
&nbsp;  
&nbsp;  
**eval_iters** : int  
Number of iterations to run validation for. validation will run eval_iters iterations on both training and validation data. Default is 3.  
&nbsp;  
&nbsp;  
**learning_rate** : float  
Learning rate of model used in back propagation while training. Default is 1e-4.  
&nbsp;  
&nbsp;  
**pad_token** : int  
The token used for padding in training data. Any pad_tokens will be ignored when calculating loss. If pad_token is None, the dec_tokenizer.pad_token will be used if available. Default is None.  
&nbsp;  
&nbsp;  
**dec_tokenizer** : TokenizerConstructor  
The tokenizer used for decoder data. Default is None.  
&nbsp;  
&nbsp;  
**save_path** : str  
Path to which the trained RoboConstructor instance is saved to every eval_intervals iterations, and after max_iters iteratons are completed. Default is None.  
&nbsp;  
&nbsp;  
**label_smoothing** : float  
Label smoothing value to use when calculating loss. Default is 0.1.  
  
## Returns
None