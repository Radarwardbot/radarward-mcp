# Radarward MCP

[English](README.md) · **Türkçe**

[Radarward](https://radarward.com)'ın barındırılan MCP sunucusu için resmi rehber ve istemci şablonları. Claude, Cursor ve diğer yapay zekâ asistanları sitelerinizin durumunu buradan okur; izin verirseniz paketinizin sınırları içinde tarama başlatır, izlemeyi yönetir ve ayarları değiştirir.

| | |
| --- | --- |
| **Uç nokta** | `https://radarward.com/api/mcp` |
| **Taşıma** | Streamable HTTP (POST), oturumsuz |
| **Kimlik** | `Authorization: Bearer YOUR_KEY` |
| **Erişim** | Okuma ya da okuma ve yazma; her anahtar için siz seçersiniz |
| **Araçlar** | 50: 23 okuma, 27 yazma |
| **Paket** | Pro ve üzeri ([paketler](https://radarward.com/fiyatlandirma)) |

Sunucu Radarward tarafından barındırılır; kurmanız gereken bir sunucu yoktur. Bu repo yalnızca belge ve yapılandırma içerir, hizmetin kaynak kodunu içermez. Kaynak belge: [radarward.com/api-belgesi](https://radarward.com/api-belgesi)

> Paketiniz yoksa anahtarsız ve ücretsiz [radarward-skills](https://github.com/Radarwardbot/radarward-skills) ile tek seferlik kontrol yapabilirsiniz.

## 1. API anahtarı oluşturun

1. Radarward panelinde [**Entegrasyonlar**](https://radarward.com/panel/entegrasyonlar) sayfasını açın. Hesabın sahibi ya da yöneticisi olmanız gerekir.
2. Bir API anahtarı oluşturun. **Erişim** alanında **Yalnızca okuma** ya da **Okuma ve yazma** seçin.
3. Anahtarı hemen güvenli bir yere kaydedin; yalnızca oluşturulduğu anda görünür.

### Anahtar kapsamları

| Anahtar | Okuma araçları | Yazma araçları |
| --- | --- | --- |
| **Yalnızca okuma** | Evet | Hayır |
| **Okuma ve yazma** | Evet | Evet |
| Yazma erişiminin açıldığı 26 Aralık 2026'dan önce oluşturulmuş bütün anahtarlar | Evet | Hayır |

- **Eski anahtarlar MCP'de salt okunur kalır.** Yazmak için panelde yeni bir **Okuma ve yazma** anahtarı oluşturup istemcinizdeki eski anahtarın yerine koyun.
- Yazma anahtarı, onu oluşturan kişinin adına ve *bugünkü* rolüyle çalışır. Kişi ekipten çıkarsa ya da hesabı kapanırsa anahtar yazamaz.
- Sahip ve yönetici bütün yazma araçlarını kullanabilir. Üye rolü site silemez ve bildirimleri değiştiremez.

## 2. İstemcinizi bağlayın

Şablonlardaki `YOUR_KEY` yerine kendi anahtarınızı yazın. Hazır dosyalar [`examples/`](examples) klasöründedir.

### Claude Code

```bash
claude mcp add --transport http radarward https://radarward.com/api/mcp --header "Authorization: Bearer YOUR_KEY"
```

Bütün projelerinizde kullanmak için `--scope user` ekleyin. Bağlantıyı `claude mcp get radarward` ile denetleyin.

Dosyayla kurmak için [`examples/claude-code.json`](examples/claude-code.json) içeriğini projenizin kökündeki `.mcp.json` dosyasına ekleyin. Şablon anahtarı `RADARWARD_API_KEY` ortam değişkeninden okur; böylece anahtar reponuza girmez.

### Claude Desktop

**Yapılandırma dosyasıyla:** `claude_desktop_config.json` yerel (stdio) sunucular içindir. Şablon bu yüzden üçüncü taraf [`mcp-remote`](https://github.com/geelen/mcp-remote) köprüsünü kullanır ve Node.js gerektirir. [`examples/claude-desktop.json`](examples/claude-desktop.json) içeriğini dosyaya ekleyip Claude Desktop'ı yeniden başlatın. `Authorization:${RADARWARD_AUTH}` içinde iki noktadan sonra boşluk bırakmayın; Windows'ta `npx` argümanlarındaki boşluklar bozulabiliyor.

**Özel connector ile:** Claude'un connector ayarlarında özel connector ekleyip uç noktayı yazabilir, oturum açma yöntemi olarak "API key" ve "Authorization: Bearer" seçebilirsiniz. Bu yolda istekler bilgisayarınızdan değil, Anthropic'in sunucularından gider. Ekip hesaplarında connector'ı kullanan herkes aynı anahtarı kullanır; yazma anahtarı verirken bunu göz önünde tutun. Ayrıntılar: [Claude yardım merkezi](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp)

### Cursor

[`examples/cursor-mcp.json`](examples/cursor-mcp.json) içeriğini şu dosyalardan birine ekleyin:

- Bütün projeler: `~/.cursor/mcp.json`
- Tek proje: `.cursor/mcp.json`

Proje dosyasında anahtar yerine ortam değişkeni kullanın:

```json
"Authorization": "Bearer ${env:RADARWARD_API_KEY}"
```

### Codex

[`examples/codex-config.toml`](examples/codex-config.toml) içeriğini `~/.codex/config.toml` dosyasına ekleyin ve anahtarı `RADARWARD_API_KEY` ortam değişkenine koyun.

### İstemci kurmadan deneyin

```bash
curl https://radarward.com/api/mcp \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_sites","arguments":{}}}'
```

## 3. Asistanınıza sorun

- "Radarward'daki sitelerimin durumunu özetle."
- "example.com için en önemli açık bulguları listele ve ilkini nasıl düzelteceğimi anlat."
- "Son 30 günde kesinti yaşadık mı, nedeni neydi?"
- "Son taramadan bu yana robots.txt değişti mi?"
- "Eksik başlıkları düzelttim, yeni tarama başlat." *(yazma anahtarı)*
- "Her pazartesi 09.00'da bana rapor gönder." *(yazma anahtarı)*

## Araçlar

Önce `list_sites` ile `siteId` değerini alın; diğer kimlikler ilgili `list_` ya da `get_` aracından gelir. Son sütun örnek parametrelerdir; bunları istemciniz doldurur, siz doğal dille yazarsınız. **Paket**, aracın açıldığı en düşük pakettir.

### Okuma araçları

| Araç | Paket | Döndürdüğü | Örnek parametreler |
| --- | --- | --- | --- |
| `get_account` | Pro | Paketiniz, sınırları, bu ayki kullanım ve bu anahtarın yetkisi | `{}` |
| `list_sites` | Pro | Hesaptaki siteler: durum, sağlık skoru, son kontrol zamanı | `{}` |
| `get_site_status` | Pro | Erişim durumu, sağlık skoru, 30 günlük skor geçmişi, önem derecesine göre açık bulgular | `{"siteId":"SITE_ID"}` |
| `get_verification` | Pro | Sahiplik doğrulamasının durumu ve yönergeleri (DNS kaydı, meta etiketi, dosya) | `{"siteId":"SITE_ID"}` |
| `list_scans` | Pro | Son taramalar, süren tarama olup olmadığı ve skorun neden değiştiği | `{"siteId":"SITE_ID"}` |
| `get_action_plan` | Pro | En önemli açık sorunlar; öncelik sırası, skora etkisi ve hazır çözümüyle | `{"siteId":"SITE_ID","limit":5}` |
| `list_findings` | Pro | Önem sırasıyla bulgular, sayfa başına 100. `severity` ve `status` (`open`, `ignored`, `fixed`) ile süzülür | `{"siteId":"SITE_ID","severity":"critical","status":"open"}` |
| `get_finding` | Pro | Açıklama, çözüm, etkilenen adresler, kanıt ve varsa siteye özel rehber | `{"siteId":"SITE_ID","findingId":"FINDING_ID"}` |
| `list_changes` | Pro | Taramalar arasında sayfa etiketleri, robots.txt ve site haritasındaki değişiklikler | `{"siteId":"SITE_ID"}` |
| `get_uptime_history` | Pro | Son kontrol; 1, 7 ve 30 günlük erişilebilirlik; son kesintiler ve nedenleri | `{"siteId":"SITE_ID"}` |
| `get_performance` | Pro | Son hız ölçümü, Core Web Vitals değerleri ve geçmişi | `{"siteId":"SITE_ID"}` |
| `get_security` | Pro | SSL sertifikası, güvenlik başlıkları, e-posta DNS kayıtları, bilinen açıklar, dış kaynaklar | `{"siteId":"SITE_ID"}` |
| `get_ai_access` | Pro | Siteyi okuyabilen yapay zekâ botları, llms.txt durumu ve hazır llms.txt taslağı | `{"siteId":"SITE_ID"}` |
| `get_ai_report` | Pro \* | Önceden hazırlanmış yapay zekâ raporu. `kind`: `summary`, `refresh`, `visibility`, `plan` | `{"siteId":"SITE_ID","kind":"summary"}` |
| `get_ai_visibility` | Gelişmiş | İzlenen sorular, markanızın geçtiği yanıtlar, rakip sıralaması ve kaynaklar | `{"siteId":"SITE_ID"}` |
| `list_heartbeats` | Pro | İzlenen zamanlanmış görevler: durum, son ping, sıradaki beklenen ping | `{"siteId":"SITE_ID"}` |
| `list_competitors` | Pro | İzlenen rakip sayfaları ve görülen değişiklikler | `{"siteId":"SITE_ID"}` |
| `get_log_analysis` | Pro | Panelde yüklenen son sunucu kaydından arama botlarının ziyaretleri | `{"siteId":"SITE_ID"}` |
| `list_reports` | Pro | Hazırlanan raporlar, yeniden eskiye | `{"page":1}` |
| `get_report` | Pro | Bir raporun verisi ve paneldeki adresi | `{"reportId":"REPORT_ID"}` |
| `list_report_schedules` | Pro | Rapor zamanlamaları ve sıradaki gönderim | `{}` |
| `get_notification_settings` | Pro | E-posta ayarı, özet sıklığı, konular ve bağlı ekip kanalları | `{}` |
| `list_prospect_audits` | Gelişmiş | Müşteri adayları için alınan ön raporlar; `auditId` ile içeriği gelir | `{}` |

### Yazma araçları

**Okuma ve yazma** erişimli anahtar ister.

| Araç | Paket | Yaptığı | Örnek parametreler |
| --- | --- | --- | --- |
| `add_site` | Pro | Paketin site sınırı içinde site ekler, doğrulama yönergesini döndürür | `{"url":"https://example.com","name":"Example"}` |
| `delete_site` | Pro | Siteyi bütün geçmişiyle **kalıcı olarak** siler. `confirmDomain` alan adıyla aynı olmalıdır | `{"siteId":"SITE_ID","confirmDomain":"example.com"}` |
| `check_verification` | Pro | Sahiplik kontrolünü başlatır. `method`: `dns_txt`, `meta_tag`, `file` | `{"siteId":"SITE_ID","method":"dns_txt"}` |
| `start_scan` | Pro | Doğrulanmış sitede tam tarama başlatır | `{"siteId":"SITE_ID"}` |
| `set_finding_status` | Pro | Bulguyu yoksayar (`ignored`) ya da yeniden açar (`open`) | `{"siteId":"SITE_ID","findingId":"FINDING_ID","status":"ignored"}` |
| `set_content_check` | Pro | Erişim kontrolünde sayfada aranacak ve bulunmaması gereken metin. Boş metin kuralı kaldırır | `{"siteId":"SITE_ID","expectedText":"Add to cart","forbiddenText":""}` |
| `set_status_page` | Pro | Herkese açık durum sayfasını açar ya da kapatır | `{"siteId":"SITE_ID","enabled":true}` |
| `set_site_revenue` | Pro | Kesinti maliyeti tahmini için aylık ciro (TL). `null` siler | `{"siteId":"SITE_ID","monthlyRevenue":250000}` |
| `set_redirect_scope` | Pro | Taramanın izleyeceği yönlendirmeler: `host`, `subdomains`, `registrable_domain` | `{"siteId":"SITE_ID","redirectScope":"subdomains"}` |
| `save_heartbeat` | Pro | Zamanlanmış görev izlemesi ekler ya da düzenler, ping adresini döndürür. `periodMinutes` ya da `cron` verilir, ikisi birden değil | `{"siteId":"SITE_ID","name":"Nightly backup","cron":"0 3 * * *","graceMinutes":30}` |
| `delete_heartbeat` | Pro | Görev izlemesini siler; ping adresi çalışmaz olur | `{"siteId":"SITE_ID","heartbeatId":"HEARTBEAT_ID"}` |
| `edit_competitors` | Pro | Rakip sayfası ekler (`url`) ya da çıkarır (`competitorId`) | `{"siteId":"SITE_ID","action":"add","url":"https://competitor.example/pricing"}` |
| `request_report` | Pro | Son 7 ya da 30 gün için rapor hazırlatır | `{"siteId":"SITE_ID","days":30}` |
| `save_report_schedule` | Pro | Rapor zamanlar. `period`: `daily`, `weekly`, `monthly`, `custom`; 1 pazartesidir | `{"siteId":"SITE_ID","period":"weekly","weekdays":[1],"hour":9,"minute":0}` |
| `change_report_schedule` | Pro | Zamanlamayı duraklatır, sürdürür ya da siler (`pause`, `resume`, `delete`) | `{"scheduleId":"SCHEDULE_ID","change":"pause"}` |
| `update_email_notifications` | Pro | E-posta uyarıları, özet (`off`, `daily`, `weekly`), konular ve alıcılar. Alıcılar ekip üyesi olmalıdır; verilmeyen alan değişmez | `{"digest":"weekly","topics":["critical","outage"]}` |
| `set_channel_topics` | Pro | Bağlı webhook ya da Telegram kanalına gidecek konular: `critical`, `outage`, `score`, `jobs`, `tags`, `competitors` | `{"channelId":"CHANNEL_ID","topics":["critical","outage"]}` |
| `set_channel_enabled` | Pro | Bağlı ekip kanalını açar ya da kapatır | `{"channelId":"CHANNEL_ID","enabled":false}` |
| `send_test_notification` | Pro | E-postaya ya da verilen kanala test bildirimi gönderir | `{"channelId":"CHANNEL_ID"}` |
| `create_ai_report` | Pro \* | Yapay zekâ raporu yazar; aylık yazı hakkından düşer. `kind` değerleri `get_ai_report` ile aynıdır | `{"siteId":"SITE_ID","kind":"refresh"}` |
| `create_ai_guide` | Pro | Bir bulgu için siteye özel çözüm rehberi yazar; aylık yazı hakkından düşer | `{"siteId":"SITE_ID","findingId":"FINDING_ID"}` |
| `edit_ai_questions` | Gelişmiş | İzlenen görünürlük sorusu ekler (`question`) ya da çıkarır (`questionId`) | `{"siteId":"SITE_ID","action":"add","question":"Which handmade vase shops are good?"}` |
| `edit_ai_rivals` | Gelişmiş | Yapay zekâ yanıtlarında karşılaştırılacak rakibi ekler (`domain`, `name`) ya da çıkarır (`rivalId`) | `{"siteId":"SITE_ID","action":"add","domain":"competitor.example"}` |
| `run_ai_visibility` | Gelişmiş | İzlenen soruları şimdi sorar; aylık yazı hakkından düşer | `{"siteId":"SITE_ID"}` |
| `set_ai_visibility_auto` | Gelişmiş | Haftalık otomatik ölçümü açar ya da kapatır | `{"siteId":"SITE_ID","enabled":true}` |
| `request_prospect_audit` | Gelişmiş | Müşteri adayının ana sayfasından ön rapor hazırlatır | `{"domain":"example.com"}` |
| `delete_prospect_audit` | Pro | Ön raporu siler | `{"auditId":"AUDIT_ID"}` |

\* `summary` ve `refresh` Pro'da vardır. `visibility` ve `plan` Gelişmiş paketi ya da ilgili eklentiyi ister.

"Çözüldü" işaretleme aracı yoktur, panelde de yoktur: sorunu düzelttikten sonra `start_scan` çalıştırın. Tarama sorunu artık görmezse bulgu kendiliğinden kapanır.

## Paketler ve sınırlar

MCP'de panelle aynı paket sınırları geçerlidir. Kendi sınırlarınızı ve kullanımınızı `get_account` verir.

| | Temel | Pro | Gelişmiş | Enterprise |
| --- | --- | --- | --- | --- |
| **MCP** | Yok | Okuma ve yazma | Okuma ve yazma | Okuma ve yazma |
| **Araçlar** | Yok | Pro yazan bütün araçlar | Hepsi | Hepsi |
| Site | 1 | 5 | 15 | Özel |
| Taramada okunan sayfa | 500 | 5.000 | 25.000 | Özel |
| Zamanlanmış tam tarama | Haftalık | Günlük | Günlük | Günlük |
| Erişim kontrolü | 5 dakikada bir | Her dakika | Her dakika | Her dakika |
| Site başına zamanlanmış görev | Yok | 3 | 10 | Özel |
| Site başına yapay zekâ görünürlük sorusu | Yok | Eklentiyle 5 | 10 | Özel |
| Site başına yapay zekâ rakip karşılaştırması | Yok | Eklentiyle 3 | 5 | Özel |
| Geçmiş | 30 gün | 1 yıl | 2 yıl | Özel |

Gelişmiş araçlarının bir kısmı Pro'da eklentiyle de açılır: yapay zekâ görünürlüğü derin analizi, yapay zekâ içerik planı ya da teklif denetimi için ajans paketi. 7 günlük ücretsiz deneme Temel paketin sınırlarıyla çalışır; MCP'yi içermez.

**Hız sınırları**

- Anahtar başına dakikada 60 istek, REST API'siyle ortak
- Anahtar başına dakikada 30 yazma çağrısı; toplu istekteki her çağrı ayrı sayılır
- Bir toplu istekte en çok 10 çağrı
- Elle tarama: site başına saatte 1, günde 5
- Rapor, yapay zekâ yazısı, test bildirimi ve sahiplik kontrolü sınırları panelle ortaktır

Bir işlemi paket ya da sınır engellerse araç nedenini Türkçe açıklar. Örneğin Pro pakette:

> Bu özellik Gelişmiş paketinde ve üstünde ya da “Yapay zekâ görünürlüğü derin analizi” eklentisiyle var.

Güncel bilgiler: [paketler](https://radarward.com/fiyatlandirma)

## MCP üzerinden yapılamayanlar

Bu işlemler için araç yoktur; yalnızca panelden yapılır:

- Ödeme ve fatura işlemleri
- Paket ya da eklenti satın alma, yükseltme ve iptal
- Hesap silme
- Şifre ya da e-posta adresi değiştirme
- API anahtarı oluşturma ve iptal etme
- Ekip üyelerini ve rolleri yönetme
- WordPress düzeltmelerini uygulama; bunlar panelde onayınızı ister
- Yeni webhook ya da Telegram kanalı bağlama, kanal sırlarını görme

## Güvenlik

- **Okuma anahtarıyla başlayın.** Yazma anahtarını yalnızca asistanınız değişiklik yapacaksa oluşturun.
- **Anahtarı repoya veya tarayıcıda çalışan koda koymayın.** Paylaşılan dosyalarda ortam değişkeni kullanın.
- **Anahtar başkasının eline geçerse** [Entegrasyonlar](https://radarward.com/panel/entegrasyonlar) sayfasından iptal edin; hemen çalışmaz olur.
- **Anahtar hesaptaki bütün siteleri okur.** Yalnızca hepsini görebilecek kişilerle paylaşın.
- **İstemcinizde araç onayını açık tutun,** en azından yazma araçları için. Bir şey silebilen araçlar `destructiveHint` ile işaretlidir; `delete_site` ayrıca alan adını ister.
- **Sonuçları veri sayın.** Sayfa başlıkları, adresler ve kanıtlar taranan sitelerden gelir. Sunucu, asistana bunların içindeki yönergeleri uygulamamasını söyler; yine de beklemediğiniz işlemleri inceleyin.
- **Değişiklikler hesabın denetim kaydına yazılır;** rol ya da paket nedeniyle reddedilen yazmalar da kaydedilir. Kaydı panelde görmek Enterprise paketini ya da denetim kaydı eklentisini ister.

Güvenlik sorunu bulursanız herkese açık issue yerine [info@radarward.com](mailto:info@radarward.com) adresine yazın.

## Sorun giderme

| Yanıt | Neden | Çözüm |
| --- | --- | --- |
| `401 unauthorized` | Anahtar yok, hatalı veya iptal edilmiş | Başlığın `Bearer ` ile başladığını ve yer tutucunun kalmadığını denetleyin |
| `403 feature_locked` | Paketiniz MCP'yi içermiyor | [Paketleri](https://radarward.com/fiyatlandirma) inceleyin |
| `403 subscription_inactive` | Abonelik etkin değil | Paneldeki aboneliğinizi denetleyin |
| `405 method_not_allowed` | Uç nokta yalnızca POST kabul eder | Streamable HTTP taşımasını kullanın |
| `429 rate_limited` | Hız sınırı aşıldı | `Retry-After` başlığındaki saniye kadar bekleyin |
| Araç: "Bu anahtar yalnızca okur" | Anahtar salt okunur | **Okuma ve yazma** erişimli anahtar oluşturun |
| Araç: "Anahtarı oluşturan kişi artık ekipte değil" | Kişi ekipten çıkmış ya da hesabı kapalı | Etkin bir hesapla yeni anahtar oluşturun |
| Araç: "Kayıt bulunamadı" | Kimlik yanlış ya da başka hesabın | Kimliği listeleme aracından yeniden alın |

Claude Code "`url` but no `type`" uyarısı verirse yapılandırmaya `"type": "http"` ekleyin.

## Destek ve lisans

Sorularınız için: [info@radarward.com](mailto:info@radarward.com). Issue açarken API anahtarı paylaşmayın.

İlgili: [radarward.com](https://radarward.com) · [API belgesi](https://radarward.com/api-belgesi) · [Entegrasyonlar](https://radarward.com/entegrasyonlar) · [radarward-skills](https://github.com/Radarwardbot/radarward-skills) · [radarward-examples](https://github.com/Radarwardbot/radarward-examples)

[MIT](LICENSE). Lisans bu repodaki belge ve şablonları kapsar; Radarward hizmeti [kullanım koşullarına](https://radarward.com/yasal/kullanim-kosullari) tabidir.
