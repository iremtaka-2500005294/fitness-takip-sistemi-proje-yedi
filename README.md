# Fitness Takip Sistemi — Kod Açıklaması

## Genel Bakış

Proje iki ana modülden oluşmaktadır:

| Dosya | Sorumluluk |
|---|---|
| `sistemi.py` | İş mantığı (OOP sınıfları, veri modeli, JSON kalıcı depolama) |
| `gui.py` | Tkinter tabanlı grafik arayüz, sayfa bileşenleri, veritabanı entegrasyonu |

Uygulama; sporcuları kayıt altına alır, antrenmanlarını takip eder, kalori ve BMI hesaplar, geçmiş verileri takvim ve grafiklerle görselleştirir. Veriler hem JSON dosyasına hem de SQLite veritabanına çift yönlü senkronize edilir.

---

## 1. `sistemi.py` — İş Mantığı Modülü

### 1.1 `Sporcu` Sınıfı

Sisteme kayıtlı her sporcuyu temsil eden ana veri sınıfıdır.

**Özellikler:**
- `sporcu_id` — Sınıf değişkeni `_id_sayaci` ile otomatik atanan benzersiz kimlik
- `ad` — Sporcunun adı (boş bırakılamaz; `strip()` ile baştaki/sondaki boşluklar temizlenir)
- `kilo` — Kilogram cinsinden ağırlık (pozitif olmalı)
- `boy` — Santimetre cinsinden boy (pozitif olmalı)
- `kayitlar` — `Takip` nesnelerinden oluşan liste; sporcunun antrenman geçmişidir

**Yapıcı doğrulama:** `__init__` içinde üç koşul kontrol edilir; herhangi biri sağlanmazsa `ValueError` fırlatılır. Bu sayede geçersiz verilerle nesne oluşturulamaz.

**Metodlar:**

| Metod | Açıklama |
|---|---|
| `ilerleme_kaydet(antrenman, kalori, tarih)` | Yeni bir `Takip` nesnesi oluşturur ve `kayitlar` listesine ekler; tarih verilmezse bugün kullanılır |
| `vucut_kitle_indeksi()` | `kilo / (boy_metre²)` formülüyle BMI hesaplar; 2 ondalık basamağa yuvarlar |
| `toplam_kalori()` | Tüm takip kayıtlarındaki kalorileri toplar |
| `ozet()` | ID, ad, kilo, boy, BMI, kayıt sayısı ve toplam kaloriyi içeren `dict` döndürür |

---

### 1.2 `Antrenman` Sınıfı

Yapılan her antrenmanı temsil eder.

**Özellikler:**
- `antrenman_id` — Otomatik artan benzersiz kimlik
- `tur` — Antrenman türü; yalnızca `TURLER` sözlüğünde tanımlı değerler kabul edilir
- `sure` — Dakika cinsinden süre (pozitif olmalı)

**Sınıf sabiti `TURLER`:** Desteklenen 8 antrenman türünü kategorileriyle eşleştiren sözlük. Hem doğrulama (izin verilen türler) hem de kategori etiketlemesi için kullanılır.

```
"Koşu"    → "Kardiyovasküler"
"Yüzme"   → "Kardiyovasküler"
"Bisiklet"→ "Kardiyovasküler"
"Ağırlık" → "Kuvvet"
"Pilates" → "Esneklik"
"Yoga"    → "Esneklik"
"HIIT"    → "Yoğun Interval"
"Yürüyüş" → "Düşük Yoğunluk"
```

**Metodlar:**

| Metod | Açıklama |
|---|---|
| `kategori` (property) | `TURLER` sözlüğünden antrenmanın kategorisini döndürür |
| `sure_saat()` | Süreyi dakikadan saate çevirir (2 ondalık basamak) |

---

### 1.3 `Takip` Sınıfı

Belirli bir güne ait tek bir antrenman kaydını temsil eder.

