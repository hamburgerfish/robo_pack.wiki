RoboConstructor.**generate**(**inputs**, **max_new_tokens**=None, **dec_tokenizer**=None, **enc_tokenizer**=None, **dec_start_token**=None, **enc_start_token**=None, **dec_end_token**=None, **enc_end_token**=None, **separator_token**=None, **new_line_token**=None, **temperature**=1, **top_k**=None, **top_p**=None)  
  
This method uses the trained `RoboConstructor` instance to generate content based on the specified conditions such as the input, number of tokens to generate, temperature, top_k and top_p. If a non-`TokenizerConstructor` tokenizer is used, this method allows the user to specify the input as a tokenized list, and specify the individual tokens essential in generating new tokens such as the start/end tokens. not specifying tokenizers results in a tokenized list output instead of a string.  
  
## Parameters
**inputs** : list[int], str  
The input context used to generate new tokens. The input can be in the form of a tokenized list of integers, or a string, if the relevant tokenizer is specified.  
&nbsp;  
&nbsp;  
**max_new_tokens** : int  
The maximum number of new tokens to generate. If dec_end_token is specified, or the specified dec_tokenizer has a not None end_token, new tokens will no longer be generated if the last token generated is the end_token. If max_new_tokens is larger than the `RoboConstructor` instance's dec_block_size, a sliding window of size dec_block_size will be used along the generated content until max_new_tokens are generated or a dec_end_token is generated. This may result in the transformer "forgetting" information or context. If max_new_tokens is None, max_new_tokens will be set to dec_block_size. Default is None.  
&nbsp;  
&nbsp;  
**dec_tokenizer** : TokenizerConstructor  
The tokenizer used for decoder data. Default is None.  
&nbsp;  
&nbsp;  
**enc_tokenizer**: TokenizerConstructor  
The tokenizer used for encoder data. Default is None.  
&nbsp;  
&nbsp;  
**dec_start_token** : int  
The start token used for decoder data. If None, `dec_tokenizer.start_token` is used. If dec_tokenizer is None or dec_tokenizer does not have a start_token, this argument must be specified if using an encoder-decoder model. Default is None.  
&nbsp;  
&nbsp;  
**enc_start_token** : int  
The start token used for encoder data. If None, `enc_tokenizer.start_token` is used. Default is None.  
&nbsp;  
&nbsp;  
**dec_end_token** : int  
The end token used for decoder data. If None, `dec_tokenizer.end_token` is used. Default is None.  
&nbsp;  
&nbsp;  
**enc_end_token** : int  
The end token used for encoder data. If None, `enc_tokenizer.end_token` is used. Default is None.  
&nbsp;  
&nbsp;  
**separator_token** : int  
Token used to separate input tokens from generated tokens, for a decoder-only model. This must be specified if distinction between input and generated tokens are necessary such as, for language translation or a chat-bot. This value should be the same token id as the tokens used between input and output in training data. Default is None.  
&nbsp;  
&nbsp;  
**new_line_token** : int  
The new line token used for decoder data. If None, `decoder_tokenzier.new_line_token` is used. If dec_tokenizer does not have a new_line_token, and new_line_token is not specified, generated content will appear as a single line of text. Default is None.  
&nbsp;  
&nbsp;  
**temperature** : float  
The temperature of the model. Higher temperatures generate more creative outputs, only if top_k > 1. It is recommended to keep this value between 1 and 1.7. Default is 1.  
&nbsp;  
&nbsp;  
**top_k** : int  
The top_k value of the model. When generating a new token, the top_k highest probabilities of the generated logits are considered and weighted random choice is made between these top_k tokens. Default is None.  
&nbsp;  
&nbsp;  
**top_p** : float  
The top_p value of the model. When generating a new token, the tokens making up a cumulative probability of top_p, in descending order of probabilities is considered when selecting a new token. A weighted random choice is made between these tokens to determine the next token. Default is None.  
  
## Returns
list[int], str