# Mobil Robot - ROS 2 ve Gazebo

Bu proje, ROS 2 Lyrical ve Gazebo Jetty kullanılarak hazırlanmış özgün bir
diferansiyel sürüşlü mobil robot simülasyonudur. Robot, engelli bir ortamda
LiDAR verisini kullanarak engellerden kaçınır.

## Derleme

Workspace ana klasöründe aşağıdaki komutları çalıştırın:

```bash
cd /path/to/mobile_robot
source /opt/ros/lyrical/setup.bash
colcon build --symlink-install
source install/setup.bash
```

## Simülasyonu çalıştırma

```bash
source /opt/ros/lyrical/setup.bash
source install/setup.bash
ros2 launch robot_bringup bringup.launch.py
```

Tek launch dosyası Gazebo'yu, robotu, ROS-Gazebo bridge bağlantılarını,
engelden kaçma node'unu ve kayıtlı RViz ayarlarını birlikte başlatır.

## Robotu manuel hareket ettirme

İleri hareket:

```bash
ros2 topic pub --rate 10 /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.3}, angular: {z: 0.0}}"
```

Robotu durdurma:

```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

## ROS topic'leri

| Topic | Mesaj tipi | Yön | Açıklama |
|---|---|---|---|
| `/cmd_vel` | `geometry_msgs/msg/Twist` | ROS -> Gazebo | Hareket komutu |
| `/odom` | `nav_msgs/msg/Odometry` | Gazebo -> ROS | Tekerlek odometrisi |
| `/tf` | `tf2_msgs/msg/TFMessage` | Gazebo -> ROS | Koordinat dönüşümleri |
| `/scan` | `sensor_msgs/msg/LaserScan` | Gazebo -> ROS | LiDAR mesafe verileri |
| `/camera/image_raw` | `sensor_msgs/msg/Image` | Gazebo -> ROS | Ön kamera görüntüsü |
| `/camera/camera_info` | `sensor_msgs/msg/CameraInfo` | Gazebo -> ROS | Kamera kalibrasyon bilgisi |
| `/imu` | `sensor_msgs/msg/Imu` | Gazebo -> ROS | IMU yönelim, açısal hız ve ivme verisi |
| `/joint_states` | `sensor_msgs/msg/JointState` | Gazebo -> ROS | Teker eklem açıları |

Aktif topic'leri kontrol etmek için:

```bash
ros2 topic list
ros2 topic echo /scan
ros2 topic echo /camera/image_raw
ros2 topic echo /odom
ros2 topic echo /imu
```

## Engelden kaçma davranışı

`robot_behavior/avoid_obstacles.py` node'u `/scan` topic'ine abone olur ve
`/cmd_vel` üzerinden hareket komutu yayınlar.

- En yakın geçerli LiDAR mesafesi `0.60 m` değerinden küçükse robot döner.
- Engel yoksa robot `0.25 m/s` hızla ileri hareket eder.

## ROS-Gazebo entegrasyonu

`ros_gz_bridge`, ROS topic'leri ile Gazebo Transport topic'leri arasındaki
mesaj dönüşümünü sağlar. Mevcut bridge bağlantıları şunlardır:

```text
/cmd_vel
/odom
/tf
/clock
/scan
/camera/image_raw
/camera/camera_info
/imu
/joint_states
```

## Paketler

- `robot_description`: URDF/Xacro robot modeli.
- `robot_gazebo`: Gazebo dünyası, simülasyon launch dosyası ve bridge'ler.
- `robot_behavior`: Sensör tabanlı engelden kaçma node'u.
- `robot_bringup`: Tüm sistemi başlatan birleşik launch dosyası.

## Mevcut durum

- Özgün URDF/Xacro robot modeli: tamamlandı
- Diferansiyel sürüş Gazebo plugin'i: tamamlandı
- ROS-Gazebo bridge: tamamlandı
- LiDAR ve ön kamera: entegre edildi
- LiDAR tabanlı engelden kaçma: entegre edildi
- RViz otomatik başlatma ve kayıtlı ayarlar: entegre edildi
- IMU sensörü: entegre edildi 
- Temas sensörü: iki kişilik grup için isteğe bağlı

## Final projesi: haritalama ve navigasyon

Aşağıdaki komutlar ROS 2 Lyrical ve Gazebo Jetty ortamı içindir. `rosdep` ile
bağımlılıkları kurup projeyi derleyin:

```bash
source /opt/ros/lyrical/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

### Haritalama

```bash
ros2 launch robot_navigation mapping.launch.py
```

