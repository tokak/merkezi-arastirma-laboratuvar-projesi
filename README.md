# Merkezi araştırma Laboratuvarı Projesi

Merkezi Araştırma Laboratuvarı için çevrimiçi randevu, analiz talepleri için proforma oluşturma, otomatik e-posta bildirimleri ve mesajlaşma sistemi içeren bir web sitesi geliştirdim. Projede ASP.NET Core, C#, Rotativa, MSSQL, Entity Framework Core, Bootstrap ve JavaScript kullandım.

***Proje Linki :*** https://eutas.ebyu.edu.tr/

### Proje Detayları

***Uygulamanın giriş ekranı*** Merkezi Araştırma Laboratuvarı kullanıcılarının sisteme güvenli bir şekilde erişmesini sağlar. Kullanıcılar, e-posta adresi ve şifre bilgileriyle kimlik doğrulaması yaparak yetkilerine uygun modüllere yönlendirilir.
<img width="1918" height="919" alt="1" src="https://github.com/user-attachments/assets/2e73d9c7-a7de-42f9-b720-73fbc8d42aed" />

***Kayıt Ol ekranı*** yeni kullanıcıların güvenli ve kontrollü şekilde kayıt olmasını sağlar. Kullanıcı bilgileri doğrulama ve güvenlik kuralları gözetilerek sisteme alınır.
<img width="1906" height="914" alt="2" src="https://github.com/user-attachments/assets/b7be5f84-ce57-4710-b748-5e60df522aab" />
##
**Kullanıcı Sözleşme Modalı** 
<img width="447" height="494" alt="3" src="https://github.com/user-attachments/assets/04cf4293-90ed-4c87-b81a-5169d5c41524" />
##
***Gizlilik Politakası Modalı*** 
<img width="429" height="578" alt="4" src="https://github.com/user-attachments/assets/95d01649-ab16-4a6a-bf27-c3b216c9cb5f" />

***Mail Doğrulama Sayfası*** kullanıcı mailini gönderilen kodu girdikten sonra sisteme giriş sağlar
<img width="1915" height="920" alt="5" src="https://github.com/user-attachments/assets/2a700efb-73b9-4ca0-b279-0eb320dfe978" />
### Doğrulama kodu
<img width="461" height="217" alt="6" src="https://github.com/user-attachments/assets/035af7c3-da6b-4606-a104-86ead8a1906f" />

### Şifremi Unuttum Sayfası
<img width="1909" height="912" alt="8" src="https://github.com/user-attachments/assets/c71cea04-8f0e-4a8b-a403-db7bb8d36aed" />

***Kullanıcı Paneli*** sisteme giriş yapan kullanıcıların randevu, analiz, proforma ve iletişim süreçlerini tek bir merkezden yönetebildiği ana kontrol ekranıdır.
Tüm işlemler sade bir arayüz üzerinden, adım adım takip edilebilir şekilde sunulur.
<img width="1919" height="915" alt="9" src="https://github.com/user-attachments/assets/5d2e21bd-1163-411f-80c6-5c3dc10ed1c9" />

### Kullanıcı Profili
<img width="1925" height="918" alt="10" src="https://github.com/user-attachments/assets/691f7a39-4ab8-4adc-a9fd-94479256a061" />

## Mevcut Cihazlar Ekranı
<img width="1905" height="917" alt="11" src="https://github.com/user-attachments/assets/8d0ae282-7dcf-4dcf-8ec1-11e9534fa8ca" />

 Merkezi Araştırma Laboratuvarı bünyesinde yer alan analiz cihazlarının kullanıcılar tarafından görüntülenmesini ve bu cihazlar için randevu oluşturulmasını sağlar.
Tüm cihazlar detaylı bilgilerle birlikte kart yapısında sunulur.

### Ekranda Sunulan Bilgiler
***Her cihaz kartında aşağıdaki bilgiler yer alır:*** Cihaz adı,Marka bilgisi,Model bilgisi,Cihazdan sorumlu personel,Cihaza ait görsel,Randevu Ekle butonu 
Bu yapı sayesinde kullanıcılar, analiz ihtiyaçlarına uygun cihazı kolayca seçebilir ve doğrudan randevu talebi oluşturabilir.

## Cihaz Randevu oluşturma ekranı
<img width="1915" height="918" alt="12" src="https://github.com/user-attachments/assets/35b3b600-376b-4903-ad0c-fc3bd1fac481" />

Cihaz Randevusu Oluşturma Sayfası, kullanıcıların seçilen laboratuvar cihazı için uygun tarih ve saat aralıklarında randevu talebi oluşturmasını sağlar.
Randevu süreci, cihazın müsaitlik durumu ve personel onay mekanizması dikkate alınarak kontrollü şekilde yürütülür.

### Randevu Oluşturma Kuralları
- Hafta sonu günleri randevuya kapalıdır
- Aynı cihaza ait dolu saat aralıkları seçilemez
- Kullanıcılar, bir cihaz için aynı gün içinde yalnızca uygun saat aralıklarını seçebilir
- Saat aralıkları sistem tarafından otomatik olarak kontrol edilir ve çakışmalar engellenir

