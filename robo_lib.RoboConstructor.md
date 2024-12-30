class robo_lib.**RoboConstructor**(**n_embed**, **dec_n_blocks**, **dec_n_head**, **dec_vocab_size**, **dec_block_size**, **dec_expansion_factor**=4, **enc_n_blocks**=0, **enc_n_head**=None, **enc_vocab_size**=None, **enc_block_size**=None, **enc_expansion_factor**=4, **dropout**=0.1, **device**=None)  
  
The `RoboConstructor` class is used for automatically creating a transformer model based on the specified configurations. The `RoboConstructor` instance can be trained and used to generate content, learned from training data, based on a specified input.  
  
## Parameters
**n_embed** : int  
The number of embedding dimensions each token is projected into for self-attention.  
&nbsp;  
&nbsp;  
**dec_n_blocks** : int  
The number of consecutive decoder blocks in the transformer.  
&nbsp;  
&nbsp;  
**dec_n_head** : int  
The number of attention heads for the decoder blocks' multi-headed self-attention. The head size is calculated as `n_embed // head_size`.  
&nbsp;  
&nbsp;  
**dec_vocab_size** : int  
The vocabulary size of the decoder tokenizer.  
&nbsp;  
&nbsp;  
**dec_block_size** : int  
The maximum length of the data the decoder is able to process at a given time. This value should not be larger than the length of each piece of decoder data. If this value is smaller than each piece of decoder data, a random section (with minimal padding) of each piece of decoder data is taken for training.  
&nbsp;  
&nbsp;  
**dec_expansion_factor** : int  
The factor by which the linear layers at the end of each decoder block projects the n_embed values into. Default is 4.  
&nbsp;  
&nbsp;  
**enc_n_blocks** : int  
The number of consecutive encoder blocks in the transformer. Default is 0.  
&nbsp;  
&nbsp;  
**enc_n_head** : int  
The number of attention heads for encoder blocks' multi-headed self-attention. The head size is calculated as `n_embed // head_size`. Default is None  
&nbsp;  
&nbsp;  
**enc_vocab_size** : int  
The vocabulary size of the encoder tokenizer. Default is None  
&nbsp;  
&nbsp;  
**enc_block_size** : int  
The maximum length of the data the encoder is able to process at a given time. This value should not be larger than the length of each piece of encoder data. If this value is smaller than each piece of encoder data, a random section (with minimal padding) of each piece of encoder data is taken for training. Default is None.  
&nbsp;  
&nbsp;  
**enc_expansion_factor** : int  
The factor by which the linear layers at the end of each encoder block projects the n_embed values into. Default is 4.  
&nbsp;  
&nbsp;  
**enc_positional_encoding** : bool  
If set to False, positional encoding is not applied to encoder input. Default is True.  
&nbsp;  
&nbsp;  
**dropout** : float  
The dropout value used for training. Dropout nullifies a random fraction of the trainable weights each iteration to optimise the training of each weight. Default is 0.1.  
&nbsp;  
&nbsp;  
**device** : str (None, "cuda", "mps", "cpu")  
The device which will be used to carry out the matrix calculations for training and generating. If device is None, the first available out of ("cuda", "mps", "cpu") will be used. It is highly recommended to install [torch cuda](https://pytorch.org/get-started/locally/) if a CUDA compatible device is available, as it is not part of the dependencies for this package. Default is None.  
  
## Attributes
**n_embed** : int  
Specified n_embed value when initialised.  
&nbsp;  
&nbsp;  
**dec_n_blocks** : int  
The number of consecutive decoder blocks in the transformer.  
&nbsp;  
&nbsp;  
**dec_n_head** : int  
The number of attention heads for the decoder blocks' multi-headed self-attention.  
&nbsp;  
&nbsp;  
**dec_vocab_size** : int  
The vocabulary size of the decoder tokenizer.  
&nbsp;  
&nbsp;  
**dec_block_size** : int  
The maximum length of the data the decoder is able to process at a given time.  
&nbsp;  
&nbsp;  
**dec_expansion_factor** : int  
The factor by which the linear layers at the end of each decoder block projects the n_embed values into.  
&nbsp;  
&nbsp;  
**dec_token_embedding_table** : torch.nn.Embedding  
The embedding table for decoder tokens, of shape (dec_vocab_size, n_embed).  
&nbsp;  
&nbsp;  
**dec_positional_embedding_table** : torch.nn.Embedding  
The embedding table for decoder positional encoding of shape (dec_block_size, n_embed)  
&nbsp;  
&nbsp;  
**decoder_blocks** : MySequential  
The sequence of decoder blocks in the transformer.  
&nbsp;  
&nbsp;  
**enc_n_blocks** : int  
The number of consecutive encoder blocks in the transformer.  
&nbsp;  
&nbsp;  
**enc_n_head** : int  
The number of attention heads for encoder blocks' multi-headed self-attention.  
&nbsp;  
&nbsp;  
**enc_vocab_size** : int  
The vocabulary size of the encoder tokenizer.  
&nbsp;  
&nbsp;  
**enc_block_size** : int  
The maximum length of the data the encoder is able to process at a given time.  
&nbsp;  
&nbsp;  
**enc_expansion_factor** : int  
The factor by which the linear layers at the end of each encoder block projects the n_embed values into.  
&nbsp;  
&nbsp;  
**enc_token_embedding_table** : torch.nn.Embedding  
The embedding table for encoder tokens, of shape (enc_vocab_size, n_embed).  
&nbsp;  
&nbsp;  
**enc_positional_embedding_table** : torch.nn.Embedding  
The embedding table for encoder positional encoding of shape (enc_block_size, n_embed)  
&nbsp;  
&nbsp;  
**encoder_blocks** : MySequential  
The sequence of encoder blocks in the transformer.  
&nbsp;  
&nbsp;  
**dropout** : float  
The dropout value used for training.  
&nbsp;  
&nbsp;  
**device** : str  
The device used to carry out the matrix calculations for training and generating.  
&nbsp;  
&nbsp;  
**ln** : torch.nn.Layernorm  
Layer normalisation applied on final decoder output.  
&nbsp;  
&nbsp;  
**lid** : torch.nn.Linear  
Final linear layer projecting final decoder output into logits of length dec_vocab_size.