# Laporan Challenge Materi 10 - Level 1

**Nama:** [ISI]  
**NIM:** 2410010272  
**Kelas:** [ISI]  
**Level:** 1  

## 1. Arsitektur sistem

Wokwi ESP32 (DHT22 + LED) -- MQTT publish suhu --> broker.emqx.io:1883 --> Node-RED Dashboard gauge.  
Node-RED ui_switch -- MQTT perintah LED --> broker.emqx.io:1883 --> ESP32 GPIO2 -- status LED --> Node-RED ui_text.  


## 2. Topik MQTT

- `iot/2410010272/sensor/suhu` (ESP32 ke dashboard)
- `iot/2410010272/aktuator/led` (dashboard ke ESP32)
- `iot/2410010272/status/led` (ESP32 ke dashboard)


## 3. Bukti Serial Monitor Wokwi

[ISI screenshot asli setelah pengujian]

## 4. Bukti Dashboard Node-RED

[ISI screenshot asli setelah pengujian]

## 5. Kendala dan solusi

[ISI masalah nyata yang dialami dan perbaikannya; jangan mengklaim hasil yang belum diuji]

## 6. Link proyek Wokwi Level 1

[ISI URL Wokwi setelah menyimpan proyek ke akun]

## 7. Verifikasi

- [ ] MQTT terhubung ke broker.emqx.io:1883
- [ ] Suhu terbit tiap 5 detik
- [ ] Gauge 0–50°C berubah
- [ ] LED ON/OFF GPIO2 dan feedback cocok
