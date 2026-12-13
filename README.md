[TR — Türkçe](#tr) | [EN — English](#en)

<a id="en"></a>

# Packet Tracer Labs

Four Packet Tracer labs I worked on for network configuration practice. Each project has its own folder containing the network file, topology image, requirements, and verification details.

| Project | Technical scope |
| --- | --- |
| [01 — VLAN, VLSM and SSH Management](vlan-vlsm-ssh/) | VLSM, native VLAN99, trunks, management interfaces and SSHv2 |
| [02 — Inter-VLAN Routing and OSPF](inter-vlan-ospf/) | Five subnets, VLANs, 802.1Q, OSPF Area 0 |
| [03 — VLAN, RIPv2 and ACL](vlan-rip-acl/) | Five VLANs, RIP version 2 and client-based access control |
| [04 — OSPF and Service-Based ACLs](ospf-acl/) | OSPF Area 0, passive-interface and service-based ACLs |

## Files

- Project `.pkt` file: the network file, which can be opened in Cisco Packet Tracer.
- `README.md`: project description, scenario objectives, configurations, and verification results.
- `configs/`: router and switch configurations.
- `images/topology.png`: an image of the network opened in the application.
- `tests/`: actual outputs from the live checks listed in the README.

Environment: I used Cisco Packet Tracer version **8.2.2**. Each project README includes the test method, expected result, and actual output.

## Verification summary

Live checks cover ICMP, SSH, HTTP/HTTPS, and FTP login/directory listing. Each project README includes actual outputs and the test scope.

---

[TR — Türkçe](#tr) | [EN — English](#en)

<a id="tr"></a>

# Packet Tracer Labs

Ağ yapılandırma pratiği kapsamında ele aldığım dört Packet Tracer laboratuvarı. Her proje; ağ dosyası, topoloji görüntüsü, gereksinimler ve doğrulama bilgileriyle ayrı klasörde yer alır.

| Proje | Teknik kapsam |
| --- | --- |
| [01 — VLAN, VLSM ve SSH Yönetimi](01-vlan-vlsm-ssh/) | VLSM, native VLAN99, trunk, yönetim arayüzleri ve SSHv2 |
| [02 — VLAN’lar Arası Yönlendirme ve OSPF](02-inter-vlan-ospf/) | Beş alt ağ, VLAN, 802.1Q, OSPF Area 0 |
| [03 — VLAN, RIPv2 ve ACL](03-vlan-rip-acl/) | Beş VLAN, RIP version 2 ve istemci bazlı erişim kontrolü |
| [04 — OSPF ve Servis Bazlı ACL](04-ospf-acl/) | OSPF Area 0, passive-interface ve servis bazlı ACL |

## Dosyalar

- Projeye ait `.pkt` dosyas?: Cisco Packet Tracer ile açılabilen ağ dosyası.
- `README.md`: proje tanımı, senaryo hedefleri, yapılandırmalar ve doğrulama sonuçları.
- `configs/`: router ve switch yapılandırmaları.
- `images/topology.png`: uygulamada açılan ağın görüntüsü.
- `tests/`: README’deki canlı kontrollerin gerçek çıktıları.

Ortam: Cisco Packet Tracer **8.2.2** versiyonunu kullandım. Her projenin README dosyasında test yöntemi, beklenen sonuç ve gerçek çıktı bulunur.


## Doğrulama özeti

Canlı kontroller ICMP, SSH, HTTP/HTTPS ve FTP giriş/dizin listeleme işlemlerini kapsar. Her projenin README dosyasında gerçek çıktılar ve test kapsamı bulunur.
