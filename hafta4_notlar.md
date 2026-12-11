# 4. Hafta — İlk Uygulamalı ROS 2 Ders Notlarım (Detaylı ve Satır Satır Açıklamalı)

Bu belge, Uludağ Üniversitesi Yapay Zeka Topluluğu 4. hafta ROS 2 (Foxy) çalışması boyunca yaptığımız tüm kurulum, terminal komutları, Turtlesim incelemesi, Launch dosyası, ilk Publisher/Subscriber paketi (`ilk_paket`), otonom araç proje görevi (`otonom_karar`) ve GitHub yükleme adımlarının ayrıntılı açıklamalarını içerir.

---

## 1. ROS 2 Temel Kavramlar ve Haberleşme Mantığı

ROS 2, birden fazla küçük programın birbirinden bağımsız çalışıp mesajlaşarak büyük bir robot/otonom sistem oluşturmasını sağlayan bir altyapıdır.

- **Node (Düğüm):** Sistem içinde tek bir sorumluluğu yerine getiren bağımsız çalışan programdır. Örneğin sensör okuyan program ayrı bir node, karar veren program ayrı bir node'dur. Bir node çökerse diğerleri çalışmaya devam edebilir.
- **Topic (Konu / Kanal):** Node'ların birbiriyle veri paylaştığı isimlendirilmiş iletişim kanalıdır (örneğin `/turtle1/cmd_vel`, `/sohbet`, `/arac_hizi`, `/karar`).
- **Publisher (Yayıncı):** Belirli bir topic üzerine veri gönderen node'dur. Kimin dinlediğini bilmek zorunda değildir; sadece veriyi kanala bırakır.
- **Subscriber (Abone / Dinleyici):** Belirli bir topic'i takip edip oraya yeni bir mesaj düştüğünde otomatik olarak çalışan node'dur.
- **Message (Mesaj Tipi):** Topic üzerinden gönderilen verinin veri yapısıdır. Publisher ve Subscriber aynı mesaj tipini kullanmak zorundadır:
  - `std_msgs/msg/String`: Metin verisi (`msg.data` bir `str` olur).
  - `std_msgs/msg/Float32`: Ondalıklı sayı verisi (`msg.data` bir `float` olur).
  - `geometry_msgs/msg/Twist`: Doğrusal (`linear.x/y/z`) ve açısal (`angular.x/y/z`) hız verisi.
- **QoS Kuyruk Boyutu (`10`):** Publisher veya Subscriber oluştururken verdiğimiz `10` sayısı, mesajlar anlık işlenemezse bellekte en fazla 10 mesajlık tampon (queue) tutulacağını belirler.
- **Underlay ve Overlay:**
  - `/opt/ros/foxy/setup.bash` dosyasını yüklemek sistemdeki hazır ROS 2 ortamını (**underlay**) açar.
  - Kendi çalışma alanımızdaki `~/ros2_ws/install/setup.bash` dosyasını yüklemek ise kendi yazdığımız paketleri bunun üstüne (**overlay**) ekler.

---

## 2. Hazırlık ve Ortam Kontrolü

Her yeni terminal açıldığında ROS 2 komutlarının (`ros2`, `colcon` vb.) çalışabilmesi için ortamın yüklenmesi gerekir.

- **`source /opt/ros/foxy/setup.bash`**  
  ROS 2 Foxy'nin kurulu olduğu dizindeki ortam değişkenlerini (`PATH`, `PYTHONPATH`, `AMENT_PREFIX_PATH`, `ROS_DISTRO` vb.) mevcut terminale tanıtır. Bu satır `~/.bashrc` dosyasına eklendiğinde her yeni terminal açılışında otomatik çalışır.
- **`printenv ROS_DISTRO`**  
  Sistemdeki `ROS_DISTRO` ortam değişkeninin değerini ekrana yazdırır. Çıktı `foxy` ise ROS 2 Foxy ortamı o terminalde aktif demektir.

---

