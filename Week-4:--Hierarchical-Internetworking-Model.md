**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 4-1 (Physical)](#lab-4-1-physical)
  * [Lab 4-1 (Packet Tracer)](#lab-4-1-packet-tracer)

* Conclusion
  * [Reflection](#reflection)
***
### Resources & Guides
* My [VLSM Lab](https://github.com/rune-seregina/net330-fa25/wiki/Week-2:-VLSM) had many the Cisco commands needed to complete this assignment
***
#### Lab 4-1 (Physical)
* VLAN Assignments
  * <img width="704" height="481" alt="image" src="https://github.com/user-attachments/assets/aba707fa-ca7a-41de-a617-ddafc16461c7" />
* Removing current config on a switch
  * `write erase`
  * `reload`
* West-MLS Config
  * CABLE INTO SWITCH AND USE PUTTY.EXE
  * Set hostname
    * `enable`
    * `config t`
    * `hostname West-MLS`
  * Configure VLAN database with all VLANs
    * [VLAN Databases Notes](https://github.com/rune-seregina/net330-fa25/wiki/Week-2:-VLSM#i-vlan-databases)
    * `ip routing`
    * <img width="529" height="283" alt="image" src="https://github.com/user-attachments/assets/a7d00026-48ec-4c40-861c-4a3a48e27902" />
    * <img width="692" height="436" alt="image" src="https://github.com/user-attachments/assets/dfe87d52-8580-4858-9def-b514106973fc" />
  * Assign Default Gateway IP Addresses
    * [VLANs to Router IPs Notes](https://github.com/rune-seregina/net330-fa25/wiki/Week-2:-VLSM#ii-routing-vlans-to-router-ips)
    * <img width="394" height="497" alt="image" src="https://github.com/user-attachments/assets/e3aaec34-2203-4453-9153-dfa4b2389b5e" />
  * Configure two trunk ports for North and South sub switches
    * [Trunk Ports Notes](https://github.com/rune-seregina/net330-fa25/wiki/Week-2:-VLSM#trunk-ports---ios-cli-commands)
    * <img width="365" height="229" alt="image" src="https://github.com/user-attachments/assets/fc836db8-0423-4a3f-99ce-4918dcfc01d2" />
    * note, we really only needed vlans 100 and 110 for our section of the network but during our troubleshooting we tried to allow all vlans
* North-West-Wing-Switch Config
  * CABLE INTO SWITCH AND USE PUTTY.EXE
  * Add VLAN 100 for West Clinic
    * `vlan 100`
    * `name WestClinic`
   * Add Access Port for PC and Trunk Port for Main Switch
      * `interface GigabitEthernet2/0/2`
      * `switchport access vlan 100`
      * `exit`
      * `interface GigabitEthernet2/0/1`
      * `switchport mode trunk`
      * `switchport trunk allowed vlan 100`
* South-West-Wing-Switch Config
  * CABLE INTO SWITCH AND USE PUTTY.EXE
  * Add VLAN 110 for West Admin
    * `vlan 110`
    * `name WestAdmin`
   * Add Access Port for PC and Trunk Port for Main Switch
      * `interface GigabitEthernet2/0/2`
      * `switchport access vlan 110`
      * `exit`
      * `interface GigabitEthernet2/0/1`
      * `switchport mode trunk`
      * `switchport trunk allowed vlan 110`
* Cabling
  * VLAN 100 : WestClinic-PC1 (FE0/0) <--> North-West-Wing-Switch (GE2/0/2) <--> West-MLS (GE2/0/1)
  * VLAN 110 : WestAdmin-PC1 (FE0/0) <--> South-West-Wing-Switch (GE2/0/2) <--> West-MLS (GE2/0/1)
* Deliverable - Clinic PC on North can ping Admin PC on South
  * Unfortunately... we cut our losses after following the same steps we did on Packet Tracer as we realized it would likely take much longer to troubleshoot what was wrong than it was worth.
***
#### Lab 4-1 (Packet Tracer)
* VLAN Table
  * <img width="684" height="605" alt="image" src="https://github.com/user-attachments/assets/5df0eac4-5b66-407c-953d-2c4a3be6ae53" />
* West-MLS
  * Hostname
    * <img width="637" height="102" alt="image" src="https://github.com/user-attachments/assets/cc12f385-fe4f-424a-8710-3084c400f478" />
  * VLAN Names
    * <img width="440" height="515" alt="image" src="https://github.com/user-attachments/assets/e3ec47c2-a758-4ae4-bdf0-3774f4db19de" />
  * VLAN Default Gateway Interfaces
    * <img width="592" height="715" alt="image" src="https://github.com/user-attachments/assets/1ae86a26-1fe2-42aa-9976-02fa1f73647d" />
  * Trunk Ports
    * <img width="512" height="17" alt="image" src="https://github.com/user-attachments/assets/06756e43-7915-4a55-8f82-c45551a244e5" />
    * <img width="577" height="26" alt="image" src="https://github.com/user-attachments/assets/19bd7055-3f73-4cb1-9505-bc445dee3f81" />
    * <img width="589" height="28" alt="image" src="https://github.com/user-attachments/assets/5a59080f-5f87-444b-bed7-0adb832da117" />
    * <img width="484" height="19" alt="image" src="https://github.com/user-attachments/assets/4f289642-6d97-404c-b453-73c6823cd60f" />
    * <img width="577" height="26" alt="image" src="https://github.com/user-attachments/assets/19bd7055-3f73-4cb1-9505-bc445dee3f81" />
    * <img width="589" height="28" alt="image" src="https://github.com/user-attachments/assets/9ebf5af2-75f2-4ccd-b30e-3c60f84c6041" />



***
#### **Reflection**
I had a lot of fun getting both un-rusty in Packet Tracer basics and making a simple hardware network for the first time!W