# DKAB Materyal Tasarım Sistemi (Mehmet Hoca)

Bu dosya, 4-8. sınıf Din Kültürü ve Ahlak Bilgisi materyallerinin (konu föyü, akıllı tahta sunumu, çalışma kâğıdı, mini test) görünüm ve içerik kurallarıdır. Örnek uygulama: `dkab/8-sinif-2-unite-zekat-sadaka.html`.

## 1. Öncelik sırası
Müfredat doğruluğu > pedagoji > anlaşılırlık > görsel. Güzel ama yanlış içerik kabul edilmez.

## 2. Renkler
| Rol | Açık tema | Koyu tema | Kullanım |
|---|---|---|---|
| Zemin | #ffffff | #10201a | Sayfa |
| Metin | #17261f | #e8efe9 | Gövde |
| İkincil metin | #4b5d54 | #a9bbb1 | Not, kaynak |
| Ana renk (yeşil) | #1f5f4a | #7fc4a6 | Başlık, üst bant, kavram |
| Ana renk zemini | #e9f3ee | #173328 | Kavram kutusu |
| Vurgu (buğday altını) | #b9821f | #e2b45a | Ayet/hadis, LGS kutusu |
| Vurgu zemini | #fbf3e2 | #2e2714 | Ayet/hadis kutusu |
| Uyarı (kırmızı) | #a33b2b | #f08b78 | Sık yapılan yanlış |
| Uyarı zemini | #fbecea | #3a1f1b | Sık yapılan yanlış |
| Çizgi | #d9e2dd | #2a4237 | Ayırıcı, tablo |

Sınıf seviyesi etiketi (üst bantta küçük yazı): 4. sınıf turuncu #c2620a · 5. sınıf yeşil #2f7d32 · 6. sınıf mavi #1d5fa8 · 7. sınıf mor #6a3d9a · 8. sınıf/LGS lacivert #1f3a68. Ana tema rengi yine yeşil kalır.

## 3. Tipografi
- Font: **Lexend** (Google Fonts), yedek: system-ui, sans-serif. Okunabilirlik için seçildi.
- Ölçüler: başlık 32-50px, bölüm başlığı 30px, alt başlık 20px, gövde 17px, not 14px. 13px altı yok.
- Akıllı tahta sunumunda gövde en az 28px, başlık en az 48px.
- Satır uzunluğu en fazla 70 karakter.

## 4. Kutu tipleri (her materyalde aynı)
| Kutu | Görünüm | İçerik kuralı |
|---|---|---|
| **Ayet / Hadis** | Altın zemin, solda 5px altın çizgi | Altında kaynak zorunlu: "Sure adı, ayet no" ya da "Kitap, bölüm, no" |
| **Kavram** | Yeşil zemin | Önce sözlük anlamı, sonra dini anlamı |
| **Sık yapılan yanlış** | Kırmızı zemin, solda 5px kırmızı çizgi | Önce yanlış cümle tırnak içinde, sonra "Yanlış." ve doğrusu |
| **Düşünme sorusu** | 2px kesikli yeşil çerçeve | Tek soru ve gerekirse bir ipucu |
| **LGS bağlantısı** | 2px düz altın çerçeve | Sınavda nasıl sorulduğunu anlatır |

## 5. Sayfa akışı (gerekeni seç)
Giriş → kavram → sade açıklama → günlük hayat örneği → ayet/hadis/kıssa → neden-sonuç → sık yapılan yanlış → düşünme sorusu → LGS bağlantısı → kısa tekrar tablosu → mini test → cevap anahtarı (katlanır, en sonda).

## 6. Soru kuralları
- LGS formatı: dört şık (A-D), tek ve tartışmasız doğru cevap.
- Çeldiriciler öğrenci yanılgısından gelir (ör. "zekât yalnız Ramazan'da verilir").
- Olumsuz kökte "değildir", "sayılmaz" kalın yazılır.
- Öncüllü sorularda I, II, III, IV alt alta.
- Cevaplar dengeli dağılır; cevap anahtarı ayrı ve sonda.

## 7. Seviye
- 4-5. sınıf: kısa, somut, hikâyeli; az terim.
- 6-7. sınıf: kavramlar arası bağ, günlük hayat, neden-sonuç.
- 8. sınıf: kavram ayrımı, ayet yorumu, çıkarım, LGS soru mantığı ve çeldirici analizi.

## 8. Görsel kuralları
- Peygamberler, sahabe ve kutsal kişiler **asla** görselleştirilmez (yüz, siluet, temsil yok).
- Ayet, hadis ve Arapça metin görselin içine yapay zekâyla yazdırılmaz; metin ayrıca eklenir.
- Uygun görseller: sembolik nesne (başak, kandil, terazi), doğa, ibadet mekânlarının genel görünümü, günlük hayat sahnesi.
- Her sayfada konuyla ilgili tek ana sembol yeterli (ör. Zekât → yedi başaklı buğday, Bakara 261).

## 9. Erişilebilirlik kontrolü (teslimden önce)
- Metin/zemin kontrastı en az 4.5:1 (WCAG AA).
- Akıllı tahtada arka sıradan okunuyor mu?
- Telefonda yatay kaydırma yok, tablolar sığıyor.
- Buton ve tıklanabilir alan en az 44px; klavyeyle gezilebilir.
- Açık ve koyu tema ikisi de okunuyor.

## 10. Kaynak ve doğruluk
- Kaynak: güncel MEB öğretim programı ve ders kitabı, ÖDSGM/LGS örnek soruları, meal için Diyanet meali.
- Ayet, hadis, kazanım kodu ve "çıkmış LGS sorusu" asla uydurulmaz; emin olunmayan yere "doğrulanmalı" yazılır.
- Her materyalin sonunda kaynak notu ve doğrulanacaklar listesi olur.
- Ajans içeriği karışmaz; "Reklam İyifikir" imzası konmaz.

## 11. Teslim öncesi kontrol listesi
- [ ] Bilgi doğruluğu ve kaynaklar
- [ ] Kazanım ve ünite uyumu (ders kitabı içindekiler)
- [ ] Sınıf seviyesi
- [ ] Dil sadeliği ve TDK yazımı
- [ ] Soru kalitesi ve cevap anahtarı
- [ ] Erişilebilirlik (bölüm 9)
