# 3. Hafta Notları: Ubuntu, ROS, Docker ve Temel Terminal

## 1. Ubuntu ve Linux

### Linux ve Ubuntu Nedir? "LTS" Ne Demek?
* **Linux:** Bilgisayarın donanımı ile yazılımları arasında köprü kuran, açık kaynak kodlu ve ücretsiz bir işletim sistemi çekirdeğidir (kernel).
* **Ubuntu:** Linux çekirdeğini temel alan, kullanımı kolay, arayüzü anlaşılır ve topluluk desteği çok geniş olan popüler bir işletim sistemidir (Linux dağıtımı).
* **LTS (Long Term Support - Uzun Süreli Destek):** Ubuntu'nun 2 yılda bir çıkardığı ve kullanıcılara 5 yıl boyunca ücretsiz güvenlik güncellemesi ile hata düzeltmesi sunduğu en kararlı sürümlerdir. Geliştirme ortamlarında yarı yolda kalmamak için genelde LTS sürümleri tercih edilir.

### Ubuntu 20.04, 22.04 ve 24.04 Farkları ve Destek Süreleri
Bu üç sürümün tamamı LTS sürümüdür. Aralarındaki temel farklar; içerdikleri çekirdek (kernel) güncelliği, yeni donanımlarla uyumları ve destekledikleri ROS sürümleridir.

| Sürüm | Kod Adı | Çıkış Tarihi | Standart Destek Bitişi | Öne Çıkan Fark / Kullanım Alanı |
| :--- | :--- | :--- | :--- | :--- |
| **Ubuntu 20.04 LTS** | Focal Fossa | Nisan 2020 | Nisan 2025 | ROS 1 (Noetic) destekleyen son sürümdür. Standart desteği sona erdiği için yeni projelerde tercih edilmez. |
| **Ubuntu 22.04 LTS** | Jammy Jellyfish | Nisan 2022 | Nisan 2027 | ROS 2 Humble ile tam uyumludur. Topluluk desteği ve paket kararlılığı açısından şu an en güvenli seçenektir. |
| **Ubuntu 24.04 LTS** | Noble Numbat | Nisan 2024 | Nisan 2029 | En güncel donanım desteğine sahiptir ve ROS 2 Jazzy ile çalışır. |

### Robotik ve Otonom Araçlarda Neden Linux Kullanılıyor?
* **ROS Desteği:** Robotik yazılımlarının standart altyapısı olan ROS ve ROS 2 doğrudan Ubuntu/Linux üzerinde çalışacak şekilde geliştirilmiştir.
* **Açık Kaynak ve Özelleştirme:** İşletim sistemine en derin seviyede müdahale edilebilir; gereksiz arka plan uygulamaları kapatılarak sistem sadece aracın ihtiyaçlarına göre hafifletilebilir.
* **Gerçek Zamanlı (Real-Time) Performans:** Otonom araçlarda sensörlerden gelen verilerin milisaniyeler içinde işlenmesi gerekir. Linux, düşük gecikme süreleriyle kararlı bir çalışma ortamı sağlar.
* **Donanım ve Sürücü Uyumu:** Lidar, kamera, radar gibi sensörlerin ve otonom araç bilgisayarlarının (NVIDIA Jetson vb.) sürücüleri öncelikli olarak Linux için yayınlanır.
* **Terminal Hakimiyeti:** Araca uzaktan bağlanıp (SSH) kod çalıştırmak ve sistem süreçlerini yönetmek terminal üzerinden çok hızlıdır.
---

---

## 2. ROS (Robot Operating System)

### ROS Nedir ve Temel Kavramları Nelerdir?
ROS, adında işletim sistemi geçse de aslında Ubuntu gibi sistemlerin üzerine kurulan, robotun farklı donanım ve yazılım birimlerinin birbiriyle haberleşmesini sağlayan açık kaynaklı bir robotik yazılım çatısıdır (middleware).

