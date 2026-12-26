# 5-6. Hafta Notları: Docker ve ROS 2 Araçları

---

## 1. Docker Nedir?

Docker, bir uygulamayı ve çalışmak için ihtiyaç duyduğu kütüphane, bağımlılık ve ayarları tek bir paket haline getirir. Bu sayede uygulamanın farklı bilgisayarlarda aynı şekilde çalışması sağlanır.

### Temel Kavramlar
- **Image:** Paketin kendisidir; salt okunur, hazır bir şablondur (ör. `ubuntu:20.04`, `python:3.10-slim`).
- **Container:** Bir image'dan başlatılan, çalışan ve izole kopyadır.
- **Dockerfile:** Bir image'ın hangi adımlarla oluşturulacağını satır satır yazan metin dosyasıdır.
- **Volume:** Bilgisayardaki (host) bir klasörü container içine bağlamaya yarar; container silinse bile veriler kaybolmaz.
- **Docker Compose:** Container ayarlarını `docker-compose.yml` dosyasında toplayıp tek komutla (`docker compose up`) başlatmayı sağlar.

### Image ile Container Farkı
- **Image** statik bir şablondur; kendi başına çalışmaz, diskte durur ve değiştirilmez.
- **Container** ise o şablondan üretilmiş çalışan örnektir; başlatılabilir, durdurulabilir ve silinebilir.
- Programlama benzetmesiyle **Image = sınıf (class)**, **Container = nesne (object)** gibidir. Aynı image'dan birden fazla container başlatılabilir.

---

## 2. Kurulum (Ubuntu)

Ubuntu'da terminal üzerinden kurulum yeterlidir (Docker Desktop isteğe bağlıdır).

1. Resmi dokümandaki apt repository adımları izlenir:
   <https://docs.docker.com/engine/install/ubuntu/>
2. Her komutta `sudo` yazmamak için kullanıcı `docker` grubuna eklenir ve oturum kapatılıp yeniden açılır:
   ```bash
   sudo usermod -aG docker $USER
   ```
3. Kurulum kontrolü yapılır:
   ```bash
   docker run hello-world
   docker compose version
   ```

Kullanılan ortam:
- İşletim Sistemi: Ubuntu 20.04.6 LTS (focal)
- Docker: `28.1.1`
- Docker Compose: `v2.35.1`

---

## 3. Temel Komutlar

| Komut | Açıklama |
|---|---|
| `docker pull ubuntu:20.04` | `ubuntu:20.04` image'ını Docker Hub'dan indirir (çalıştırmaz). |
| `docker images` | Bilgisayarda indirili olan Docker image'larını listeler. |
| `docker run -it --rm ubuntu:20.04` | `ubuntu:20.04` image'ından etkileşimli terminal (`-it`) ile container başlatır; `--rm` container kapanınca otomatik silinmesini sağlar. |
| `exit` | Container içindeki terminalden çıkar ve ana işlem kapandığı için container'ı durdurur. |
| `docker ps` | Çalışmakta olan container'ları listeler. |
| `docker ps -a` | Çalışan ve durdurulmuş tüm container'ları listeler. |
| `docker exec -it <container> bash` | Çalışmakta olan bir container'ın içine yeni bir `bash` terminali ile girer. |
| `docker stop <container>` | Çalışan bir container'ı düzgün şekilde durdurur (silmez). |
| `docker rm <container>` | Durdurulmuş bir container'ı siler. |
| `docker rmi <image>` | Kayıtlı bir image'ı siler (kullanan container varsa önce container silinmelidir). |

> **Not (`--rm` ve `exit` detayı):** `--rm` ile başlatılan bir container `exit` ile kapatıldığında otomatik silinir, dolayısıyla `docker ps -a` listesinde görünmez. `docker exec -it <container> bash`, `docker stop` veya `docker rm` denemek için container'ın `--rm` olmadan başlatılmış olması (ve `exec`/`stop` için ayrı bir terminalde hâlâ çalışıyor olması) gerekir.

---

## 4. ROS'a Bağlanma

Container içinde ROS 2 kurulu olmadığı için, container'daki Python kodu Ubuntu'daki ROS 2 ile bir köprü üzerinden haberleşir. İki seçenek arasından **UDP köprüsü** kullanıldı.

### Kullanılan Mimari (UDP Köprüsü)

```mermaid
flowchart LR
    A["arac_kodu.py<br/>(Docker Container)"] -->|"UDP 5005 (JSON: adim, hiz, mesafe)"| B["udp_kopru_node.py<br/>(ROS 2 - Ubuntu)"]
    B -->|"/arac_durum (String)"| C["karar_node.py<br/>(ROS 2 - Ubuntu)"]
    C -->|"/karar (DUR / YAVASLA / DEVAM)"| B
    B -->|"UDP 5006 (karar)"| A
```

