# Devir notları: Gitar kat haritası

Yeni oturum bu dosyayı okuyup kaldığı yerden devam etsin.

## Durum özeti

- **Ne:** Gitar öğrenen kullanıcı için tek sayfalık çalışma sitesi. Kullanıcı, hocasının gösterdiği “kat haritalarını” (majör gam derece haritaları, 6./5./4. tel köklü) ve akorları kendisi işaretleyip saklıyor.
- **Kod:** Tek dosya, `index.html` (HTML + CSS + JS, kütüphane yok, build yok). `README.md` özellik listesi.
- **Repo / dal:** `enesseval/guitar`, dal `claude/adoring-cray-oopom1`. Repodaki tek dal bu ve varsayılan dal olarak ayarlı. Repo public.
- **Önizleme (Claude artifact):** https://claude.ai/artifact/BsWPF6kNnvxdyFV22cTw8L
  - slug `5808aeee-7567-4526-98ca-9f281e0f3061`, son yayınlanan sürüm `1797197472-bbe2`, okuma: owner.
  - Güncellemek için: `publish_files` ile `index.html` gönder, slug ve base_version ver.
- **Ortam:** Bu repo için kişisel bir bulut ortamı açıldı: `guitar`. Yeni oturumu bu ortamda başlat. İçinde kayıtlı token yok.

## Vercel'de yayında

- **Adres:** https://guitar-one-sooty.vercel.app
- Vercel projesi `guitar` (`prj_jPMyY7ZvBK0nDHNvtfXXJq0sGLPh`), takım “Enes' projects” (`team_WHviu8QPSnbrky9Hg3x5em7G`). Framework yok, build yok.
- **Git bağlı değil.** Vercel, `enesseval/guitar`'ı bağlamayı reddetti (“GitHub hesabına Login Connection ekle”). Git kaynaklı deploy da `git_info_fail` ile düştü.
- Bu yüzden şimdilik **push otomatik yayına girmez.** Güncellemek için Vercel MCP `create_deployment` ile `index.html`'i dosya olarak gönder: `project: "guitar"`, `target: "production"`, `files: [{file:"index.html", encoding:"utf-8", data:…}]`. Sonra `list_deployment_files` ile dönen `uid`'i yereldeki `sha1sum index.html` ile karşılaştır.
- Kullanıcı Vercel'de GitHub'ı bağlarsa (Account Settings → Authentication → GitHub) `create_git_project` ile repo bağlanabilir. Ondan sonra varsayılan dala her push otomatik yayına girer.

## Kullanıcının kararları (bunlara uy)

Kullanıcı Türkçe ve samimi konuşuyor (“hacı”). Cevaplar Türkçe olsun.

1. **Sayfa hiçbir şeyi kendisi hesaplayıp doldurmaz.** Örnek veri yok, otomatik harita yok, akor adı otomatik bulunmaz, ton seçimi yok. Her şeyi kullanıcı girer.
2. **Kafa (headstock) sağda.** Perdeler sola doğru artar; hocanın görüntüsü böyle.
3. **6. tel en üstte, 1. tel en altta.** Çevirme düğmesi kaldırıldı. Sesler de buna göre: en üst sıra kalın Mi (E2).
4. **Ses özelliği kalsın.** Sapa ya da diyagrama dokununca Web Audio ile o notanın sesi çalar.
5. **Haritalar kullanıcının açtığı sekmeler.** “+ Yeni harita” ile ekler, adını kendisi koyar, silebilir (silince “Geri al” çıkar). Sabit 6/5/4 sekmeleri kaldırıldı.
6. **Tekrar dokunmak silmez.** İşaretli bir noktaya tekrar dokunmak sadece sesi çalar. Silme yalnızca Silgi seçiliyken olur; bu kural sapta da akor diyagramında da geçerli.
7. **1–7 numaralarının her birinin kendi rengi var:** 1 sarı `#ffd23f`, 2 turuncu `#ff8c42`, 3 kırmızı `#ff5c5c`, 4 mor `#b28dff`, 5 turkuaz `#2fd1c5`, 6 fıstık yeşili `#b8e04a`, 7 kum `#e0b07a`.
8. **Roma rakamları (I ii iii IV V vi vii°) ayrı bir blokta** (akor kartı bölümünde “Akor dereceleri”). Kendi renkleri var: majör pembe `#ff5fd2`, minör mavi `#5fb4ff`, dim yeşil `#3fdc7a`. 1–7 renkleriyle karıştırılmamalı ve sapın hemen altında olmamalı. Sadece gösterge; tıklanınca bir şey olmaz.
9. **Akor kartı:** 3/4/5 perde genişlik, başlangıç perdesi seçilir. Noktalar boş ya da 1–7 numaralı olabilir. Kafanın yanına dokununca açık (o) ya da susturulmuş (×) olur. Akor adını ve notu kullanıcı yazar. **Barre:** Barre seçiliyken önce bir uçtaki tele, sonra aynı perdede diğer uca dokunulur; Silgi barreyi de siler.
10. **Tasarım:** Koyu gül ağacı/espresso zemin, sarı başlık bandı, Baloo 2 ve Nunito fontları. Kullanıcı tasarımı beğendi; korunmalı.

## Teknik notlar

- **localStorage anahtarları:**
  - `kat.prefs`: `{active}`
  - `kat.maps2`: `[{id, name, marks:{"<tel>-<perde>": 0..6}}]`
  - `kat.cards`: `[{id, start, width, frets[6], labels[6], barres[{fr,a,b}], name, note}]`
  - `kat.draft2`: editördeki taslak
- **Dizi sırası:** `frets`, `labels` ve barre `a`/`b` indeksleri 0 = 6. tel … 5 = 1. tel. `frets` değerleri: `null` susturulmuş, `0` açık tel, `n` perde numarası. `labels` değerleri: `null` boş nokta, `0..6` → 1–7.
- **Eski veri dönüştürme (kaldırma):**
  - Eski `kat.maps` (`{6:{},5:{},4:{}}`) içindeki dolu haritalar `kat.maps2` sekmelerine çevrilir.
  - `kat.prefs.top === 1` (eski çevrilmiş görünüm) ise haritalar, kartlar ve taslak ters çevrilir.
  - Eski örnek kartlar (`ex:true`) silinir.
- **Test:** Playwright hazır kurulu (`require('playwright')`). Masaüstü (1100–1200 px) ve `devices['iPhone 13']` ile ekran görüntüsü alıp bakıldı. Ekran görüntülerini repo klasörüne değil, scratchpad'e kaydet.

## Fikir listesi (kullanıcı henüz istemedi)

- Minör gam haritaları.
- Rastgele soru soran test modu.
- Haritaları ve kartları dışa/içe aktarma (cihazlar arası taşıma; şu an sadece tarayıcıda saklanıyor).
