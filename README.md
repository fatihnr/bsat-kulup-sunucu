# Bilişim Kulübü Sunucusu (BSAT Dönem Ödevi)

- **Ad Soyad:** Fatih Anar
- **Port:** 8057

## Yapılan Adımlar

- **Adım 0 — Depo ve Kurulum:** GitHub'da herkese açık `bsat-kulup-sunucu` deposunu oluşturdum, Windows'a WSL üzerinden Ubuntu kurup SSH anahtarıyla depoyu `~/kulup-sunucu` klasörüne klonladım ve Git kullanıcı bilgilerimi tanımladım.
- **Adım 1 — Makineyi Tanıma:** `free`, `df`, `nproc` ve `ip` komutlarıyla sanal Ubuntu ortamının bellek, disk, çekirdek sayısı ve IP bilgilerini inceleyip `kanitlar/1-makine.txt` dosyasına kaydettim.
- **Adım 2 — Kulüp Klasörü:** `kulup` grubunu oluşturup `anarf` kullanıcımı bu gruba ekledim. `/srv/kulup` dizinini açıp sahipliğini `anarf:kulup`, izinlerini ise `drwxrwxr-x` (`775`) olarak ayarladım.
- **Adım 3 — Web Sunucusu (Nginx):** Nginx'i kurup `/etc/nginx/sites-available/default` dosyasındaki portu `8057`, kök dizini ise `/srv/kulup` olarak güncelledim. `nginx -t` ile ayarı doğrulayıp servisi yeniden başlattım ve açılışta otomatik çalışacak şekilde etkinleştirdim.
- **Adım 4 — Duyuru Betiği ve Cron:** `duyurular.txt` içine kulüp duyurularını yazdım ve `duyuru.sh` betiğindeki satır sayısı (`cat | wc -l`) ile tarih (`date`) kısımlarını tamamlayıp çalıştırma izni verdim. Betiği tam yoluyla her 5 dakikada bir çalışacak şekilde `crontab`'a ekledim ve yeni duyuru ekleyerek sayfanın otomatik güncellendiğini doğruladım.
- **Adım 5 — Ağdan Kontrol:** `ss` ve `grep` ile `8057` portunun dinlendiğini, `curl -sI` ile `HTTP/1.1 200 OK` yanıtı döndüğünü ve tarayıcıda kulüp sayfasının açıldığını kontrol ettim.
- **Adım 6 — Günlükler:** `journalctl` ile Nginx servis günlüğünün ve `tail` ile `/var/log/nginx/access.log` erişim günlüğünün son 5 satırını `kanitlar/6-gunluk.txt` dosyasına kaydettim.
- **Adım 7 — Yedekleme:** `~/yedek` klasörünü oluşturup `/srv/kulup` dizinini `tar` ile bugünün tarihini taşıyan sıkıştırılmış arşive (`kulup-2026-12-20.tar.gz`) yedekledim ve içeriğini açmadan listeledim.
- **Adım 8 — README ve GitHub:** Tüm adımları ayrı commit'ler halinde GitHub'a gönderdim ve yapılanları bu `README.md` dosyasında özetledim.

## Yapay Zekâ Kullanımı

Ödevde Gemini'dan yararlandım. Her adımı yapay zekaya kontrol ettirdim ve doğrulattım.
