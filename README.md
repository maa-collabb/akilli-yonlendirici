# Akıllı Yönlendirici

Claude Code için Türkçe yönlendirme becerisi. İsteğe uygun kurulu beceriyi seçmeye, ajanları gerektiğinde kullanmaya, bağlamı küçük tutmaya ve riskli işlemlerden önce onay almaya yönlendirir.

*A Turkish-language Claude Code skill that routes requests to the right installed skill, limits agent use, keeps context small and gates risky actions.*

## Kurulum

Depoyu indirin, depo klasöründe PowerShell açın:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force ".\skills\akilli-yonlendirici" "$HOME\.claude\skills\"
```

macOS ve Linux:

```bash
mkdir -p ~/.claude/skills && cp -R skills/akilli-yonlendirici ~/.claude/skills/
```

Yeni bir oturum açın.

## Kullanım

Uygun isteklerde Claude beceriyi kendisi seçebilir. Doğrudan çağırmak için:

```text
/akilli-yonlendirici Giriş sayfasındaki hatayı bul ve düzelt
```

## Sınırlar

- Beceri bir talimat dosyasıdır. Otomatik seçim modelin kararına bağlıdır, garanti edilmez.
- Güvenlik kuralları yönlendiricidir. Teknik engel için Claude Code izinlerini ve hook'ları kullanın.
- Yalnızca kurulu becerilere yönlendirir, yeni beceri kurmaz.
- Token tasarrufu ölçülmedi.

## Gizlilik ve geri bildirim

Bu depo betik, hook, ağ çağrısı veya kullanım takibi içermez. Beceri, sohbet içindeki düzeltmelerinize uyum sağlar ve bunları geliştiriciye göndermez.

Deneyiminizi paylaşmak isterseniz [geri bildirim formunu](https://github.com/maa-collabb/akilli-yonlendirici/issues/new?template=deneyim.yml) doldurun. Form herkese açıktır, kişisel veya gizli bilgi yazmayın.

## Lisans

[MIT](LICENSE)