**Özellikler:**
- `tarih` — `date` nesnesi; kaydın hangi güne ait olduğunu gösterir
- `kalori` — Yakılan kalori miktarı (negatif olamaz)
- `antrenman` — Bu kayıtla ilişkili `Antrenman` nesnesi

**Metodlar:**

| Metod | Açıklama |
|---|---|
| `gunluk_ozet()` | Tarih, antrenman türü, kategori, süre ve kaloriyi içeren `dict` döndürür |

**İlişki:** `Takip`, `Sporcu` ile `Antrenman` arasındaki köprü nesnesidir. Bir sporcu birden fazla `Takip` kaydına sahip olabilir; her `Takip` tam olarak bir `Antrenman`'a bağlıdır.

---

### 1.4 `FitnessTakipSistemi` Sınıfı

Tüm sporcuları ve antrenmanları merkezi olarak yöneten koordinatör sınıftır.

**Özellikler:**
- `sporcular` — `{sporcu_id: Sporcu}` formatında sözlük
- `antrenmanlar` — Tüm `Antrenman` nesnelerinin listesi
- `dosya_yolu` — JSON kayıt dosyasının yolu; varsayılan olarak `data/fitness_verisi.json` kullanılır (proje köküne göreli mutlak yol `_PROJE_KOK` değişkeniyle hesaplanır)

**Metodlar:**

| Metod | Açıklama |
|---|---|
| `sporcu_ekle(ad, kilo, boy)` | Yeni `Sporcu` oluşturur, sözlüğe ekler ve nesneyi döndürür |
| `sporcu_bul(sporcu_id)` | ID ile sporcu arar; bulunamazsa `None` döndürür |
| `sporcu_sil(sporcu_id)` | Sporcuyu sözlükten kaldırır; başarı durumuna göre `bool` döndürür |
| `tum_sporcular()` | Tüm sporcu nesnelerinin listesini döndürür |
| `antrenman_olustur(tur, sure)` | Yeni `Antrenman` oluşturur, `antrenmanlar` listesine ekler ve döndürür |
| `haftalik_rapor(sporcu_id)` | Son 7 günün `Takip` kayıtlarını döndürür |
| `en_aktif_sporcu()` | En fazla `Takip` kaydına sahip sporcuyu döndürür |
| `kaydet()` | Tüm veriyi JSON formatında diske yazar |
| `yukle()` | JSON dosyasından veriyi belleğe yükler; dosya yoksa `False` döndürür |

**Kalıcı Depolama (`kaydet` / `yukle`):**

`kaydet()` çalıştığında sınıf sayaçları, sporcular ve her sporcunun takip kayıtları (antrenman türü ve süresiyle birlikte) iç içe JSON nesnesi olarak `fitness_verisi.json` dosyasına yazılır.

`yukle()` ise bu dosyayı okurken `object.__new__()` ile yapıcıyı atlatarak nesneleri doğrudan oluşturur; bu sayede ID'ler ve tarihler kayıtlı haliyle geri yüklenir. Antrenman nesneleri için geçici bir sayaç (`sonraki_antrenman_id`) kullanılarak ID bütünlüğü korunur. Yükleme sonunda `Sporcu._id_sayaci` ve `Antrenman._id_sayaci` mevcut maksimum değerlere göre güncellenir.

---

## 2. `gui.py` — Grafik Arayüz Modülü

### 2.1 Tema Sabitleri

`C` sözlüğü (renkler) ve `F` sözlüğü (yazı tipleri) tüm bileşenler tarafından merkezi kaynak olarak kullanılır.

**Renk mantığı:**
- `sidebar` (`#1E2A3A`) — Koyu lacivert sol navigasyon
- `primary` (`#2563EB`) — Ana mavi; aktif öğeler, seçimler
- `success` (`#10B981`) — Yeşil; başarılı işlemler
- `danger` (`#EF4444`) — Kırmızı; sil, hata, Pazar günleri
- `warning` (`#F59E0B`) — Turuncu; uyarı, kalori göstergesi
- `purple` (`#8B5CF6`) — Mor; en aktif sporcu istatistiği