### Randevu Akışı
- Kullanıcı cihazı seçer
- Uygun tarih (hafta içi) belirlenir
- Sadece boş saat aralıkları işaretlenebilir
- Randevu talebi oluşturulur
- Talep, cihazdan sorumlu personelin onayına düşer
Onay sonrası cihaz, belirtilen saat aralığında cihazı kullanmak için merkeze gelebilir

## Randevularım – Görüntüleme, Güncelleme ve İptal
<img width="1915" height="915" alt="13" src="https://github.com/user-attachments/assets/b816d743-4c1a-4384-ac62-78d5a87244da" />
Bu ekran, kullanıcıların oluşturdukları cihaz randevularını durumlarına göre listeleyip yönetebilmelerini sağlar.
Randevular; cihaz, tarih, saat aralığı ve onay durumlarıyla birlikte tablo halinde sunulur.
### Randevu Güncelleme
<img width="1913" height="911" alt="14" src="https://github.com/user-attachments/assets/7020d871-0a6f-4332-9d31-26cd061e750f" />

## Cihazların analizleri için proforma oluşturma

<img width="1897" height="918" alt="15" src="https://github.com/user-attachments/assets/06161a46-053a-4f79-a2c1-379fba9bf848" />
<img width="1899" height="909" alt="16" src="https://github.com/user-attachments/assets/c52f0a9a-1e98-4418-b80b-5e7147868cda" />
<img width="1913" height="912" alt="17" src="https://github.com/user-attachments/assets/e45f1abc-a8c8-458a-aca3-5146defe70b0" />
<img width="1916" height="910" alt="18" src="https://github.com/user-attachments/assets/5a421c13-0f3e-4de9-95d3-3b89ede1aa16" />
<img width="1894" height="913" alt="19" src="https://github.com/user-attachments/assets/df7e646e-83d8-42b3-a133-fdf2498dc675" />
<img width="1918" height="916" alt="20" src="https://github.com/user-attachments/assets/0319250b-77a7-4283-bc20-dc9bdc6f3f97" />
<img width="1880" height="898" alt="21" src="https://github.com/user-attachments/assets/1faf766a-d6ce-48a1-a731-b5a27fa78bf7" />

Proforma Oluşturma Sayfası, laboratuvar cihazlarından talep edilen analizler için proforma belgelerinin sistem üzerinden oluşturulmasını sağlar.
Kullanıcı, analiz seçiminden ödeme ve e-imza sürecine kadar tüm adımları tek bir ekran üzerinden yönetebilir.
### Analiz Seçimi ve Hesaplama
- Kullanıcı, cihazlara ait analiz türünü seçer
- Analize ait birim fiyat sistem tarafından otomatik olarak getirilir
- Girilen miktara göre toplam tutar anlık olarak hesaplanır
- Seçilen analizler, tablo halinde listelenir ve düzenlenebilir
### Ödeme Türü
- TÜBİTAK / BAP aracılığıyla ödeme
- Diğer ödemeler (KDV uygulanarak)
Ödeme türüne göre tutar hesaplamaları otomatik yapılır
### Proforma Kimin İçin?
Kullanıcı, proformayı:
- Kendisi için
- Başka bir kişi / kurum adına
oluşturabilir

### Elektronik İmza (E-İmza) Süreci
Kullanıcı, proforma için e-imza talep edip etmeyeceğini belirler
***E-imza talep edilirse:***
- Proforma oluşturulur
- Personel proformayı sistemden indirir
- Proforma elektronik imza ile imzalanır
İmzalı belge tekrar uygulama üzerinden kullanıcıya iletilir

# Anlık Mesajlaşma 
SignalR kullanılarak kullanıcı ve admin anlık mesajlasabilirler.
<img width="1918" height="914" alt="22" src="https://github.com/user-attachments/assets/8f775df9-64ee-456a-bec6-a68f10f29e23" />
<img width="1920" height="915" alt="23" src="https://github.com/user-attachments/assets/ce9e0ae9-e956-4d10-a76d-d1f3bf5a3535" />
<img width="1916" height="915" alt="24" src="https://github.com/user-attachments/assets/cca2d35a-dcf9-45be-8a56-080f252e6d35" />

### Şifre Yenileme Ekranı
<img width="1915" height="919" alt="25" src="https://github.com/user-attachments/assets/08b0f884-a3af-4bc4-bee9-c017d793ed63" />


# Admin Sayfası 
Admin Paneli, Merkezi Araştırma Laboratuvarı Yönetim Sisteminin tüm operasyonel süreçlerinin merkezi olarak yönetildiği kontrol ekranıdır.
Bu panel üzerinden sistemin cihaz, analiz, randevu, proforma ve kullanıcı işlemleri uçtan uca izlenir ve yönetilir.
- admin, sık kullanılan yönetim işlemlerine tek tıklama ile erişebilir:
- Cihaz Ekle: Sisteme yeni analiz cihazı tanımlama
- Analiz Tanımla: Cihazlara bağlı analiz türlerini ve fiyatlarını ekleme
- Sonuç Yükle: Kullanıcı analiz sonuçlarını sisteme ekleme
- Sorumlu Kişi Ekle: Cihazlardan sorumlu personel atama
Bu yapı, yönetimsel işlemlerin hızlı ve kontrollü şekilde yapılmasını sağlar.

