# EcoThrottle-Wokwi

link project wokwi: https://wokwi.com/projects/483541954172645377

ECO-THROTTLE adalah simulasi unit informasi pengemudi dan proteksi arus berlebih (over current) untuk kendaraan listrik hemat energi KHAD TEAM UMY. Pada mobil hemat energi kategori listrik (Kontes Mobil Hemat Energi), bukaan pedal gas (throttle) menentukan besarnya arus listrik yang ditarik motor dari baterai. Arus yang terlalu tinggi dapat memicu panas berlebih, mempercepat degradasi baterai, serta memboroskan energi yang seharusnya dipakai untuk menempuh jarak sejauh mungkin.
Karena simulasi dijalankan sepenuhnya di browser menggunakan Wokwi Simulator tanpa baterai maupun sensor arus fisik, besarnya arus baterai dihitung secara matematis dari bukaan throttle dengan model arus puncak 30,0 A (di throttle 100%) disertai efek lag bertahap untuk meniru inersia motor listrik. Seluruh logika sistem ditulis dengan pemrograman Arduino (C++) pada ESP32 dengan struktur kode modular dan penjadwalan non-blocking berbasis millis().

Komponen Perangkat Keras (Simulasi) & Pustaka Wokwi

Komponen / Library
Antarmuka
Peran dalam Sistem
ESP32 DevKit v4
Micro-USB (5 V)
Mikrokontroler utama: membaca ADC 12-bit, menghitung arus & logika histeresis, mengatur OLED, buzzer, dan telemetry Serial.
Potensiometer
Analog ADC1 (GPIO 34)
Mewakili bukaan pedal gas (throttle) dengan tegangan suplai 3,3 V agar rentang ADC akurat di skala 0–4095.
OLED SSD1306 128×64
I2C (0x3C)
Menampilkan persentase throttle, bar visual, arus baterai (A), banner peringatan, grafik sparkline, serta statistik PK dan OC.
Buzzer Pasif (Piezo)
Output PWM (GPIO 18)
Memberikan alarm suara putus-putus pada frekuensi 2.000 Hz hanya ketika status over current aktif.
Adafruit GFX & SSD1306
libraries.txt
Dua library wajib di Wokwi untuk inisialisasi komunikasi I2C serta rendering teks, bangun geometri, dan grafik piksel pada OLED.


<img width="652" height="540" alt="Screenshot 2026-12-19 222529" src="https://github.com/user-attachments/assets/d2a06ca3-83e8-4283-a52c-17402c7bfe53" />

. Pembacaan & Filter Throttle: Potensiometer dibaca melalui pin ADC1 GPIO 34 (resolusi 12-bit, nilai 0–4095). Untuk menghilangkan derau listrik dan getaran nilai (jitter), kode memakai buffer moving average berisi 12 sampel. Ujung pembacaan diberi deadzone (≤ 60 dikunci ke 0% dan ≥ 4035 dikunci ke 100%) agar titik nol dan bukaan penuh mudah dicapai.

 Simulasi Arus Baterai & Efek Inersia: Bukaan throttle dipetakan ke arus target linear I_target = (throttle% / 100) × 30,0 A. Arus aktual simulasi tidak melonjak seketika, melainkan diperbarui setiap 20 ms memakai persamaan pelambatan orde satu: I += (I_target − I) × 0,06. Ketika throttle 0% dan arus turun di bawah 0,05 A, nilai dikunci tepat ke 0,0 A.
   
 Proteksi Over Current dengan Histeresis: Flag proteksi aktif hanya saat arus melewati 25,0 A (sekitar 83% bukaan throttle). Setiap kali status berubah dari NORMAL ke OVER CURRENT, counter insiden (overCurrentCount) bertambah tepat satu kali. Status bahaya baru kembali mati setelah arus benar-benar turun di bawah 22,0 A sehingga tidak terjadi alarm berkedip cepat (chattering) di sekitar ambang batas.
 
  Kendali Keluaran Paralel (Non-Blocking): Buzzer pasif memerlukan sinyal gelombang kotak berfrekuensi (PWM melalui fungsi tone() pada 2.000 Hz) agar membran bergetar, bukan sekadar logika HIGH DC. Seluruh tugas—sampling ADC, perekaman buffer grafik, kedip banner, bunyi beep, pembaruan OLED, dan cetak CSV—dijalankan terpisah memakai perbandingan selisih millis() sehingga tidak saling menghambat.


<img width="637" height="470" alt="Screenshot 2026-12-16 121127" src="https://github.com/user-attachments/assets/b5917419-9af5-44a0-85e7-4cf3e1f462ac" />


  <img width="976" height="566" alt="Screenshot 2026-12-19 222346" src="https://github.com/user-attachments/assets/9c3faaf1-70ba-4153-b978-c907644a61cf" />