**Yazı tipleri:** `Segoe UI` temelli; `stat` (22pt bold) istatistik kartları için, `mono` (`Consolas` 9pt) sayısal gösterimler için kullanılır.

---

### 2.2 Modül Düzeyindeki Yardımcı Fonksiyonlar

GUI genelinde paylaşılan tekrar eden widget kalıplarını kapsüller:

| Fonksiyon | Açıklama |
|---|---|
| `kart(parent, **kw)` | Temalı, kenarlıklı `tk.Frame` döndürür; kart görünümü için kullanılır |
| `etiket(parent, text, stil, fg)` | Temalı `tk.Label` döndürür; `F[stil]` ile yazı tipi seçilir |
| `form_satiri(parent, lbl_text, var, row, hint)` | Grid layout içine etiket + `Entry` + isteğe bağlı ipucu satırı yerleştirir; `tk.StringVar` bağlar |
| `buton(parent, text, cmd, color, fg)` | Temalı, düz kenarlı `tk.Button` döndürür; varsayılan renk `primary` |

Bu yardımcılar sayesinde sayfa sınıflarındaki kod tekrarı azaltılmış, tutarlı görünüm sağlanmıştır.

---

### 2.3 `FitnessApp` Sınıfı (Ana Pencere)

`tk.Tk`'den kalıtım alır; uygulamanın ana penceresi ve koordinatörüdür.

**Başlatma akışı:**
1. `FitnessTakipSistemi` nesnesi oluşturulur.
2. `sistem.yukle()` ile JSON'dan veriler yüklenir.
3. `sistem_db_senkronize()` ile veritabanı güncel tutulur.
4. Pencere ayarları (başlık, boyut, arka plan) uygulanır.
5. `WM_DELETE_WINDOW` protokolüne `_kapat()` bağlanır; kapanırken `sistem.kaydet()` otomatik çalışır.
6. `ttk.Style` ile global Treeview, Scrollbar ve Combobox stilleri ayarlanır.
7. Üst başlık çubuğu ve içerik alanı oluşturulur; üç sayfa nesnesi hazırlanır.
8. Uygulama "Sporcular" sayfasıyla açılır.

**Arayüz düzeni:**

```
┌──────────────────────────────────────────────────────┐
│  Üst Başlık (52px — koyu lacivert)                   │
├──────────────┬───────────────────────────────────────┤
│  Sol Sidebar │  Aktif Sayfa                          │
│  (210px)     │  • Sporcu Yönetimi                    │
│  – Menü      │  • Antrenman Takvimi                  │
│              │  • Raporlar & İstatistikler            │
└──────────────┴───────────────────────────────────────┘
```

**Metodlar:**

| Metod | Açıklama |
|---|---|
| `sayfa_goster(key)` | Aktif sayfayı gizler, yenisini gösterir; sidebar buton rengini günceller |
| `tablo_yenile()` | `sistem.kaydet()` çağırır, ardından üç sayfayı da günceller |
| `_kapat()` | Kapatma öncesi veriyi kaydeder |

---

### 2.4 `SporcuSayfasi` Sınıfı (Sayfa 1)

Sporcu ekleme, silme ve listeleme işlemlerini yönetir.

**Düzen:** İki sütunlu grid. Sol sütunda (280px sabit genişlik) form kartı; sağ sütunda (esnek genişlik) sporcu tablosu yer alır.

**Sol form kartı:**
- Ad Soyad, Kilo, Boy alanları `tk.StringVar` ile bağlı `Entry` bileşenleridir.
- Altında BMI kategorileri referans tablosu gösterilir (Zayıf / Normal / Fazla Kilolu / Obez; her kategori renk kodlu).
- Durum etiketi işlem sonucunu (başarı ya da uyarı) görsel geri bildirimle gösterir.

