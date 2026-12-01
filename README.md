# BilgiTR — Kaynaklı Soru-Cevap Asistanı (RAG)

27 Türkçe bilgi makalesinden oluşan bir doküman arşivi üzerinde doğal dille sorulan sorulara **doğru kaynağı göstererek (citation)** yanıt veren bir Retrieval-Augmented Generation (RAG) sistemi.

## 🎯 Projenin Amacı
Kullanıcıların doküman arşivindeki bilgilere doğal dille soru sorabilmesini sağlamak, getirilen yanıtların hangi kaynaktan geldiğini şeffaf biçimde göstermek ve sistemin **bilgi getirme (retrieval) başarısını sayısal metriklerle** kanıtlamaktır.

## ⚙️ Mimari ve Yöntem
* **Veri Ön İşleme & Parçalama (Chunking):** Türkçe karakterlere (`İ -> i`, `I -> ı`) duyarlı normalizasyon uygulandı. Dokümanlar bağlam bütünlüğünü koruyacak şekilde **100 kelimelik** ve **20 kelime örtüşmeli (overlap)** 134 parçaya bölündü; her parçaya konu başlığı bağlam olarak eklendi.
* **Vektörleştirme ve Arama (Retrieval):** Türkçe sondan eklemeli bir dil olduğu için kelime köklerini yakalamak amacıyla **Karakter N-Gram (3–5) TF-IDF** ve **Kosinüs Benzerliği (Cosine Similarity)** kullanıldı.
* **Kaynak Gösterimi (Citation):** Getirilen her metin parçası, kaynak dosya adı ve benzerlik skoruyla etiketlenerek döndürüldü.

## 📊 Ölçüm ve Ablasyon Sonuçları
Sistem, 27 test sorusundan oluşan `gold_set.json` üzerinde değerlendirildi ve 7 farklı tasarım konfigürasyonu kıyaslandı:

| Deney | Parça Sayısı | Hit-Rate@k | MRR | Keyword Hit | İsabet |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Baseline (Kelime TF-IDF, chunk=100, k=3) | 134 | 0.963 | 0.938 | 0.481 | 26/27 |
| **Seçilen Model (Karakter N-Gram, chunk=100, k=3)** | **134** | **0.963** | **0.926** | **0.556** | **26/27** |
| Küçük Parça (char_ngram, chunk=50, k=3) | 256 | 0.963 | 0.944 | 0.444 | 26/27 |
| Büyük Parça (char_ngram, chunk=250, k=3) | 54 | 0.926 | 0.864 | 0.852 | 25/27 |
| Tam Doküman (Bölmeden, chunk=2000, k=3) | 27 | 1.000 | 0.901 | 1.000 | 27/27 |
| Tek Sonuç (char_ngram, chunk=100, k=1) | 134 | 0.889 | 0.889 | 0.481 | 24/27 |
| Geniş Sonuç (char_ngram, chunk=100, k=5) | 134 | 0.963 | 0.926 | 0.704 | 26/27 |

* **Ana Bulgular:** Seçilen model ilk 3 sonuçta (**Hit-Rate@3**) **%96.3 (26/27)** doğruluk ve **0.926 MRR** skoru yakaladı. Karakter n-gram yaklaşımı Türkçe ekleri yakalayarak anahtar kelime isabetini kelime bazlı aramaya kıyasla %48.1'den %55.6'ya çıkardı.

## 📁 Proje Yapısı
* `rag.py`: Korpusu indeksleyen, `gold_set.json` üzerinde metrikleri hesaplayan ve örnek kaynaklı yanıt üreten bağımsız Python betiği.
* `analiz.ipynb`: Veri keşfi (EDA), parçalama stratejisi, ablasyon deneyleri ve hata analizini içeren uçtan uca Jupyter Notebook.
* `RAPOR.md`: Teknik bulguların iş diliyle özetlendiği proje raporu.
* `data/`: 27 Türkçe makale (`corpus/`) ve değerlendirme veri seti (`gold_set.json`).

## 🚀 Kurulum ve Çalıştırma

```bash
git clone https://github.com<KULLANICI_ADIN>/bilgitr-turkish-rag-assistant.git
cd bilgitr-turkish-rag-assistant

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Değerlendirme metriklerini ve örnek soru-cevap çıktısını çalıştırmak için:
python rag.py
```