- **Docker tarafı (`docker_arac/arac_kodu.py`):** Python'un standart `socket` ve `json` modülleriyle `127.0.0.1:5005` portuna hız ve mesafe verisi gönderir, `5006` portundan dönen `/karar` bilgisini dinler. Örnek veri formatı:
  ```json
  {"adim": 0, "hiz": 26.4, "mesafe": 12.0}
  ```
- **Ubuntu/ROS 2 tarafı (`ros2_kopru/udp_kopru_node.py`):** UDP `5005` portunu dinler, gelen JSON verisini `/arac_durum` topic'ine yayınlar ve `/karar` topic'ine gelen mesajı UDP ile container'a geri yollar.
- **Karar node'u (`ros2_kopru/karar_node.py`):** `/arac_durum` içindeki `mesafe` değerine göre `/karar` topic'ine şu kararları yayınlar:
  - `mesafe < 5.0 m` → `DUR`
  - `5.0 m <= mesafe < 15.0 m` → `YAVASLA`
  - `mesafe >= 15.0 m` → `DEVAM`

### Çalıştırma Sırası ve Örnek Çıktı

Üç ayrı terminal sırayla başlatılır:
1. Terminal 1: `python3 ros2_kopru/udp_kopru_node.py` (`source /opt/ros/foxy/setup.bash` sonrası)
2. Terminal 2: `python3 ros2_kopru/karar_node.py` (`source /opt/ros/foxy/setup.bash` sonrası)
3. Terminal 3: `docker_arac` klasöründe `docker run --rm --network host arac-kodu` (veya `docker compose up`)

`arac_kodu.py` çalışırken ürettiği örnek çıktı:
```text
[ARAC] Baslatildi. Kopru hedefi: 127.0.0.1:5005 | Karar dinleme portu: 5006
[ARAC] Adim 000 | Hiz: 26.40 km/s | Mesafe: 12.00 m | /karar: YAVASLA
[ARAC] Adim 001 | Hiz: 34.96 km/s | Mesafe: 15.89 m | /karar: DEVAM
[ARAC] Adim 002 | Hiz: 42.17 km/s | Mesafe: 19.17 m | /karar: DEVAM
```

`udp_kopru_node.py` ve `karar_node.py` tarafında görülen örnek log formatı:
```text
# udp_kopru_node.py
[INFO] [udp_kopru_node]: /arac_durum <- {"adim": 0, "hiz": 26.4, "mesafe": 12.0} (kaynak: 127.0.0.1:5006)
[INFO] [udp_kopru_node]: /karar -> YAVASLA (hedef: 127.0.0.1:5006)

# karar_node.py
[INFO] [karar_node]: Mesafe: 12.00 m -> /karar: YAVASLA
```

### UDP Köprüsünün Artıları ve Eksileri

**Artıları:**
- **Ek kurulum gerektirmez:** Ne Ubuntu tarafına `ros-foxy-rosbridge-suite` ne de container içine `roslibpy` kurmak gerekir.
- **Hafif ve hızlıdır:** Docker image'ı küçük kalır, UDP düşük gecikmeli iletişim sağlar.
- **Anlaşılırdır:** İki sürecin ağ üzerinden nasıl konuştuğunu ve verinin ROS 2 topic'ine nasıl aktarıldığını doğrudan gösterir.

**Eksileri:**
- **Köprü kodu elle yazılır:** Soket dinleme, JSON doğrulama ve hata yönetimi geliştiriciye aittir.
- **Teslimat garantisi yoktur:** UDP bağlantısızdır; paketler kaybolabilir veya sırasız gelebilir (kritik mesajlarda TCP/rosbridge veya ek kontrol gerekir).
- **Esnekliği sınırlıdır:** Yeni topic veya mesaj tipi eklendiğinde köprü kodunun da güncellenmesi gerekir.

### rosbridge ile Kısa Karşılaştırma

| Özellik | UDP Köprüsü | rosbridge |
|---|---|---|
| Ek paket kurulumu | Yok | Var (`ros-foxy-rosbridge-suite` + `roslibpy`) |
| Köprü kodu | Elle yazılır | Hazır (`rosbridge_server`) |
| İletişim | UDP (`socket`) | WebSocket (`localhost:9090`) |
| Yeni topic ekleme | Köprü kodu güncellenir | İstemciden doğrudan bağlanılır |

---

## 5. Dockerfile

Kullanılan dosya: [`docker_arac/Dockerfile`](../docker_arac/Dockerfile)

```dockerfile
FROM python:3.10-slim
ENV PYTHONUNBUFFERED=1
WORKDIR /app
RUN python --version
COPY arac_kodu.py .
CMD ["python", "arac_kodu.py"]
```

