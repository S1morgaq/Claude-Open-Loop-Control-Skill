---
name: security-audit
description: Tüm kod tabanını güvenlik açıkları için tarar (sızmış anahtar, enjeksiyon, yetkilendirme, CORS, bağımlılık zafiyeti), önem sırasıyla raporlar ve onay sonrası testlerle kapatır. Kullanıcı "güvenlik taraması", "açık bul", "güvenli mi", "API key sızmış mı" dediğinde ve yayın öncesinde kullan. Yalnızca bekleyen değişiklikleri incelemek için kullanma.
model: opus
allowed-tools: Read, Grep, Glob, Bash(npm audit --json), PowerShell(npm audit --json)
---

# Güvenlik Denetimi

**Kural: Rapor onaylanmadan hiçbir dosyayı değiştirme.**

## 1. Tara (salt okunur)
- Önce yığını, giriş noktalarını (route, form, CLI, webhook) ve hassas veriyi belirle.
- **Gizli bilgi:** kodda anahtar, token, parola; `.env` dosyaları ve `.gitignore`; varsa git geçmişi
- **Enjeksiyon:** SQLi, XSS, komut enjeksiyonu, path traversal, SSRF
- **Veri işleme:** güvensiz deserializasyon, eksik girdi doğrulama
- **Erişim:** eksik auth, IDOR, rol kontrolü, oturum ve cookie ayarları
- **Yapılandırma:** geniş CORS, eksik güvenlik başlıkları, açık debug modu
- **Sızıntı:** log, hata mesajı ve API yanıtlarında hassas veri
- **Bağımlılık:** `npm audit --json`, `pip-audit` veya yığının kendi aracı
  - Araç ya da lock dosyası yoksa "taranamadı" yaz; izinsiz kurma veya oluşturma. Eski görünen sürümleri şüpheli listele.

## 2. Doğrula
- Girdiyi kaynağından tehlikeli kullanıma kadar izle.
- Arada doğrulama veya kaçış varsa bulguyu ele.
- Hatalı kod kesin ama etkisi bir koşula bağlıysa bulgu say, koşulu yaz.
- Hatanın kendisi kanıtlanamıyorsa (ör. ilgili dosya eksik) "şüpheli" say.

## 3. Raporla
| Önem | Ölçüt |
|---|---|
| Kritik | Girişsiz kod çalıştırma veya veri ele geçirme, gerçek görünen anahtar |
| Yüksek | Yetki aşımı, başkasının verisine erişim, girişsiz hizmet kesintisi |
| Orta | Ek koşul gerektiren istismar, teknik bilgi sızıntısı, örnek görünen anahtar |
| Düşük | Sertleştirme eksiği |

- Her bulgu: `[önem] yol:satır`, sorun, teorik istismar (1-2 cümle), çözüm
- Sonda: şüpheliler, taranamayan alanlar ve nedenleri
- Anahtarları maskele (`sk-...1234`); çalışan saldırı kodu yazma, anahtarı deneme.
- Açık yoksa bunu söyle, bulgu uydurma.
- Hangi bulguların düzeltileceğini sor ve **dur**.

## 4. Kapat (yalnızca onaylananlar)
- Önce açığı yakalayan, başarısız olan testi yaz.
- En küçük düzeltmeyi yap:
  - SQL → parametrik sorgu
  - XSS → çıktı kaçışı, güvenli DOM API'si
  - Komut → kabuksuz çağrı, argüman dizisi
  - Girdi → sunucuda izin listeli doğrulama şeması
  - IDOR → sorguda sahiplik kontrolü
  - CORS ve başlık → açık origin listesi, CSP, HSTS
  - Anahtar → ortam değişkeni ve `.gitignore`
- Bağımlılıkta kırıcı sürüm yükseltmesi için ayrıca onay al.
- Mevcut testlerin tümünü çalıştır; meşru kullanımı doğrulayan test de ekle.
- Düzeltmeyi `implementer`, denetimi `code-reviewer` yapsın.

## 5. Bitir
- Kapatılan, açık kalan ve test edilemeyen bulguları listele.
- Sızmış anahtar için kullanıcıya iptal edip yenilemesini söyle; koddan silmek yetmez.
