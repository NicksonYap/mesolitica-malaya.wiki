We recently released Audio LLM and Speech LLM that been trained on top of https://huggingface.co/mesolitica/Malaysian-Qwen2.5-7B-Instruct,

1. Audio LLM, https://huggingface.co/mesolitica/Malaysian-Qwen2.5-7B-Audio-Instruct,

- The model suitable for audio understanding, it is been trained on various audio classification domains, ASR, Audio translation, speaker diarization, and audio description.
- We use freezed Whisper Large V3 Encoder without any pooling, means 30 seconds audio consumed 1500 tokens or 1 token equal to 0.02 seconds.
- Projection, Embedding and LM Head layers are done in full parameter finetuning.
- LoRA for other linear layers with rank 64 and alpha 128.
- Training done in multipacking with 8192 context length.
- List of dataset inside model card.

2. Speech LLM, https://huggingface.co/mesolitica/Malaysian-Qwen2.5-7B-Speech-Instruct,

- The model suitable for speech instructions, it is been trained on actual conversations related to coding, politics, chat assistant and general QA.
- We use freezed Whisper Large V3 Encoder without any pooling, means 30 seconds audio consumed 1500 tokens or 1 token equal to 0.02 seconds.
- Projection, Embedding and LM Head layers are done in full parameter finetuning.
- LoRA for other linear layers with rank 64 and alpha 128.
- Training done in multipacking with 10240 context length.
- List of dataset inside model card.