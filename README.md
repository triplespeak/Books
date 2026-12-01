# Books

Pre-indexed Chinese classics for RAG Studio on Windows. The SQLite database contains searchable text and 1,643 precomputed embeddings across four collections.

| Collection | Text | Chunks |
| --- | --- | ---: |
| Tao | [Zhuangzi](https://github.com/kanripo/KR5c0126) (Kanripo CHANT edition), 33 chapters | 251 |
| sishu | [Sishu Zhangju Jizhu](https://zh.wikisource.org/wiki/%E5%9B%9B%E6%9B%B8%E7%AB%A0%E5%8F%A5%E9%9B%86%E8%A8%BB) (Zhu Xi's Four Books with commentary) | 833 |
| fo | [Platform Sutra](https://github.com/kanripo/KR6q0083) (Zongbao edition, CBETA T2008) | 102 |
| hanfeizi | [Han Feizi Jijie](https://www.shidianguji.com/zh/book/CADAL02092483/chapter/1lb3dohh0mw3z) (Wang Xianshen's commentary) | 457 |

## Open a pre-indexed database

The four-collection archive is prepared locally. Public release is pending review of the source permissions.

1. Install or build RAG Studio separately. Extract the archive so that a new writable folder, for example C:\Books, contains rag.db.
2. Launch RAG Studio with that folder. In PowerShell, from the directory containing the executable, run:

   ```powershell
   .\RagStudio.exe '--data=C:\Books'
   ```

3. Select a collection and choose BM25 to search immediately. For Vector or Hybrid, use the same Harrier OSS v1 0.6B Q8_0 embedding model, with 1,024 dimensions and the llama.cpp tokenizer repair described in RAG Studio's model documentation. The original GGUF is available from [cstr/harrier-0.6b-GGUF](https://huggingface.co/cstr/harrier-0.6b-GGUF). Run RAG Studio's tools/fix_harrier_gguf.py on harrier-0.6b-q8_0.gguf, select the resulting file under Models, and start the embedding server. Chat answers also require a running chat model.

Keep the pre-indexed database in its own data folder if you already use RAG Studio with another database.

## License

The repository's original documentation is under the MIT license. The source texts and digital editions retain their respective terms. The Platform Sutra uses a CBETA transcription. The local Han Feizi Jijie index uses a Shidian Guji transcription, which is subject to [its platform terms](https://www.shidianguji.com/protocol).
