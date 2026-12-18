## Proje

Proje ismi IEU_KUTUPHANE ve amacı kütüphane kayıtlarının yönetimini dijitalleştirerek otomatikleştirir ve yönetimi kolaylaştırır.

## Gereksinimler

Xampp yada mamp ile güncel mysql sürümünün yüklü olması gerekiyor.
Aynı zamanda php'nin yüklü de olması gerekiyor.

## Veri tabanı yüklmesi

- 01_schema.sql : Veri tabanını ve tablolar ile kısıtları ve anahtarları oluşturur.
- 02_data.sql : Veri girişlerini yapar.
- 03_procedures.sql : Crud işlemleri için gereken procedurler ve hesaplama için gereken functionlar
- 04_triggers.sql : Crud işlemleri yapılırken otomatik işlem girişimlerini yapar.
- 05_views_indexes.sql : Verileri gerekli olduğu şekilde görüntüleme için viewler ve hızlı aratma için - işaretleme için indexler yapımları.
- 06_users.sql : Grantların yani kullanıcıların sisteme girilmesi.
- backup.sql : Veri tabanının tamamen baştan sona oluşturulması, bütün işlemlerin yapılıp ve kullanıcılarında girilmesi için.

Not: Proje düzen kuralı için trigger data dan sonra yazılmıştır ama data girişindeki işlemlerin trigger tetikleyip bazı kayıtları da öyle yüklediği için 01_schema.sql sonra direkt 04_triggers.sql çalıştırılmanız önerilir çünkü öncesine datayı çalıştırırsanız bazı örnek kayıtlar eksik kalacaktır.

## Veri tabanı kullanıcıları

birinci kullanıcı:

İsim: mufettis
Şifre: Mufettis.1234

Not: Sadece bütün verileri görüntüleyebilir.

ikinci kullanıcı:

İsim: memur
Şifre: Memur.1234

Not: sadece bütün verileri görüntüleyip kullanıcılar ile bağlantılı işlemleri yapabilir.

Üçüncü kullanıcı:

İsim: katalogcu
Şifre: Katalogcu.1234

Not: Sadece uyeler ile bağlantısı olmayan bütün verileri görüntüleyebilip sadece kitaplar ile ilgili işlemleri yapabilir.

## Veri tabanı kılavuz kodları

-- Öncelikli veri işlemleri --

CALL SP_UYE_EKLE('Üyenin adı', 'Üyenin soyadı', 'Üyenin e-posta adresi', 'Telefon numarası');
CALL SP_YAZAR_EKLE(
    'Yazarın adı', 'Yazarın soyadı',
    'Doğum tarihi', NULL,
    'Yazarın memleketi', 'Yazarın biyografisi'
);
CALL SP_TUR_EKLE(
    'Türün adı', 'Türün açıklaması', 'Türün ilk örneği', 'Türü ortaya çıkaran kişi'
);
CALL SP_YAYIN_EVI_EKLE(
    'Yayınevinin adı', 'Yayınevi sahibinin adı', 'Yayınevinin e-posta adresi', 'Telefon numarası'
);
CALL SP_CEZA_EKLE('Kuralın adı', 'Kuralın açıklaması', 'Kural ihlalinin sonucu');

-- İkinci veri işlemleri -- 

CALL SP_KITAP_EKLE('Kitabın adı', 'Yayın tarihi', @sayfa_sayisi, 'Rafta');
CALL SP_KITAP_YAZAR_EKLE(@kitap_id, @yazar_id);
CALL SP_KITAP_TUR_EKLE(@kitap_id, @tur_id);
CALL SP_KITAP_YAYIN_EVI_EKLE(@kitap_id, @yayin_evi_id);

-- Üçüncül veri işlemleri --

CALL SP_KITAP_TUM_BILGI_EKLE(
    'Kitabın adı', 'Yayın tarihi', @sayfa_sayisi, 'Rafta',
    @yazar_id, @tur_id, @yayin_evi_id
);

-- Dördüncül veri işlemleri --

CALL SP_KITAP_ODUNC_VER(@kitap_id, @uye_id);
CALL SP_KITAP_TESLIM_AL(@kitap_id);