* **Node (Düğüm):** Sistemde tek bir spesifik görevi yerine getiren çalıştırılabilir programlardır (Örn: Lidar verisi okuyan node, rota planlayan node).
* **Topic (Konu):** Node'ların sürekli veri akışı sağlamak için kullandığı iletişim kanallarıdır (Örn: `/arac_hizi` topic'i).
* **Publisher (Yayıncı):** Belirli bir topic üzerinden dışarıya veri gönderen node'dur (Örn: Sensör verisini yayınlayan birim).
* **Subscriber (Abone):** İlgilendiği topic'e bağlanarak oradan akan veriyi dinleyen ve kullanan node'dur (Örn: Sensör verisine göre karar veren kontrol birimi).
* **Package (Paket):** ROS projelerinde kodların, bağımlılıkların ve yapılandırma dosyalarının düzenli bir şekilde gruplandığı temel yazılım birimleridir.

### ROS 1 ve ROS 2 Arasındaki Temel Farklar
* **Merkezi Yapı:** ROS 1'de tüm iletişimi yöneten `roscore` adlı merkezi bir yapı vardır ve bu yapı çökerse tüm sistem durur. ROS 2 tamamen dağıtık (merkeziyetsiz) çalışır; node'lar birbirini otomatik bulur.
* **İletişim Altyapısı:** ROS 2, endüstri standardı olan **DDS (Data Distribution Service)** protokolünü kullanır. Bu sayede veri iletimi çok daha hızlı, güvenilir ve şifrelenebilirdir.
* **Gerçek Zamanlılık (Real-Time):** ROS 1 gerçek zamanlı sistemler için uygun değilken, ROS 2 otonom araçlar gibi milisaniyelik tepki gerektiren kritik sistemler için uygundur.
* **Platform Desteği:** ROS 1 temelde sadece Linux odaklıyken, ROS 2 Linux'un yanı sıra Windows ve macOS üzerinde de çalışabilir.

### ROS Sürümleri, Uyumlu Ubuntu Sürümleri ve Destek Süreleri

| ROS Sürümü | Nesil | Uyumlu Ubuntu Sürümü | Çıkış Tarihi | Destek Bitiş Tarihi (EOL) | Durum / Not |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Noetic** | ROS 1 | Ubuntu 20.04 (Focal) | Mayıs 2020 | Mayıs 2025 | Son ROS 1 sürümüdür, desteği sona ermiştir. |
| **Foxy** | ROS 2 (LTS) | Ubuntu 20.04 (Focal) | Haziran 2020 | Haziran 2023 | Desteği sona ermiştir. |
| **Galactic** | ROS 2 | Ubuntu 20.04 (Focal) | Mayıs 2021 | Kasım 2022 | Ara sürümdür, desteği sona ermiştir. |
| **Humble** | ROS 2 (LTS) | Ubuntu 22.04 (Jammy) | Mayıs 2022 | Mayıs 2027 | Aktif LTS sürümüdür. Endüstride ve eğitimde en yaygın kullanılandır. |
| **Iron** | ROS 2 | Ubuntu 22.04 (Jammy) | Mayıs 2023 | Kasım 2024 | Ara sürümdür, desteği sona ermiştir. |
| **Jazzy** | ROS 2 (LTS) | Ubuntu 24.04 (Noble) | Mayıs 2024 | Mayıs 2029 | Güncel LTS sürümüdür. |
| **Kilted** | ROS 2 | Ubuntu 24.04 (Noble) | Mayıs 2025 | Kasım 2026 | Ara sürümdür (18 ay destekli). |
| **Lyrical** | ROS 2 (LTS) | Ubuntu 26.04 (Resolute) | Mayıs 2026 | Mayıs 2031 | Yeni nesil LTS sürümüdür. |
---

## 3. Gazebo ve RViz

### Gazebo Nedir ve Ne İşe Yarar?
* **Gazebo**, robotların ve otonom araçların gerçek dünyaya çıkmadan önce sanal bir ortamda test edilmesini sağlayan **3 boyutlu fizik tabanlı bir simülasyon ortamıdır**.
* İçerisinde yerçekimi, sürtünme, ışık, gölge ve çarpışma gibi gerçek dünya fizik kuralları bulunur.
* Aracın üzerindeki kamera, lidar, radar ve IMU gibi sensörleri sanal olarak taklit ederek ROS sistemine sanki gerçek dünyadan geliyormuş gibi sensör verisi üretir.

