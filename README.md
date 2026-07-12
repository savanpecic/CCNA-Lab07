# CCNA-Lab07

# CCNA Lab: Implementacija i Troubleshooting Router-on-a-Stick (ROAS)

![lab7](lab7.png)

Ovaj repozitorijum sadrži praktičnu Cisco Packet Tracer laboratorijsku vježbu koja demonstrira implementaciju i dijagnostiku problema kod **Router-on-a-Stick (ROAS)** konfiguracije.

Router-on-a-Stick omogućava komunikaciju između više VLAN-ova korištenjem jednog fizičkog interfejsa rutera i više logičkih podinterfejsa (subinterfaces).

---

# Ciljevi laboratorije

Nakon završetka ove vježbe trebalo bi da razumijete:

- Kreiranje VLAN-ova na Cisco switchu
- Konfiguraciju Access portova
- Konfiguraciju Trunk porta
- Router-on-a-Stick (ROAS) koncept
- 802.1Q encapsulation
- Konfiguraciju podinterfejsa (Subinterfaces)
- Inter-VLAN Routing
- Verifikaciju konfiguracije pomoću Cisco IOS komandi
- Osnovni troubleshooting ROAS okruženja

---

# Topologija mreže

```text
         [R1]
      Cisco 2911
        Gi0/0
          |
          |
      Trunk Link
          |
        Fa0/1
         [S1]
     Cisco 2960
      /      \
     /        \
 Fa0/2        Fa0/3
   |             |
 [PC-A]       [PC-B]

 VLAN 10      VLAN 20
 Studenti     Profesori

10.1.10.10   10.1.20.10
```

---

# Adresiranje

| Uređaj | Interfejs | IP adresa |
|---------|-----------|------------|
| PC-A | NIC | 10.1.10.10/24 |
| R1 | Gi0/0.10 | 10.1.10.1/24 |
| R1 | Gi0/0.20 | 10.1.20.1/24 |
| PC-B | NIC | 10.1.20.10/24 |

---

# VLAN konfiguracija

| VLAN | Naziv |
|------|--------|
| 10 | Studenti |
| 20 | Profesori |

---

# Korak 1 – Konfiguracija Switcha (S1)

Kreiramo VLAN-ove, dodjeljujemo Access portove računarima i konfigurišemo Trunk port prema ruteru.

```cisco
enable
configure terminal

vlan 10
 name Studenti

vlan 20
 name Profesori

exit

interface fastethernet 0/2
 switchport mode access
 switchport access vlan 10
 exit

interface fastethernet 0/3
 switchport mode access
 switchport access vlan 20
 exit

interface fastethernet 0/1
 switchport mode trunk
 no shutdown
```

---

# Korak 2 – Konfiguracija Rutera (R1)

Prvo aktiviramo fizički interfejs, a zatim kreiramo podinterfejse za svaki VLAN.

```cisco
enable
configure terminal

interface gigabitethernet 0/0
 no shutdown
 exit

interface gigabitethernet 0/0.10
 encapsulation dot1q 10
 ip address 10.1.10.1 255.255.255.0
 exit

interface gigabitethernet 0/0.20
 encapsulation dot1q 20
 ip address 10.1.20.1 255.255.255.0
 exit
```

---

# Korak 3 – Konfiguracija Krajnjih Uređaja

## PC-A

| Parametar | Vrijednost |
|------------|------------|
| IP adresa | 10.1.10.10 |
| Maska | 255.255.255.0 |
| Default Gateway | 10.1.10.1 |

---

## PC-B

| Parametar | Vrijednost |
|------------|------------|
| IP adresa | 10.1.20.10 |
| Maska | 255.255.255.0 |
| Default Gateway | 10.1.20.1 |

---

# Kako funkcioniše ROAS?

Kada PC-A šalje paket prema PC-B:

1. Paket dolazi na switch preko Access porta u VLAN-u 10.
2. Switch dodaje 802.1Q VLAN tag.
3. Paket putuje preko Trunk linka prema ruteru.
4. Ruter prima paket na podinterfejsu Gi0/0.10.
5. Ruter vrši rutiranje između mreža.
6. Paket izlazi kroz podinterfejs Gi0/0.20.
7. Dodaje se VLAN 20 oznaka.
8. Switch uklanja VLAN tag prije slanja prema PC-B.
9. PC-B prima paket.

Na ovaj način uređaji iz različitih VLAN-ova mogu međusobno komunicirati.

---

# Testiranje

Sa računara PC-A otvorite Command Prompt i pokrenite:

```text
ping 10.1.20.10
```

Očekivani rezultat:

```text
Reply from 10.1.20.10
Reply from 10.1.20.10
Reply from 10.1.20.10
Reply from 10.1.20.10
```

Prvi ping može biti neuspješan zbog ARP procesa.

---

# Verifikacija

Na ruteru pokrenuti:

```cisco
show ip interface brief | include GigabitEthernet0/0
```

Očekivani izlaz:

```text
GigabitEthernet0/0         unassigned      YES unset  up    up
GigabitEthernet0/0.10      10.1.10.1       YES manual up    up
GigabitEthernet0/0.20      10.1.20.1       YES manual up    up
```

---

# Troubleshooting

## Problem 1: Subinterfejsi su down/down

Provjeriti da li je fizički interfejs aktiviran:

```cisco
interface gigabitethernet 0/0
 no shutdown
```

---

## Problem 2: Ping između VLAN-ova ne radi

Provjeriti da li je port prema ruteru trunk:

```cisco
show interfaces trunk
```

---

## Problem 3: Pogrešan VLAN ID

Provjeriti da VLAN ID na switchu odgovara VLAN ID-u na podinterfejsu:

```cisco
encapsulation dot1q 10
encapsulation dot1q 20
```

---

## Problem 4: Pogrešan Default Gateway

PC-A mora koristiti:

```text
10.1.10.1
```

PC-B mora koristiti:

```text
10.1.20.1
```

---
