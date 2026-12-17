# Duyuru içerik yönetimi ve yayın ilkeleri

Bu depo, MSB Akademi için bağımsız ve statik bir duyuru arayüzü örneğidir. Mevcut sürümde giriş, yönetici paneli, çevrim içi veri tabanı veya yayın onay mekanizması bulunmaz.

## Yayın öncesi kontrol
1. Duyuru metni yetkili içerik sorumlusu tarafından hazırlanmalı ve doğrulanmalıdır.
2. Başlık, kategori, yayın tarihi, özet ve tam metin kontrol edilmelidir.
3. Kaynak adı ve varsa resmî kaynak bağlantısı eklenmelidir.
4. Süresi dolan veya geçersiz duyurular kaldırılmalı ya da arşivlenmelidir.
5. Her değişiklik sürüm kontrolünde izlenebilir olmalıdır.

## Güvenlik ve kapsam
- Örnek kayıtlar gerçek kurum duyurusu, emir, talimat veya resmî açıklama değildir.
- Gizli, kişisel, hassas veya operasyonel bilgi bu herkese açık depoya eklenmemelidir.
- Kurumsal kullanım öncesinde ilgili makamın içerik, bilgi güvenliği ve yayın onayı alınmalıdır.
- Harici bağlantılar yalnızca doğrulanmış kaynaklara yönlendirmelidir.

## Veri modeli
assets/js/announcements.js içindeki her kayıt şu alanları destekler:
- id: benzersiz kayıt anahtarı
- title: duyuru başlığı
- category: kategori adı
- date: YYYY-MM-DD biçiminde yayın tarihi
- pinned: öne çıkarma durumu
- status: görüntülenen durum etiketi
- summary: liste kartındaki kısa açıklama
- body: ayrıntı penceresindeki tam metin
- sourceName ve sourceUrl: kaynak bilgisi

## Bilinen sınırlar
Bu sürümde yayın/son kullanma tarihi otomatik yönetimi, kullanıcı yetkilendirmesi, duyuru ekleme paneli, e-posta bildirimi ve veri tabanı entegrasyonu yoktur. Bunlar ayrı bir güvenli yönetim ve kimlik doğrulama tasarımı gerektirir.