## 3. Workspace (Çalışma Alanı) ve Klasörlerin Görevi

Kendi ROS 2 paketlerimizi geliştirmek ve derlemek için bir çalışma alanı (**workspace**) oluşturduk:

- **`mkdir -p ~/ros2_ws/src`**  
  `ros2_ws` klasörünü ve içindeki `src` alt klasörünü tek komutla oluşturur. `-p` parametresi, üst klasör henüz yoksa hata vermeden onu da oluşturmasını sağlar.
- **`colcon build`**  
  Workspace ana dizininde (`~/ros2_ws`) çalıştırılır. `src/` içindeki tüm paketleri tarar, Python/C++ yapılandırmalarını işler ve çalıştırılabilir hale getirir.
  - Sadece tek bir paketi derlemek istediğimizde `colcon build --packages-select <paket_adi>` kullanırız (örneğin `colcon build --packages-select otonom_karar`).
- **`source ~/ros2_ws/install/setup.bash`**  
  Derleme bittikten sonra yeni oluşturduğumuz paketlerin `ros2 run` tarafından bulunabilmesi için çalıştırılır.

### `colcon build` Sonrası Oluşan 4 Klasör Ne İşe Yarar?

| Klasör | Görevi |
|---|---|
| **`src/` (Source)** | Yazdığımız veya dışarıdan eklediğimiz tüm ROS 2 paketlerinin kaynak kodlarının durduğu yerdir. Kod geliştirme sadece burada yapılır. |
| **`build/`** | Derleme esnasında paketlerin geçici ara dosyalarının, önbelleklerin ve derleme artifaktlarının oluşturulduğu klasördür. |
| **`install/`** | Paketlerin derlenmiş, çalıştırılmaya hazır son halini ve ortamı terminale tanıtan `setup.bash` / `local_setup.bash` betiklerini içerir. |
| **`log/`** | `colcon build` ve ROS çalışma süreçlerinde oluşan log, uyarı ve hata kayıtlarının tarih/saat bazlı tutulduğu klasördür. |

> **Önemli:** `build/`, `install/` ve `log/` klasörleri bilgisayara özel üretilen çıktılar olduğu için GitHub'a yüklenmezler (`.gitignore` ile hariç tutulurlar).

---

## 4. Turtlesim İncelemesi ve Tek Seferde Başlatma (`Launch`)

### Kullanılan Komutlar
- **`ros2 run turtlesim turtlesim_node`**: `turtlesim` paketindeki simülasyon ekranını (mavi kaplumbağa penceresi) başlatır.
- **`ros2 run turtlesim turtle_teleop_key`**: Klavyeden ok tuşlarını ve yön tuşlarını okuyup hız mesajı üreten kontrol node'unu başlatır. *(Ok tuşlarının çalışması için klavye odağının bu terminal penceresinde olması gerekir.)*
- **`ros2 node list`**: O anda ROS 2 ağında aktif çalışan node isimlerini listeler (`/turtlesim`, `/teleop_turtle`).
- **`ros2 topic list`**: Aktif topic kanallarını listeler (`/turtle1/cmd_vel`, `/turtle1/pose`, `/turtle1/color_sensor`, `/rosout`, `/parameter_events`).
- **`ros2 topic echo /turtle1/pose`**: Kaplumbağanın anlık konum (`x`, `y`), açı (`theta`) ve hız verilerini terminale canlı olarak yazdırır.
- **`ros2 topic info /turtle1/cmd_vel` (ve `-v`)**: Topic'in mesaj tipini (`geometry_msgs/msg/Twist`), kaç yayıncısı (`Publisher count`) ve kaç dinleyicisi (`Subscription count`) olduğunu gösterir.
- **`rqt_graph`**: Node'lar ve topic'ler arasındaki bağlantıyı görsel bir diyagram halinde çizer.

