# cinematic-3d-video

[![CI](https://github.com/cumalibilgic/cinematic-3d-video/actions/workflows/ci.yml/badge.svg)](https://github.com/cumalibilgic/cinematic-3d-video/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/cumalibilgic/cinematic-3d-video)](https://github.com/cumalibilgic/cinematic-3d-video/releases)
[![License: MIT](https://img.shields.io/github/license/cumalibilgic/cinematic-3d-video)](LICENSE)

**Bir cümle yaz, 3D videonu al.** Claude'un kodla 3D sahne yazmasını, sahneyi kare kare render etmesini ve sana MP4
vermesini sağlayan bir [Claude skill'i](https://docs.claude.com).

[English](README.md) · [Kurulum](#kurulum) · [Ne isteyebilirsin](#ne-isteyebilirsin) · [Kılavuz](docs/guide.tr.md) · [Değişiklikler](CHANGELOG.md)

![PULSE: bir API izleme aracı için 12 saniyelik lansman filmi](examples/pulse/preview.gif)

<sub>[`examples/pulse`](examples/pulse): beş çekimlik, 12 saniyelik lansman filmi. Yapan: [@250541024](https://github.com/250541024).</sub>

## Örnekler

<table>
  <tr>
    <td align="center"><a href="examples/title-reveal"><img src="examples/title-reveal/preview.gif" width="190" alt="Logo ve başlık açılışı"></a><br><sub>Başlık açılışı</sub></td>
    <td align="center"><a href="examples/product-turntable"><img src="examples/product-turntable/preview.gif" width="190" alt="Dönen ürün tanıtımı"></a><br><sub>Ürün tanıtımı</sub></td>
    <td align="center"><a href="examples/fly-through"><img src="examples/fly-through/preview.gif" width="190" alt="Kamera turu"></a><br><sub>Kamera turu</sub></td>
    <td align="center" rowspan="2"><a href="examples/vertical-social"><img src="examples/vertical-social/preview.gif" width="155" alt="Dikey sosyal medya reklamı"></a><br><sub>Dikey reklam</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="examples/kinetic-type"><img src="examples/kinetic-type/preview.gif" width="190" alt="Kinetik tipografi"></a><br><sub>Kinetik tipografi</sub></td>
    <td align="center"><a href="examples/3d-title"><img src="examples/3d-title/preview.gif" width="190" alt="Küplerden 3D başlık"></a><br><sub>3D başlık</sub></td>
    <td align="center"><a href="examples/data-bars"><img src="examples/data-bars/preview.gif" width="190" alt="Veri animasyonu"></a><br><sub>Veri animasyonu</sub></td>
  </tr>
</table>

Bir de müziğine göre hareket eden [`audio-reactive`](examples/audio-reactive) sahnesi var.

## Kurulum

Claude Code'un içinde şunu çalıştır:

```
/plugin install cinematic-3d-video --marketplace cumalibilgic/cinematic-3d-video
```

Bilgisayarında şu araçlar da olmalı:

| Araç | Windows | macOS |
|---|---|---|
| Node.js 22+ | `winget install OpenJS.NodeJS.LTS` | `brew install node` |
| ffmpeg | `winget install Gyan.FFmpeg` | `brew install ffmpeg` |
| Chrome ya da Edge | Edge zaten kurulu | `brew install --cask google-chrome` |
| Blender 4.x ya da 5.x (isteğe bağlı, fotogerçekçi işler için) | `winget install BlenderFoundation.Blender` | [blender.org](https://www.blender.org/download/) |

Kurulumdan sonra yeni bir terminal aç. Ekran kartı şart değil ama render'ı çok hızlandırır.

<details>
<summary><b>Plugin'i güncelleme ve eski Claude Code sürümleri</b></summary>

Güncellemek için şunları çalıştır, sonra Claude Code'u yeniden başlat:

```bash
claude plugin marketplace update cinematic-3d-video
claude plugin update cinematic-3d-video@cinematic-3d-video
```

Claude Code sürümün 2.1.275'ten eskiyse önce marketplace'i ekle:

```
/plugin marketplace add cumalibilgic/cinematic-3d-video
/plugin install cinematic-3d-video@cinematic-3d-video
```

</details>

<details>
<summary><b>Claude.ai ya da masaüstü uygulaması</b></summary>

Son sürümdeki [`cinematic-3d-video.zip`](https://github.com/cumalibilgic/cinematic-3d-video/releases/latest/download/cinematic-3d-video.zip)
dosyasını indir ve *Ayarlar, Yetenekler (Skills)* bölümünden yükle. Skill'in Node, ffmpeg ve Chrome çalıştırabilen bir
oturuma ihtiyacı var; en rahatı Claude Code ya da kod çalıştırabilen bir masaüstü oturumu.

Zip'i kendin hazırlamak istersen `cinematic-3d-video` klasörünü ziple. Zip'in içinde, `SKILL.md` dosyasını barındıran bu
klasör olmalı.

</details>

<details>
<summary><b>Skill klasörü olarak: skill'i düzenlemek ya da bir sürümde kalmak için</b></summary>

Bunu plugin'in yerine kullan, ikisini birden kurma: Claude skill'i iki kez görür.

```bash
# macOS / Linux
git clone https://github.com/cumalibilgic/cinematic-3d-video ~/.claude/skills/cinematic-3d-video
# Windows (PowerShell)
git clone https://github.com/cumalibilgic/cinematic-3d-video "$env:USERPROFILE\.claude\skills\cinematic-3d-video"
```

Güncellemek için o klasörde `git pull` çalıştır. Plugin ve `git clone`, `main` dalını izler; biten işler
[sürümler](https://github.com/cumalibilgic/cinematic-3d-video/releases) arasında oraya eklenir. Son sürümde kalmak için
klasörde şunu çalıştır, yeni sürüme geçerken `git fetch` sonrasında tekrarla:

```bash
git checkout "$(git describe --tags --abbrev=0 origin/main)"
```

</details>

<details>
<summary><b>Antigravity (App, CLI, IDE)</b></summary>

`SKILL.md` açık Agent Skills biçimini kullanır. Antigravity onu global skill klasöründe ya da proje içindeki
`.agents/skills/cinematic-3d-video` klasöründe bulur:

```bash
# macOS / Linux
git clone https://github.com/cumalibilgic/cinematic-3d-video ~/.gemini/config/skills/cinematic-3d-video
# Windows (PowerShell)
git clone https://github.com/cumalibilgic/cinematic-3d-video "$env:USERPROFILE\.gemini\config\skills\cinematic-3d-video"
```

</details>

## Ne isteyebilirsin

Videoyu anlatman yeter, komutları Claude çalıştırır. Başlamak için birkaç istek:

- *"'AURORA' için 10 saniyelik, parlayan halkalı, yavaş kamera dönüşlü sinematik 3D intro yap, dikey 1080x1920."*
- *"Yansıtıcı bir zeminde, parlak siyah kablosuz kulaklık kutusunun 6 saniyelik dönen ürün tanıtımı, yumuşak stüdyo ışığı."*
- *"Havada süzülen küplerden oluşan neon bir şehirde 15 saniyelik kamera turu, 4k, hareket bulanıklığıyla."*
- *"YouTube videolarımın üstüne koyabileceğim, 'NOVA' için arka planı saydam bir logo animasyonu."*
- *"`muzik.mp3` ile birlikte atan soyut bir döngü, Instagram için kare format."*

Claude tam render'dan önce örnek karelere bakar. Böylece uzun render'ı beklemeden görünümü yönlendirebilirsin ("ışık
daha sıcak olsun", "kamera daha yavaş").

## Nasıl çalışıyor

```
sahne.html (Three.js)  -->  headless Chrome, kare kare  -->  ffmpeg  -->  video.mp4
```

Render aracı gerçek zamanlı kayıt yapmaz, zamanı kare kare kendisi ilerletir. Ağır bir sahne daha uzun sürer ama videoda
takılma olmaz. npm bağımlılığı yoktur. Fotogerçekçi işler için Blender yolu da var.

## Bu skill ile yapılanlar

<table>
  <tr>
    <td width="400"><img src="https://github.com/user-attachments/assets/0bfd4584-9e16-4e26-b852-092b5c7579d4" width="380" alt="RepoDNA tanıtım videosu"></td>
    <td><b><a href="https://github.com/Cihanak1/RepoDNA">RepoDNA</a> tanıtım videosu</b>, <a href="https://github.com/Cihanak1">@Cihanak1</a><br>30 saniye, 16:9 ve 4:5 (<a href="https://github.com/cumalibilgic/cinematic-3d-video/issues/47">#47</a>)</td>
  </tr>
</table>

Sen de bir video yaptıysan linki ya da GIF'iyle [bir issue aç](https://github.com/cumalibilgic/cinematic-3d-video/issues/new),
buraya eklenebilir.

## Daha fazlası

- [Kılavuz](docs/guide.tr.md): elle render alma, sık kullanılan seçenekler, örnekler, repo içeriği, bilinen sınırlar
- [Sayfa sözleşmesi](references/contract.md) (İngilizce): Three.js olsun olmasın, kendi web sayfanı render etme
- [Sorun giderme](references/troubleshooting.md) (İngilizce): siyah kareler, yavaş render, QA uyarıları
- [Katkıda bulunma](CONTRIBUTING.md) (İngilizce): testler ve pull request'ler

[@250541024](https://github.com/250541024), [@EmreCansever](https://github.com/EmreCansever),
[@Ohualtex](https://github.com/Ohualtex) ve [@Cihanak1](https://github.com/Cihanak1): katkılarınız için teşekkürler.

MIT lisanslıdır, bkz. [LICENSE](LICENSE). Bu skill işine yaradıysa bir ⭐ başkalarının da onu bulmasına yardım eder.
