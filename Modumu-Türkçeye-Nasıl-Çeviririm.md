Önce bir mod yapmadıysan bir mod oluştur. Bu işlemleri modunu bitirdikten sonra yaparsın. Modu test ederken INT (İngilizce-INTernational) formatıyla test etmen gerekecek çünkü herkes bu dili kullanıyor

## INT Dosyan Var
* Kendi Yaptığın Mod Klasörünün ana klasörüne gel (modinfo.ini burada bulunur)
* Localization klasörüne tıkla (MODKLASÖRÜN/Localization)
* INT klasörünü kopyasını oluştur
* Kopyasını oluşturduğun klasörü TRK olarak adlandır
* TRK klasörününü aç (MODKLASÖRÜN/Localization/TRK)
* İçindeki *.**INT** dosya uzantısını *.**TRK** olarak adlandır (Örneğin: collectibles.**INT**)
* Yeniden adlandırdığın Dosyayı Gelişmiş bir Metin Editörüyle aç (Önerim Notepad++)
* Adım 2'yi takip et

### Adım 2 Encoding Değiştirmek
**DİKKAT! Bu işlem sonrası dosya içindeki yazılar değişebilir bu yüzden yedek al!**

* **Notepad++** yazılımı üzerinden tarif ettim:
* Menü'den Encoding üzerine gel
* **UTF-16 LE BOM** yazan seçeneğe tıkla
* İşlem tamamlandı

## Kapanış
* Dosya içindeki yazıları Türkçeye çevirmeyi ve kaydetmeyi unutma
* Yaptığın mod çevirisini Çeviriyi kullanan herkes Türkçe oynayabilir
* Çeviri hakkında soru(ları)n varsa yardımcı olabilirim. Teşekkür edeceksen de buradayım

### INT Dosyan Yok
* Mod oluşturduğun klasörüne gel (modinfo.ini'yi bul)
* Localization klasörünün oluşturulmuş olması gerek, tıkla
* TRK klasörü oluştur
* Burada sağ tıklayıp **Yeni Metin Belgesi** oluştur
* Farklı kaydet
* Uzantısını Tüm Dosyalar olarak ayarla
* .TXT uzantısını .TRK olarak değiştir
* Uzantısını değiştirdiğin dosyayı Gelişmiş Metin Editörüyle aç
* Adım 2 'yi takip et

* * Localizationda sadece TRK kullanmıyorsun değil mi? INT formatını kullanmayı sakın unutma, yoksa sadece Türkçe kullanan kullanıcılara hitap edersin. Modunu kullanan %99 mod yazılarını ?INT? olarak olarak görür (Tanımsız Çeviri stringleri)