### Hangi Node Yayınlıyor, Hangisi Dinliyor?
1. **`/teleop_turtle`** node'u klavyeden basılan tuşları hız komutuna çevirir ve **`/turtle1/cmd_vel`** topic'ine **yayınlar (Publisher)**.
2. **`/turtlesim`** node'u **`/turtle1/cmd_vel`** topic'ini **dinler (Subscriber)** ve kaplumbağayı ekranda hareket ettirir.
3. Aynı **`/turtlesim`** node'u kaplumbağanın güncel koordinatlarını **`/turtle1/pose`** topic'ine **yayınlar (Publisher)**.
4. Biz terminalde **`ros2 topic echo /turtle1/pose`** çalıştırdığımızda, geçici bir **Subscriber** açarak bu topic'i dinlemiş oluruz.

### Tek Seferde Başlatma: `turtlesim_baslat.launch.py` (Satır Satır Açıklama)

İki programı her seferinde ayrı terminallerde elle çalıştırmak yerine tek komutla açmak için [turtlesim_baslat.launch.py](file:///home/elif/Desktop/hafta4_ros2/turtlesim_baslat.launch.py) dosyasını yazdık (`ros2 launch turtlesim_baslat.launch.py`):

```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        Node(
            package='turtlesim',
            executable='turtlesim_node',
            name='turtlesim',
            output='screen',
        ),
        Node(
            package='turtlesim',
            executable='turtle_teleop_key',
            name='teleop_turtle',
            prefix='gnome-terminal --wait --',
            output='screen',
        ),
    ])
```

- **Satır 3–4 (`import`lar):** `LaunchDescription`, başlatılacak tüm node'ları bir arada tutan liste kapsayıcısıdır. `Node` sınıfı ise her bir `ros2 run` komutunun Python launch karşılığıdır.
- **Satır 7 (`def generate_launch_description():`):** `ros2 launch` komutu bir `.launch.py` dosyasını okuduğunda mutlaka bu isimdeki fonksiyonu arar ve döndürdüğü `LaunchDescription` nesnesini çalıştırır.
- **Satır 10–15 (İlk `Node` — `turtlesim_node`):**
  - `package='turtlesim'`: Node'un bulunduğu paket.
  - `executable='turtlesim_node'`: Çalıştırılacak programın adı.
  - `name='turtlesim'`: Node'un ROS ağındaki adı (`ros2 node list`te görülür).
  - `output='screen'`: Node'un log ve hata çıktılarını terminale basar.
- **Satır 16–23 (İkinci `Node` — `turtle_teleop_key`):**
  - **`prefix='gnome-terminal --wait --'`**: `ros2 launch` tüm çıktıları tek terminalde topladığı için klavyeden ok tuşlarını doğrudan okuyacak ayrı bir interaktif pencereye ihtiyaç vardır. `prefix`, ROS 2'ye bu komutu doğrudan değil, başına `gnome-terminal --wait --` ekleyerek yeni bir Ubuntu terminal penceresi içinde başlatmasını söyler. `--wait` bayrağı, ana terminalde `Ctrl + C` yaptığımızda açılan pencerenin de düzgünce kapanmasını sağlar.

---

## 5. İlk Publisher ve Subscriber Paketi (`ilk_paket`) — Satır Satır Açıklama

### Paket Oluşturma Komutu
```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python ilk_paket --dependencies rclpy std_msgs
```
- `--build-type ament_python`: Paketin Python ile yazılacağını belirtir.
- `--dependencies rclpy std_msgs`: Paket oluşturulurken `package.xml` içine `rclpy` ve `std_msgs` bağımlılıklarını otomatik ekler.

### Yapılandırma Dosyaları

#### 1) `src/ilk_paket/package.xml`
- `<name>ilk_paket</name>`: Paketin ROS sistemindeki adıdır.
- `<depend>rclpy</depend>` ve `<depend>std_msgs</depend>`: Paketin çalışması için Python ROS 2 istemci kütüphanesine (`rclpy`) ve standart mesaj paketine (`std_msgs`) ihtiyaç duyduğunu bildirir.
- `<build_type>ament_python</build_type>`: `colcon` derleyicisinin bu paketi Python paketi olarak işlemesini sağlar.

#### 2) `src/ilk_paket/setup.py`
```python
    entry_points={
        'console_scripts': [
            'yayinci = ilk_paket.publisher_node:main',
            'dinleyici = ilk_paket.subscriber_node:main',
        ],
    },
```
- `packages=[package_name]`: `ilk_paket/` altındaki Python modüllerini pakete dahil eder.
- `data_files`: `package.xml` ve `resource/ilk_paket` dosyalarını ROS'un `ament_index` dizinine kaydeder (aksi halde `ros2 run` paketi bulamaz).
- `entry_points` -> `console_scripts`: `ros2 run` ile çalıştırılacak komutları tanımlar.
  - `'yayinci = ilk_paket.publisher_node:main'` demek: Terminalde `ros2 run ilk_paket yayinci` yazıldığında `ilk_paket` klasöründeki `publisher_node.py` dosyasının içindeki `main` fonksiyonunu çalıştır demektir.
  - `'dinleyici = ilk_paket.subscriber_node:main'` demek: `ros2 run ilk_paket dinleyici` yazıldığında `subscriber_node.py` içindeki `main` fonksiyonunu çalıştır demektir.

---

### `publisher_node.py` — Satır Satır Açıklama

Dosya: [src/ilk_paket/ilk_paket/publisher_node.py](file:///home/elif/Desktop/hafta4_ros2/src/ilk_paket/ilk_paket/publisher_node.py)

```python
1:  """Saniyede bir String mesaji yayinlayan ilk ROS 2 publisher node'u."""
2:
3:  import rclpy
4:  from rclpy.node import Node
5:  from std_msgs.msg import String
6:
7:
8:  class MesajYayinci(Node):
9:      """/sohbet topic'ine saniyede bir String mesaji gonderir."""
10:
11:     def __init__(self):
12:         super().__init__('mesaj_yayinci')
13:         self.publisher_ = self.create_publisher(String, '/sohbet', 10)
14:         self.sayac = 0
15:         self.timer = self.create_timer(1.0, self.timer_callback)
16:
17:     def timer_callback(self):
18:         msg = String()
19:         msg.data = f'Merhaba ROS 2! Mesaj no: {self.sayac}'
20:         self.publisher_.publish(msg)
21:         self.get_logger().info(f'Yayinlandi: "{msg.data}"')
22:         self.sayac += 1
23:
24:
25: def main(args=None):
26:     rclpy.init(args=args)
27:     node = MesajYayinci()
28:     try:
29:         rclpy.spin(node)
30:     except KeyboardInterrupt:
31:         pass
32:     finally:
33:         node.destroy_node()
34:         if rclpy.ok():
35:             rclpy.shutdown()
36:
37:
38: if __name__ == '__main__':
39:     main()
```

- **Satır 3 (`import rclpy`):** ROS 2 Python kütüphanesini içe aktarır (`init`, `spin`, `shutdown`, `ok` fonksiyonları buradan gelir).
- **Satır 4 (`from rclpy.node import Node`):** Kendi node sınıfımızı türeteceğimiz temel `Node` sınıfını alır.
- **Satır 5 (`from std_msgs.msg import String`):** Topic üzerinden göndereceğimiz `String` mesaj tipini alır.
- **Satır 8 (`class MesajYayinci(Node):`):** Python nesne yönelimli yapıda `Node` sınıfından miras alarak kendi yayıncı düğümümüzü tanımlarız.
- **Satır 11–12 (`def __init__(self):` ve `super().__init__('mesaj_yayinci')`):** Kurucu metot çalışınca üst sınıf olan `Node`'u başlatır ve ROS ağında bu düğüme `mesaj_yayinci` adını verir.
- **Satır 13 (`self.create_publisher(String, '/sohbet', 10)`):** `String` tipinde veri taşıyan, `/sohbet` isimli topic'e bağlı ve kuyruk boyutu `10` olan bir yayıncı nesnesi oluşturur.
- **Satır 14 (`self.sayac = 0`):** Gönderilen her mesajı numaralandırmak için sayaç değişkeni başlatır.
- **Satır 15 (`self.create_timer(1.0, self.timer_callback)`):** Her `1.0` saniyede bir otomatik olarak `self.timer_callback` fonksiyonunu çağıran zamanlayıcı kurar.
- **Satır 17–22 (`timer_callback`):**
  - **Satır 18:** `msg = String()` ile boş bir ROS `String` mesaj nesnesi üretir.
  - **Satır 19:** `msg.data = ...` ile mesajın metin alanını doldurur.
  - **Satır 20:** `self.publisher_.publish(msg)` ile mesajı `/sohbet` topic'ine gönderir.
  - **Satır 21:** `self.get_logger().info(...)` ile terminale `[INFO] [zaman] [mesaj_yayinci]: ...` formatında log yazar.
  - **Satır 22:** Sayacı 1 artırır.
- **Satır 25–35 (`main` fonksiyonu):**
  - **Satır 26 (`rclpy.init(args=args)`):** ROS 2 haberleşme altyapısını (DDS) başlatır.
  - **Satır 27 (`node = MesajYayinci()`):** Yayıncı düğüm nesnesini oluşturur.
  - **Satır 28–31 (`try: rclpy.spin(node)`):** Programın hemen kapanmamasını sağlar; düğümü açık tutup zamanlayıcıyı sürekli çalıştırır. `Ctrl + C` basıldığında `KeyboardInterrupt` yakalanıp program çökmeden `finally` bloğuna geçilir.
  - **Satır 32–35 (`finally`):** `node.destroy_node()` ile düğümün kaynaklarını serbest bırakır. `if rclpy.ok(): rclpy.shutdown()` kontrolü, `Ctrl + C` sonrası ROS 2 henüz kapanmadıysa güvenli şekilde kapatır (zaten kapandıysa tekrar kapatıp hata vermesini önler).
- **Satır 38–39:** Dosya doğrudan Python ile çalıştırılırsa `main()` fonksiyonunu başlatır.

---

### `subscriber_node.py` — Satır Satır Açıklama

Dosya: [src/ilk_paket/ilk_paket/subscriber_node.py](file:///home/elif/Desktop/hafta4_ros2/src/ilk_paket/ilk_paket/subscriber_node.py)

```python
13:         self.subscription = self.create_subscription(
14:             String,
15:             '/sohbet',
16:             self.listener_callback,
17:             10,
18:         )
19:
20:     def listener_callback(self, msg):
21:         self.get_logger().info(f'Alindi: "{msg.data}"')
```

- **Satır 12 (`super().__init__('mesaj_dinleyici')`):** Düğüme `mesaj_dinleyici` adını verir.
- **Satır 13–18 (`self.create_subscription(...)`):**
  - `String`: Beklenen mesaj tipi (Publisher ile aynı olmalı).
  - `'/sohbet'`: Dinlenecek topic adı (Publisher ile birebir aynı olmalı).
  - `self.listener_callback`: Topic'e her yeni mesaj geldiğinde otomatik çalıştırılacak geri çağırma (callback) fonksiyonu.
  - `10`: Kuyruk boyutu.
- **Satır 20–21 (`listener_callback`):** Yeni mesaj ulaştığında ROS 2 bu fonksiyonu çağırır ve gelen nesneyi `msg` parametresi olarak verir; `msg.data` ile metni okuyup terminale yazdırırız.
- **Satır 24–35 (`main`):** `rclpy.spin(node)` düğümü ayakta tutar ve gelen mesajları sürekli dinleyip `listener_callback`e yönlendirir.

---

## 6. Proje Görevi (`otonom_karar`) — Satır Satır Açıklama

Proje görevinde araç hızını ve engel mesafesini ayrı topic'lerde yayınlayan bir sensör düğümü ile bu iki veriyi dinleyip sürüş kararı üreten bir karar düğümü geliştirdik.

### Sistem Veri Akışı
```text
[sensor_node]  --(Float32)-->  /arac_hizi       --\
               --(Float32)-->  /engel_mesafesi  ---+-->  [karar_node]  --(String)-->  /karar
```

---

### 1) Saf Python Karar Mantığı: `arac_fonksiyonlari.py`

Dosya: [src/otonom_karar/otonom_karar/arac_fonksiyonlari.py](file:///home/elif/Desktop/hafta4_ros2/src/otonom_karar/otonom_karar/arac_fonksiyonlari.py)

Hız ve engel değerlendirme fonksiyonlarını ROS kodundan ayrı bir dosyada tuttuk; böylece mantığı ROS başlatmadan da tek başına test edebiliyoruz ve kod okunabilir kalıyor.

```python
4:  def hiz_degerlendir(hiz: float) -> str:
5:      """Arac hizina (km/s) gore hiz seviyesini dondurur."""
6:      if hiz <= 0.0:
7:          return 'duruyor'
8:      if hiz <= 30.0:
9:          return 'dusuk'
10:     if hiz <= 70.0:
11:         return 'normal'
12:     return 'yuksek'
```
- **Satır 4–12 (`hiz_degerlendir`):** Aracın `km/s` cinsinden hızına göre sınıf belirler: `0` ve altı `'duruyor'`, `30`'a kadar `'dusuk'`, `70`'e kadar `'normal'`, `70` üstü `'yuksek'`.

```python
15: def engel_degerlendir(mesafe: float) -> str:
16:     """Engele olan mesafeye (metre) gore risk seviyesini dondurur."""
17:     if mesafe < 5.0:
18:         return 'kritik'
19:     if mesafe < 15.0:
20:         return 'dikkat'
21:     return 'guvenli'
```
- **Satır 15–21 (`engel_degerlendir`):** Metre cinsinden engel mesafesini risk sınıfına çevirir: `5 m` altı `'kritik'`, `5–15 m` arası `'dikkat'`, `15 m` ve üstü `'guvenli'`.

```python
24: def karar_ver(hiz: float, mesafe: float) -> str:
25:     """Hiz ve engel seviyelerini birlestirip surus karari uretir."""
26:     hiz_seviyesi = hiz_degerlendir(hiz)
27:     engel_seviyesi = engel_degerlendir(mesafe)
28:
29:     if engel_seviyesi == 'kritik':
30:         return 'fren'
31:     if engel_seviyesi == 'dikkat' and hiz_seviyesi in ('normal', 'yuksek'):
32:         return 'yavasla'
33:     return 'devam'
```
- **Satır 24–33 (`karar_ver`):**
  - **Satır 26–27:** Önce yukarıdaki iki yardımcı fonksiyonu çağırıp hız ve engel etiketlerini alır.
  - **Satır 29–30:** Mesafe `'kritik'` (`< 5.0 m`) ise hız ne olursa olsun acil durum olarak `'fren'` döndürür.
  - **Satır 31–32:** Mesafe `'dikkat'` (`5–15 m`) aralığında ve araç `'normal'` veya `'yuksek'` hızdaysa `'yavasla'` döndürür.
  - **Satır 33:** Diğer güvenli veya düşük hızlı durumlarda `'devam'` döndürür.

---

### 2) Sensör Düğümü: `sensor_node.py`

Dosya: [src/otonom_karar/otonom_karar/sensor_node.py](file:///home/elif/Desktop/hafta4_ros2/src/otonom_karar/otonom_karar/sensor_node.py)

```python
3:  import random
...
7:  from std_msgs.msg import Float32
...
13:     def __init__(self):
14:         super().__init__('sensor_node')
15:         self.hiz_pub = self.create_publisher(Float32, '/arac_hizi', 10)
16:         self.engel_pub = self.create_publisher(Float32, '/engel_mesafesi', 10)
17:         self.timer = self.create_timer(1.0, self.veri_yayinla)
18:
19:     def veri_yayinla(self):
20:         hiz_msg = Float32()
21:         engel_msg = Float32()
22:
23:         hiz_msg.data = round(random.uniform(0.0, 100.0), 1)
24:         engel_msg.data = round(random.uniform(1.0, 30.0), 1)
25:
26:         self.hiz_pub.publish(hiz_msg)
27:         self.engel_pub.publish(engel_msg)
28:
29:         self.get_logger().info(
30:             f'Sensor verisi -> Hiz: {hiz_msg.data:.1f} km/s | Engel: {engel_msg.data:.1f} m'
31:         )
```

- **Satır 3 (`import random`):** Gerçek araç sensörleri yerine simüle edilmiş rastgele hız ve mesafe değerleri üretmek için Python'un `random` modülünü alır.
- **Satır 7 (`from std_msgs.msg import Float32`):** Sayısal (ondalıklı) veri taşıyacağımız için `String` yerine `Float32` mesaj tipini kullanırız.
- **Satır 14:** Düğüme `sensor_node` adını verir.
- **Satır 15–16:** Tek bir düğüm içinde **iki ayrı publisher** oluşturur: biri `/arac_hizi` konusuna, diğeri `/engel_mesafesi` konusuna yayın yapar.
- **Satır 17:** Saniyede bir (`1.0` sn) `veri_yayinla` fonksiyonunu tetikler.
- **Satır 20–21:** İki ayrı `Float32()` mesaj nesnesi oluşturur.
- **Satır 23–24:** `random.uniform(a, b)` ile belirtilen aralıkta rastgele ondalıklı sayı üretir ve `round(..., 1)` ile virgülden sonra 1 basamağa yuvarlar (`0.0–100.0 km/s` ve `1.0–30.0 m`).
- **Satır 26–27:** Üretilen değerleri kendi topic'lerine yayınlar.
- **Satır 29–31:** Yayınlanan değerleri `:.1f` formatıyla terminale bilgi olarak yazar.

---

### 3) Karar Düğümü: `karar_node.py`

Dosya: [src/otonom_karar/otonom_karar/karar_node.py](file:///home/elif/Desktop/hafta4_ros2/src/otonom_karar/otonom_karar/karar_node.py)

```python
5:  from std_msgs.msg import Float32, String
6:
7:  from otonom_karar.arac_fonksiyonlari import karar_ver
...
13:     def __init__(self):
14:         super().__init__('karar_node')
15:         self.son_hiz = None
16:         self.son_engel = None
17:
18:         self.create_subscription(Float32, '/arac_hizi', self.hiz_callback, 10)
19:         self.create_subscription(Float32, '/engel_mesafesi', self.engel_callback, 10)
20:         self.karar_pub = self.create_publisher(String, '/karar', 10)
21:
22:         self.timer = self.create_timer(1.0, self.karar_yayinla)
23:
24:     def hiz_callback(self, msg):
25:         self.son_hiz = msg.data
26:
27:     def engel_callback(self, msg):
28:         self.son_engel = msg.data
29:
30:     def karar_yayinla(self):
31:         if self.son_hiz is None or self.son_engel is None:
32:             return
33:
34:         karar = karar_ver(self.son_hiz, self.son_engel)
35:         karar_msg = String()
36:         karar_msg.data = karar
37:         self.karar_pub.publish(karar_msg)
38:
39:         self.get_logger().info(
40:             f'Hiz: {self.son_hiz:.1f} km/s, Engel: {self.son_engel:.1f} m -> Karar: {karar}'
41:         )
```

- **Satır 5:** Hem sensörlerden `Float32` dinleyeceği hem de `/karar`a `String` basacağı için iki mesaj tipini de içe aktarır.
- **Satır 7:** Aynı paket içindeki `arac_fonksiyonlari.py` dosyasından `karar_ver` fonksiyonunu içe aktarır.
- **Satır 15–16 (`self.son_hiz = None`, `self.son_engel = None`):** İki farklı topic'ten veriler ayrı zamanlarda geldiği için son gelen hız ve mesafe değerlerini sınıf özelliklerinde saklarız. Başlangıçta henüz veri gelmediğini bilmek için `None` atarız.
- **Satır 18–19:** İki ayrı topic'e abone olur:
  - `/arac_hizi` geldiğinde `hiz_callback` çalışır ve `self.son_hiz` güncellenir (Satır 24–25).
  - `/engel_mesafesi` geldiğinde `engel_callback` çalışır ve `self.son_engel` güncellenir (Satır 27–28).
- **Satır 20:** Sonucu yayınlayacağımız `/karar` (`String`) yayıncısını oluşturur.
- **Satır 22 & 30–41 (`karar_yayinla`):**
  - **Satır 31–32 (`if self.son_hiz is None or self.son_engel is None: return`):** İki sensör topic'inden de en az birer ölçüm gelmeden karar üretilmesini engeller (eksik veriyle yanlış karar verilmesini önleyen güvenlik kontrolüdür).
  - **Satır 34:** Güncel hız ve engel mesafesini `karar_ver(...)` fonksiyonuna gönderir.
  - **Satır 35–37:** Dönen sonucu (`'devam'`, `'yavasla'` veya `'fren'`) `String` mesajına koyup `/karar` topic'ine yayınlar.
  - **Satır 39–41:** Hız, engel mesafesi ve alınan kararı terminale yazdırır.

### `otonom_karar/setup.py` ve Çalıştırma
[src/otonom_karar/setup.py](file:///home/elif/Desktop/hafta4_ros2/src/otonom_karar/setup.py) içindeki `console_scripts` bölümüne şu iki giriş eklendi:
- `'sensor = otonom_karar.sensor_node:main'`
- `'karar = otonom_karar.karar_node:main'`

Çalıştırmak için 3 terminal açılır:
1. `source ~/ros2_ws/install/setup.bash && ros2 run otonom_karar sensor`
2. `source ~/ros2_ws/install/setup.bash && ros2 run otonom_karar karar`
3. `ros2 topic echo /karar` (çıkan `data: devam`, `data: yavasla`, `data: fren` kararlarını canlı gösterir).

---

## 7. Git ve GitHub İş Akışı (Depo Hazırlama ve Yükleme)

Projeyi ayrı bir GitHub reposu olarak paylaşmak için `hafta4_ros2` klasörünü düzenledik:

- **[.gitignore](file:///home/elif/Desktop/hafta4_ros2/.gitignore):** `build/`, `install/`, `log/`, `__pycache__/`, `*.py[cod]` gibi derleme ve önbellek dosyalarının Git tarafından takip edilmesini engeller.
- **[README.md](file:///home/elif/Desktop/hafta4_ros2/README.md):** GitHub depo ana sayfasında görünen özet ve çalıştırma rehberi.
- **`sudo apt update && sudo apt install -y git`:** Ubuntu üzerine Git sürüm kontrol aracını kurar.
- **`git init` ve `git checkout -b main`:** Klasörü bir Git deposuna dönüştürür ve ana dalı `main` olarak açar.
- **`git remote add origin <repo_url>`:** Yerel klasörü GitHub'daki uzak repoyla (`origin`) ilişkilendirir.
- **`git config --global user.name` / `user.email`:** Yapılan commit'lerin kime ait olduğunu kaydeder.
- **`git add .`:** `.gitignore` dışındaki tüm değişiklikleri bir sonraki commit için hazırlar (stage).
- **`git commit -m "..."`:** Hazırlanan dosyaların anlık görüntüsünü açıklama mesajıyla yerel geçmişe kaydeder.
- **`git push -u origin main`:** Yerel `main` dalındaki commit'leri GitHub üzerindeki uzak repoya yükler (kimlik doğrulama için şifre yerine GitHub Personal Access Token kullanılır).
