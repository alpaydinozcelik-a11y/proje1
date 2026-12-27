# Banka Müşterisi Kaybı: Hangi Müşteriler Ayrılma Riski Taşıyor?

**BIL545 – Veri Madenciliğinde İleri Konular**  
**Üsküdar Üniversitesi · 2026–2027 Güz · Grup 01**  
**Konu:** 9.28 – Banka müşterisi kaybı  
**Depo:** https://github.com/gulsenmurat/proje1

**Güncel çalışma: Proje 2 — Final**

- [Proje 2 — Final dosyaları](./proje2/)
- [Proje 1 — Vize arşivi](./proje1/README.md)

## 1. Grup bilgileri

| Üye | Öğrenci numarası |
|---|---|
| Murat Gülşen | 264309500 |
| Halil Çankaroğlu | 264329016 |
| Mesut İşsever | 264329015 |
| Alp Aydın Özçelik | 244312033 |
| Melih Turgut | 244309019 |

- **Grup adı:** Grup 01
- **Grup tipi:** 5 kişi; Bölüm 1–3 ile Ek Paket 1 ve Ek Paket 2
- **İletişim sorumlusu:** Murat Gülşen — murat.gulsen@st.uskudar.edu.tr
- **Sunum ve teslim:** Final: 14. hafta; kesin tarih STIX duyurusunda

## 2. Proje 2 — Final (8 Aralık 2026 yönergesi)


Proje 1 içeriği [arşiv README dosyasında](./proje1/README.md) korunmuştur. Proje 2 için teslim yalnız GitHub üzerinden `proje2/` klasörüne yapılır; ayrıca STIX yüklemesi yoktur. Kesin tarih STIX duyurusundadır.

### Çalıştırma

1. [Proje 2 notebook](proje2/BIL545_Proje2_Grup01.ipynb) dosyasını Colab ile açın.
2. Kaggle kaynağından `Churn_Modelling.csv` dosyasını indirin; veri depoda paylaşılmaz. Lisans bilgisi Proje 1 kaydında Unknown olarak belirtilmiştir.
3. `proje1/` klasöründen [p1_hat.joblib](proje1/p1_hat.joblib) ve [p1_meta.json](proje1/p1_meta.json) dosyalarını alın. Yalnız güvenilir kendi model hattınızı yükleyin.
4. Scikit-learn sürümü 1.6.1 olmalıdır. Gerekirse `%pip install scikit-learn==1.6.1` çalıştırıp çalışma zamanını yeniden başlatın.
5. Üç dosyayı Colab `/content` dizinine yükleyin ve Çalışma zamanı → Tümünü çalıştır seçeneğini kullanın. Seed 42; 5 kat × 5 tekrar katmanlı çapraz doğrulama.

### Sonuç özeti

| Deney | ROC AUC (ortalama ± SS) |
|---|---|
| Ana HGB modeli | 0,8593 ± 0,0087 |
| NumOfProducts hariç | 0,7941 ± 0,0106 |
| Aykırı eğitim kayıtları çıkarıldığında | 0,8599 ± 0,0092 |
| Küme bilgisi eklenince | 0,8595 ± 0,0095 |
| Küme başına model | 0,8529 ± 0,0103 |

Kümeleme k=2; ARI 0,9914, siluet 0,1457. IF–LOF Spearman 0,6239; ilk 20 kayıtta ortaklık yok. Yaş gruplarında TPR farkları gözlenmiştir. HGB açıklanabilirlik analizinde NumOfProducts ve Age öne çıkmıştır. Bulgular nedensellik veya gerçek dünyada adillik garantisi değildir. NumOfProducts ölçüm zamanı bilinmediğinden olası zamansal sızıntı adayıdır. Önceki SHA-256 kaydı olmadığından Proje 1 ile dosya özeti eşitliği doğrulanamamıştır.

### Katkı ve video sırası (teyit bekliyor)

| Üye | Önerilen sorumluluk | Planlanan video bölümü |
|---|---|---|
| Murat Gülşen | 4.1; sonuç, model kartı, araştırma yönü | Ortak bölüm |
| Halil Çankaroğlu | 1.1–1.4 (4.2) | Kümeleme |
| Mesut İşsever | 2.1–2.3 (4.3) | Aykırı gözlem |
| Alp Aydın Özçelik | 3.0–3.2 ve E2.0–E2.1 (4.4, 4.6) | Adillik ve açıklanabilirlik |
| Melih Turgut | E1.1–E1.3 (4.5) | Kümeleme ve sınıflandırma |

Bu tablo planlanan görev dağılımıdır. Gerçek katkılar ve commit kayıtları teslim öncesinde teyit edilmelidir.

**Proje 2 video bağlantısı:** [Google Drive bağlantısı eklenecek]. Her üye yaklaşık üç dakika kendi kodunu ve çıktılarını anlatacaktır. Bağlantıya sahip herkesin görüntüleme yetkisi kontrol edilmelidir.

**Yapay zekâ kullanımı:** ChatGPT kod taslağı, yöntem açıklamaları ve notebook düzenlemesinde kullanılmıştır. Grup üyeleri kendi katkılarını ve nihai yorumları doğrulamalıdır.

## 3. Proje 1 — Vize arşivi

[Proje 1 ayrıntılı README, sonuçlar, kaynaklar ve sunum](./proje1/README.md).
