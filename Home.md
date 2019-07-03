# Code-Duplication Wiki
###### _Project name pending_

File structure

```
┬
├ main.py               # Main code runs here - pulls requests from StackExchange
├ astformer.py          # Forms abstract syntax tree and sanitizes code if possible
├ gitpickler.py         # Serializer for the API call results
├ gitdump.pickle        # The pickle dump file
├ keyword_analyzer.py   # Analyzes keywords for the tokenizer
├ sanitizecode.py       # Backend for ASTFormer
├ scraper.py            # Web scraper to get code blocks for analysis
└ trie.py               # Trie data structure
```
