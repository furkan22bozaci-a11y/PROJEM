# PitchScope — Football Analytics

Türkçe futbol oyuncusu sezon istatistikleri paneli. Oyuncu arama, takım ve sezon filtreleri, gol ve asist liderleri, sıralanabilir tablo.

## Veri
`oyuncu_sezon_istatistikleri.csv` dosyasını bu deponun kök dizinine yükleyin. Site aynı dizindeki CSV'yi otomatik yükler. Dosya yoksa 5 örnek kayıt gösterilir. Site üzerinden CSV seçmek de mümkündür; bu işlem yalnızca tarayıcıda gerçekleşir.

Beklenen sütunlar: player_id, Oyuncu, Sezon, Takım, Maç, Gol, Asist, Sarı kart, Kırmızı kart, Dakika.

## Yayınlama
Settings → Pages → Build and deployment → Source: GitHub Actions seçin. Ardından Actions → Deploy PitchScope → Run workflow. Yayın adresi: https://furkan22bozaci-a11y.github.io/PROJEM/

## Kapsam
Bu panel oyuncu sezon verilerini gösterir; lig puan durumları ve 1958'den başlayan tarihsel veriler bu CSV'de bulunmaz. Maç toplamı oyuncu maçlarının toplamıdır, benzersiz karşılaşma sayısı değildir. Veri dosyasını yayımlamadan önce lisansını kontrol edin.
