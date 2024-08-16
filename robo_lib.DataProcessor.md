class robo_lib.**DataProcessor**(**dec_tokenizer**, **enc_tokenizer**=None)  
  
DataProcessor can be used to process data into a format suitable for training transformers. This includes tokenization, padding, cleaning, trimming and generating masks. This class is initialised by specifying the decoder (and encoder) tokenizers.  
  
## Parameters
**dec_tokenizer** : robo_lib.TokenizerConstructor  
The tokenizer used for the decoder data.  
&nbsp;  
&nbsp;  
**enc_tokenizer** : robo_lib.TokenizerConstructor  
Thetokenizer used for the encoder data. If the transformer is decoder-only, this argument can be left unspecified. Default is None.  

## Attributes
**dec_tokenizer** : robo_lib.TokenizerConstructor  
The tokenizer specified as dec_tokenizer upon initialisation.  
&nbsp;  
&nbsp;  
**enc_tokenizer** : robo_lib.TokenizerConstructor  
The tokenizer specified as enc_tokenizer upon initialisation