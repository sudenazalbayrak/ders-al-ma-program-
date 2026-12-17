# Yapay Zekâ ile Kişiselleştirilmiş Ders Çalışma Planı Hazırlama

## Ödevin / Projenin Amacı

Bu projenin amacı; öğrencilerin akademik hedeflerine, mevcut seviyelerine, günlük müsait zaman aralıklarına ve konu bazlı eksiklerine göre **gün gün, saat saat kişiselleştirilmiş ders çalışma programı** oluşturan yapay zekâ destekli bir planlama sistemi tasarlamaktır.

Sistem, klasik çalışma programlarından farklı olarak öğrencinin yalnızca hangi derse çalışacağını değil; **hangi konunun hangi alt bölümünde problem yaşadığını** analiz eder ve çalışma programını bu probleme çözüm üretecek şekilde dinamik olarak şekillendirir.

---

## Genel Açıklama ve Temel Özellikler

### 1. Günlük ve Saatlik Detaylı Planlama
- Öğrencinin haftalık uygunluk durumuna göre her güne ve saat bloğuna özel çalışma görevleri atanır.
- Her zaman bloğunda ders, konu, alt başlık, tahmini süre ve çalışma türü (*konu tekrarı, temel soru çözümü, deneme analizi vb.*) net olarak belirtilir.

### 2. Eksik Konu ve Alt Bölüm Problemi Teşhisi
- Öğrencinin deneme sınavı, test sonuçları veya öz değerlendirmeleri analiz edilerek eksik olduğu konular belirlenir.
- Sorunun yalnızca konu genelinde değil, **o konunun hangi alt bölümünde** olduğu (ör. *bilgi eksiği, soru tipi tanıyamama, işlem hatası, hız/süre problemi*) tespit edilir.
- Yapay zekâ, tespit edilen probleme uygun çözüm odaklı çalışma stratejisi önerir.

### 3. "Ertesi Güne Kaydırmama — Sonraki Haftaya Aktarma" Kuralı
- Öğrencinin o gün planlanan bir konuyu tamamlamaması durumunda, bu görev **ertesi güne kaydırılmaz** ve sonraki günün programını bozmaz.
- Yapılmayan konular, `"Ertelenen Görev"` etiketiyle **bir sonraki haftanın planlama havuzuna** aktarılır.
- Bir sonraki haftanın programı oluşturulurken bu konular yüksek öncelikle atanarak öğrencinin eksik konuyu mutlaka tamamlaması sağlanır.

---

## Sistemin Temel Veri Yapısı (Özet)

- **Öğrenci Profili:** Hedef sınav/ders, haftalık müsait gün ve saat aralıkları.
- **Konu ve Alt Başlık Haritası:** `Ders -> Konu -> Alt Bölüm`, hakimiyet puanı (0–100) ve problem tipi.
- **Zaman Bloğu (Plan):** `hafta_no`, `gun`, `baslangic_saati`, `bitis_saati`, `alt_baslik_id`, `calisma_turu`, `durum` (`planlandi`, `tamamlandi`, `sonraki_haftaya_aktarildi`) ve `erteleme_sayisi`.

---

## Hedeflenen Çıktı

Bu proje ile öğrencilerin plansızlıktan ve biriken görev yükünden kaynaklanan motivasyon kaybını önleyen, gerçekçi, takip edilebilir ve eksik kapatmaya odaklı bir çalışma deneyimi sunulması hedeflenmektedir.