## Anlık Sistem Durumu (Dashboard)
- Panelde, sistemin genel durumunu özetleyen istatistik kartları yer alır:
- Bekleyen Randevular: Onay bekleyen randevu talepleri
- Kabul Edilen Randevular: Onaylanmış randevular
- Reddedilen Randevular: İptal veya reddedilen randevular
- Eklenen Cihaz Sayısı: Sistemde kayıtlı toplam cihaz sayısı
- Analiz Sayısı: Tanımlanmış analiz işlemleri
- E-İmza Bekleyen Proformalar: İmzalanması gereken proformalar
- Her kart üzerinden ilgili detay ekranlarına doğrudan geçiş yapılabilir.

### Yönetim Yetkileri
- Süper admin rolü aşağıdaki yetkilere sahiptir
- Cihaz ve analiz tanımlamalarını yönetme
- Randevu süreçlerini izleme ve denetleme
- Proforma oluşturma ve e-imza süreçlerini takip etme
- Mesajlaşma ve kullanıcı işlemlerini denetleme
- Sistem genelinde tam yetki ile işlem yapma

***Cihaz yönetimi:*** admin cihazları ekleyebilir,silebilir ve cihazların analizlerini ekleyebilir 
<img width="1906" height="909" alt="28" src="https://github.com/user-attachments/assets/9b04e273-e861-4c89-b623-4772379ba6d1" />
<img width="1910" height="912" alt="29" src="https://github.com/user-attachments/assets/2dec280e-2b4e-4c3f-bf78-c362141a4216" />
<img width="1916" height="913" alt="30" src="https://github.com/user-attachments/assets/3d5f7113-cdd5-4b55-8cd1-c1703a17601c" />

***Onay Bekleyen Cihaz Randevuları*** admin randevuyu onaylama veya reddetme ile kullanıcı sayfada ve mail olarak bilgilendirilir.
<img width="1907" height="911" alt="31" src="https://github.com/user-attachments/assets/a7d3366f-756a-47d6-a489-11ebfe7491e5" />
<img width="1914" height="916" alt="33" src="https://github.com/user-attachments/assets/7133a168-d774-4229-a344-dfb669561830" />
<img width="1916" height="913" alt="34" src="https://github.com/user-attachments/assets/35fc77dd-6740-41e1-91dd-4eaed3f7c963" />
<img width="1916" height="917" alt="35" src="https://github.com/user-attachments/assets/79e13fbc-17b5-4077-b744-e491cc7a0851" />
<img width="688" height="491" alt="36" src="https://github.com/user-attachments/assets/f105eab0-79d8-44da-b943-866f7e972926" />


### E-imzasız oluşturulan proformalar(analizler için)
<img width="1911" height="906" alt="37" src="https://github.com/user-attachments/assets/6a8176f5-ab41-48b4-ade2-5322e46b330b" />
***E-imza için indirilen proforma imzalanıp, kullanıcıda bulunan işlem butonu ile e-imzalı proforma yüklenir***
<img width="1920" height="915" alt="38" src="https://github.com/user-attachments/assets/599c7c96-a014-4b45-a086-60a67701ef52" /> 
<img width="1918" height="909" alt="39" src="https://github.com/user-attachments/assets/ef121d02-c71c-47e4-a35f-416670e46248" />
<img width="650" height="373" alt="40" src="https://github.com/user-attachments/assets/44fe25b7-1b90-419e-b0d4-ca08c67aaa9d" />
<img width="1919" height="893" alt="41" src="https://github.com/user-attachments/assets/72a2c04f-68ec-4f3c-8583-d3ba3c9d83e8" />

### kullanıcının yapmış oldugu analiz değerlendirme sonucu 
<img width="1919" height="920" alt="42" src="https://github.com/user-attachments/assets/c20ceb72-02c2-4c5a-852d-fc077de7c53f" />
<img width="1912" height="893" alt="43" src="https://github.com/user-attachments/assets/b5b80653-2ae0-4659-a5f5-170004456f4c" />
<img width="1912" height="893" alt="43" src="https://github.com/user-attachments/assets/c09352cf-1160-4031-9773-09aec93ee0fa" />


## Admin kullanıcı listesi ve admin işlemleri 
<img width="1916" height="919" alt="44" src="https://github.com/user-attachments/assets/53a31816-973c-4c4b-98c6-4511d4ea7576" />
<img width="1918" height="895" alt="45" src="https://github.com/user-attachments/assets/7b1b13c7-ae63-437b-9b92-2b52f6f306a2" />
<img width="1913" height="880" alt="46" src="https://github.com/user-attachments/assets/5ead5ff6-920f-454a-b22b-aa54c11b09e0" />

















