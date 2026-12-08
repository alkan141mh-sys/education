# Öğrenme zemini (Education)

Yapay zekâ destekli, açık kaynak bir öğrenme zemini. Bugünkü çekirdek: `personal-educator` skill'i (v2, 24 Kasım 2026 pilotu) ve kuralları zorlayan araçlar (`skill/scripts/edu_tools.py`). Uzun vadeli hedef ve aşamalar: `docs/vizyon-notu.md`.

Bu proje **öğrenme yöntemini** geliştirmek içindir; konu öğretimi (devre, moleküler haberleşme…) başka projelerde yapılır.

## Çalışma kuralları
- **Önce tasarım.** Kod yazmadan önce düz metin, derinlemesine bir tasarım yazılır ve Muhammet onaylar. Yolda tasarlamak ölçek ve verim sorunu çıkarıyor.
- **Kural değişiklikleri kanıta dayanır.** Kanıt ya bir oturum gözlemidir ya da Muhammet'in tarihli bir tasarımcı geri bildirimidir. Her yeni ya da değişen kural için kaynağı yazılır: oturum gözlemiyse hangi oturumda, hangi yanlış anlamadan çıktığı; geri bildirimse tarihi ve hangi belgede kayıtlı olduğu (28 Kasım kararı).
- **Skill değişikliklerine Muhammet karar verir.** `skill/SKILL.md` için önce değişikliği gerekçesiyle öner, onay gelmeden uygulama.
- Kodu Claude yazar; Muhammet fikir, tasarım, veri ve testten sorumludur. Açıklamaları sade Türkçe yaz; kod ve kod yorumları İngilizce kalır.
- `skill/scripts/tests.json` elle etiketlendi. Bir testi geçirmek için beklenen sonucu değiştirme; beklenti yanlışsa bunu söyle ve sor.

## Dosyalar
| Dosya | Ne |
|---|---|
| `skill/scripts/edu_tools.py` | Deterministik yardımcılar: `calc`, `names`, `gate`, `transition`, `svglint`, `maplint`, `metrics`, `due`/`review`, `planmap`, `hdl` (Verilog kâhini: `synth`, `sim`), `selftest` |
| `names.json` | İsim kaydı (devre konusunun etiketleri ve anlamları) |
| `map-region1.json` | Müfredat haritası, Bölge 1 (besleme yolu) |
| `planmap-region1.json` | Bölge 1'in plan haritası tanımı (`planmap` için) |
| `skill/scripts/tests.json` | Elle etiketlenmiş test seti (`selftest`); `map_from` vakaları yanındaki `map-region1.json` kopyasını okur |
| `skill/scripts/fonts/` | Inter (panonun yazı tipi; `svglint` yazı genişliğini bununla ölçer, OFL lisansı) |
| `skill/` | personal-educator skill paketi: `SKILL.md` + `scripts/`. claude.ai'ye bu klasörün zip'i yüklenir (5 Aralık) |
| `docs/vizyon-notu.md` | Vizyon notu (Word dosyasının metne çevrilmiş hâli; asıl dosya klasörün kökünde) |
| `docs/eklenti-taramasi.md` | Claude ve ChatGPT eklenti/skill taraması (27 Kasım): aday kurallar, kayıt şeması önerisi, lisans notları |

## Komutlar
```
python skill/scripts/edu_tools.py selftest      # edu_tools.py veya names.json her değiştiğinde çalıştır; 53/53 ve "font": "Inter" beklenir (Yosys yoksa 51/51, `skipped`: v9, v10)
python skill/scripts/edu_tools.py calc "div(2.495, 10e3, 15e3)"
python skill/scripts/edu_tools.py maplint map-region1.json --model <öğrenci-modeli>.json
python skill/scripts/edu_tools.py hdl synth sayac.v --top cnt          # çıkarılan donanım: FF bitleri, latch, mux
python skill/scripts/edu_tools.py hdl sim sayac.v --top cnt --show rst,q --set en=1 --set-at 1:rst=1 --out-svg w.svg --num V2.4
```
`hdl` Yosys ister (`pip install yowasp-yosys`; pip sürümünde `sim` komutu yok, araç `sat -seq` kullanır). Verilen girişler dışındaki girişler 0'da tutulur; sıfırlanmayan yazmaçlar `x` başlar. Tasarım: `claude/verilog-tasarim.md` (8 Aralık).
Windows'ta Türkçe karakterler ve Ω için `PYTHONUTF8=1` gerekir; `.claude/settings.json` bunu ayarlıyor. Bağımlılık: `pip install -r requirements.txt` (Pillow; Verilog için isteğe bağlı `yowasp-yosys`).

## Bilinmesi gerekenler
- `skill/SKILL.md` claude.ai'ye bağlı: proje belgelerini `project_read`/`project_write` ile, öğrenci modelini ve panoyu artifact veritabanından (`db_get`, `db_write`) okuyor. Claude Code'da bunların karşılığı henüz tasarlanmadı. Bu yüzden skill şimdilik `.claude/skills/` altında değil, yalnızca kaynak olarak duruyor.
- Belgelerde geçen `claude/...` yolları claude.ai'deki "education" projesinin belgeleridir (öğrenme tasarımı, yanlış anlama kaydı, aşama belgeleri). Bu klasörde değiller.
- Öğrenci modeli, oturum kayıtları ve yanlış anlama kayıtları gerçek öğrenci verisidir. Gizlilik kararı verilene kadar git'e girmezler (`.gitignore`).
- Git deposu 24 Kasım 2026'da başlatıldı (`main` dalı). Uzak depo: `origin` → github.com/alkan141mh-sys/education (herkese açık, MIT lisansı). Commit'ler GitHub'ın noreply e-postasıyla atılır. `.claude/settings.json` depoda; kişisel ayarlar `.claude/settings.local.json` dosyasına gider ve git'e girmez.
- **Skill paketi (5 Aralık):** `edu_tools.py` skill'in içinde gider, çünkü diğer projeler bu projeye ulaşamıyor. Betik `names.json`'u önce çalışma klasöründen okur; komutları repo kökünden çalıştır. Betik veya SKILL.md değişince `skill/` klasörünü zip'leyip claude.ai'de Ayarlar > Yetenekler > Skills'ten yeniden yükle; inceleme kartı yalnızca SKILL.md'yi kaydeder.
