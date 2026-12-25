[English](README.md) | **Türkçe**

# İmzasız

**Bir yapay zekâ kelimelerini böyle seçiyor, görebileceğin kadar yavaş.**

### [▶ Tarayıcıda aç](https://mehmetemreak.github.io/unsigned/#tr)

![Bir cümle kıvrılarak kendini yazıyor. Seçmediği kelimeler soluk renkte yanında kalıyor. Kırmızı bir kıvılcım birine konuyor ve cümle değişiyor. Görüntü İngilizce sürümden.](assets/preview.gif)

Kırmızı noktaya bas, bir ses konuşmaya başlasın. Başka bir şey söyleyebileceği her yerde, seçmediği kelimeleri de görüyorsun. Birine dokunursan onu söylüyor.

İki dakikadan kısa sürüyor ve sesli. Sonuna kadar kal.

## LLM ne demek?

LLM, **large language model (büyük dil modeli)** demek. Claude ve ChatGPT gibi sohbet botlarının arkasında bu tür programlar var ve şöyle yazıyorlar:

1. O ana kadarki metne bakıyor.
2. Sırada gelebilecek her şeye bir olasılık veriyor.
3. Birini seçip metne ekliyor.
4. Birinci adıma dönüyor.

Bu olasılıkları, insanların yazdığı muazzam miktarda metinden öğrendi. *İmzasız* sana ikinci ve üçüncü adımı gösteriyor, yani normalde fark edilemeyecek kadar hızlı geçen kısmı.

## Türkçesi çeviri değil

İngilizcede seçim kelimelerin arasında duruyor. Türkçede kelimenin **içinde** de durabiliyor, çünkü anlamın bir kısmı ekte: `yaz-{mış|ıp durmuş|ıp bırakmış}`. Gerçek modeller de çoğu zaman bütün bir kelimeyi değil, kelimenin bir parçasını seçer.

Bir de -mış var. Bu ses hiç çay bardağı tutmadı, bildiği ne varsa insanlardan duydu. Türkçe bunu tek bir ekle söyleyebiliyor.

## Ne gerçek, ne kurgu

Bu bir gösterim, gerçek bir model değil. Sen izlerken hiçbir şeyi bir yapay zekâ hesaplamıyor.

| | *İmzasız*'da | Gerçek bir LLM'de |
|---|---|---|
| **Kelimeler nereden geliyor** | Seçenekleriyle birlikte önceden yazıldı | Model her adımda hesaplıyor |
| **Her dönüşteki seçenek** | İki ile altı arası | On binlerce ya da daha fazla ([GPT-2'de 50.257](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf), [Gemma 2B'de 256.000](https://arxiv.org/abs/2512.22682)) |
| **Olasılıklar** | Hepsi eşit | Hiç eşit değil |
| **Olasılığı belirleyen** | Hiçbir şey, zar atılıyor | Önceki metnin tamamı |

Metnin dönebileceği 62 yer var, bu da 25.815.178.338.202.058.303.235.686.400 farklı hal demek. Seninkini büyük ihtimalle senden başka kimse görmeyecek.

## Kendi bilgisayarında çalıştır

Tek bir HTML dosyası, kurulum gerektirmiyor. Depoyu indir ve `index.html` dosyasını aç. Metin kodda `TEXT` içinde duruyor. Her `{a|b|c}` bir dönüş noktası.

## Künye

[mehmetemreak](https://github.com/mehmetemreak) tarafından, Claude ile birlikte yapıldı.

Kardeş proje [The tenth line](https://github.com/mehmetemreak/the-tenth-line/blob/main/README.tr.md): o konuşmuyor, yargılıyor.
