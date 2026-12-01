# Books

Reusable text chunks and precomputed embeddings for Zhu Xi's Sishu Zhangju Jizhu (四書章句集註).

- [chunks.jsonl](https://github.com/triplespeak/Books/releases/download/v1.0.0/chunks.jsonl) contains 833 UTF-8 text records. Each line is a JSON object with `chunk_id`, `document`, `sequence`, and `text`.
- [embeddings.npy](https://github.com/triplespeak/Books/releases/download/v1.0.0/embeddings.npy) contains an 833 x 1,024 NumPy array of float32 vectors. Row 0 matches line 1 of the JSONL file, and so on. Keep that order when pairing vectors with chunk IDs.

## Embedding model

[Microsoft Harrier OSS v1 0.6B](https://huggingface.co/microsoft/harrier-oss-v1-0.6b), using the [Q8_0 GGUF conversion](https://huggingface.co/cstr/harrier-0.6b-GGUF) with the llama.cpp tokenizer repair and last-token pooling. The repaired file used was `harrier-0.6b-q8_0-llamacpp.gguf` (SHA-256 `89a78a2fe48c338b9e9d3c33c9315d946bf4dce74d18faae7bc94ae9475ff311`). Generate compatible query vectors with the same model and compare them to the stored vectors using cosine similarity.

Text from [Chinese Wikisource](https://zh.wikisource.org/wiki/%E5%9B%9B%E6%9B%B8%E7%AB%A0%E5%8F%A5%E9%9B%86%E8%A8%BB). The classical work is public domain. Wikisource contributions retain [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) where applicable. The repository documentation is MIT licensed.
