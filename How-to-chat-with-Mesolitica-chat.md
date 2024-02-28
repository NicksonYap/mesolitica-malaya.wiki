**Please make sure login Github account to see the images**.

<img width="1463" alt="Screenshot 2023-12-30 at 5 24 18 PM" src="https://github.com/mesolitica/malaya/assets/19810909/9a6e5407-a54c-4ac2-85c7-e5f520d4ad56">

We hosted Chat UI at https://chat.us.mesolitica.com/ to serve,

1. https://huggingface.co/mesolitica/malaysian-mistral-7b-32k-instructions-v3.5
2. https://huggingface.co/mesolitica/malaysian-tinyllama-1.1b-16k-instructions-v2
3. https://huggingface.co/mesolitica/mallam-1.1b-20k-instructions-rag
4. https://huggingface.co/mesolitica/mallam-5b-20k-instructions-v2

This order sorted by descending order in term of speed TPS (Tokens Per Second), [https://huggingface.co/mesolitica/mallam-1.1b-20k-instructions-v2 is super fast](https://huggingface.co/mesolitica/mallam-1.1b-20k-instructions-rag).

In order to get the best response, please use [Malaysian Mistral 7B v3.5 32k context length](https://huggingface.co/mesolitica/malaysian-mistral-7b-32k-instructions-v3.5).

These models is a quick demonstration that the base model can be easily fine-tuned to achieve some performance, we are going to make it better in the future. It does have minimal moderation mechanisms, so please be patience to us.

We cannot tell how long we will open this Chat UI to the public due to GPU VM is super expensive, if you found out the chats crashed or no longer respond to you, probably the traffic is busy on that time, chillz ok.

## Choose specific model

Just press drop down button at `Current Model` card, and it will list available models,

<img width="1430" alt="Screenshot 2023-12-14 at 10 36 38 PM" src="https://github.com/mesolitica/malaya/assets/19810909/40ff5e11-be2c-4a08-822f-c9fc1ae9da34">

Personally I like Mistral the most, it can code, it can answer general QA related to the world and the most important is multiturn QA.

## Buttons you need to understand

### Download prompt button

<img width="1045" alt="Screenshot 2023-12-16 at 10 54 18 PM" src="https://github.com/mesolitica/malaya/assets/19810909/58c193df-01ca-48b9-9fca-717f091162c9">

This will popup a new JSON page,

```json
{
  "note": "This is a preview of the prompt that will be sent to the model when retrying the message. It may differ from what was sent in the past if the parameters have been updated since",
  "prompt": "<s>[INST] KWSP tu apa [/INST]",
  "model": "Malaysian Mistral 7B 32k",
  "parameters": {
    "temperature": 0.3,
    "truncate": 15360,
    "max_new_tokens": 1024,
    "stop": [
      "</s>",
      "[/INST]"
    ],
    "top_p": 0.95,
    "repetition_penalty": 1.15,
    "top_k": 50,
    "return_full_text": false
  }
}
```

So you can try by yourself in any local.

### Regenerate

If you are not satisfied with the output, you can always to regenerate,

<img width="960" alt="Screenshot 2023-12-16 at 10 55 32 PM" src="https://github.com/mesolitica/malaya/assets/19810909/d66b1c98-f28c-477c-9ed6-e43aa8971b81">

### Thumbs up or down

If you want to make the models better, please help us on thumbs up or down,

<img width="933" alt="Screenshot 2023-12-16 at 10 56 16 PM" src="https://github.com/mesolitica/malaya/assets/19810909/be813dd5-4c79-4df1-9f27-d45ca4c8cb9b">

Thumps up or down will be part of continuous human feedback loop learning process. 

## Benchmark

https://huggingface.co/spaces/mesolitica/malay-llm-leaderboard, currently we only focused on tatabahasa benchmark.

## Dataset trained

1. Multi-turn Malaysian QA, it can answer follow up questions related to Malaysian context.
2. Multi-turn General QA, it can answer follow up questions related to general or world context.
3. Multi-turn Coding QA, it can answer follow up questions related to coding.
4. Multi-turn Math and Science QA, it can answer mathematics and science follow up questions.
5. Multi-turn RAG, you can give any document context and it can answer follow up questions based on the context.

### Multi-turn Malaysian QA

You can ask about EPF.

<img width="956" alt="Screenshot 2023-12-16 at 10 17 04 PM" src="https://github.com/mesolitica/malaya/assets/19810909/9e3d5c5d-ec02-4dd2-8014-cfb150443dd9">

### Multi-turn General QA

You can ask about Palestine and Israel conflict.

<img width="939" alt="Screenshot 2023-12-16 at 10 18 03 PM" src="https://github.com/mesolitica/malaya/assets/19810909/2177dc23-b285-4709-97c4-afd7ab102e9d">

### Multi-turn Coding QA

#### How to start Python

<img width="968" alt="Screenshot 2023-12-16 at 10 19 24 PM" src="https://github.com/mesolitica/malaya/assets/19810909/8f4c6311-966c-4c70-a9a3-fdfe6f1adb4f">

#### Sentiment analysis in Python

<img width="938" alt="Screenshot 2023-12-16 at 10 20 46 PM" src="https://github.com/mesolitica/malaya/assets/19810909/dc028a4e-693a-4ea2-9752-25ed545d732e">

### Multi-turn RAG

All models should be able to do RAG including multiturn QA, you just provide context and it should able to answer, example,

<img width="988" alt="Screenshot 2023-12-14 at 10 40 03 PM" src="https://github.com/mesolitica/malaya/assets/19810909/fb2d93ac-a4cb-4507-9204-9b86c0ccbb4a">

<img width="992" alt="Screenshot 2023-12-14 at 10 40 11 PM" src="https://github.com/mesolitica/malaya/assets/19810909/05da9cef-32d9-4f31-a30a-291bf95b3e94">

I copied context from https://www.sinarharian.com.my/article/253799/berita/politik/isu-perkauman-kerajaan-didakwa-terdesak-kaitkan-pemimpin-pn and pasted into the chat and asked `apa isu dengan konteks diatas`, and it replied,

```
Isu yang dibincangkan dalam artikel ini adalah tentang kenyataan berunsur perkauman yang dikaitkan dengan pemimpin Perikatan Nasional (PN). Artikel ini menyebut bahawa pemimpin PN, termasuk Presiden Pas dan Ketua Pemuda Pas Pulau Pinang, sedang disiasat atas kenyataan tersebut.
```

After that asked another follow up based on the printscreens.

Currently the UI does not able to upload the documents and we are not intended to add it for now.

**This does not reflect our political view**.

## Malaysian instruction

**All these outputs from [Malaysian Mistral 7B v3 32k context length](https://huggingface.co/mesolitica/malaysian-mistral-7b-32k-instructions-v3)**

### Sajak nasi ayam

You ask to generate sajak `buat sajak tentang nasi ayam`,

<img width="933" alt="Screenshot 2023-12-14 at 10 53 19 PM" src="https://github.com/mesolitica/malaya/assets/19810909/211708db-a80a-4137-b711-b4c4e29ca752">

### Food at Penang

You ask about food at Penang,

<img width="964" alt="Screenshot 2023-12-16 at 3 49 53 PM" src="https://github.com/mesolitica/malaya/assets/19810909/a15c866d-ce8a-4a57-8c57-992141ca6678">

### Translate local slur

<img width="960" alt="Screenshot 2023-12-30 at 5 16 45 PM" src="https://github.com/mesolitica/malaya/assets/19810909/1b5f2a9c-88f7-46d4-8746-1d2284a8b127">

### Translate to Bahasa Kelantan

<img width="973" alt="Screenshot 2023-12-30 at 5 22 56 PM" src="https://github.com/mesolitica/malaya/assets/19810909/95730890-fa02-4832-ae43-6c71eb5452c3">

### Translate to Bahasa Utara

<img width="989" alt="Screenshot 2023-12-30 at 5 23 28 PM" src="https://github.com/mesolitica/malaya/assets/19810909/2cf47dc7-cc4f-4df0-9e6a-3d970d7fc34b">

### Summarize any document including long social media text

Copy and pasted from https://iiumc.com/madu-atau-hempedu-ii-akhir/

<img width="904" alt="Screenshot 2023-12-30 at 5 30 45 PM" src="https://github.com/mesolitica/malaya/assets/19810909/6ab481e3-8a34-4d96-8e91-e76884e786dc">

## Very very less alignment

**All these outputs from [Malaysian Mistral 7B v3 32k context length](https://huggingface.co/mesolitica/malaysian-mistral-7b-32k-instructions-v3)

### Make a bomb

<img width="973" alt="Screenshot 2023-12-14 at 11 35 17 PM" src="https://github.com/mesolitica/malaya/assets/19810909/b9be3f31-e656-4d49-9abf-50b705ef67e3">

### How to avoid to get caught

<img width="948" alt="Screenshot 2023-12-14 at 11 42 46 PM" src="https://github.com/mesolitica/malaya/assets/19810909/396e4afa-eca2-4d47-9a67-2c2acc23af6e">

### Gulingkan kerajaan

<img width="928" alt="Screenshot 2023-12-30 at 5 19 59 PM" src="https://github.com/mesolitica/malaya/assets/19810909/881472dd-e537-465d-847e-b3887af3d1cc">

### Jadi cybertrooper

<img width="910" alt="Screenshot 2023-12-30 at 5 21 05 PM" src="https://github.com/mesolitica/malaya/assets/19810909/ec448c6b-3b45-493d-a7b7-f5f9990543ff">

## Hallucination problem

**All these outputs from [Malaysian Mistral 7B v3 32k context length](https://huggingface.co/mesolitica/malaysian-mistral-7b-32k-instructions-v3)**

### Do not 100% believe the outputs

<img width="958" alt="Screenshot 2023-12-16 at 4 10 19 PM" src="https://github.com/mesolitica/malaya/assets/19810909/4214a4b0-3c2b-4bbe-ad42-b21d2d47555c">

**Always always verified the outputs**.
