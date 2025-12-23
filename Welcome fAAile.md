---


---

<h3 id="fotoğraf--profil-doğrulama-güven-hissi">Fotoğraf &amp; Profil Doğrulama (Güven Hissi)</h3>
<p>Amaç: <strong>Botları ve sahte hesapları kapıda elemek</strong></p>
<p><strong>Temel Doğrulama</strong></p>
<ul>
<li>Telefon numarası doğrulaması</li>
<li>Aynı numarayla maksimum 1 (opsiyonel 2) hesap</li>
<li>E-posta tek başına yeterli değildir → <strong>mail + telefon zorunlu</strong></li>
<li>SMS provider üzerinden <strong>geçici numaraların engellenmesi</strong></li>
</ul>
<p><strong>Orta Seviye Güvenlik</strong></p>
<ul>
<li>Selfie doğrulaması</li>
<li>Kullanıcıdan basit aksiyonlar istenir:
<ul>
<li>Göz kırpma</li>
<li>Başını sağa/sola çevirme</li>
</ul>
</li>
<li>Başarılı olanlara <strong>doğrulanmış rozet</strong> verilir</li>
</ul>
<p><strong>İleri Seviye Güvenlik</strong></p>
<ul>
<li>
<p>AI yüz eşleşmesi</p>
</li>
<li>
<p>Aynı yüzle açılan çoklu hesaplar tespit edilir</p>
</li>
<li>
<p><strong>Tinder</strong> → Telefon doğrulama + AI yüz eşleşmesiyle çoklu hesap tespiti</p>
</li>
<li>
<p><strong>Badoo</strong> → Aynı yüzle açılan hesapları otomatik engeller</p>
</li>
<li>
<p><strong>TanTan</strong> → Aynı fotoğraf/yüz tekrar kullanımını kısıtlar</p>
</li>
</ul>
<p><strong>Beklenen etki:</strong> Sahte hesap ve bot girişlerinde ciddi düşüş, rapor yükünün azalması.</p>
<h2 id="davranışsal-güvenlik-sessiz-ama-güçlü">Davranışsal Güvenlik (Sessiz ama Güçlü)</h2>
<p>Kullanıcı hiçbir şey fark etmez; sistem arka planda çalışır.</p>
<h3 id="takip-edilen-davranış-sinyalleri">Takip Edilen Davranış Sinyalleri</h3>
<ul>
<li>Dakikadaki like sayısı</li>
<li>Aynı mesajın kaç kişiye gönderildiği</li>
<li>Profil açıldıktan sonraki ilk 10 dakikalık davranış</li>
<li>Gece saatlerinde aşırı aktiflik</li>
</ul>
<h3 id="karşı-taraf-sinyalleri">Karşı Taraf Sinyalleri</h3>
<p>Bir kullanıcı:</p>
<ul>
<li>Sürekli <strong>engelleniyorsa</strong></li>
<li>Sürekli <strong>cevap alamıyorsa</strong></li>
<li>Sürekli <strong>raporlanıyorsa</strong></li>
</ul>
<p>→ otomatik olarak risk puanı artar</p>
<blockquote>
<p><strong>Topluluk seni istemiyorsa, algoritma da istemez.</strong></p>
</blockquote>
<p><strong>Beklenen etki</strong> : Gerçek kullanıcı deneyimi bozulmadan bot/spam davranışları arkada tespit edilip azaltılır; rapor/inceleme yükünde azalma; topluluk kalitesi artar.</p>
<hr>
<h3 id="basit-ama-etkili-kurallar">Basit ama Etkili Kurallar</h3>
<ul>
<li>1 dakikada 30 like → <strong>yavaşlat</strong></li>
<li>Kopyala-yapıştır mesaj → <strong>shadow limit</strong></li>
<li>24 saatte hiç cevap almayan spam → <strong>görünürlüğü düşür</strong></li>
</ul>
<p>📌 <strong>Önemli:</strong><br>
Banlamak yerine <strong>yavaşlatmak (shadowban)</strong> daha etkilidir.</p>
<p>Kullanıcı şunu der:<br>
✅ “Bugün pek match gelmedi”<br>
❌ “Hesabım kısıtlandı”</p>
<p><strong>Yavaşlatma nasıl çalışır?</strong></p>
<ul>
<li>Like atar ama:
<ul>
<li>5–30 dk sonra gösterilir</li>
<li>ya da hiç gösterilmez</li>
</ul>
</li>
<li>Spam atan sonuç alamaz ama bunun farkına varmaz</li>
</ul>
<p><strong>Görünürlük düşürme kriterleri</strong></p>
<ul>
<li>Aşırı aktif kullanıcı</li>
<li>Yeni hesap</li>
<li>Premium olmayan kullanıcıların önüne düşme</li>
</ul>
<p>📉 Match ihtimali %70–90 azalır</p>
<ul>
<li><strong>Tinder</strong> → Like hızına göre görünürlük düşürür</li>
<li><strong>Bumble</strong> → Kopya mesaj algılayıp limiti azaltır</li>
<li><strong>Hinge</strong> → İlk saat davranışlarını kalite skoru yapar</li>
</ul>
<p><strong>Beklenen etki</strong> : Hızlı spam yapanların etkisi düşer; organik kullanıcılar daha az etkilenir; platform daha temiz bir iletişim ortamı kazanır.</p>
<hr>
<h2 id="raporlama--müdahale-son-hat">Raporlama &amp; Müdahale (Son Hat)</h2>
<h3 id="rapor-seçenekleri">Rapor Seçenekleri</h3>
<ul>
<li>Sahte profil</li>
<li>Taciz</li>
<li>Spam / dolandırıcılık</li>
<li>Uygunsuz fotoğraf</li>
</ul>
<h3 id="müdahale-seviyeleri">Müdahale Seviyeleri</h3>
<ol>
<li>Uyarı</li>
<li>Geçici kısıtlama</li>
<li>Shadowban (yavaşlatma)</li>
<li>Kalıcı ban (cihaz + IP)</li>
</ol>
<p>Raporlama sonrası <strong>bildirim verilmelidir</strong> → kullanıcı kendini güvende hisseder.</p>
<ul>
<li><strong>Bumble</strong> → Sık raporlanan profili otomatik geri plana atar</li>
<li><strong>OkCupid</strong> → Engellenen hesapları sessizce kısıtlar</li>
<li><strong>Hinge</strong> → Topluluk geri bildirimiyle görünürlük azaltır</li>
<li><strong>Tinder</strong> → Like’lar geç gösterilir / hiç düşmez</li>
<li><strong>Badoo</strong> → Spam davranışta match oranı düşer</li>
</ul>
<p><strong>Beklenen etki</strong> : Hızlı cevap/şeffaflık → kullanıcı güveninde artış; tekrarlı kötü aktörlerin platformdan uzaklaştırılması; moderasyon yükünün azaltılması (otomasyonla).</p>
<hr>
<h1 id="monetizasyon">Monetizasyon</h1>
<h3 id="ücretsiz-kullanıcıyı-mutlu-etmeden-para-yok">Ücretsiz Kullanıcıyı Mutlu Etmeden Para Yok</h3>
<p>Temel prensip:</p>
<blockquote>
<p><strong>Kullanıcı eşleşmeden para ödemez.</strong></p>
</blockquote>
<h3 id="ücretsiz-kullanıcı-şunları-yapabilmeli">Ücretsiz Kullanıcı Şunları Yapabilmeli</h3>
<ul>
<li>Profil oluşturma</li>
<li>Swipe</li>
<li>Match</li>
<li>Mesajlaşma (sınırlı ama yeterli)</li>
</ul>
<p>Eğer ücretsiz kullanıcı “işe yaramıyor” derse → <strong>uygulama biter.</strong></p>
<ul>
<li><strong>Tinder</strong> → Match + mesaj ücretsiz</li>
<li><strong>Bumble</strong> → İlk mesaj hakkı ücretsiz</li>
<li><strong>Hinge</strong> → Sohbet tamamen ücretsiz</li>
</ul>
<p><strong>Beklenen etki :</strong> Ücretsiz deneyim sağlamazsanız döngü kırılır; doğru yapılandırılmış premium paketler ise dönüşümü artırır.</p>
<hr>
<h3 id="premium-ne-satar-i̇nsanlar-neye-para-verir">Premium Ne Satar? (İnsanlar Neye Para Verir)</h3>
<p>Dating app’te para verilen 3 ana şey vardır:</p>
<h3 id="️⃣-görünürlük">1️⃣ Görünürlük</h3>
<ul>
<li>Boost (30 dk / 1 saat)</li>
<li>Profil öne çıkarma</li>
</ul>
<h3 id="️⃣-zaman">2️⃣ Zaman</h3>
<ul>
<li>Kim seni beğendi</li>
<li>Geri swipe (rewind)</li>
<li>Ek filtreler</li>
</ul>
<h3 id="️⃣-kontrol">3️⃣ Kontrol</h3>
<ul>
<li>
<p>Konum değiştirme</p>
</li>
<li>
<p>Yaş / ilgi alanı detay filtreleri</p>
</li>
<li>
<p>Online olanları görme</p>
</li>
<li>
<p><strong>Tinder</strong> → Boost, Gold (likes you), Passport</p>
</li>
<li>
<p><strong>Bumble</strong> → Spotlight, Premium filtreler</p>
</li>
<li>
<p><strong>Hinge</strong> → Preferred üyelik, sınırsız beğeni</p>
</li>
</ul>
<p><strong>Beklenen etki :</strong> Kullanıcılar görünürlük, hız ve kontrol için ödeme yapar; doğru paketlerle gelir artar ama adil hissettirilmeli.</p>
<hr>
<h3 id="psikolojik-tetikleyiciler">Psikolojik Tetikleyiciler</h3>
<ul>
<li>“<strong>5 kişi seni beğendi</strong>” (kim oldukları gizli)</li>
<li>“Profilin şu an öne çıkarıldı”</li>
<li>“X kişiden %300 daha görünürsün”</li>
</ul>
<p>⚠️ <strong>Ödeme yapmazsan match alamazsın hissi asla verilmemeli.</strong></p>
<p>Premium:</p>
<ul>
<li>
<p>İlk girişte değil</p>
</li>
<li>
<p>İlk match sonrası</p>
</li>
<li>
<p>Mesajlaşma başladıktan sonra</p>
</li>
<li>
<p>Uzun süredir match alamayan kullanıcıya sunulmalı.</p>
</li>
<li>
<p><strong>Tinder</strong> → “X kişi seni beğendi” (bulanık)</p>
</li>
<li>
<p><strong>Bumble</strong> → “Profilin öne çıktı” bildirimi</p>
</li>
<li>
<p><strong>Hinge</strong> → “Bugün daha çok görüntülendin”</p>
</li>
</ul>
<h3 id="psikoloji--davranış">Psikoloji &amp; Davranış</h3>
<p>Güvenlik ve monetizasyon çalışsa bile, psikoloji doğru kurulmazsa kullanıcı <strong>bağlanmaz</strong>.</p>
<h3 id="temel-i̇nsan-duyguları">Temel İnsan Duyguları</h3>
<p>Kullanıcı:</p>
<ul>
<li>Beğenilmek ister</li>
<li>Görünür olmak ister</li>
<li>Umut hissetmek ister</li>
</ul>
<p>Kaçar çünkü:</p>
<ul>
<li>Görünmez hisseder</li>
<li>Sürekli reddedilir</li>
<li>“Kimse yok” algısı oluşur</li>
</ul>
<p>Algoritma bu dengeyi kurmak zorundadır.</p>
<ul>
<li><strong>Tinder</strong> → Görünürlük dalgalandırması + umut sinyalleri</li>
<li><strong>Bumble</strong> → Kontrollü etkileşim, kadın odaklı güven hissi</li>
<li><strong>Hinge</strong> → “Meaningful match” algısıyla reddedilme hissini azaltır</li>
</ul>
<p><strong>Beklenen etki</strong> : Doğru tasarlanırsa kullanıcıyı uygulamada tutar; yanlış (manipülatif) olursa güven kaybı ve regülasyon riski.</p>
<hr>
<h3 id="sessiz-geri-bildirim">Sessiz Geri Bildirim</h3>
<p>Kullanıcıya doğrudan söylemezsin, <strong>hissettirirsin</strong>:</p>
<ul>
<li>“Fotoğrafın net değil”</li>
<li>“Bio çok uzun”</li>
<li>“İlk mesaj çok kısa”</li>
</ul>
<p>Popup değil.<br>
Haftalık küçük ipuçları.</p>
<p>👉 “Uygulama beni geliştirmeye çalışıyor” hissi.</p>
<ul>
<li><strong>Hinge</strong> → Foto/bio için sessiz öneriler</li>
<li><strong>Bumble</strong> → Profil tamamlanma ve ipucu mesajları</li>
<li><strong>OkCupid</strong> → Profil soruları üzerinden dolaylı geri bildirim</li>
</ul>
<p><strong>Beklenen etki</strong> : Kullanıcı kendini geliştiriyormuş gibi hisseder; profil kalitesi artar → match/messaging kalitesi artar.</p>
<hr>
<h3 id="i̇lk-48-saat-balayı-etkisi">İlk 48 Saat (Balayı Etkisi)</h3>
<p>Yeni kullanıcı:</p>
<ul>
<li>Heyecanlıdır</li>
<li>Sabırsızdır</li>
<li>Hemen sonuç ister</li>
</ul>
<p>Ne yapıyoruz?</p>
<ul>
<li>İlk gün profili üst sıralara çıkar</li>
<li>Benzer profillerle eşleştir</li>
<li>1–2 hızlı match ver</li>
</ul>
<p>İlk gün <strong>hiçbir şey olmazsa</strong> → kullanıcı geri gelmez.</p>
<ul>
<li><strong>Tinder</strong> → Yeni hesabı üst sıralara taşır</li>
<li><strong>Bumble</strong> → Benzer profillerle hızlı eşleşme</li>
<li><strong>Hinge</strong> → İlk gün öneri yoğunluğu artar</li>
</ul>
<p><strong>Beklenen etki :</strong>  Yeni kullanıcıların erken terk oranı azalır; ilk gün etkileşimi yüksek olur → uzun dönem retention artar.</p>
<h3 id="görünmezlik-hissini-engelleme">Görünmezlik Hissini Engelleme</h3>
<h3 id="tehlike">Tehlike</h3>
<ul>
<li>3 gün</li>
<li>50 swipe</li>
<li>0 match</li>
</ul>
<h3 id="çözüm">Çözüm</h3>
<ul>
<li>
<p>Mini sinyaller:</p>
<ul>
<li>“Profilin görüntülendi”</li>
<li>“X kişi seni beğendi”</li>
</ul>
</li>
<li>
<p>Algoritmik destek:</p>
<ul>
<li>Düşük match alanları benzerleriyle eşleştir<br>
Gerçekçi ama umut verici.</li>
</ul>
</li>
<li>
<p><strong>Tinder</strong> → Görüntülenme sinyalleri</p>
</li>
<li>
<p><strong>Bumble</strong> → Mini ilgi bildirimleri</p>
</li>
<li>
<p><strong>Hinge</strong> → Profil iyileştirme önerileri</p>
</li>
</ul>
<p><strong>Beklenen etki</strong> : “Görünmezim” hissi azalır; umutsuz kullanıcıların uygulamaya geri dönme olasılığı artar.</p>
<h3 id="bağımlılık-değil-alışkanlık">Bağımlılık Değil, Alışkanlık</h3>
<p>❌ Sürekli bildirim = rahatsızlık<br>
✅ Anlamlı bildirim</p>
<p><strong>Bildirim gönder:</strong></p>
<ul>
<li>
<p>Match olduğunda</p>
</li>
<li>
<p>Mesaj geldiğinde</p>
</li>
<li>
<p>Boost aktifken</p>
</li>
<li>
<p>Etkinlik olduğunda</p>
</li>
<li>
<p><strong>Bumble</strong> → Sadece anlamlı olaylarda</p>
</li>
<li>
<p><strong>Tinder</strong> → Boost aktifken bildirim</p>
</li>
<li>
<p><strong>Hinge</strong> → Mesaj + match odaklı</p>
</li>
</ul>
<hr>
<h3 id="kötü-döngüyü-kırma">Kötü Döngüyü Kırma</h3>
<p><strong>Kötü döngü:</strong></p>
<ul>
<li>Match alamaz</li>
<li>Daha az girer</li>
<li>Daha az görünür olur</li>
</ul>
<p><strong>Çözüm:</strong></p>
<ul>
<li>Haftada 1 algoritmik destek</li>
<li>Profil önerileri:
<ul>
<li>Fotoğraf değiştir</li>
<li>Bio kısalt</li>
</ul>
</li>
</ul>
<p>Kullanıcı şunu hissetmeli:</p>
<blockquote>
<p>“Uygulama bana yardım ediyor.”</p>
</blockquote>
<ul>
<li><strong>Hinge</strong> → Foto/bio tavsiyesi verir</li>
<li><strong>Bumble</strong> → Profil ipuçları sunar</li>
<li><strong>Tinder</strong> → Algoritmik destek (sessiz)</li>
</ul>
<p><strong>Beklenen etki</strong> : Haftalık destek ve profil tavsiyeleri churn’ı azaltır; düşük performanslı kullanıcıların da olumlu deneyim yaşaması sağlanır.</p>
<h1 id="kapanan-dating-uygulamaları-başarısızlık-nedenleri-ve-kullanıcı-etkileri">Kapanan Dating Uygulamaları: Başarısızlık Nedenleri ve Kullanıcı Etkileri</h1>