### RViz Nedir? Gazebo'dan Farkı Nedir?
* **RViz (ROS Visualization)**, ROS üzerinde akan verileri 3 boyutlu olarak görselleştirmeye yarayan bir **hata ayıklama ve izleme arayüzüdür**.
* **Temel Fark:** Gazebo **dış dünyayı ve fiziği** simüle eder (veri üretir); RViz ise **aracın algısını ve kararlarını** görselleştirir (veri tüketir). RViz'de fizik kuralları veya çarpışma hesaplamaları yoktur; sadece lidar nokta bulutlarını, kamera görüntüsünü, aracın konumunu ve hesaplanan sürüş rotasını ekrana çizer.

### Otonom Araç Geliştirirken İkisi Birlikte Nasıl Kullanılır?
Geliştirme sürecinde iki araç birbirini tamamlayacak şekilde aynı anda çalıştırılır:
1. **Gazebo** tarafında sanal bir şehir/pist ortamı ve otonom araç modeli çalıştırılır. Gazebo'daki sanal sensörler çevre verilerini ROS topic'lerine yayınlar.
2. Yazılan otonom sürüş algoritmaları bu sensör verilerini işleyerek şerit takibi, engel tespiti ve rota planlaması yapar; ardından Gazebo'daki araca hız ve direksiyon komutları gönderir.
3. **RViz** ekranında ise aracın sensörlerden aldığı bu verileri nasıl yorumladığı, engelleri doğru yerde görüp görmediği ve oluşturduğu rotanın doğruluğu canlı olarak izlenip analiz edilir.

### ROS 2 ve Gazebo Sürüm Eşleşmeleri

| ROS 2 Sürümü | Önerilen Gazebo Sürümü | Notlar |
| :--- | :--- | :--- |
| **ROS 2 Humble** | **Gazebo Fortress** | Humble için resmi LTS simülatör eşleşmesidir. (Eski Gazebo Classic 11 ile de kullanılabilir.) |
| **ROS 2 Jazzy** | **Gazebo Harmonic** | Jazzy için resmi simülatör eşleşmesidir. Gazebo Classic desteği bu sürümde sona ermiştir. |

---

## 4. Docker

### Docker Nedir ve Neden Kullanılır?
* **Docker**, uygulamaları ve bu uygulamaların çalışması için gereken tüm kütüphane, bağımlılık ve ayarları **konteyner (container)** adı verilen izole paketler haline getirip çalıştırmayı sağlayan açık kaynaklı bir platformdur.
* **Neden Kullanılır?**
  * **Taşınabilirlik ve Uyum:** *"Benim bilgisayarımda çalışıyordu"* sorununu ortadan kaldırır; bir bilgisayarda hazırlanan ortam başka bir bilgisayarda (veya doğrudan otonom aracın üzerindeki bilgisayarda) hiçbir kurulum farkı olmadan birebir aynı şekilde çalışır.
  * **Hafiflik ve Hız:** Geleneksel sanal makineler (VM) gibi ayrı bir işletim sistemi çekirdeği barındırmaz; ana işletim sisteminin çekirdeğini paylaştığı için çok az kaynak tüketir ve saniyeler içinde başlar.
  * **İzolasyon:** Bilgisayarın ana sistemini bozmadan farklı ROS sürümlerini veya kütüphaneleri birbirinden bağımsız konteynerlerde test etmeye olanak tanır.

### Dockerfile, Image ve Container Arasındaki Farklar
Bu üç kavram birbirini takip eden bir üretim sürecinin parçalarıdır:

