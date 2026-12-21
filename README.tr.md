[English](./README.md) · **Türkçe**

# Qwen-Image-2512 · Image Studio

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/emrebalkan16/qwen-image-2512-colab-image-studio/blob/main/qwen_image_studio.ipynb)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB)
![Motor Diffusers](https://img.shields.io/badge/Motor-Diffusers-087F8C)
![Ağırlıklar BF16](https://img.shields.io/badge/A%C4%9F%C4%B1rl%C4%B1klar-BF16-6750cc)
![Görsel PNG](https://img.shields.io/badge/G%C3%B6rsel-PNG-A43421)

Telefonunuzdan bir görseli anlatın ve PNG olarak indirin. Türkçe web arayüzü, Colab GPU'sunda Diffusers ile [Qwen-Image-2512](https://huggingface.co/Qwen/Qwen-Image-2512) modelini çalıştırır.

<p align="center">
  <img src="./docs/flow-tr.svg" width="280" alt="Açıklama · ngrok · FastAPI · Qwen-Image-2512 · BF16 · PNG en fazla 1664 px">
</p>

[![Örnekler: halı dokuyan bir kadın, bir konferans afişi, bir kahve markası logosu, bir kitap kapağı ve gün batımında Kız Kulesi](./docs/sample.jpg)](https://emrebalkan16.github.io/#gorseller)

*[Galeriyi görün](https://emrebalkan16.github.io/#gorseller): altı seride 54 görsel. Her biri tek bir İngilizce açıklamadan, RTX PRO 6000 Blackwell üzerinde yaklaşık 46 sn'de üretildi. Kişiler ve marka gerçek değildir.*

> Gerçek kişileri, markaları veya belgeleri taklit eden görseller üretmeyin. Görsellerin yapay zekâyla üretildiğini belirtin. Açıklamalar ve görseller ngrok üzerinden Colab oturumunuza iletilir.

## Hızlı başlangıç

1. Colab düğmesiyle [notebook'u](./qwen_image_studio.ipynb) açın. **RTX PRO 6000 Blackwell 96 GB** veya **A100 80 GB** çalışma zamanını seçin. 20B görsel modeli ve Qwen2.5-VL metin kodlayıcısı BF16'da yaklaşık 54 GB yer kaplar, bu yüzden notebook en az 62 GiB boş GPU belleği ister. Daha küçük GPU'larda 1. adımda `OFFLOAD = True` yapın. Bu ayar çok daha yavaştır.
2. Çalışma zamanında yaklaşık 65 GB boş disk olduğundan emin olun. Sabitlenmiş ağırlıklar Hugging Face'te BF16 olarak durur (53,7 GiB).
3. Colab Secrets bölümünde aşağıdaki değerleri ekleyip notebook erişimini açın.

| Anahtar | Değer |
| --- | --- |
| NGROK_TOKEN | [ngrok erişim anahtarı](https://dashboard.ngrok.com/get-started/your-authtoken) |
| IMAGE_PASSWORD | En az 12 karakterlik giriş parolası |
| IMAGE_USERNAME | İsteğe bağlı kullanıcı adı. Varsayılan değer admin. |
| IMAGE_API_KEY | Web arayüzünde isteğe bağlı. API istemcileri için en az 32 karakterlik rastgele anahtar belirleyin. |
| HF_TOKEN | Daha hızlı indirme için isteğe bağlı [Hugging Face anahtarı](https://huggingface.co/settings/tokens) |

4. STOP kapalıyken **Tümünü çalıştır** seçeneğini kullanın. 4. adım modeli indirir ve ilerlemeyi yazdırır. 8. adım 16:9 bir deneme görseli üretir. 9. adım HTTPS tünelini açıp QR kodunu gösterir. Oturumu açık tutun.
5. QR kodunu tarayıp giriş yapın. Görseli anlatın, en-boy oranını ve isterseniz bir seed değeri seçin. Sayfa ilerlemeyi ve kalan süreyi gösterir. Sayfayı yenilerseniz veya sekmeye geri dönerseniz iş takibi devam eder.

Konuyu, mekânı, ışığı ve kamerayı tam cümlelerle anlatın. Örnek: "Golden hour on a rooftop terrace in Istanbul, the Galata Tower softly blurred behind two friends, 35mm photograph, shallow depth of field." Model en iyi İngilizce ve Çince açıklamalarla çalışır. Tabela, afiş ve kitap kapağı gibi görsellerdeki İngilizce yazıları doğru yazar. ı, İ, ş ve ğ gibi harfler içeren Türkçe yazılar ise çoğu zaman hatalı çıkar.

Bu stüdyo [Wan 2.2 video stüdyosuyla](https://github.com/emrebalkan16/wan-2.2-i2v-colab-video-studio) birlikte kullanılabilir: görseli burada üretin, orada videoya çevirin. İki model 96 GB'lık tek bir GPU'ya birlikte sığmaz. Birini başlatmadan önce diğerini kapatın.

## Oturumu yönetme

İş sayaçları ve GPU belleği için `studio_status()`, sunucu günlüğü için `logs()` çalıştırın. Tüneli ve sunucuyu kapatıp GPU'yu boşaltmak için `stop_studio()` çağırın veya `STOP = True` yapıp yalnızca 11. adımı çalıştırın. Ağırlıklar diskte kalır, 7–9. adımlar stüdyoyu yeniden indirmeden başlatır. Tümünü çalıştırmadan önce STOP değerini False yapın. Notebook'u paylaşmadan önce deneme görseli ve QR kodu dahil çıktıları temizleyin.

## API

[.env.example](.env.example) dosyasını bilgisayarınızda .env adıyla kopyalayın. Sonunda eğik çizgi olmadan genel adresi ve Colab'daki API anahtarını yazın. `requests` ve `python-dotenv` paketlerini kurun.

```python
import os, time, requests
from pathlib import Path
from dotenv import load_dotenv

load_dotenv(".env")
base = os.environ["IMAGE_BASE_URL"].rstrip("/")
headers = {"Authorization": "Bearer " + os.environ["IMAGE_API_KEY"],
           "ngrok-skip-browser-warning": "1"}
r = requests.post(base + "/v1/images/generate", headers=headers, timeout=60,
    json={"prompt": "A cozy wooden cabin beside a calm mountain lake at sunrise, photorealistic.",
          "shape": "16:9"})
r.raise_for_status()
job = base + "/v1/jobs/" + r.json()["id"]
while True:
    time.sleep(5)
    r = requests.get(job, headers=headers, timeout=30)
    r.raise_for_status()
    state = r.json()
    if state["state"] == "error":
        raise RuntimeError(state["message"])
    if state["state"] == "done":
        break
    print(state["state"], state.get("step", 0), "/", state["steps"])
r = requests.get(job, headers=headers, params={"download": "true"}, timeout=60)
r.raise_for_status()
Path("output.png").write_bytes(r.content)
```

İsteğe bağlı alanlar: `seed` (0–2147483647) aynı sonucu tekrar üretir. `DELETE /v1/jobs/{id}` sıradaki veya çalışan işi iptal eder. Oturum sayaçları için kimlik doğrulamalı `GET /v1/stats` isteği gönderin.

## Sınırlar ve sorun giderme

- Açıklama: 1–2000 karakter.
- Çıktı: Qwen-Image-2512'nin resmî boyutlarında PNG. `shape` değeri `16:9` (1664×928, varsayılan), `9:16` (928×1664), `1:1` (1328×1328), `4:3` (1472×1104), `3:4` (1104×1472), `3:2` (1584×1056) veya `2:3` (1056×1584) olabilir. 50 adım, 4,0 true CFG ve resmî negatif açıklama kullanılır.
- RTX PRO 6000 Blackwell (96 GB) üzerinde ölçülen süreler: 16:9 görsel 46 sn (adım başına yaklaşık 0,9 sn), diğer oranlar 46–51 sn.
- Tek GPU çalışanı aynı anda bir görsel üretir. En fazla 4 iş çalışabilir veya sırada bekleyebilir. Her tarayıcı oturumu veya API anahtarı için bir iş kabul edilir. HTTP 429 alırsanız iş bittikten sonra tekrar deneyin.
- Biten görseller 30 dakika boyunca indirilebilir. Son 8 sonuç bellekte tutulur. Tarayıcı oturumu 6 saat sürer.
- Başlatma başarısız olursa `logs()` çıktısını okuyun. Boş GPU belleğini ve diski 2. adımda kontrol edin. Model ve kütüphane sürümleri sabittir: Diffusers 0.43.0, Transformers 5.27.1 ve CUDA 12.8 ile PyTorch 2.11.0.

Model, Qwen ekibi tarafından Apache 2.0 lisansıyla sunulmaktadır.