CALL SP_UYE_CEZA_VER(@uye_id, @kural_id, 'Üyenin kuralı nasıl ihlal ettiği');
CALL SP_UYE_CEZA_GUNCELLE(@ceza_id, @uye_id, @kural_id, 'Yeni ceza açıklaması');

-- Beşincil veri işlemleri --

CALL SP_UYE_GUNCELLE(
    @uye_id, 'Üyenin adı', 'Üyenin soyadı', 'E-posta adresi', 'Telefon numarası'
);

CALL SP_KITAP_GUNCELLE(
    @kitap_id, 'Kitabın adı', 'Yayın tarihi', @sayfa_sayisi, 'Kitabın durumu'
);

CALL SP_YAZAR_GUNCELLE(
    @yazar_id, 'Yazarın adı', 'Yazarın soyadı',
    'Doğum tarihi', NULL, 'Memleket', 'Biyografi'
);

CALL SP_TUR_GUNCELLE(
    @tur_id, 'Türün adı', 'Türün açıklaması', 'Türün ilk örneği', 'Türü ortaya çıkaran kişi'
);

CALL SP_YAYIN_EVI_GUNCELLE(
    @yayin_evi_id, 'Yayınevinin adı', 'Sahibinin adı', 'E-posta adresi', 'Telefon numarası'
);

CALL SP_KITAP_YAZAR_GUNCELLE(@kitap_yazar_id, @kitap_id, @yazar_id);
CALL SP_KITAP_TUR_GUNCELLE(@kitap_tur_id, @kitap_id, @tur_id);
CALL SP_KITAP_YAYIN_EVI_GUNCELLE(@kitap_yayinci_id, @kitap_id, @yayin_evi_id);

-- Altıncıl veri işlemleri --

CALL SP_UYELIK_BITIR(@uye_id);
CALL SP_UYE_AT(@uye_id, 'Üyenin atılma nedeni');

CALL SP_KITAP_BAGI_SIFIRLA(@kitap_id);
CALL SP_KITAP_SIL_TUM_BAGLANTILARLA(@kitap_id);

-- Yedincil veri işlemleri --

SELECT FN_GECIKME_GUNU(@alim_tarihi) AS GECIKME_GUNU;
SELECT FN_CEZA_HESAPLA(@alim_tarihi, NULL) AS OTOMATIK_CEZA;
SELECT FN_CEZA_HESAPLA(@alim_tarihi, @manuel_ceza) AS MANUEL_CEZA;

CALL SP_AKTIF_UYE_CEZA_SAYILARI();
CALL SP_ANTIKA_KITAPLARI_LISTELE();
CALL SP_GECIKMIS_KITAPLARI_LISTELE();
CALL SP_BES_CEZA_ALAN_UYELERI_LISTELE();

-- Sekizincil veri işlemleri --

SELECT * FROM VW_KITAP_YAYINEVI_RIGHT;
SELECT * FROM VW_KITAP_YAZAR_INNER;
SELECT * FROM VW_KITAP_UYE_INNER;
SELECT * FROM VW_KITAP_TUR_LEFT;
SELECT * FROM VW_UYE_GECMIS_FULL;
SELECT * FROM VW_ATILAN_UYELER;
SELECT * FROM VW_AKTIF_UYE;
SELECT * FROM FN_AKTIF_ODUNC_LISTE;
SELECT * FROM FN_GECIKMIS_KITAPLAR;
SELECT * FROM VW_KUTUPHANE_SON_ISLEMLER;
SELECT * FROM VW_KITAPLAR_DETAYLI;
SELECT * FROM VW_KAYIP_KITAPLAR;
SELECT * FROM VW_DEFORME_KITAPLAR;
SELECT * FROM VW_OKUNABILIR_KITAPLAR;
SELECT * FROM UYELER_YEDEK WHERE UYE_ID = @uye_id;
SELECT * FROM GECMIS_KITAP_UYE WHERE KITAP_ID = @kitap_id;

## Kullanılan yapay zeka araçları

Codex: Arayüz yapımı ile yazılımsal ve kodsal hataları çözümlme.