* **Dockerfile:** Bir Docker imajının nasıl oluşturulacağını adım adım tanımlayan metin tabanlı komut dosyasıdır (bir nevi kurulum tarifidir; hangi temel sistemin kullanılacağı ve hangi paketlerin kurulacağı burada yazar).
* **Image (İmaj):** Dockerfile'ın derlenmesiyle oluşan, içinde işletim sistemi katmanı, kodlar ve tüm kütüphanelerin bulunduğu **salt okunur (değiştirilemeyen) kalıp/şablondur**. Tek başına çalışmaz, çalıştırılmayı bekleyen bir pakettir.
* **Container (Konteyner):** Bir imajın çalıştırılmış, canlı ve aktif halidir. İmaj kalıbından üretilen izole çalışma alanıdır; başlatılabilir, durdurulabilir ve aynı imajdan birden fazla bağımsız konteyner oluşturulabilir.

---

## 5. Temel Terminal Komutları

### Ubuntu Terminal Komutları
* **`pwd` (Print Working Directory):** O anda terminalde hangi klasör (dizin) içinde bulunduğumuzu tam dosya yolu olarak ekrana yazdırır.
* **`ls` (List):** Bulunduğumuz klasörün içindeki dosya ve alt klasörleri listeler.
* **`cd <klasör_adı>` (Change Directory):** Belirtilen klasörün içine geçiş yapmamızı sağlar (`cd ..` bir üst klasöre çıkar).
* **`mkdir <klasör_adı>` (Make Directory):** Bulunduğumuz konumda yeni bir klasör oluşturur.
* **`cp <kaynak> <hedef>` (Copy):** Bir dosyayı veya klasörü (klasör için `-r` parametresiyle) başka bir konuma kopyalar.
* **`mv <kaynak> <hedef>` (Move):** Bir dosyayı/klasörü başka bir yere taşır veya aynı konumda adını değiştirmek için kullanılır.
* **`rm <dosya_adı>` (Remove):** Dosyaları kalıcı olarak siler (klasör silmek için `rm -r` kullanılır; geri dönüşüm kutusuna gitmez).
* **`cat <dosya_adı>`:** Bir dosyanın içeriğini terminale doğrudan yazdırarak hızlıca okumamızı sağlar.
* **`nano <dosya_adı>`:** Terminal içinde çalışan basit ve kullanışlı bir metin editörüdür; dosya oluşturmak veya düzenlemek için kullanılır.
* **`sudo apt update`:** Ubuntu'daki paket depolarının listesini günceller; hangi yazılımın yeni sürümü çıkmış kontrol eder (kurulum yapmaz, sadece listeyi yeniler).
* **`sudo apt install <paket_adı>`:** Depolardan belirtilen program veya kütüphaneyi indirip sisteme kurar.

### ROS 2 Terminal Komutları
* **`source /opt/ros/<sürüm>/setup.bash`:** ROS 2 ortam değişkenlerini mevcut terminale tanıtır. Yeni bir terminal açıldığında `ros2` komutlarının çalışabilmesi için bu komutun çalıştırılması gerekir.
* **`ros2 run <paket_adı> <node_adı>`:** Belirtilen ROS 2 paketinin içindeki belirli bir düğümü (node) çalıştırır.
* **`ros2 node list`:** Sistemde o anda aktif olarak çalışan tüm ROS 2 düğümlerinin (node) isimlerini listeler.
* **`ros2 topic list`:** Sistemde aktif olarak veri yayınlanan veya dinlenen tüm haberleşme kanallarının (topic) listesini gösterir.
* **`ros2 topic echo <topic_adı>`:** Belirtilen topic üzerinden akan anlık verileri canlı olarak terminal ekranına yazdırır.

### Docker Terminal Komutları
* **`docker ps`:** Şu anda arka planda aktif olarak çalışan konteynerleri (container) listeler (`docker ps -a` durdurulmuş olanlar dahil tümünü gösterir).
* **`docker images`:** Bilgisayarda yerel olarak kayıtlı olan tüm Docker imajlarını (image) boyut ve etiket bilgileriyle listeler.
* **`docker stop <container_id_veya_adı>`:** Çalışmakta olan bir konteyneri güvenli bir şekilde durdurur.