### Temel Komutlar
- **`FROM`:** Image'ın hangi temel image üzerine inşa edileceğini belirler (burada `python:3.10-slim`). Her Dockerfile `FROM` ile başlar.
- **`RUN`:** Image oluşturulurken (`docker build` aşamasında) bir kez çalıştırılan komuttur. Genellikle paket kurmak için kullanılır.
- **`COPY`:** Bilgisayardaki dosya veya klasörleri image içine kopyalar (`arac_kodu.py` dosyasını `/app` klasörüne ekler).
- **`CMD`:** Container başlatıldığında (`docker run` aşamasında) varsayılan olarak çalışacak komutu tanımlar (`python arac_kodu.py`).

Yardımcı komutlar:
- **`ENV PYTHONUNBUFFERED=1`:** Python çıktılarının tamponlanmadan anında ekrana yazılmasını sağlar.
- **`WORKDIR /app`:** Sonraki komutların çalışacağı klasörü `/app` olarak ayarlar.

### Çalıştırma
```bash
cd docker_arac
docker build -t arac-kodu .
docker run --rm --network host arac-kodu
```

`--network host` parametresi container'ın Ubuntu'nun kendi ağ arayüzünü kullanmasını sağlar. Böylece container içindeki `127.0.0.1`, Ubuntu'daki `localhost` ile aynı olur ve UDP paketleri doğrudan ROS 2 köprü node'una ulaşır.

---

## 6. Docker Compose

Kullanılan dosya: [`docker_arac/docker-compose.yml`](../docker_arac/docker-compose.yml)

```yaml
services:
  arac-kodu:
    build: .
    network_mode: host
    container_name: arac-kodu
    environment:
      - PYTHONUNBUFFERED=1
      - KOPRU_HOST=127.0.0.1
      - KOPRU_PORT=5005
      - YEREL_PORT=5006
```

### Çalıştırma
```bash
cd docker_arac
docker compose up
docker compose down
```

### `docker run` ile Docker Compose Farkı
- **`docker run`:** Tek bir container'ı terminalden bayraklarla (`--rm`, `--network host`, `-e`, `-v` vb.) başlatmak için kullanılır. Ayarlar komut satırında kaldığından tekrar etmesi ve paylaşması zordur.
- **Docker Compose:** Build yolu, ağ modu, portlar, volume'ler, ortam değişkenleri ve birden fazla servis tek bir `docker-compose.yml` dosyasında tutulur. Tek komutla (`docker compose up` / `docker compose down`) başlatılıp durdurulur.

---

## 7. rosbag2

`rosbag2`, ROS 2 topic'lerinde akan mesajları diske kaydedip daha sonra aynı zamanlamayla tekrar oynatmaya yarar. Gerçek araç veya sensör olmadan test ve hata ayıklama yapmak için kullanılır.

### Kullanılan Komutlar
```bash
# Terminal 1: Hazır talker node'u
ros2 run demo_nodes_cpp talker

# Terminal 2: /chatter topic'ini kaydetme (Ctrl+C ile durdurulur)
ros2 bag record -o kayit /chatter

# Kayıt bilgisini inceleme
ros2 bag info kayit

# Talker kapatıldıktan sonra kaydı oynatma
ros2 bag play kayit

# Terminal 3: Oynatılan mesajları izleme
ros2 topic echo /chatter
```

`/arac_durum` ve `/karar` topic'lerini kaydetmek için:
```bash
ros2 bag record -o arac_kayit /arac_durum /karar
ros2 bag info arac_kayit
ros2 bag play arac_kayit
```

### Kayıt Klasöründeki Dosyalar
`ros2 bag record -o kayit /chatter` çalıştırıldığında oluşan `kayit/` klasöründe (ROS 2 Foxy varsayılan olarak SQLite3 kullanır) iki dosya bulunur:

1. **`kayit_0.db3`** (genel olarak `<klasor_adi>_0.db3`): Topic mesajlarını ve zaman damgalarını tutan SQLite3 veritabanı dosyasıdır.
2. **`metadata.yaml`**: Kayıt süresi, başlangıç zamanı, toplam mesaj sayısı, topic adları, mesaj tipleri ve depolama biçimi (`sqlite3`) gibi üst verileri tutan YAML dosyasıdır. `ros2 bag info` komutu bilgilerini bu dosyadan okur.

`ros2 bag info kayit` çıktısında genel olarak şu alanlar yer alır (örnek görünüm):
```text
Files:             kayit_0.db3
Bag size:          ...
Storage id:        sqlite3
Duration:          ...
Start:             ...
End:               ...
Messages:          ...
Topic information: Topic: /chatter | Type: std_msgs/msg/String | Count: ... | Serialization Format: cdr
```
