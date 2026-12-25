# Radarward MCP

[Radarward](https://radarward.com)'ın barındırılan MCP sunucusu için resmi rehber ve istemci şablonları. Claude, Cursor ve diğer MCP istemcileri, Radarwardbot'un izlediği sitelerin durumunu, bulgularını ve erişim geçmişini buradan okur.

*Official docs and client configuration templates for the hosted, read-only Radarward MCP server: website uptime, security, speed, and technical SEO data for AI assistants.*

| | |
| --- | --- |
| **Uç nokta** | `https://radarward.com/api/mcp` |
| **Taşıma** | Streamable HTTP (POST), oturumsuz |
| **Kimlik** | `Authorization: Bearer <YOUR_RADARWARD_API_KEY>` |
| **Erişim** | Salt okunur |
| **Paket** | Pro ve üzeri ([paketler](https://radarward.com/fiyatlandirma)) |
| **Sınır** | Anahtar başına dakikada 60 istek, okuma API'siyle ortak |

Sunucu Radarward tarafından barındırılır; kurmanız gereken bir sunucu yoktur. Bu repo yalnızca belge ve yapılandırma içerir. Kaynak belge: [radarward.com/api-belgesi](https://radarward.com/api-belgesi)

> Paketiniz yoksa anahtarsız ve ücretsiz [radarward-skills](https://github.com/Radarwardbot/radarward-skills) ile tek seferlik kontrol yapabilirsiniz.

## 1. API anahtarı oluşturun

1. Radarward paneline girin ve **Entegrasyonlar** sayfasını açın.
2. Bir API anahtarı oluşturun. MCP salt okunurdur, okuma anahtarı yeterlidir.
3. Anahtarı hemen güvenli bir yere kaydedin; yalnızca oluşturulduğu anda görünür.

Anahtar başkasının eline geçerse aynı sayfadan iptal edin. Anahtarı repoya veya tarayıcıda çalışan koda koymayın.

## 2. İstemcinizi bağlayın

Şablonlardaki `<YOUR_RADARWARD_API_KEY>` yerine kendi anahtarınızı yazın.

### Claude Code

Uzak HTTP sunucularını doğrudan destekler. Terminalde:

```bash
claude mcp add --transport http radarward https://radarward.com/api/mcp \
  --header "Authorization: Bearer <YOUR_RADARWARD_API_KEY>"
```

Bütün projelerinizde kullanmak için `--scope user` ekleyin. Bağlantıyı `claude mcp get radarward` ile denetleyin.

Dosyayla kurmak için [`examples/claude-code.json`](examples/claude-code.json) içeriğini projenizin kökündeki `.mcp.json` dosyasına ekleyin. `.mcp.json` genellikle repoya eklenir; bu durumda anahtarı dosyaya yazmayın, ortam değişkeni kullanın:

```json
"Authorization": "Bearer ${RADARWARD_API_KEY}"
```

### Cursor

Uzak HTTP sunucularını doğrudan destekler. [`examples/cursor-mcp.json`](examples/cursor-mcp.json) içeriğini şu dosyalardan birine ekleyin:

- Bütün projeler: `~/.cursor/mcp.json`
- Tek proje: `.cursor/mcp.json`

Proje dosyasında ortam değişkeni kullanın:

```json
"Authorization": "Bearer ${env:RADARWARD_API_KEY}"
```

### Claude Desktop

**Yapılandırma dosyasıyla:** `claude_desktop_config.json` yerel (stdio) sunucular içindir. Şablon bu yüzden [`mcp-remote`](https://github.com/geelen/mcp-remote) köprüsünü kullanır ve Node.js gerektirir. [`examples/claude-desktop.json`](examples/claude-desktop.json) içeriğini dosyaya ekleyip Claude Desktop'ı yeniden başlatın. `Authorization:${RADARWARD_AUTH}` içinde iki noktadan sonra boşluk bırakmayın; Windows'ta `npx` argümanlarındaki boşluklar bozulabiliyor.

**Özel connector ile:** Claude'un connector ayarlarında özel connector ekleyip uç noktayı yazabilir, oturum açma yöntemi olarak "API key" ve "Authorization: Bearer" seçebilirsiniz. Bu yolda istekler bilgisayarınızdan değil, Anthropic'in sunucularından gider. Ekip hesaplarında connector'ı kullanan herkes aynı anahtarı kullanır. Ayrıntılar: [Claude yardım merkezi](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp)

### Codex

`~/.codex/config.toml` dosyasına ekleyin ve anahtarı `RADARWARD_API_KEY` ortam değişkenine koyun:

```toml
[mcp_servers.radarward]
url = "https://radarward.com/api/mcp"
bearer_token_env_var = "RADARWARD_API_KEY"
```

### İstemci kurmadan deneyin

```bash
curl https://radarward.com/api/mcp \
  -H "Authorization: Bearer <YOUR_RADARWARD_API_KEY>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_sites","arguments":{}}}'
```

## 3. Asistanınıza sorun

- "Radarward'daki sitelerimin durumunu özetle."
- "ornek.com için en önemli açık bulguları listele ve ilkini nasıl düzelteceğimi anlat."
- "Son 30 günde kesinti yaşadık mı, nedeni neydi?"
- "Son taramadan bu yana robots.txt değişti mi?"

## Araçlar

[API belgesinde](https://radarward.com/api-belgesi) yayımlanan araçlar:

| Araç | Parametreler | Döndürdüğü |
| --- | --- | --- |
| `list_sites` | Yok | Hesaptaki siteler: durum, sağlık skoru, son kontrol zamanı |
| `get_site_status` | `siteId` | Erişim durumu, sağlık skoru, 30 günlük skor geçmişi, açık bulgu sayıları |
| `list_findings` | `siteId`, `severity?`, `page?` | Açık bulgular, en önemlisi üstte; sayfa başına 100 kayıt |
| `get_finding` | `siteId`, `findingId` | Bulgunun açıklaması, çözümü, etkilenen adresleri ve kanıtı |
| `list_changes` | `siteId` | Taramalar arasında değişen sayfa etiketleri, robots.txt ve site haritası |
| `get_uptime_history` | `siteId` | Son kontrol; 1, 7 ve 30 günlük erişilebilirlik; son kesintiler ve nedenleri |

`?` isteğe bağlı parametreyi gösterir. Araçlar site ekleyemez, tarama başlatamaz ve ayar değiştiremez.

## Sorun giderme

| Yanıt | Neden | Çözüm |
| --- | --- | --- |
| `401 unauthorized` | Anahtar yok, hatalı veya iptal edilmiş | Başlığın `Bearer ` ile başladığını ve yer tutucunun kalmadığını denetleyin |
| `403 feature_locked` | Paketiniz API'yi içermiyor | [Paketleri](https://radarward.com/fiyatlandirma) inceleyin |
| `403 subscription_inactive` | Abonelik etkin değil | Paneldeki aboneliğinizi denetleyin |
| `403 key_owner_inactive` | Anahtarı oluşturan kişi ekipte değil ya da hesabı kapalı | Etkin bir hesapla yeni anahtar oluşturun |
| `429 rate_limited` | Hız sınırı aşıldı | `Retry-After` başlığındaki saniye kadar bekleyin |

Claude Code "`url` but no `type`" uyarısı verirse yapılandırmaya `"type": "http"` ekleyin.

## Destek ve lisans

Sorularınız için: [info@radarward.com](mailto:info@radarward.com). Issue açarken API anahtarı paylaşmayın.

[MIT](LICENSE). Lisans bu repodaki belge ve şablonları kapsar; Radarward hizmeti [kullanım koşullarına](https://radarward.com/yasal/kullanim-kosullari) tabidir.
