[TR — Türkçe](#tr) | [EN — English](#en)

<a id="en"></a>

# VLAN, RIPv2 and ACL

A RIP version 2 and ACL lab connecting two routers, two switches, four computers, and one server across five VLANs.

![VLAN, RIP and ACL topology](images/topology.png)

| Device | VLAN | IP address | Gateway |
| --- | --- | --- | --- |
| PC0 | 10 | `192.168.1.11/24` | `192.168.1.1` |
| PC1 | 20 | `192.168.2.11/24` | `192.168.2.1` |
| PC2 | 30 | `192.168.3.11/24` | `192.168.3.1` |
| PC3 | 40 | `192.168.4.11/24` | `192.168.4.1` |
| Server0 | 50 | `192.168.5.11/24` | `192.168.5.1` |

## Access policy

- PC1 is denied HTTP/HTTPS access to the server.
- PC2 is denied FTP access to the server.
- PC3 is denied communication with PC1 and PC2.
- Permit rules allow traffic outside these restrictions.

ACLs are applied inbound on the router subinterface of the source VLAN. HTTP, HTTPS, and FTP services are enabled on the server. FTP lab account: **cisco / cisco**.

Device configurations are available in [configs/](configs/).

## Scenario and objectives

This section defines the technical scope implemented in the current network file.

### Network configuration

1. Place users in VLAN10, VLAN20, VLAN30, and VLAN40; place the server in VLAN50.
2. Assign the server’s Switch1 port to VLAN50.
3. Configure the Switch1–Router1 link as a trunk.
4. Configure 802.1Q subinterfaces and IP addresses for VLAN30, VLAN40, and VLAN50 on Router1.
5. Enable the required interfaces.
6. Use RIPv2 between the two routers.

### Access policy

| Source | Destination | Traffic | Target behavior |
| --- | --- | --- | --- |
| PC1 | Server | HTTP, HTTPS | Deny |
| PC2 | Server | FTP | Deny |
| PC3 | PC1, PC2 | All communication | Deny |
| Other | Other | Traffic outside the rules above | Allow |

## Verification

**11 live checks** in Cisco Packet Tracer **8.2.2** produced the expected results. Successful access is the criterion for allow tests; blocked access is the criterion for deny tests.

### Live tests

| Source | Destination | Protocol | Expected | Result | Evidence |
| --- | --- | --- | --- | --- | --- |
| PC0 | `192.168.5.11` | ICMP | Allow | Passed | [Output](tests/PC0-ping-192.168.5.11.txt) |
| PC3 | `192.168.2.11` | ICMP | Deny | Passed | [Output](tests/PC3-ping-192.168.2.11.txt) |
| PC3 | `192.168.3.11` | ICMP | Deny | Passed | [Output](tests/PC3-ping-192.168.3.11.txt) |
| PC3 | `192.168.1.11` | ICMP | Allow | Passed | [Output](tests/PC3-ping-192.168.1.11.txt) |
| PC0 | `http://192.168.5.11` | HTTP | Allow | Passed | [Output](tests/PC0-http-192.168.5.11.txt) |
| PC1 | `http://192.168.5.11` | HTTP | Deny | Passed | [Output](tests/PC1-http-192.168.5.11.txt) |
| PC1 | `https://192.168.5.11` | HTTPS | Deny | Passed | [Output](tests/PC1-https-192.168.5.11.txt) |
| PC0 | `https://192.168.5.11` | HTTPS | Allow | Passed | [Output](tests/PC0-https-192.168.5.11.txt) |
| PC2 | `http://192.168.5.11` | HTTP | Allow | Passed | [Output](tests/PC2-http-192.168.5.11.txt) |
| PC1 | `192.168.5.11` | FTP login + directory listing | Allow | Passed | [Output](tests/PC1-ftp-192.168.5.11.txt) |
| PC2 | `192.168.5.11` | FTP | Deny | Passed | [Output](tests/PC2-ftp-192.168.5.11.txt) |


### Repeating the tests
On PC0, open `http://192.168.5.11` and `https://192.168.5.11` in Web Browser; the same addresses should time out on PC1. On PC1, run `ftp 192.168.5.11` and use `cisco` / `cisco`; `dir` lists the directory and `quit` closes the session. The same FTP connection should be blocked on PC2. PC3’s pings to PC1/PC2 should be blocked, while its ping to PC0 should succeed.

---

[TR — Türkçe](#tr) | [EN — English](#en)

<a id="tr"></a>

# VLAN, RIPv2 ve ACL

İki router, iki switch, dört bilgisayar ve bir sunucuyu beş VLAN üzerinde birleştiren RIP version 2 ve ACL laboratuvarı.

![VLAN, RIP ve ACL topolojisi](images/topology.png)

| Cihaz | VLAN | IP adresi | Ağ geçidi |
| --- | --- | --- | --- |
| PC0 | 10 | `192.168.1.11/24` | `192.168.1.1` |
| PC1 | 20 | `192.168.2.11/24` | `192.168.2.1` |
| PC2 | 30 | `192.168.3.11/24` | `192.168.3.1` |
| PC3 | 40 | `192.168.4.11/24` | `192.168.4.1` |
| Server0 | 50 | `192.168.5.11/24` | `192.168.5.1` |

## Erişim politikası

- PC1'in sunucuya HTTP/HTTPS erişimi engellenir.
- PC2'nin sunucuya FTP erişimi engellenir.
- PC3'ün PC1 ve PC2 ile iletişimi engellenir.
- Bu kuralların dışındaki trafik için izin tanımları bulunur.

ACL'ler kaynak VLAN'ın router alt arayüzünde giriş yönünde uygulanır. Sunucunun HTTP, HTTPS ve FTP servisleri açıktır. FTP laboratuvar hesabı: **cisco / cisco**.

Cihaz yapılandırmaları [configs/](configs/) klasöründedir.

## Senaryo ve hedefler

Bu bölüm, mevcut ağ dosyasında uygulanan teknik kapsamı tanımlar.

### Ağ yapılandırması

1. Kullanıcıları VLAN10, VLAN20, VLAN30 ve VLAN40; sunucuyu VLAN50 içinde ele almak.
2. Sunucunun Switch1 portunu VLAN50'ye atamak.
3. Switch1–Router1 bağlantısını trunk olarak yapılandırmak.
4. Router1 üzerinde VLAN30, VLAN40 ve VLAN50 için 802.1Q alt arayüzlerini ve IP adreslerini tanımlamak.
5. Gerekli arayüzleri etkinleştirmek.
6. İki router arasında RIPv2 kullanmak.

### Erişim politikası

| Kaynak | Hedef | Trafik | Hedef davranış |
| --- | --- | --- | --- |
| PC1 | Sunucu | HTTP, HTTPS | Engelle |
| PC2 | Sunucu | FTP | Engelle |
| PC3 | PC1, PC2 | Tüm iletişim | Engelle |
| Diğer | Diğer | Yukarıdaki kuralların dışında kalan trafik | İzin ver |

## Doğrulama

Cisco Packet Tracer **8.2.2** üzerinde **11 canlı kontrol** beklenen sonucu verdi. İzin testlerinde erişim, engel testlerinde erişimin kesilmesi başarı ölçütüdür.

### Canlı testler

| Kaynak | Hedef | Protokol | Beklenen | Sonuç | Kanıt |
| --- | --- | --- | --- | --- | --- |
| PC0 | `192.168.5.11` | ICMP | İzin | Geçti | [Çıktı](tests/PC0-ping-192.168.5.11.txt) |
| PC3 | `192.168.2.11` | ICMP | Engel | Geçti | [Çıktı](tests/PC3-ping-192.168.2.11.txt) |
| PC3 | `192.168.3.11` | ICMP | Engel | Geçti | [Çıktı](tests/PC3-ping-192.168.3.11.txt) |
| PC3 | `192.168.1.11` | ICMP | İzin | Geçti | [Çıktı](tests/PC3-ping-192.168.1.11.txt) |
| PC0 | `http://192.168.5.11` | HTTP | İzin | Geçti | [Çıktı](tests/PC0-http-192.168.5.11.txt) |
| PC1 | `http://192.168.5.11` | HTTP | Engel | Geçti | [Çıktı](tests/PC1-http-192.168.5.11.txt) |
| PC1 | `https://192.168.5.11` | HTTPS | Engel | Geçti | [Çıktı](tests/PC1-https-192.168.5.11.txt) |
| PC0 | `https://192.168.5.11` | HTTPS | İzin | Geçti | [Çıktı](tests/PC0-https-192.168.5.11.txt) |
| PC2 | `http://192.168.5.11` | HTTP | İzin | Geçti | [Çıktı](tests/PC2-http-192.168.5.11.txt) |
| PC1 | `192.168.5.11` | FTP giriş + dizin listesi | İzin | Geçti | [Çıktı](tests/PC1-ftp-192.168.5.11.txt) |
| PC2 | `192.168.5.11` | FTP | Engel | Geçti | [Çıktı](tests/PC2-ftp-192.168.5.11.txt) |


### Testleri tekrar çalıştırma
PC0 Web Browser üzerinden `http://192.168.5.11` ve `https://192.168.5.11` açılabilir; aynı adresler PC1'de zaman aşımına uğramalıdır. PC1'de `ftp 192.168.5.11` komutuyla `cisco` / `cisco` hesabı kullanılır; `dir` dizin listesini gösterir, `quit` oturumu kapatır. Aynı FTP bağlantısı PC2'de engellenmelidir. PC3'ün PC1/PC2'ye pingleri engellenirken PC0'a pingi çalışmalıdır.
