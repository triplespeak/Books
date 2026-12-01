# Books

Pre-indexed Chinese classics for RAG Studio on Windows. The release contains Zhu Xi's [Sishu Zhangju Jizhu](https://zh.wikisource.org/wiki/%E5%9B%9B%E6%9B%B8%E7%AB%A0%E5%8F%A5%E9%9B%86%E8%A8%BB) in 33 documents and 833 pre-indexed chunks.

## Open a pre-indexed database

Download [Books-v1.0.0.zip](https://github.com/triplespeak/Books/releases/download/untagged-44750b3962c4007f9703/Books-v1.0.0.zip).

1. Install or build RAG Studio separately. Extract the archive so that a new writable folder, for example C:\Books, contains rag.db.
2. Launch RAG Studio with that folder. In PowerShell, from the directory containing the executable, run:

   ```powershell
   .\RagStudio.exe '--data=C:\Books'
   ```

3. Select a collection and choose BM25 to search immediately. For Vector or Hybrid, use the same Harrier OSS v1 0.6B Q8_0 embedding model, with 1,024 dimensions and the llama.cpp tokenizer repair described in RAG Studio's model documentation. The original GGUF is available from [cstr/harrier-0.6b-GGUF](https://huggingface.co/cstr/harrier-0.6b-GGUF). Run RAG Studio's tools/fix_harrier_gguf.py on harrier-0.6b-q8_0.gguf, select the resulting file under Models, and start the embedding server. Chat answers also require a running chat model.

Keep the pre-indexed database in its own data folder if you already use RAG Studio with another database.

## License

The repository's original documentation is MIT licensed. The classical text is in the public domain. Wikisource contributors are credited through the source page history, and [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) applies where applicable. The release includes source attribution.
