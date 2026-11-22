# BEK Kids Studio — Ücretsiz bulut prototipi

Bu klasör, BEK AI deposundaki mevcut Video Studio sayfasını bozmadan ayrı bir çocuk animasyonu üretim prototipi ekler.

## Ne yapar?

- Kaggle'ın ücretsiz GPU oturumunda CogVideoX-2B ile yaklaşık 6 saniyelik 3D çizgi film sahnesi üretir.
- Türkçe sahne açıklamasını İngilizceye çevirir (video modeli İngilizce istemlerle çalışır).
- Piper'ın Türkçe DFKI orta kalite ses modeliyle anlatım sesi üretir.
- FFmpeg ile sesi videoya ekleyip MP4 hazırlar.
- Gradio arayüzü geçici bir bağlantı verir; telefon tarayıcısından açılabilir.

## Önemli sınırlar

- Bu, sürekli açık bir sunucu değildir. Kaggle oturumu açıkken çalışır; oturum sona erince geçici Gradio bağlantısı da kapanır.
- Kaggle GPU kotası ve GPU sırası değişebilir. Ücretsiz kullanım garanti süreklilik sağlamaz.
- İlk model indirme birkaç GB veri ve zaman gerektirir. Üretim T4 GPU'da yavaş olabilir.
- Modelin varsayılan çıktısı yaklaşık 480×720, 8 FPS ve 6 saniyedir. 1080p / uzun videolar hedeflenmez.
- Karakter kimliği sahneler arasında garanti edilmez. Bu ilk sürüm metinden video üretir; karakter referanslı I2V sonraki aşamadır.
- Ses DFKI Piper Türkçe tek konuşmacı, orta kalite bir sestir; profesyonel oyuncu seslendirmesi değildir.
- Google çeviri servisi istem metnini İngilizceye çevirmek için kullanılır. Seslendirme yerel olarak Piper ile yapılır.

## Kurulum (bir kez)

1. Kaggle hesabında **New Notebook** oluştur.
2. Notebook ayarlarında **Internet: On** ve **Accelerator: GPU (T4 x2)** seç.
3. Bu depodaki `BEK_Kids_Studio_Kaggle.ipynb` dosyasını bilgisayarından/telefonundan notebook olarak içe aktar. İçe aktarma menüsü görünmüyorsa GitHub'dan dosyayı indirip Kaggle'da Upload Notebook seç.
4. Hücreleri sırayla çalıştır. İlk kurulum model ağırlıklarını indirir; uzun sürebilir.
5. Son hücre Gradio için geçici bir `*.gradio.live` bağlantısı gösterecek. Bağlantıyı telefonda aç.
6. Türkçe sahne açıklaması ve kısa Türkçe anlatım yazıp **Video oluştur** düğmesine bas.
7. MP4'ü üretim tamamlanınca indir. Oturumu kapatmadan önce dosyanı al.

## Lisans

- Video modeli: [CogVideoX](https://github.com/zai-org/CogVideo) ve [THUDM/CogVideoX-2b](https://huggingface.co/THUDM/CogVideoX-2b). Model kartındaki lisans ve kullanım koşullarını ayrıca kontrol et.
- Ses modeli: [Piper Turkish DFKI](https://huggingface.co/rhasspy/piper-voices/tree/main/tr/tr_TR/dfki/medium). Model kartı ve eğitim veri lisansını incele.
- Bu klasördeki entegrasyon kodu MIT lisansı altında sunulur.

## Güvenlik

Gradio paylaşım bağlantısı oturum boyunca internete açık olabilir. Özel bilgi, yüz fotoğrafı veya hassas içerik yükleme. Bu prototipte hesap sistemi veya özel kullanıcı erişim kontrolü yoktur.