**Sporcu ekleme akışı (`_ekle`):**
1. Form değerleri doğrulanır (boşluk, sayısal tip, pozitif değer).
2. `sporcu_ekle_db()` ile SQLite'a yazılır.
3. `sistem.sporcu_ekle()` ile yerel sisteme eklenir.
4. Durum etiketi güncellenir (DB'ye yazılamazsa uyarı rengi gösterilir).
5. `app.tablo_yenile()` ile tüm görünümler senkronize edilir.

**Sporcu silme akışı (`_sil`):**
1. Tablodaki seçim kontrol edilir.
2. Onay dialogu gösterilir.
3. `sporcu_sil_db()` ile SQLite'tan silinir.
4. `sistem.sporcu_sil()` ile yerel sistemden silinir.
5. Görünümler yenilenir.

**`doldur()`:** Tablodaki tüm satırlar temizlenir ve `sistem.tum_sporcular()` ile yeniden doldurulur; her satırda `ozet()` verileri gösterilir.

---

### 2.5 `AntrenmanSayfasi` Sınıfı (Sayfa 2)

Ay bazlı interaktif takvim ve antrenman kayıt formu içerir.

**Düzen:** İki sütunlu grid. Sol sütunda takvim kartı (esnek); sağ sütunda kaydırılabilir bir Canvas içinde form kartı ve antrenman türleri efsanesi yer alır.

**Takvim bileşeni:**

Ay navigasyonu için `◀` / `▶` butonları `_onceki_ay()` / `_sonraki_ay()` metodlarını tetikler. Ay değiştikçe `_takvim_ciz()` tüm hücreleri yeniden çizer.

`_takvim_ciz()` çalışma mantığı:
- `calendar.monthcalendar()` ile ayın haftalık dizisi alınır (0 = boş hücre).
- Her gün hücresi için arka plan rengi belirlenir: seçili gün açık mavi, bugün çok açık mavi, diğerleri beyaz.
- O güne ait antrenman kayıtları renkli etiket (`tk.Frame` + `tk.Label`) olarak hücre içine yerleştirilir; en fazla 3 etiket gösterilir, fazlası `+N daha` olarak özetlenir.
- Pazar sütunundaki gün numaraları kırmızı, bugünkü gün mavi ile gösterilir.
- Her hücreye `<Button-1>` olayı bağlanır; tıklama `_gun_sec()` metodunu tetikler.

**Antrenman kayıt akışı (`_kaydet`):**
1. Sporcu ve gün seçimi zorunlu; eksikse `messagebox.showwarning` gösterilir.
2. Tür, süre ve kalori değerleri doğrulanır.
3. `antrenman_ekle_db()` ile SQLite'a yazılır.
4. `sistem.antrenman_olustur()` ile `Antrenman` nesnesi oluşturulur.
5. `sporcu.ilerleme_kaydet()` ile `Takip` nesnesi sporcuya eklenir.
6. `app.tablo_yenile()` ve `_takvim_ciz()` ile görünümler anlık güncellenir.

**`TUR_RENK` sözlüğü:** Her antrenman türüne renk atar; hem takvim hücre etiketlerinde hem de sağ paneldeki efsane kartında kullanılır.

---

### 2.6 `RaporSayfasi` Sınıfı (Sayfa 3)

Sistem genelindeki istatistikleri ve sporcu bazlı detayları görselleştirir.

**Üst stat kartları** (`_stat_kart`): Dört kart yan yana sıralanır — Toplam Sporcu, Toplam Kayıt, Toplam Kalori ve En Aktif Sporcu. Her kart simge + büyük sayı + başlık içerir. `guncelle()` çağrıldığında kartlar yeniden oluşturulur.

**Sol panel:** `tk.Listbox` içinde sporcu listesi. Seçim yapıldığında `_sporcu_sec()` tetiklenir ve sağ detay paneli güncellenir.

**Sağ detay paneli** (`_detay_ciz`): Seçili sporcu için üç bölüm içerir:

1. **BMI Göstergesi:** Sayısal BMI değeri, kategorisi (Zayıf/Normal/Fazla Kilolu/Obez) ve ilgili renk kodlu yatay progress bar. Bar doluluk oranı `max(0, min((bmi - 10) / 30, 1))` formülüyle 10–40 arası BMI aralığına normalize edilir.

2. **Antrenman Dağılımı + Haftalık Kalori:**
   - Sol kart: Her antrenman türünün toplam kayıtlar içindeki yüzdesini orantılı yatay bar olarak gösterir; türlere `TUR_RENK` renkleri uygulanır.
   - Sağ kart: Son 7 günün günlük kalori toplamlarını dikey mini bar chart olarak gösterir; maks. kalori değerine göre 70px yüksekliğe normalize edilir. Veri olmayan günlerde `—` gösterilir.

3. **Antrenman Geçmişi Tablosu:** Tüm `Takip` kayıtları tarihe göre azalan sırada `ttk.Treeview` içinde listelenir; sütunlar Tarih, Antrenman, Kategori, Süre ve Kalori'dir. Satırlar `alt` etiketi ile alternatif arka plan rengine sahiptir.

**Kaydırma desteği:** Sağ detay alanı `tk.Canvas` + `ttk.Scrollbar` kombinasyonuyla dikey kaydırmayı destekler. `<MouseWheel>` olayı tüm pencereye bağlanarak fare tekerleği de çalışır.

---

## 3. Veritabanı Entegrasyonu

`gui.py`, `database.veritabani` modülünden dört fonksiyonu içe aktarır:

| Fonksiyon | Çağrıldığı yer | Amaç |
|---|---|---|
| `sistem_db_senkronize(sistem)` | `FitnessApp.__init__` | Uygulama açılışında JSON ↔ SQLite senkronizasyonu |
| `sporcu_ekle_db(ad, kilo, boy)` | `SporcuSayfasi._ekle` | Yeni sporcuyu SQLite'a yazar |
| `sporcu_sil_db(ad)` | `SporcuSayfasi._sil` | Sporcuyu SQLite'tan siler |
| `antrenman_ekle_db(ad, tur, sure, kalori, tarih)` | `AntrenmanSayfasi._kaydet` | Antrenman kaydını SQLite'a yazar |

Her DB işlevi başarı/başarısızlık bilgisini `bool` olarak döndürür. GUI bu değere göre durum etiketini yeşil (başarılı) veya turuncu (uyarı — yalnızca yerel kayıt) renkte gösterir. DB hatası uygulamayı durdurmaz; yalnızca bilgilendirici bir uyarı verilir.

---

## 4. Veri Akışı

```
Kullanıcı Eylemi (GUI)
        │
        ▼
FitnessApp (Koordinatör)
   ├── FitnessTakipSistemi (İş Mantığı + JSON)
   │     ├── Sporcu
   │     │     └── [Takip → Antrenman]
   │     └── [Antrenman]
   │
   ├── database.veritabani (SQLite)
   │     sporcu_ekle_db / sporcu_sil_db / antrenman_ekle_db
   │
   └── data/fitness_verisi.json  (JSON kalıcı depolama)
```

---

## 5. Dosya Yapısı (Çalışma Zamanı)

| Dosya/Konum | İçerik |
|---|---|
| `data/fitness_verisi.json` | Sporcular ve takip kayıtları (JSON) |
| `kullanicilar.json` *(veya SQLite db)* | SQLite veritabanı dosyası |
| `core/sistemi.py` | İş mantığı modülü |
| `gui.py` | Grafik arayüz modülü |
| `database/veritabani.py` | SQLite yardımcı fonksiyonları |
