# Akıllı Ders Planım – Yapay Zekâ ile Kişiselleştirilmiş Ders Çalışma Planı

## 1. Projenin Amacı
**Akıllı Ders Planım**, öğrencilerin akademik hedeflerine, mevcut seviyelerine, günlük müsait zaman aralıklarına ve konu bazlı eksiklerine göre **gün gün, saat saat kişiselleştirilmiş ders çalışma programı** oluşturan yapay zekâ destekli bir web uygulamasıdır.

Klasik çalışma programlarından farklı olarak sistem; her öğrenciye aynı şablonu sunmak yerine öğrencinin **hangi konunun hangi alt bölümünde problem yaşadığını** analiz eder ve programı bu probleme çözüm üretecek şekilde dinamik olarak şekillendirir.

---

## 2. Hedef Kitle ve Erişim
- **Hedef Kitle:** Tüm öğrenci grupları.
- **Platform:** Telefon, tablet ve bilgisayardan kolayca erişilebilen web uygulaması (Responsive tasarım).
- **Temel Öncelikler:** Veri güvenliği, öğrenci gizliliği, motivasyon ve aşırı çalışma yükünün (yığılmanın) önlenmesi.

---

## 3. Projenin Temel Özellikleri

### Günlük ve Saatlik Detaylı Planlama
- Öğrencinin haftalık uygunluk durumuna göre her güne ve saat bloğuna özel çalışma görevleri atanır.
- Her zaman bloğunda; ders, konu, alt başlık, tahmini süre ve çalışma türü (*konu tekrarı, temel soru çözümü, deneme analizi vb.*) net olarak belirtilir.

### Eksik Konu ve Alt Bölüm Problemi Teşhisi
- Öğrencinin test/deneme sonuçları ve performans verileri analiz edilerek eksik olduğu konular belirlenir.
- Sorunun yalnızca konu genelinde değil, **o konunun tam olarak hangi alt bölümünde** olduğu (*bilgi eksiği, soru tipi tanıyamama, işlem hatası, hız/süre problemi*) tespit edilir.
- Yapay zekâ, tespit edilen probleme uygun çözüm odaklı çalışma stratejisi önerir.

### "Ertesi Güne Kaydırmama — Sonraki Haftaya Aktarma" Kuralı
- Öğrencinin o gün planlanan bir konuyu tamamlamaması durumunda, bu görev **ertesi güne kaydırılmaz** ve sonraki günün programını bozmaz.
- Yapılmayan konular, `"Ertelenen Görev"` etiketiyle **bir sonraki haftanın planlama havuzuna** aktarılır.
- Bir sonraki hafta planı oluşturulurken bu konular yüksek öncelikle atanır; üst üste ertelenen konular daha küçük parçalara bölünerek öğrencinin konuyu mutlaka tamamlaması sağlanır.

### Motivasyon ve Yığılma Önleme
- Uzun ve yoğun bloklar yerine mola süreleri, ders çeşitliliği ve ulaşılabilir hedefler planlanır.
- Kontrolsüz görev birikmesi engellenerek öğrencinin sıkılması ve sistemden kopması önlenir.

### Güvenlik ve Veri Gizliliği
- Öğrencilerin kişisel ve akademik verilerinin korunması için güvenli kimlik doğrulama, yetkilendirme ve veri şifreleme mekanizmaları kullanılır.

---

## 4. Sistemin Veri Yapısı (Özet)
- **Öğrenci Profili:** Hedef sınav/ders, haftalık müsait gün ve saat aralıkları.
- **Konu ve Alt Başlık Haritası:** `Ders -> Konu -> Alt Bölüm`, hakimiyet puanı (`0–100`) ve problem tipi.
- **Zaman Bloğu (Plan):** `hafta_no`, `gun`, `baslangic_saati`, `bitis_saati`, `alt_baslik_id`, `calisma_turu`, `durum` (`planlandi`, `tamamlandi`, `sonraki_haftaya_aktarildi`) ve `erteleme_sayisi`.

---

## 5. Planlanan Uygulama Modülleri
1. Öğrenci kayıt ve giriş sistemi
2. Öğrenci profil ve hedef belirleme ekranı
3. Ders ve konu yönetimi
4. Eksik konu analiz sistemi
5. Günlük ve haftalık çalışma programı
6. Tamamlanmayan görevlerin haftalık aktarım sistemi
7. Yapay zekâ destekli öğrenme asistanı
8. Başarı ve ilerleme raporları
9. Güvenlik ve hesap yönetimi

---

## 6. GitHub Depo Yapısı
| Dosya / Klasör | İçerik |
| :--- | :--- |
| `README.md` | Ödevin amacı ve genel açıklaması |
| `promptlar.md` | İlk ve iyileştirilmiş promptlar |
| `karsilastirma.md` | Yapay zekâ araçlarının çıktı karşılaştırmaları |
| `sonuc.md` | Öğrencinin kendi değerlendirmesi |
| `ekran-goruntuleri/` | Uygulama sürecine ait ekran görüntüleri |
| `ciktilar/` | Oluşturulan nihai ürün veya içerik |