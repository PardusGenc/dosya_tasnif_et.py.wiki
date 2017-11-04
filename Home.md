Dizin ve bütün alt dizinlerindeki resim dosyalarınızı mesala: "2017_02" (2017 Yılının şubat ayında çekilmiş olanlar) şeklinde tasnif eder.
Eğer -t parametresini verirseniz dosyaları taşır.

**Kullanımı**: dosya_tasnif_et.py -k <kaynak_dizin> -h <hedef_dizin> -f <dosya_nevi> -t (dosyaları taşı)

**Misalen** : dosya_tasnif_et.py -k "/home/hasan/resimler/bitasnif" -h "/home/hasan/resimler/tasnif" -f "*.jpg" -t

Bu örnekteki kullanım ile; "/home/hasan/resimler/bitasnif" dizin ve alt dizinlerindeki bütün jpg uzantılı dosyaları tarihine göre tasnif ederek "/home/hasan/resimler/tasnif" dizininin altına taşır. Taşımak istemezseniz -t parametresini kullanmayın.