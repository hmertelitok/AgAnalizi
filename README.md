# Framework ve Kütüphane Kullanım Alışkanlıkları Ağ Analizi

Bu proje, yazılım geliştirici öğrencilerin framework ve kütüphane kullanım alışkanlıklarını ağ analizi yöntemiyle incelemek amacıyla hazırlanmıştır.

## Proje İçeriği

Projede öğrenciler düğüm olarak, öğrenciler arasındaki ortak framework/kütüphane kullanımları ise bağlantı olarak ele alınmıştır. Ortak teknoloji sayısı bağlantı ağırlığı olarak kullanılmıştır.

## Kullanılan Teknolojiler

- Python
- Pandas
- NetworkX
- Matplotlib
- Jupyter Notebook

## Dosyalar

- `FrameworkKutuphaneAgAnalizi.ipynb`: Ağ analizi kodları ve görselleştirmeler
- `DugumVeriSeti.xlsx`: Anonimleştirilmiş düğüm veri seti
- `BaglantilarVeriSeti.xlsx`: Anonimleştirilmiş bağlantılar veri seti

## Araştırma Soruları

1. En fazla farklı framework ve kütüphane kullanan öğrenci kimdir?
2. Framework ve kütüphanelerle haftalık olarak en fazla çalışan öğrenci kimdir?
3. Hangi iki öğrenci arasında en fazla ortak framework/kütüphane kullanımı vardır?
4. En fazla diğer öğrencilerle ortak teknoloji kullanan öğrenci kimdir?
5. Ortak teknoloji sayıları dikkate alındığında en güçlü bağlantılara sahip öğrenci kimdir?
6. En çok kullanılan framework/kütüphane hangisidir?

## Süre Değişkeni Hakkında

Düğüm veri setinde haftalık çalışma süreleri anketten aralık halinde alınmıştır. Bu nedenle analizde kullanılabilmesi için süre aralıkları sayısal temsil değerlerine dönüştürülmüştür. 

Anket cevabı 5 saatten az olanlar için süre değeri 3, 6 ile 15 saat arası olanlar için 10.5, 16 ile 30 saat arası olanlar için 23 ve 30 saatten fazla olanlar için ise 35 olarak belirlenmiştir.

`Sure_Aralik` sütunu katılımcıların ankette verdiği orijinal süre aralığını, `Sure` sütunu ise analizde kullanılan sayısal temsil değerini göstermektedir.

## Not

Veri setlerinde katılımcıların gerçek isimleri kaldırılmıştır. Katılımcılar anonim öğrenci kodlarıyla temsil edilmiştir.