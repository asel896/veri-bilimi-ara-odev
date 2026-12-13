# Veri Bilimi Ara Ödev – E-Ticaret Veri Analizi

Bu repo, **Türkiye Yapay Zeka Akademisi** veri bilimi eğitimi kapsamında hazırlanan ara ödev çalışmasını içermektedir. Çalışmada bir e-ticaret veri seti üzerinde veri keşfi, veri temizleme, aykırı değer analizi ve temel görselleştirme adımları uygulanmıştır.

## Dosya İçeriği
* `Veri_Bilimi_Ara_Odev.ipynb`: Tüm analiz adımlarını, grafikleri ve soru bazlı yorumları içeren Google Colab/Jupyter Notebook dosyası.
* `e_ticaret_veri_seti.csv`: Analizde kullanılan ham e-ticaret veri seti.

## Uygulanan Adımlar
1. **Veri Setini Tanıma:** İlk/son kayıtların incelenmesi, boyut bilgisi, `info()` ve `describe()` özetleri ile sayısal/kategorik sütun ayrımı.
2. **Eksik Veri Analizi ve Doldurma:** Sütun bazlı eksik veri oranlarının hesaplanması; sayısal değişkenlerin (`indirim_orani`, `musteri_puani`) medyan, kategorik değişkenlerin (`odeme_turu`, `musteri_tipi`) mod ile doldurulması.
3. **Veri Tipi Dönüşümü ve Özellik Üretimi:** `siparis_tarihi` sütununun `datetime` tipine çevrilerek yıl, ay, gün ve haftanın günü sütunlarının oluşturulması.
4. **Veri Temizleme:** Tekrarlayan (duplicate) kayıtların silinmesi, `sehir` ve `kategori` sütunlarındaki tutarsız yazımların standartlaştırılması ve mantıksal olarak hatalı kayıtların çıkarılması.
5. **Aykırı Değer ve Dağılım Analizi:** `birim_fiyat` için IQR yöntemiyle aykırı değer tespiti; `toplam_tutar` için histogram ve box plot görselleştirmeleri.
6. **Kategorik ve Sayısal Analizler:** Kategori dağılımları, müşteri tipi yüzdeleri, ödeme türü grafiği (count plot) ve grup bazlı ortalama karşılaştırmaları.

## Kullanılan Teknolojiler
* Python
* Pandas & NumPy
* Matplotlib & Seaborn
* Google Colab
