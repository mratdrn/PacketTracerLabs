[TR — Türkçe](#tr) | [EN — English](#en)

<a id="en"></a>

# VLAN, VLSM and SSH Management

A local network lab that divides `192.168.26.0/24` among user groups using VLSM and manages three switches through VLAN99.

![VLAN and switch management topology](images/topology.png)

| VLAN | Group | Subnet |
| --- | --- | --- |
| 10 | IT | `192.168.26.0/26` |
| 20 | HR | `192.168.26.64/27` |
| 30 | SALES | `192.168.26.96/28` |
| 40 | GUEST | `192.168.26.112/29` |
| 99 | MANAGEMENT | `192.168.26.120/29` |

## Management

- Admin: `192.168.26.122/29`.
- Switch0: `192.168.26.123/29`.
- Switch1: `192.168.26.124/29`.
- Switch2: `192.168.26.125/29`.

Inter-switch links use native VLAN99 and explicit VLAN allow lists. All three switches have SSHv2, RSA keys, and local authentication. Lab account: **admin / cisco**.

Inter-VLAN routing is outside this scenario; endpoints in the same VLAN and the management VLAN operate within their respective subnets.

Device configurations are available in [configs/](configs/).

## Scenario and objectives

This section defines the technical scope implemented in the current network file.

### VLAN and VLSM plan

Base network: `192.168.26.0/24`. Choose the smallest subnet that meets each group’s host requirement.

| VLAN | Name | Host requirement | Members |
| --- | --- | --- | --- |
| 10 | IT | 50 | PC1, PC5 |
| 20 | HR | 20 | PC2, PC6 |
| 30 | SALES | 10 | PC3, PC7 |
| 40 | GUEST | 5 | PC4, PC8 |
| 99 | MANAGEMENT | 4 | Admin, Switch0, Switch1, Switch2 |

Native VLAN: **99**. Subnets and CIDR masks are listed in the addressing table above.

### Port and address assignments

| Device | Port | VLAN | Address position in subnet |
| --- | --- | --- | --- |
| PC1 | Switch0 Fa0/1 | 10 | First usable |
| PC2 | Switch0 Fa0/2 | 20 | First usable |
| PC3 | Switch0 Fa0/3 | 30 | First usable |
| PC4 | Switch0 Fa0/4 | 40 | First usable |
| PC5 | Switch1 Fa0/5 | 10 | Second usable |
| PC6 | Switch1 Fa0/6 | 20 | Second usable |
| PC7 | Switch1 Fa0/7 | 30 | Second usable |
| PC8 | Switch1 Fa0/8 | 40 | Second usable |
| Admin | Switch0 Fa0/24 | 99 | Second usable |
| Switch0 | VLAN99 management interface | 99 | Third usable |
| Switch1 | VLAN99 management interface | 99 | Fourth usable |
| Switch2 | VLAN99 management interface | 99 | Fifth usable |

### Switch management

1. Create VLANs with the specified IDs and names.
2. Configure Switch2 Gi0/1–Switch0 Gi0/1 and Switch2 Gi0/2–Switch1 Gi0/1 as trunk links.
3. Configure VLAN99 as the native and management VLAN.
4. Set the device names to exactly `Switch0`, `Switch1`, and `Switch2`.
5. Set the domain name to `lab.local`; configure remote management with RSA keys and a local user.
6. Use `admin` / `cisco` as the lab credentials and save the configurations.

This local network scenario does not require a default gateway, DNS, or DHCP. Addresses must be static.

## Verification

**10 live checks** in Cisco Packet Tracer **8.2.2** produced the expected results. Successful access is the criterion for allow tests; blocked access is the criterion for deny tests.

### Live tests

| Source | Destination | Protocol | Expected | Result | Evidence |
| --- | --- | --- | --- | --- | --- |
| Admin | `192.168.26.123` | ICMP | Allow | Passed | [Output](tests/Admin-ping-192.168.26.123.txt) |
| Admin | `192.168.26.124` | ICMP | Allow | Passed | [Output](tests/Admin-ping-192.168.26.124.txt) |
| Admin | `192.168.26.125` | ICMP | Allow | Passed | [Output](tests/Admin-ping-192.168.26.125.txt) |
| PC1 | `192.168.26.2` | ICMP | Allow | Passed | [Output](tests/PC1-ping-192.168.26.2.txt) |
| PC2 | `192.168.26.66` | ICMP | Allow | Passed | [Output](tests/PC2-ping-192.168.26.66.txt) |
| PC3 | `192.168.26.98` | ICMP | Allow | Passed | [Output](tests/PC3-ping-192.168.26.98.txt) |
| PC4 | `192.168.26.114` | ICMP | Allow | Passed | [Output](tests/PC4-ping-192.168.26.114.txt) |
| Admin | `192.168.26.123` | SSH | Authentication | Passed | [Output](tests/Admin-ssh-Switch0.txt) |
| Admin | `192.168.26.124` | SSH | Authentication | Passed | [Output](tests/Admin-ssh-Switch1.txt) |
| Admin | `192.168.26.125` | SSH | Authentication | Passed | [Output](tests/Admin-ssh-Switch2.txt) |


### Repeating the tests
On the Admin computer, `ssh -l admin 192.168.26.123` connects to Switch0; use `.124` for Switch1 and `.125` for Switch2. The password is `cisco`; use `exit` to log out. In the user VLANs, ping between two computers in the same subnet.

---

[TR — Türkçe](#tr) | [EN — English](#en)

<a id="tr"></a>

# VLAN, VLSM ve SSH Yönetimi

`192.168.26.0/24` bloğunu VLSM ile kullanıcı gruplarına ayıran; VLAN99 üzerinden üç switch'in yönetimini ele alan yerel ağ laboratuvarı.

![VLAN ve switch yönetimi topolojisi](images/topology.png)

| VLAN | Grup | Alt ağ |
| --- | --- | --- |
| 10 | IT | `192.168.26.0/26` |
| 20 | HR | `192.168.26.64/27` |
| 30 | SALES | `192.168.26.96/28` |
| 40 | GUEST | `192.168.26.112/29` |
| 99 | MANAGEMENT | `192.168.26.120/29` |

## Yönetim

- Admin: `192.168.26.122/29`.
- Switch0: `192.168.26.123/29`.
- Switch1: `192.168.26.124/29`.
- Switch2: `192.168.26.125/29`.

Switch'ler arası bağlantılarda native VLAN99 ve açık VLAN izin listeleri kullanılır. Üç switch'te SSHv2, RSA anahtarları ve yerel kimlik doğrulama bulunur. Laboratuvar hesabı: **admin / cisco**.

Bu senaryoda VLAN'lar arası yönlendirme hedeflenmez; aynı VLAN'daki uçlar ve yönetim VLAN'ı kendi alt ağlarında çalışır.

Cihaz yapılandırmaları [configs/](configs/) klasöründedir.

## Senaryo ve hedefler

Bu bölüm, mevcut ağ dosyasında uygulanan teknik kapsamı tanımlar.

### VLAN ve VLSM planı

Ana ağ: `192.168.26.0/24`. Her grup için host ihtiyacını karşılayan en küçük alt ağ seçilmelidir.

| VLAN | Ad | Host ihtiyacı | Üyeler |
| --- | --- | --- | --- |
| 10 | IT | 50 | PC1, PC5 |
| 20 | HR | 20 | PC2, PC6 |
| 30 | SALES | 10 | PC3, PC7 |
| 40 | GUEST | 5 | PC4, PC8 |
| 99 | MANAGEMENT | 4 | Admin, Switch0, Switch1, Switch2 |

Native VLAN: **99**. Alt ağlar ve CIDR maskeleri yukarıdaki adresleme tablosunda yer alır.

### Port ve adres atamaları

| Cihaz | Port | VLAN | Alt ağdaki adres sırası |
| --- | --- | --- | --- |
| PC1 | Switch0 Fa0/1 | 10 | İlk kullanılabilir |
| PC2 | Switch0 Fa0/2 | 20 | İlk kullanılabilir |
| PC3 | Switch0 Fa0/3 | 30 | İlk kullanılabilir |
| PC4 | Switch0 Fa0/4 | 40 | İlk kullanılabilir |
| PC5 | Switch1 Fa0/5 | 10 | İkinci kullanılabilir |
| PC6 | Switch1 Fa0/6 | 20 | İkinci kullanılabilir |
| PC7 | Switch1 Fa0/7 | 30 | İkinci kullanılabilir |
| PC8 | Switch1 Fa0/8 | 40 | İkinci kullanılabilir |
| Admin | Switch0 Fa0/24 | 99 | İkinci kullanılabilir |
| Switch0 | VLAN99 yönetim arayüzü | 99 | Üçüncü kullanılabilir |
| Switch1 | VLAN99 yönetim arayüzü | 99 | Dördüncü kullanılabilir |
| Switch2 | VLAN99 yönetim arayüzü | 99 | Beşinci kullanılabilir |

### Switch yönetimi

1. VLAN'ları belirtilen ID ve adlarla oluşturmak.
2. Switch2 Gi0/1–Switch0 Gi0/1 ve Switch2 Gi0/2–Switch1 Gi0/1 bağlantılarını trunk yapmak.
3. VLAN99'u native VLAN ve yönetim VLAN'ı olarak yapılandırmak.
4. Cihaz adlarını tam olarak `Switch0`, `Switch1` ve `Switch2` yapmak.
5. Alan adını `lab.local` olarak ayarlamak; RSA anahtarları ve yerel kullanıcıyla uzaktan yönetim yapılandırmak.
6. Laboratuvar kullanıcı bilgisi olarak `admin` / `cisco` kullanmak ve yapılandırmaları kaydetmek.

Bu yerel ağ senaryosunda varsayılan ağ geçidi, DNS veya DHCP gerekmiyor. Adresler statik olmalıdır.

## Doğrulama

Cisco Packet Tracer **8.2.2** üzerinde **10 canlı kontrol** beklenen sonucu verdi. İzin testlerinde erişim, engel testlerinde erişimin kesilmesi başarı ölçütüdür.

### Canlı testler

| Kaynak | Hedef | Protokol | Beklenen | Sonuç | Kanıt |
| --- | --- | --- | --- | --- | --- |
| Admin | `192.168.26.123` | ICMP | İzin | Geçti | [Çıktı](tests/Admin-ping-192.168.26.123.txt) |
| Admin | `192.168.26.124` | ICMP | İzin | Geçti | [Çıktı](tests/Admin-ping-192.168.26.124.txt) |
| Admin | `192.168.26.125` | ICMP | İzin | Geçti | [Çıktı](tests/Admin-ping-192.168.26.125.txt) |
| PC1 | `192.168.26.2` | ICMP | İzin | Geçti | [Çıktı](tests/PC1-ping-192.168.26.2.txt) |
| PC2 | `192.168.26.66` | ICMP | İzin | Geçti | [Çıktı](tests/PC2-ping-192.168.26.66.txt) |
| PC3 | `192.168.26.98` | ICMP | İzin | Geçti | [Çıktı](tests/PC3-ping-192.168.26.98.txt) |
| PC4 | `192.168.26.114` | ICMP | İzin | Geçti | [Çıktı](tests/PC4-ping-192.168.26.114.txt) |
| Admin | `192.168.26.123` | SSH | Kimlik doğrulama | Geçti | [Çıktı](tests/Admin-ssh-Switch0.txt) |
| Admin | `192.168.26.124` | SSH | Kimlik doğrulama | Geçti | [Çıktı](tests/Admin-ssh-Switch1.txt) |
| Admin | `192.168.26.125` | SSH | Kimlik doğrulama | Geçti | [Çıktı](tests/Admin-ssh-Switch2.txt) |


### Testleri tekrar çalıştırma
Admin bilgisayarında `ssh -l admin 192.168.26.123` komutu Switch0'a bağlanır; `.124` Switch1 ve `.125` Switch2 içindir. Parola `cisco`, oturumdan çıkış komutu `exit` olarak kullanılır. Kullanıcı VLAN'larında aynı alt ağdaki iki bilgisayar arasında ping yapılabilir.