Başka bir terminalde `source /opt/ros/lyrical/setup.bash` ve
`source install/setup.bash` komutlarından sonra:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
ros2 run nav2_map_server map_saver_cli -f src/robot_navigation/maps/my_map --ros-args -p use_sim_time:=true
```

Robotu odalarda dolaştırıp RViz'deki haritayı takip edin; kaydetme komutunu ayrı
bir terminalde çalıştırın. Harita dosyalarını kaydettikten sonra haritalama
sistemini kapatın. Kaydedilen harita ve world aynı ortamı temsil etmelidir.

### Konumlama ve navigasyon

```bash
ros2 launch robot_navigation navigation.launch.py
```

Bu mod kayıtlı haritayı, AMCL'yi ve Nav2'yi açar; SLAM başlatmaz.
RViz'de başlangıç pozunu gerektiğinde `2D Pose Estimate` ile düzeltin.
`2D Goal Pose` aracıyla boş ve erişilebilir bir noktaya hedef verin; hedefe
ulaştığında diğer iki hedefi de sırayla aynı şekilde gönderin. RViz'deki
Global Plan, Local Plan, Global Costmap ve Local Costmap katmanlarını izleyin.

**Doğru başlangıç konumu gözlemi:** Gazebo ve RViz'in yan yana gösterildiği
görüntüde robot, her iki görünümde de ortamın alt kısmında ve aynı iç duvarın
solunda görülmektedir. RViz'de kayıtlı harita ve costmap katmanları açıktır.
Bu tek görüntü, konum tahmininin hareket sırasında yakınsadığını veya LiDAR
noktalarının tüm duvarlarla tam örtüştüğünü tek başına kanıtlamaz; bu kontroller
robot hareket ettirilerek ayrıca yapılmalıdır.


**Hareket sonrası gözlem:** Robot ilerledikten sonra Gazebo ve RViz'de yine
aynı iç duvarın solunda görünmektedir. RViz'de parçacıklar robot çevresinde
toplanmış, LiDAR noktalarının bir kısmı haritadaki duvarlara yakın görünmüştür.
Tek bir görüntüyle yakınsamanın zaman içindeki seyri ve konum hatası ölçülemez.


**Yanlış konum testi:** `2D Pose Estimate` ile bilerek yanlış ama harita içindeki
boş bir poz seçin. Parçacık bulutunu ve LiDAR-duvar hizasını gözleyin; güvenli
bir alanda robotu yavaşça hareket ettirip veya döndürüp tahmini izleyin.
AMCL her yanlış pozdan kendiliğinden toparlanmayabilir; düzelmezse gerçek
konuma yakın yeniden başlangıç pozu verin. İlk durum, sonuç ve gerekli
müdahaleyi ekran görüntüleriyle raporlayın. Manuel teleop ve Nav2 aynı anda
hız komutu göndermemeli; aktif bir navigasyon hedefi varken teleop çalıştırmayın.

**Yanlış konum testi gözlemi:** Gönderilen görüntüde Gazebo'da robot ortamın
alt kısmında, RViz'deki tahmini ise sol üst bölgededir. Parçacıklar geniş bir
alana dağılmış ve LiDAR noktaları haritadaki duvarlarla belirgin biçimde
uyuşmamıştır. Bu görüntüde konum tahmini henüz doğru konumla örtüşmemektedir;
ilk görüntü robot hareket ettirilmeden önce alınmıştır.


**Yanlış başlangıçtan hareket sonrası:** Robot hareket ettirildikten sonra
parçacıklar daha dar bir bölgede toplanmış görünse de LiDAR noktaları haritanın
duvarlarıyla belirgin biçimde örtüşmemiştir. Bu denemede doğru konuma
yakınsama doğrulanamamıştır. Gerçek konuma ve yöne yakın yeniden başlangıç pozu
verildiğinde toparlanma olup olmadığı ayrıca test edilmelidir.


**Elle düzeltme sonrası:** RViz'de `2D Pose Estimate` ile Gazebo'daki gerçek
konuma ve yöne yakın bir başlangıç tahmini verildi. Ardından robot klavye ile
döndürülüp hareket ettirildi. Sonraki görüntüde LiDAR noktaları önceki yanlış
tahmine göre haritadaki duvar ve engellerle daha iyi örtüşmektedir. Bu denemede
yanlış tahminden kendiliğinden toparlanma gözlenmemiş, elle başlangıç tahmini
ve sonrasındaki hareketin ardından hizalama iyileşmiştir. Ayrı bir ölçüm
yapılmadığından bu iki adımın katkıları ayrı ayrı belirlenememiştir; görüntü
hassas bir konum hatası ölçümü sağlamamaktadır.


**Üç hedef testi - görüntü kayıtları:** Üç görüntüde robot farklı konumlarda,
Gazebo ve RViz'de benzer bölgelerde görülmektedir. Costmap katmanları ve rota
çizgileri görüntülerde yer almaktadır. Testi yapan kişinin gözlemine göre robot,
RViz'den sırayla verilen üç hedefin her birine ulaşarak durmuştur. Görüntüler
tek başına her planın güncel olduğunu veya hedefe varış durumunu kanıtlamaz.

- [Hedef 1 görüntüsü](docs/images/hedef1.png)
- [Hedef 2 görüntüsü](docs/images/hedef2.png)
- [Hedef 3 görüntüsü](docs/images/hedef3.png)

**Yeni engel testi:** Harita kaydedildikten sonra navigasyon çalışırken başka
bir terminalden aşağıdaki komutu çalıştırın. `-x` ve `-y` Gazebo dünya
koordinatlarıdır; engeli önceden seçilmiş yol üzerindeki boş bir noktaya,
robotun ve diğer cisimlerin içine gelmeyecek şekilde yerleştirin. Gerekirse
rakamları değiştirin. Engelin haritada bulunmadığını ve robotun yerel costmap
üzerinden tepkisini Gazebo ve RViz'de kaydedin.

```bash
source /opt/ros/lyrical/setup.bash
source install/setup.bash
ros2 run ros_gz_sim create -world obstacle_world -name new_obstacle \
  -file "$(ros2 pkg prefix robot_navigation)/share/robot_navigation/models/new_obstacle.sdf" \
  -x -3.0 -y 1.2 -z 0.3
