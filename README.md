# Kaldırım teslimat robotu: simülasyon videoları

AID 466 (İnsan–Robot Etkileşimi) dönem projesinin Gazebo videoları, ekip içinde paylaşmak için.
Ekip: Murat Han Seven, Merve Baykan, Meriç Olcay.

Teslimat robotu kaldırımda, parkta, meydanda ve bir büfe önünde yayaların arasından geçiyor. Robot ROS 2 ile
sürülüyor. Yürüyen insanlar eşyaların ve birbirlerinin etrafından dolaşıyor ama robota yol vermiyor; robota yer
açmak robotun işi. Robot onların nereye gittiğini bilmiyor, hareketlerinden olasılıksal olarak tahmin ediyor ve
gerekirse durup bekliyor. İki robot da (geleneksel A* ve human-aware A*) bekleyebiliyor; aralarındaki tek fark
human-aware robotun insanların etrafına koyduğu sosyal maliyet.

## Klasörler

- `anket-videolari/`: ankette katılımcıların izlediği videolar. Her video sahnedeki bir kişinin gözünden tek,
  kesintisiz bir çekim (meydanda büfedeki güvenlik kamerası). Kişi başını robota çevirerek onu baştan sona izler.
  Sağ altta aynı anın genel görünümü var; izlenen kişi orada "Siz / You" diye işaretli.
- `genel-gorunum/`: aynı koşuların sabit, eğik genel görünümü.
- `demo/`: sunumdaki 2 dakikalık demo videosu.
- `kusbakisi.png`: her sahnede iki robotun ve yürüyenlerin yolu, yukarıdan.
- `eski-surumler/v1/`: ilk sürüm (yürüyenler robota yol veriyordu, anket videoları genel görünümdü). Artık
  kullanılmıyor; karşılaştırma için duruyor.

## Hangi video ne?

Ankette iki robot var: beklemeli geleneksel A* ve beklemeli human-aware A*. Katılımcılara hangisinin hangisi
olduğu söylenmez. Bu tablo sadece ekip içindir.

| Video | Sahne | Kimin gözünden | Robot | YouTube (liste dışı) |
|---|---|---|---|---|
| clip_00_example | Örnek (alışma) | Bankta oturan kişi | Geleneksel A* + bekleme | [link](https://youtu.be/AY-TlNrInGY) |
| clip_08 | Dar kaldırım | Telefonla konuşan kişi | Geleneksel A* + bekleme | [link](https://youtu.be/mVqH7THjOEs) |
| clip_07 | Dar kaldırım | Telefonla konuşan kişi | Human-aware A* + bekleme | [link](https://youtu.be/OLP7LDL5ZMg) |
| clip_05 | Park yolu | Bankta oturan kişi | Geleneksel A* + bekleme | [link](https://youtu.be/ONynWwQ6B2s) |
| clip_03 | Park yolu | Bankta oturan kişi | Human-aware A* + bekleme | [link](https://youtu.be/TvT1KmEkiE8) |
| clip_04 | Meydan | Büfedeki güvenlik kamerası | Geleneksel A* + bekleme | [link](https://youtu.be/dGveNnynv9Y) |
| clip_02 | Meydan | Büfedeki güvenlik kamerası | Human-aware A* + bekleme | [link](https://youtu.be/3EAFZow4cWg) |
| clip_06 | Büfe kuyruğu | Sıradaki kişi | Geleneksel A* + bekleme | [link](https://youtu.be/upkalFRehPw) |
| clip_01 | Büfe kuyruğu | Sıradaki kişi | Human-aware A* + bekleme | [link](https://youtu.be/RZBkJ-idmAc) |

## Ölçümler (her koşul 5 kez koşuldu, medyan)

Robot gövdesinin bir insana en yakın mesafesi ve 1,2 m'lik kişisel alanda geçen süre:

| Sahne | Geleneksel + bekleme | Human-aware + bekleme |
|---|---|---|
| Dar kaldırım | 0,27 m / 6,0 s | 1,49 m / 0 s |
| Park yolu | 0,27 m / 7,0 s | 1,41 m / 0 s |
| Meydan | 0,35 m / 7,7 s | 0,79 m / 3,4 s |
| Büfe kuyruğu | 0,29 m / 3,0 s | 0,45 m / 1,6 s |

40 koşunun hiçbirinde insan–insan, insan–eşya veya insan–robot teması yok.