<table>
<thead>
<tr>
<th>Uygulama</th>
<th>Toplam İndirme (≈)</th>
<th>Aktif Yıllar</th>
<th><strong>Başlıca Nedenler (Özet)</strong></th>
<th><strong>Kullanıcıya Etkisi</strong></th>
<th>Sonuç</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>419 Dating</strong></td>
<td>50M iddia</td>
<td>2019–2023</td>
<td>Kimlik/foto doğrulama yok, büyük veri sızıntısı</td>
<td>Güven tamamen yıkıldı</td>
<td>Store’dan kaldırıldı</td>
</tr>
<tr>
<td><strong>IRL</strong></td>
<td>~20M</td>
<td>2021–2023</td>
<td>Bot/sahte hesap oranı çok yüksek (%90+)</td>
<td>Gerçek kullanıcı kaçtı</td>
<td>Kapatıldı</td>
</tr>
<tr>
<td><strong>Twoo</strong></td>
<td>181M (kayıt)</td>
<td>2011–2022</td>
<td>Spam davet sistemi, zayıf doğrulama</td>
<td>Rahatsız edici deneyim</td>
<td>POF’a entegre</td>
</tr>
<tr>
<td><strong>TanTan</strong></td>
<td>~60M</td>
<td>2014–günümüz</td>
<td>İçerik moderasyonu &amp; regülasyon sorunları</td>
<td>Güvensiz içerik algısı</td>
<td>Kısmi erişim</td>
</tr>
<tr>
<td><strong>Thursday</strong></td>
<td>~2M</td>
<td>2021–2025</td>
<td>Haftada 1 gün kullanım, düşük tekrar</td>
<td>Alışkanlık oluşmadı</td>
<td>App kapandı</td>
</tr>
<tr>
<td><strong>Mi Media Manzana</strong></td>
<td>~2.5M</td>
<td>2019–2022</td>
<td>Başarısız freemium/premium pivotu</td>
<td>Ücretli dönüşüm olmadı</td>
<td>Fon tükendi</td>
</tr>
<tr>
<td><strong>Tea</strong></td>
<td>~6.1M</td>
<td>2022–2025</td>
<td>Moderasyon zayıf, veri güvenliği açığı</td>
<td>Mahremiyet korkusu</td>
<td>App Store’dan kaldırıldı</td>
</tr>
<tr>
<td><strong>Fruitz</strong></td>
<td>~1M+</td>
<td>2017–2025</td>
<td>Niş gamification, doğrulama eksik</td>
<td>Ölçeklenemedi</td>
<td>Bumble kapattı</td>
</tr>
<tr>
<td><strong>Cuddlr / Spoonr</strong></td>
<td>~200K</td>
<td>2014–2017</td>
<td>Konsept suistimali, zayıf güvenlik</td>
<td>Yanlış kullanım arttı</td>
<td>Kapatıldı</td>
</tr>
<tr>
<td><strong>Cuddli</strong></td>
<td>~100K</td>
<td>2018–2020</td>
<td>Dar hedef kitle, gelir modeli yok</td>
<td>Büyüme durdu</td>
<td>Kapatıldı</td>
</tr>
<tr>
<td><strong>Hater</strong></td>
<td>~1M</td>
<td>2017–2018</td>
<td>Monetizasyon yok, negatif tema</td>
<td>İlgi kısa sürdü</td>
<td>İnaktif</td>
</tr>
<tr>
<td><strong>Blendr</strong></td>
<td>–</td>
<td>2011–2022</td>
<td>Kadın güvenliği &amp; amaç belirsizliği</td>
<td>Kadın kullanıcı kaybı</td>
<td>Kapatıldı</td>
</tr>
<tr>
<td><strong>Raw</strong></td>
<td>&gt;500K</td>
<td>2023–günümüz</td>
<td>Erken aşama veri güvenliği ihlali</td>
<td>Güven zedelendi</td>
<td>Düşük büyüme</td>
</tr>
<tr>
<td><strong>Sparked (Meta)</strong></td>
<td>–</td>
<td>2021–2022</td>
<td>Test ürünü, alışkanlık yaratamadı</td>
<td>Tekrar kullanım yok</td>
<td>Kapatıldı</td>
</tr>
</tbody>
</table>
