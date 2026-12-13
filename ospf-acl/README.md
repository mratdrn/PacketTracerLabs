[TR — Türkçe](#tr) | [EN — English](#en)

<a id="en"></a>

# OSPF and Service-Based ACLs

An OSPF Area 0 and service-based ACL lab with three routers, four user VLANs, and a central server network.

![OSPF and access control topology](images/topology.png)

| Segment | Network / address |
| --- | --- |
| VLAN10 | `192.168.10.0/24` |
| VLAN20 | `192.168.20.0/24` |
| VLAN30 | `192.168.30.0/24` |
| VLAN40 | `192.168.40.0/24` |
| Router0–Router2 | `172.16.0.0/16` |
| Router1–Router2 | `172.17.0.0/16` |
| Server0 | `208.67.223.42/30` |

## Access policy

- Access between VLAN10 and VLAN20 is blocked.
- VLAN30 is denied access to the server.
- VLAN40 is allowed HTTP and ICMP access to the server; other traffic is blocked.
- VLAN20 is allowed access to the server through FTP control and passive data ports; HTTP, HTTPS, and ICMP access is blocked.

User-facing and server-facing interfaces are passive for OSPF; router links are active. ACLs are applied inbound on the relevant user subinterface. FTP lab account: **cisco / cisco**.

Device configurations are available in [configs/](configs/).

## Scenario and objectives

This section defines the technical scope implemented in the current network file.

### Network and routing

1. Use `192.168.10.0/24`, `192.168.20.0/24`, `192.168.30.0/24`, and `192.168.40.0/24` for VLAN10, VLAN20, VLAN30, and VLAN40 respectively.
2. Assign computer ports to the appropriate VLANs; configure the required trunks and router subinterfaces.
3. Assign computers valid IP addresses from their own subnets and appropriate gateways.
4. Use OSPF Area 0 on all routers and advertise the required networks.
5. Use passive-interface settings to prevent unnecessary OSPF messages on internal user networks.
6. Restrict access to the server at `208.67.223.42/30` according to the policy below.

### Access policy

| Source | Destination | Traffic | Target behavior |
| --- | --- | --- | --- |
| VLAN10 | VLAN20 | All communication | Deny |
| VLAN20 | VLAN10 | All communication | Deny |
| VLAN30 | Server | All communication | Deny |
| VLAN40 | Server | HTTP, ICMP | Allow |
| VLAN40 | Server | Other traffic | Deny |
| VLAN20 | Server | FTP control TCP 21 and passive data TCP 1024–65535 | Allow |
| VLAN20 | Server | Traffic outside the allow list above | Deny |


## Verification

**13 live checks** in Cisco Packet Tracer **8.2.2** produced the expected results. Successful access is the criterion for allow tests; blocked access is the criterion for deny tests.

### Live tests

| Source | Destination | Protocol | Expected | Result | Evidence |
| --- | --- | --- | --- | --- | --- |
| PC0 | `192.168.20.10` | ICMP | Deny | Passed | [Output](tests/PC0-ping-192.168.20.10.txt) |
| PC2 | `192.168.10.10` | ICMP | Deny | Passed | [Output](tests/PC2-ping-192.168.10.10.txt) |
| PC4 | `208.67.223.42` | ICMP | Deny | Passed | [Output](tests/PC4-ping-208.67.223.42.txt) |
| PC4 | `192.168.40.10` | ICMP | Allow | Passed | [Output](tests/PC4-ping-192.168.40.10.txt) |
| PC6 | `208.67.223.42` | ICMP | Allow | Passed | [Output](tests/PC6-ping-208.67.223.42.txt) |
| PC2 | `208.67.223.42` | ICMP | Deny | Passed | [Output](tests/PC2-ping-208.67.223.42.txt) |
| PC0 | `208.67.223.42` | ICMP | Allow | Passed | [Output](tests/PC0-ping-208.67.223.42.txt) |
| PC6 | `http://208.67.223.42` | HTTP | Allow | Passed | [Output](tests/PC6-http-208.67.223.42.txt) |
| PC6 | `https://208.67.223.42` | HTTPS | Deny | Passed | [Output](tests/PC6-https-208.67.223.42.txt) |
| PC4 | `http://208.67.223.42` | HTTP | Deny | Passed | [Output](tests/PC4-http-208.67.223.42.txt) |
| PC2 | `http://208.67.223.42` | HTTP | Deny | Passed | [Output](tests/PC2-http-208.67.223.42.txt) |
| PC2 | `208.67.223.42` | FTP login + directory listing | Allow | Passed | [Output](tests/PC2-ftp-208.67.223.42.txt) |
| PC6 | `208.67.223.42` | FTP | Deny | Passed | [Output](tests/PC6-ftp-208.67.223.42.txt) |


### Repeating the tests
On PC6, `http://208.67.223.42` and ping to the server should work; HTTPS and FTP should be blocked. On PC2, run `ftp 208.67.223.42` with `cisco` / `cisco`; `dir` retrieves the listing over a passive data connection. PC2’s HTTP and ICMP access should be blocked. PC4 should be unable to reach the server but should be able to reach PC6.

---

[TR — Türkçe](#tr) | [EN — English](#en)

<a id="tr"></a>

# OSPF ve Servis Bazlı ACL

Üç router, dört kullanıcı VLAN'ı ve merkezi sunucu ağı üzerinde OSPF Area 0 ve servis bazlı ACL laboratuvarı.

![OSPF ve erişim denetimi topolojisi](images/topology.png)

| Bölüm | Ağ / adres |
| --- | --- |
| VLAN10 | `192.168.10.0/24` |
| VLAN20 | `192.168.20.0/24` |
| VLAN30 | `192.168.30.0/24` |
| VLAN40 | `192.168.40.0/24` |
| Router0–Router2 | `172.16.0.0/16` |
| Router1–Router2 | `172.17.0.0/16` |
| Server0 | `208.67.223.42/30` |

## Erişim politikası

- VLAN10 ve VLAN20 arasında erişim engellenir.
- VLAN30'un sunucuya erişimi engellenir.
- VLAN40'ın sunucuya HTTP ve ICMP erişimine izin verilir; diğer trafik engellenir.
- VLAN20'nin sunucuya FTP kontrol ve pasif veri portları üzerinden erişimine izin verilir; HTTP, HTTPS ve ICMP erişimi engellenir.

Kullanıcı ve sunucu arayüzleri OSPF için passive; router bağlantıları aktif olarak ayarlanmıştır. ACL'ler ilgili kullanıcı alt arayüzünde giriş yönünde uygulanır. FTP laboratuvar hesabı: **cisco / cisco**.

Cihaz yapılandırmaları [configs/](configs/) klasöründedir.

## Senaryo ve hedefler

Bu bölüm, mevcut ağ dosyasında uygulanan teknik kapsamı tanımlar.

### Ağ ve yönlendirme

1. VLAN10, VLAN20, VLAN30 ve VLAN40 için sırasıyla `192.168.10.0/24`, `192.168.20.0/24`, `192.168.30.0/24` ve `192.168.40.0/24` ağlarını kullanmak.
2. Bilgisayar portlarını ilgili VLAN'lara atamak; gerekli trunk ve router alt arayüzlerini yapılandırmak.
3. Bilgisayarlara kendi alt ağlarından geçerli IP adresleri ve uygun ağ geçitleri atamak.
4. Tüm router'larda OSPF Area 0 kullanmak ve gerekli ağları duyurmak.
5. İç kullanıcı ağlarına gereksiz OSPF mesajları gönderilmesini passive-interface ayarlarıyla önlemek.
6. `208.67.223.42/30` adresli sunucuya erişimi aşağıdaki politikaya göre sınırlandırmak.

### Erişim politikası

| Kaynak | Hedef | Trafik | Hedef davranış |
| --- | --- | --- | --- |
| VLAN10 | VLAN20 | Tüm iletişim | Engelle |
| VLAN20 | VLAN10 | Tüm iletişim | Engelle |
| VLAN30 | Sunucu | Tüm iletişim | Engelle |
| VLAN40 | Sunucu | HTTP, ICMP | İzin ver |
| VLAN40 | Sunucu | Diğer trafik | Engelle |
| VLAN20 | Sunucu | FTP kontrolü TCP 21 ve pasif veri TCP 1024–65535 | İzin ver |
| VLAN20 | Sunucu | Yukarıdaki izin listesinin dışındaki trafik | Engelle |


## Doğrulama

Cisco Packet Tracer **8.2.2** üzerinde **13 canlı kontrol** beklenen sonucu verdi. İzin testlerinde erişim, engel testlerinde erişimin kesilmesi başarı ölçütüdür.

### Canlı testler

| Kaynak | Hedef | Protokol | Beklenen | Sonuç | Kanıt |
| --- | --- | --- | --- | --- | --- |
| PC0 | `192.168.20.10` | ICMP | Engel | Geçti | [Çıktı](tests/PC0-ping-192.168.20.10.txt) |
| PC2 | `192.168.10.10` | ICMP | Engel | Geçti | [Çıktı](tests/PC2-ping-192.168.10.10.txt) |
| PC4 | `208.67.223.42` | ICMP | Engel | Geçti | [Çıktı](tests/PC4-ping-208.67.223.42.txt) |
| PC4 | `192.168.40.10` | ICMP | İzin | Geçti | [Çıktı](tests/PC4-ping-192.168.40.10.txt) |
| PC6 | `208.67.223.42` | ICMP | İzin | Geçti | [Çıktı](tests/PC6-ping-208.67.223.42.txt) |
| PC2 | `208.67.223.42` | ICMP | Engel | Geçti | [Çıktı](tests/PC2-ping-208.67.223.42.txt) |
| PC0 | `208.67.223.42` | ICMP | İzin | Geçti | [Çıktı](tests/PC0-ping-208.67.223.42.txt) |
| PC6 | `http://208.67.223.42` | HTTP | İzin | Geçti | [Çıktı](tests/PC6-http-208.67.223.42.txt) |
| PC6 | `https://208.67.223.42` | HTTPS | Engel | Geçti | [Çıktı](tests/PC6-https-208.67.223.42.txt) |
| PC4 | `http://208.67.223.42` | HTTP | Engel | Geçti | [Çıktı](tests/PC4-http-208.67.223.42.txt) |
| PC2 | `http://208.67.223.42` | HTTP | Engel | Geçti | [Çıktı](tests/PC2-http-208.67.223.42.txt) |
| PC2 | `208.67.223.42` | FTP giriş + dizin listesi | İzin | Geçti | [Çıktı](tests/PC2-ftp-208.67.223.42.txt) |
| PC6 | `208.67.223.42` | FTP | Engel | Geçti | [Çıktı](tests/PC6-ftp-208.67.223.42.txt) |


### Testleri tekrar çalıştırma
PC6'da `http://208.67.223.42` ve sunucuya ping çalışmalı; HTTPS ve FTP engellenmelidir. PC2'de `ftp 208.67.223.42` ile `cisco` / `cisco` hesabı kullanılır; `dir` pasif veri bağlantısı üzerinden listeyi getirir. PC2'nin HTTP ve ICMP erişimi engellenmelidir. PC4 sunucuya erişememeli, PC6'ya ulaşabilmelidir.
