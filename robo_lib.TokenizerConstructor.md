class robo_lib.**TokenizerConstructor**(**min_frequency**=2, 
                 **tokenizer_type**="BPE", 
                 **pre_tokenizers**=["Whitespace"], 
                 **normalizers**=["Lowercase", "NFD", "StripAccents", "Strip"], 
                 **special_tokens**=[], 
                 **unknown_token_string**="\<unk>", 
                 **start_token_string**="\<sos>", 
                 **end_token_string**="\<eos>", 
                 **pad_token_string**="\<pad>", 
                 **new_line_token_string**="\n", 
                 **vocab_size**=30000)  
  
A custom tokenizer constructor that can be trained on any .txt file. This is a simplified implementation of the [tokenizers](https://pypi.org/project/tokenizers/#description) library.
## Parameters
**min_frequency** : int  
The frequency a token must appear in the training data for it to be part of the tokenizer's vocabulary. Default is 2.  
&nbsp;  
&nbsp;  
**tokenizer_type** : str ("BPE", "WordLevel", "WordPiece", "Unigram")  
The type of tokenisation to use. Default is "BPE".  
&nbsp;  
&nbsp;  
**pre_tokenizers** : list[str], str  
The type of pre-tokenizer(s) to use. Pre-tokenizers treats the data in a certain way for tokenizing. For example, "Whitespace" separates tokens by spaces. Multiple pre-tokenizers can be specified as a list. Default is ["Whitespace"].  
&nbsp;  
&nbsp;  
**normalizers** : list[str], str  
The type of normalizer(s) to use. Normalizers process the data in a certain way before tokenizing. For example "Lowercase" converts text to lowercase, so uppercase and lowercase values are treated as the same value. Multiple normalizers can be specified as a list. Default is ["Lowercase", "NFD", "StripAccents", "Strip"]  
&nbsp;  
&nbsp;  
**special_tokens** : list[str], str  
Any special tokens specified here, will manually added to the tokenizer's vocabulary. Special tokens are not converted to strings when decoded. unknown_token_string, start_token_string, end_token_string, pad_token_string and new_line_token_string are automatically included in special_tokens. Default is [].  
&nbsp;  
&nbsp;  
**unknown_token_string** : str  
The token used to tokenize values not present in the tokenizer's vocabulary. Default is "\<unk>".  
&nbsp;  
&nbsp;  
**start_token_string** : str  
The token used to indicate the start of a sentence. Default is "\<sos>".  
&nbsp;  
&nbsp;  
**end_token_string** : str  
The token used to indicate the end of a sentence. Default is "\<eos>".  
&nbsp;  
&nbsp;  
**pad_token_string** : str  
The token used to pad sentendes to a desired length. Default is "\<pad>".  
&nbsp;  
&nbsp;  
**new_line_token_string** : str  
The token used as a linebreak. Default is "\n".  
&nbsp;  
&nbsp;  
**vocab_size** : int  
The maximum vocabulary size of the tokenizer. Default is 30000.
  
## Attributes
**vocab_size**  
Vocabulary size of tokenizer. untrained tokenizers have a vocab_size of None.  
&nbsp;  
&nbsp;  
**special_tokens**  
A list of special tokens present in the tokenizer's vocabulary, including: unknown_token_string, start_token_string, end_token_string, pad_token_string, new_line_token_string if specified in initialisation.  
&nbsp;  
&nbsp;  
**unkown_token**  
The tokenizer's unkown token id, if unkown_token_string was specified in initialisation.  
&nbsp;  
&nbsp;  
**start_token**  
The tokenizer's start token id, if start_token_string was specified in initialisation.  
&nbsp;  
&nbsp;  
**end_token**  
The tokenizer's end token id, if end_token_string was specified in initialisation.  
&nbsp;  
&nbsp;  
**pad_token**  
The tokenizer's pad token id, if pad_token_string was specified in initialisation.  
&nbsp;  
&nbsp;  
**new_line_token**  
The tokenizer's new_line token id, if new_line_token_string was specified in initialisation.  
&nbsp;  
&nbsp;  
**tokenizer_type**  
The tokenizer's tokenizing type, specified in initialisation. This value is not the specified string, but its respective `tokenizers.Tokenizer` instance.
&nbsp;  
&nbsp;  
**trainer**  
The tokenizer's trainer. This is the `tokenizer_type`'s respective trainer. This value is the `tokenizers.trainers.*Trainer` instance.
