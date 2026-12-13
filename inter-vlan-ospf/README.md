[TR — Türkçe](#tr) | [EN — English](#en)

<a id="en"></a>

# Inter-VLAN Routing and OSPF

An OSPF Area 0 lab with three routers connected in a triangle, linking five local subnets through three switches and six computers. VLAN10/20 and VLAN30/40 use 802.1Q subinterfaces; the third user segment uses the default VLAN.

![Multi-router network topology](images/topology.png)

## End-device addresses

| Device | VLAN | IP address | Gateway |
| --- | --- | --- | --- |
| PC0 | 10 | `192.168.10.10/24` | `192.168.10.1` |
| PC1 | 20 | `192.168.20.10/24` | `192.168.20.1` |
| PC2 | 1 | `192.168.1.2/24` | `192.168.1.1` |
| PC3 | 1 | `192.168.1.3/24` | `192.168.1.1` |
| PC4 | 30 | `192.168.30.10/24` | `192.168.30.1` |
| PC5 | 40 | `192.168.40.10/24` | `192.168.40.1` |

## Configuration

VLANs, access/trunk ports, router subinterfaces, and endpoint gateways are configured. OSPF advertises all local networks in Area 0; user-facing interfaces are passive. The existing IP plan on router links has been retained.

Device configurations are available in [configs/](configs/).

## Scenario and objectives

This section defines the technical scope implemented in the current network file.

### Addressing

| Network segment | Subnet |
| --- | --- |
| Default VLAN (VLAN1) | `192.168.1.0/24` |
| VLAN10 | `192.168.10.0/24` |
| VLAN20 | `192.168.20.0/24` |
| VLAN30 | `192.168.30.0/24` |
| VLAN40 | `192.168.40.0/24` |

### Objectives

1. Assign valid IP addresses and appropriate default gateways to computers in their respective subnets.
2. Use the first usable IP address of each subnet on the router’s local network connection.
3. Configure VLAN and port assignments on switches; configure the required router–switch links as trunks.
4. Configure inter-VLAN routing using subinterfaces on the required routers.
5. Use OSPF Area 0 between routers.
6. Provide end-to-end connectivity between all computers.

## Verification

**5 live checks** in Cisco Packet Tracer **8.2.2** produced the expected results. Successful access is the criterion for allow tests; blocked access is the criterion for deny tests.

### Live tests

| Source | Destination | Protocol | Expected | Result | Evidence |
| --- | --- | --- | --- | --- | --- |
| PC0 | `192.168.20.10` | ICMP | Allow | Passed | [Output](tests/PC0-ping-192.168.20.10.txt) |
| PC0 | `192.168.1.2` | ICMP | Allow | Passed | [Output](tests/PC0-ping-192.168.1.2.txt) |
| PC0 | `192.168.1.3` | ICMP | Allow | Passed | [Output](tests/PC0-ping-192.168.1.3.txt) |
| PC0 | `192.168.30.10` | ICMP | Allow | Passed | [Output](tests/PC0-ping-192.168.30.10.txt) |
| PC0 | `192.168.40.10` | ICMP | Allow | Passed | [Output](tests/PC0-ping-192.168.40.10.txt) |


### Repeating the tests
On PC0, open Desktop → Command Prompt and ping the other computers’ IP addresses. If packets are lost during initial ARP resolution, repeat the command. On the router CLI, use `show ip ospf neighbor` and `show ip route` to check routing.

---

[TR — Türkçe](#tr) | [EN — English](#en)

<a id="tr"></a>

# VLAN’lar Arası Yönlendirme ve OSPF

Üç router'ın üçgen bağlantı oluşturduğu; beş yerel alt ağı, üç switch ve altı bilgisayarla birleştiren OSPF Area 0 laboratuvarı. VLAN10/20 ve VLAN30/40 ağlarında 802.1Q alt arayüzleri, üçüncü kullanıcı bölümünde varsayılan VLAN kullanılır.

![Çok router'lı ağ topolojisi](images/topology.png)

## Uç cihaz adresleri

| Cihaz | VLAN | IP adresi | Ağ geçidi |
| --- | --- | --- | --- |
| PC0 | 10 | `192.168.10.10/24` | `192.168.10.1` |
| PC1 | 20 | `192.168.20.10/24` | `192.168.20.1` |
| PC2 | 1 | `192.168.1.2/24` | `192.168.1.1` |
| PC3 | 1 | `192.168.1.3/24` | `192.168.1.1` |
| PC4 | 30 | `192.168.30.10/24` | `192.168.30.1` |
| PC5 | 40 | `192.168.40.10/24` | `192.168.40.1` |

## Yapılandırma

VLAN'lar, access/trunk portları, router alt arayüzleri ve uç cihaz ağ geçitleri tanımlıdır. OSPF tüm yerel ağları Area 0 içinde duyurur; kullanıcı arayüzleri passive olarak ayarlanmıştır. Router bağlantılarındaki mevcut IP planı korunmuştur.

Cihaz yapılandırmaları [configs/](configs/) klasöründedir.

## Senaryo ve hedefler

Bu bölüm, mevcut ağ dosyasında uygulanan teknik kapsamı tanımlar.

### Adresleme

| Ağ bölümü | Alt ağ |
| --- | --- |
| Varsayılan VLAN (VLAN1) | `192.168.1.0/24` |
| VLAN10 | `192.168.10.0/24` |
| VLAN20 | `192.168.20.0/24` |
| VLAN30 | `192.168.30.0/24` |
| VLAN40 | `192.168.40.0/24` |

### Hedefler

1. Bilgisayarlara ait oldukları alt ağlardan geçerli IP adresleri ve uygun varsayılan ağ geçitleri atamak.
2. Router'ların yerel ağ bağlantılarında ilgili alt ağın ilk kullanılabilir IP adresini kullanmak.
3. Switch'lerde VLAN ve port atamalarını yapılandırmak; gerekli router–switch bağlantılarını trunk yapmak.
4. Gerekli router'larda alt arayüzlerle VLAN'lar arası yönlendirme yapılandırmak.
5. Router'lar arasında OSPF Area 0 kullanmak.
6. Tüm bilgisayarlar arasında uçtan uca iletişim sağlamak.

## Doğrulama

Cisco Packet Tracer **8.2.2** üzerinde **5 canlı kontrol** beklenen sonucu verdi. İzin testlerinde erişim, engel testlerinde erişimin kesilmesi başarı ölçütüdür.

### Canlı testler

| Kaynak | Hedef | Protokol | Beklenen | Sonuç | Kanıt |
| --- | --- | --- | --- | --- | --- |
| PC0 | `192.168.20.10` | ICMP | İzin | Geçti | [Çıktı](tests/PC0-ping-192.168.20.10.txt) |
| PC0 | `192.168.1.2` | ICMP | İzin | Geçti | [Çıktı](tests/PC0-ping-192.168.1.2.txt) |
| PC0 | `192.168.1.3` | ICMP | İzin | Geçti | [Çıktı](tests/PC0-ping-192.168.1.3.txt) |
| PC0 | `192.168.30.10` | ICMP | İzin | Geçti | [Çıktı](tests/PC0-ping-192.168.30.10.txt) |
| PC0 | `192.168.40.10` | ICMP | İzin | Geçti | [Çıktı](tests/PC0-ping-192.168.40.10.txt) |


### Testleri tekrar çalıştırma
PC0 → Desktop → Command Prompt üzerinden diğer bilgisayarların IP adreslerine ping gönderilebilir. İlk ARP çözümlemesi sırasında kayıp görülürse komut yeniden çalıştırılmalıdır. Yönlendirme kontrolü için router CLI'sinde `show ip ospf neighbor` ve `show ip route` kullanılabilir.