```

Bu test gerçek bir kaçınma gözlemlenmedikçe tamamlanmış sayılmaz. Engel çok
yakında veya geçidi tamamen kapatıyorsa robot durabilir ya da farklı bir rota
arayabilir. Yerel planın engel çevresinde değişimini ve hedefe erişimi gösterin.

**Yeni engel testi görüntüleri:** Gazebo'da turuncu engel robotun yakınında
görülmektedir; RViz'de karşılık gelen bölgede lidar noktaları ve costmap alanı
görünmektedir. Testi yapan kişinin gözlemine göre robot engelin etrafından
otonom olarak geçip hedefine ulaşmıştır. İkinci görüntü robotu engelin diğer
tarafında gösterir; iki sabit görüntü geçişin tamamını tek başına göstermez.

- [Yeni engel: ilk görüntü](docs/images/yeni_engel1.png)
- [Yeni engel: ikinci görüntü](docs/images/yeni_engel2.png)

**TF ve zaman:** `ros2 run rqt_tf_tree rqt_tf_tree` ile
`map → odom → base_link → lidar_link` zincirini kontrol edip ekran görüntüsü
alın. Nav2, SLAM, robot_state_publisher, bridge ve RViz simülasyon zamanıyla
çalışacak şekilde ayarlanmıştır. Çalışan düğümlerde `ros2 param get /amcl
use_sim_time` gibi komutlarla da doğrulayın.

`rqt_tf_tree` kurulu değilse bağımlılıkları yukarıdaki `rosdep install`
komutuyla kurun. Navigasyon açıkken temel kontroller:

```bash
ros2 lifecycle get /amcl
ros2 lifecycle get /controller_server
ros2 lifecycle get /planner_server
ros2 lifecycle get /bt_navigator
ros2 param get /amcl use_sim_time
ros2 param get /controller_server use_sim_time
ros2 topic echo /clock --once
```

Lifecycle düğümlerinin `active` durumda olması ve `/clock` değerinin yayınlanması
beklenir. TF ağacını ve diğer düğümlerin `use_sim_time` değerini de ayrıca
kontrol edin. Yerel plan, robot hedefe giderken MPPI'nin
`/controller_server/optimal_path` topic'inden gösterilir.

### Rapor ve gösterim için kanıtlar

- Haritalama sırasında ve kaydedilen haritada RViz görüntüleri.
- Doğru ve yanlış başlangıç pozu, parçacık bulutu ve yanlış poz testinin sonucu.
- Üç hedefin sıralı gösterimi; her hedefe ulaşılıp ulaşılmadığı.
- Haritada olmayan yeni engel, yerel costmap ve robotun gerçek tepkisi.
- TF ağacı ekran görüntüsü ve grup üyelerinin katkı tablosu.

Bu sonuçlar simülasyonda gözlenip kaydedilmeden başarılı sayılmamalıdır. Canlı
sunum için aynı adımları içeren bir yedek video da hazırlayın.

### Seçimler ve parametreler

- Haritalama: `slam_toolbox`; konumlama: Nav2 AMCL; planlama: Nav2 NavFn;
  yerel kontrol: Nav2 MPPI. Paketler `robot_navigation` launch dosyalarında
  bir araya getirilir.
- Gövde yaklaşık 0.50 × 0.35 m olduğundan costmap'lerde güvenlik payıyla
  dairesel yarıçap 0.32 m, inflation mesafesi 0.50 m seçilmiştir.
- Global costmap `map`, yerel costmap `odom`, robot çerçevesi `base_link`,
  LiDAR kaynağı `/scan`; her iki costmap yeni engelleri LiDAR'dan işaretler.
- Diferansiyel sürüş için ileri hız 0.25 m/s, geri hız 0.15 m/s, açısal hız
  0.8 rad/s ile sınırlandırıldı. Gazebo bridge `Twist` kullandığından Nav2 hız
  hattında damgasız komutlar seçildi.
- Bu değerler başlangıç ayarlarıdır; gerçek simülasyon sonuçlarına göre güvenli
  geçiş, engel algılama ve hedefe erişim test edilerek ayarlanmalıdır.
