# 🌿 Lunchtime: Cozy Create and Cooking (v2.7.2) — Türkçe Yama

**Minecraft 1.20.1 (Forge)** için hazırlanan **Lunchtime: Cozy Create and Cooking** mod paketinin açık kaynaklı Türkçe çeviri paketidir.

> **Not:** Bu depodaki çeviriler **yapay zeka desteğiyle** hazırlanmıştır. Hatalı, devrik veya eksik bir ifade görürseniz Issue veya Pull Request açarak katkıda bulunabilirsiniz.

---

## ✨ Neler Çevrildi? *(70+ Mod)*

- **Görevler, Rehberler ve Meslekler:** `Ember's Questing` (`K` görev kitabı + arayüzü), `Lunchtime Jobs` (`J` meslekler + ödül açıklamaları), `Miso's Guide`, `Field Guide`, `Patchouli`
- **Yemek, Tarım ve İçecek:** `Lunchtime's Little Cookbook`, `Farmer's Delight`, `Delightful`, `Croptopia`, `Farm & Charm`, `Bakery`, `Brewery`, `Vinery`, `Meadow`, `Brewin' And Chewin'`, `HerbalBrews`, `Beachparty`, `Pizza Delight`, `Youkai's Feasts`, `Kaleidoscope` serisi (`Cookery`, `Grilling`, `Chinese Food`, `Tavern`, `Dim Wine`, `End`, `Nether`, `World Liquor`), `Spice of Life: Carrot Edition`
- **Create, Depolama & Ekonomi:** `Create`, `Create Central Kitchen`, `Create Enchantment Industry`, `Create Confectionery`, `Create Lazy Tick`, `Create Schematic Checker`, `Create Gunsmithing`, `Create Numismatics`, `Steam_Rails`, `Create Railways Navigator`, `Pantographs & Wires`, `Tom's Simple Storage`
- **Macera, Ekipman & Canlılar:** `Relics`, `Artifacts`, `Curios`, `Simply Swords`, `Too Many Bows`, `NTGL`, `Starcatcher` & `Starcatcher Delight`, `Icy's Better Horses`, `Butchery`, `Easy Mob Farm`, `End Remastered`, `Naturalist`, `Species`, `Faunify`, `Critters & Companions`, `More Villagers`, `Exposure`, `Pooltable`, `Plushie Buddies`
- **Yapı, Biyom & Atmosfer:** `Quark`, `Regions Unexplored`, `BetterEnd`, `BetterNether`, `Yung's Cave Biomes`, `Spelunkery` & `Spelunkery Plus`, `Supplementaries`, `Dusty Decorations`, `Cozy Home`, `Building But Better`, `Deck the Fir`, `Gentle Seasons`, `Atmospherics`, `Alex's Caves`, `Weavers Paradise`
- **Arayüz, Harita & Büyüler:** `Item Descriptions`, `Jade`, `Tips`, `JEI`, `JEED`, `JER`, `Advanced Loot Info`, `ClientSort`, `Effortless Building`, `Immersive Overlays`, `Ember's Atlas`, `Ember's Teams and Claims` ve **12 moddaki 220 büyü adı/açıklaması** (`Enchantment Descriptions` dahil)
- **Ayarlar & Görsel Efektler:** `Entity Texture Features`, `Entity Model Features`, `Fzzy Config`, `Particular`, `OK Zoomer`, `ModernFix`, `Punchy Moves`

---

## 📦 Kurulum (Oyuncular ve Tek Oyunculu)

1. **[Releases](https://github.com/BenOnur/lunchtime-tr-yama/releases/tag/v1.0)** sayfasından **`Lunchtime-TR-Yama.zip`** dosyasını indirin:
   - Doğrudan indirme: [`Lunchtime-TR-Yama.zip`](https://github.com/BenOnur/lunchtime-tr-yama/releases/download/v1.0/Lunchtime-TR-Yama.zip)
2. CurseForge'da **Lunchtime Cozy Create and Cooking** paketine sağ tıklayıp **Open Folder (Klasörü Aç)** deyin.
3. İndirdiğiniz `Lunchtime-TR-Yama.zip` içindeki **`config`** ve **`resourcepacks`** klasörlerini doğrudan bu klasörün içine sürükleyip bırakın *(değiştirme sorarsa **Evet / Üzerine Yaz** deyin)*.
4. Oyuna girip **Ayarlar → Kaynak Paketleri** menüsünden **`Lunchtime-TR-Kaynak-Paketi.zip`** paketini sağdaki **Seçilenler** listesine geçirin ve **Tamam**'a tıklayın.
   - *(Oyun dili İngilizce ise **Ayarlar → Dil** kısmından **Türkçe** seçin.)*

---

## 🖥️ Sunucu Sahipleri İçin Not

Çok oyunculu sunucularda **`K` Görev Kitabı**, **`J` Meslek Ödülleri** ve **Miso rehber konuşmaları** sunucudan okunur:
- **Görev Kitabı:** `config/embersquesting/books/main/` klasörünü sunucunun aynı dizinine koyun.
- **Miso Rehberi:** `config/misos_guide/guidepacks/lunchtime/` (`triggers.json`, `pages.json`, `chat_messages.json`) dosyalarını sunucunun aynı dizinine koyun.
- **Meslek Ödülleri:** Release sayfasındaki **`lunchtimejobs_tr_datapack.zip`** dosyasını sunucunun `world/datapacks/` klasörüne atıp sunucuyu yeniden başlatın.
- Diğer tüm çeviriler `Lunchtime-TR-Kaynak-Paketi.zip` üzerinden istemci tarafında çalışır.

---

## 📂 Depo Yapısı (Açık Kaynak)

Tüm çeviri dosyaları düz metin `.json` olarak doğrudan bu repoda incelenebilir:
- `resourcepack/` — İstemci kaynak paketinin açık hâli (`assets/*/lang/tr_tr.json`)
- `config/` — `Ember's Questing` ve `Miso's Guide` çeviri JSON'ları
- `datapack/lunchtimejobs_tr/` — Sunucu taraflı meslek ödülleri datapack'i
