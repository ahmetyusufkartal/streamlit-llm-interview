# Teknik Mülakat Asistanı

Teknik mülakat pratiği için geliştirilmiş bir Streamlit prototipi. Bir rol ve deneyim seviyesi seçerek örnek teknik sorulara cevap verebilir ve modelden geri bildirim alabilirsiniz. Llama ve Mistral sayfalarında zorluk seviyesi de seçilebilir.

![Açılış ekranındaki mülakat animasyonu](gif%20-2.gif)

## Model seçenekleri

| Seçenek | Nasıl çalışır? |
| --- | --- |
| **Llama 3** | Ollama üzerinden yerelde çalışır. Soru üretme, geri bildirim ve karşılıklı mülakat akışında kullanılır. |
| **Mistral 7B Instruct v0.3** | Model ağırlıklarını Hugging Face’ten indirir ve `mistral-inference` ile yerelde çalıştırır. |
| **GPT-2** | `openai-community/gpt2` modelini Hugging Face Transformers ile yükler. Arayüzde “ChatGPT” olarak görünen bu sayfa ChatGPT API’sini kullanmaz. |

## Yerelde başlatma

Git ve Python kurulu olmalı. Bir sanal ortam kullanmanız önerilir.

```bash
git clone https://github.com/ahmetyusufkartal/streamlit-llm-interview.git
cd streamlit-llm-interview
python -m pip install "streamlit>=1.36" pandas numpy
python -m streamlit run streamlit_app.py
```

Açılış ekranının ardından önce **Llama** sayfasını denemek için [Ollama’yı](https://ollama.com/download) kurup çalıştırın. Bir terminalde şu komutları çalıştırın:

```bash
ollama pull llama3
python -m pip install langchain-ollama
```

Uygulama zaten açıksa, paketleri kurduktan sonra yeniden başlatın. Kenar çubuğundan **Llama** sayfasını veya karşılıklı mülakat için **mulakat** sayfasını seçin.

Diğer sayfalar ek bağımlılıklar ister. **GPT-2** için `transformers` ve sisteminize uygun [PyTorch](https://pytorch.org/get-started/locally/) gerekir. **Mistral** için ayrıca `mistral-inference`, `transformers` ve `huggingface-hub` gerekir; deponun [kurulum notları](Requirements.txt) CUDA 12.1 ortamını örnek alır. `Requirements.txt` bir not dosyasıdır; doğrudan `pip install -r` ile kullanılmaz.

## Kullanım notu

Bu proje mülakat pratiği içindir. Modelin geri bildirimi hatalı olabilir ve işe alım değerlendirmesi yerine geçmez. Deneysel PDF özgeçmiş sayfasında pratik yaparken gerçek kişisel bilgiler yerine örnek veri kullanın.
