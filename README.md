[EN — English](#en) | [TR — Türkçe](#tr)

<a id="en"></a>

# Packet Tracer Labs

This repository contains the Cisco Packet Tracer projects I worked on to practice network configuration. Each project has its own folder containing the network file, topology image, requirements, and verification details.

| Project | Technical scope |
| --- | --- |
| [VLAN, VLSM and SSH Management](vlan-vlsm-ssh/) | VLSM, native VLAN99, trunks, management interfaces and SSHv2 |
| [Inter-VLAN Routing and OSPF](inter-vlan-ospf/) | Five subnets, VLANs, 802.1Q, OSPF Area 0 |
| [VLAN, RIPv2 and ACL](vlan-rip-acl/) | Five VLANs, RIP version 2 and client-based access control |
| [OSPF and Service-Based ACLs](ospf-acl/) | OSPF Area 0, passive-interface and service-based ACLs |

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

[EN — English](#en) | [TR — Türkçe](#tr)

<a id="tr"></a>

# Packet Tracer Labs

Bu proje deposunda, ağ yapılandırma pratiği kapsamında üzerinde çalıştığım Cisco Packet Tracer projeleri yer almaktadır. Her proje; ağ dosyası, topoloji görüntüsü, gereksinimler ve doğrulama bilgileriyle ayrı bir klasörde yer alır.

| Proje | Teknik kapsam |
| --- | --- |
| [VLAN, VLSM ve SSH Yönetimi](vlan-vlsm-ssh/) | VLSM, native VLAN99, trunk, yönetim arayüzleri ve SSHv2 |
| [VLAN’lar Arası Yönlendirme ve OSPF](inter-vlan-ospf/) | Beş alt ağ, VLAN, 802.1Q, OSPF Area 0 |
| [VLAN, RIPv2 ve ACL](vlan-rip-acl/) | Beş VLAN, RIP version 2 ve istemci bazlı erişim kontrolü |
| [OSPF ve Servis Bazlı ACL](ospf-acl/) | OSPF Area 0, passive-interface ve servis bazlı ACL |

## Dosyalar

- Projeye ait `.pkt` dosyası: Cisco Packet Tracer ile açılabilen ağ dosyası.
- `README.md`: proje tanımı, senaryo hedefleri, yapılandırmalar ve doğrulama sonuçları.
- `configs/`: router ve switch yapılandırmaları.
- `images/topology.png`: uygulamada açılan ağın görüntüsü.
- `tests/`: README’deki canlı kontrollerin gerçek çıktıları.

Ortam: Cisco Packet Tracer **8.2.2** sürümünü kullandım. Her projenin README dosyasında test yöntemi, beklenen sonuç ve gerçek çıktı bulunur.

## Doğrulama özeti

Canlı kontroller ICMP, SSH, HTTP/HTTPS ve FTP giriş/dizin listeleme işlemlerini kapsar. Her projenin README dosyasında gerçek çıktılar ve test kapsamı bulunur.
