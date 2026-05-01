# statik.analiz.araclar
# yaren-aksu
# PE Dosya Analiz ve Arama Araçları

Windows 10/11 ortamında çalışan, herhangi bir dış kütüphane gerektirmeden dosya ve klasörlerde belirli içeriklerin aranmasını sağlayan dört temel uygulama seti.

## 📋 Proje Genel Bakış

Bu proje, dosya okuma, içerik tarama, dizin bazlı arama ve PE dosya analizi konularını kapsayan modüler araçlar içerir. Tüm uygulamalar C++ ile geliştirilmiş olup, Windows API'lerini kullanarak native performans sunar.

## 🔧 Sistem Gereksinimleri

- **İşletim Sistemi**: Windows 10/11
- **Derleyici**: Microsoft Visual Studio (cl) veya MinGW (g++)
- **Kütüphaneler**: Sadece Windows SDK (harici kütüphane gerektirmez)
- **Mimari**: x86, x64 desteği

## 📁 Uygulama Listesi

### 🔹 Uygulama 1: Dosya Başlığı Okuyucu (`uygulama1.cpp`)

**Amaç**: Herhangi bir dosyanın ilk iki baytını okuma ve analiz etme

**Özellikler**:
- Dosyanın ilk 2 baytını ASCII, Hex ve Decimal formatlarında gösterir
- Dosya türü tahmini (PE, JPEG, PNG, PDF, vb.)
- Windows API kullanarak güvenli dosya okuma
- Hata yönetimi ve detaylı çıktı

**Kullanım**:
```cmd
uygulama1.exe <dosya_yolu>
uygulama1.exe C:\Windows\notepad.exe
```

**Çıktı Örneği**:
```
=== DOSYA BASLIGI OKUYUCU ===
Dosya: C:\Windows\notepad.exe
Okunan bayt sayisi: 2
Dosyanin ilk iki bayti: MZ
Hex formatinda: 0x4D 0x5A
Decimal formatinda: 77 90
Dosya turu tahmini: PE Executable (.exe, .dll)
```

---

### 🔹 Uygulama 2: Sabit İçerik Arayıcı (`uygulama2.cpp`)

**Amaç**: Belirtilen dosya içerisinde belirli string'lerin aranması

**Özellikler**:
- Case-insensitive (büyük/küçük harf duyarsız) arama
- Bulunan her konum için hex ve decimal adres bilgisi
- Buffer tabanlı verimli okuma (8KB buffer)
- İlerleme göstergesi (büyük dosyalar için)
- Overlap kontrolü ile string kaçırma önleme

**Kullanım**:
```cmd
uygulama2.exe <dosya_yolu> <aranan_string>
uygulama2.exe C:\test\malware.exe MALWARE
```

**Çıktı Örneği**:
```
BULUNDU: 'MALWARE' ifadesi 0x1000 (4096) adresinde bulundu.
BULUNDU: 'MALWARE' ifadesi 0x2500 (9472) adresinde bulundu.
Toplam 2 adet 'MALWARE' bulundu.
```

---

### 🔹 Uygulama 3: Klasör Bazlı Toplu Arama (`uygulama3.cpp`)

**Amaç**: Belirtilen klasördeki (sadece ilk seviye) tüm dosyalarda string arama

**Özellikler**:
- Recursive olmayan klasör tarama (alt klasörler dahil edilmez)
- Her dosya için ayrı arama sonucu ve istatistik
- Dosya tipi analizi ve kategorilendirme
- Detaylı rapor oluşturma ve dosyaya kaydetme
- Başarı oranı ve özet istatistikler

**Kullanım**:
```cmd
uygulama3.exe <klasör_yolu> [aranan_string]
uygulama3.exe C:\test\ MALWARE
```

**Çıktı Örneği**:
```
=== ARAMA SONUCLARI ===
DOSYA ADI                    DURUM     ADET      BOYUT       TIP
----------------------------------------------------------------
malware.exe                  BULUNDU   3         1.2 MB      Executable
clean_file.txt              YOK       -         456 B       Text
suspicious.dll               BULUNDU   1         834 KB      Executable
```


**⚠️ Önemli Not**: Bu araçlar güvenlik analizi ve eğitim amaçlıdır. Yasal çerçevede kullanılması gerekmektedir.
