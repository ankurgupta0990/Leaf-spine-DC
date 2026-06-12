# Leaf-spine-DC
Modern-DC
Interface reference -
++++++++++++++++++++
Device	Role	Interface	IP Address	PeerDevice	PeerInterface	Peer IP
Spine1	Spine	Ethernet1	10.0.0.0/31	Leaf1	Ethernet2	10.0.0.1
Spine1	Spine	Ethernet2	10.0.0.2/31	Leaf2	Ethernet1	10.0.0.3
Spine1	Spine	Loopback0	192.168.0.1/32	—	—	—
Spine2	Spine	Ethernet1	10.0.0.4/31	Leaf1	Ethernet1	10.0.0.5
Spine2	Spine	Ethernet2	10.0.0.6/31	Leaf2	Ethernet2	10.0.0.7
Spine2	Spine	Loopback0	192.168.0.2/32	—	—	—
Leaf1	Leaf	Ethernet1	10.0.0.5/31	Spine2	Ethernet1	10.0.0.4
Leaf1	Leaf	Ethernet2	10.0.0.1/31	Spine1	Ethernet1	10.0.0.0
Leaf1	Leaf	Loopback0	192.168.1.1/32	—	—	—
Leaf2	Leaf	Ethernet1	10.0.0.3/31	Spine1	Ethernet2	10.0.0.2
Leaf2	Leaf	Ethernet2	10.0.0.7/31	Spine2	Ethernet2	10.0.0.6
Leaf2	Leaf	Loopback0	192.168.1.2/32	—	—	—


BGP Summary
++++++++++
Device	Role	AS Number	Router ID	BGP Neighbor	Neighbor AS	Neighbor IP
Spine1	Spine	65000	192.168.0.1	Leaf1	65100	10.0.0.1
Spine1	Spine	65000	192.168.0.1	Leaf2	65101	10.0.0.3
Spine2	Spine	65001	192.168.0.2	Leaf1	65100	10.0.0.5
Spine2	Spine	65001	192.168.0.2	Leaf2	65101	10.0.0.7
Leaf1	Leaf	65100	192.168.1.1	Spine1	65000	10.0.0.0
Leaf1	Leaf	65100	192.168.1.1	Spine2	65001	10.0.0.4
Leaf2	Leaf	65101	192.168.1.2	Spine1	65000	10.0.0.2
Leaf2	Leaf	65101	192.168.1.2	Spine2	65001	10.0.0.6


Subnet Reference
++++++++++++++++
Subnet	Spine IP	Spine Device	Spine Interface	Leaf IP	Leaf Device	Leaf Interface
10.0.0.0/31	10.0.0.0	Spine1	Ethernet1	10.0.0.1	Leaf1	Ethernet2
10.0.0.2/31	10.0.0.2	Spine1	Ethernet2	10.0.0.3	Leaf2	Ethernet1
10.0.0.4/31	10.0.0.4	Spine2	Ethernet1	10.0.0.5	Leaf1	Ethernet1
10.0.0.6/31	10.0.0.6	Spine2	Ethernet2	10.0.0.7	Leaf2	Ethernet2





Spine1#sh run
! Command: show running-config
! device: Spine1 (vEOS, EOS-4.24.5M)
!
! boot system flash:/vEOS-lab.swi
!
transceiver qsfp default-mode 4x10G
!
service routing protocols model multi-agent
!
hostname Spine1
!
spanning-tree mode mstp
!
no aaa root
!
username admin role network-admin secret sha512 $6$jnrfeSFEbggOf9dN$g2J2lhz4JEa5APyuD.mn9yah7DQU4yeVVN1cByj18KXhiXDySS02DqAB1qN.qkf58O1VS9PeAOzG8VRyZrpBJ1
!
interface Ethernet1
   description to-leaf1-eth2
   no switchport
   ip address 10.0.0.0/31
!
interface Ethernet2
   description to-leaf2-eth1
   no switchport
   ip address 10.0.0.2/31
!
interface Ethernet3
!
interface Ethernet4
!
interface Ethernet5
!
interface Ethernet6
!
interface Ethernet7
!
interface Ethernet8
!
interface Loopback0
   ip address 192.168.0.1/32
!
interface Management1
   ip address 192.168.133.101/24
!
ip routing
!
router bgp 65000
   router-id 192.168.0.1
   maximum-paths 4
   neighbor 10.0.0.1 remote-as 65100
   neighbor 10.0.0.1 description leaf1
   neighbor 10.0.0.1 maximum-routes 12000
   neighbor 10.0.0.3 remote-as 65101
   neighbor 10.0.0.3 description leaf2
   neighbor 10.0.0.3 maximum-routes 12000
   neighbor 192.168.1.1 remote-as 65100
   neighbor 192.168.1.1 update-source Loopback0
   neighbor 192.168.1.1 ebgp-multihop 5
   neighbor 192.168.1.1 send-community extended
   neighbor 192.168.1.1 maximum-routes 12000
   neighbor 192.168.1.2 remote-as 65101
   neighbor 192.168.1.2 update-source Loopback0
   neighbor 192.168.1.2 ebgp-multihop 5
   neighbor 192.168.1.2 send-community extended
   neighbor 192.168.1.2 maximum-routes 12000
   !
   address-family evpn
      neighbor 192.168.1.1 activate
      neighbor 192.168.1.2 activate
   !
   address-family ipv4
      neighbor 10.0.0.1 activate
      neighbor 10.0.0.3 activate
      network 192.168.0.1/32
!
end


+++++++++++++++


spine2#sh run
! Command: show running-config
! device: spine2 (vEOS, EOS-4.24.5M)
!
! boot system flash:/vEOS-lab.swi
!
transceiver qsfp default-mode 4x10G
!
service routing protocols model multi-agent
!
hostname spine2
!
spanning-tree mode mstp
!
no aaa root
!
username admin role network-admin secret sha512 $6$Y2.6p15Qdo4whH3M$oTjlX58MzyT6a/WksoFohGD/S4kc2AOAz4tUJHbMfwOK.opPv97WZJTmFRgm.3vaFBdHMfwDeqfhzfRTyJ49l.
!
interface Ethernet1
   description to-leaf1-eth1
   no switchport
   ip address 10.0.0.4/31
!
interface Ethernet2
   description to-leaf2-eth2
   no switchport
   ip address 10.0.0.6/31
!
interface Ethernet3
!
interface Ethernet4
!
interface Ethernet5
!
interface Ethernet6
!
interface Ethernet7
!
interface Ethernet8
!
interface Loopback0
   ip address 192.168.0.2/32
!
interface Management1
   ip address 192.168.133.102/24
!
ip routing
!
router bgp 65001
   router-id 192.168.0.2
   maximum-paths 4
   neighbor 10.0.0.5 remote-as 65100
   neighbor 10.0.0.5 description leaf1
   neighbor 10.0.0.5 maximum-routes 12000
   neighbor 10.0.0.7 remote-as 65101
   neighbor 10.0.0.7 description leaf2
   neighbor 10.0.0.7 maximum-routes 12000
   neighbor 192.168.1.1 remote-as 65100
   neighbor 192.168.1.1 update-source Loopback0
   neighbor 192.168.1.1 ebgp-multihop 5
   neighbor 192.168.1.1 send-community extended
   neighbor 192.168.1.1 maximum-routes 12000
   neighbor 192.168.1.2 remote-as 65101
   neighbor 192.168.1.2 update-source Loopback0
   neighbor 192.168.1.2 ebgp-multihop 5
   neighbor 192.168.1.2 send-community extended
   neighbor 192.168.1.2 maximum-routes 12000
   !
   address-family evpn
      neighbor 192.168.1.1 activate
      neighbor 192.168.1.2 activate
   !
   address-family ipv4
      neighbor 10.0.0.5 activate
      neighbor 10.0.0.7 activate
      network 192.168.0.2/32
!
end


++++++++++++++++



leaf1#sh run
! Command: show running-config
! device: leaf1 (vEOS, EOS-4.24.5M)
!
! boot system flash:/vEOS-lab.swi
!
transceiver qsfp default-mode 4x10G
!
service routing protocols model multi-agent
!
hostname leaf1
!
spanning-tree mode mstp
!
no aaa root
!
username admin role network-admin secret sha512 $6$pH0BUmSMW2k2xY3J$HXje/omD4D4figxJ5MKOgi3uND3CZko/oIKb9tTDMwvrqebsKXJlIto9eCnwDHLxzVbfCHpbTU5cMkF2re/DO1
!
vlan 100
   name Servers
!
interface Ethernet1
   description to-spine2-eth1
   no switchport
   ip address 10.0.0.1/31
!
interface Ethernet2
   description to-spine1-eth1
   no switchport
   ip address 10.0.0.5/31
!
interface Ethernet3
   description Host1
   switchport access vlan 100
   spanning-tree portfast
!
interface Ethernet4
!
interface Ethernet5
!
interface Ethernet6
!
interface Ethernet7
!
interface Ethernet8
!
interface Loopback0
   ip address 192.168.1.1/32
!
interface Management1
   ip address 192.168.133.111/24
!
interface Vlan100
   description Anycast-Gateway
   ip address 192.168.100.1/24
!
interface Vxlan1
   vxlan source-interface Loopback0
   vxlan udp-port 4789
   vxlan vlan 100 vni 10100
   vxlan learn-restrict any
!
ip routing
!
router bgp 65100
   router-id 192.168.1.1
   maximum-paths 4
   neighbor 10.0.0.0 remote-as 65000
   neighbor 10.0.0.0 description spine1
   neighbor 10.0.0.0 maximum-routes 12000
   neighbor 10.0.0.4 remote-as 65001
   neighbor 10.0.0.4 description spine2
   neighbor 10.0.0.4 maximum-routes 12000
   neighbor 192.168.0.1 remote-as 65000
   neighbor 192.168.0.1 update-source Loopback0
   neighbor 192.168.0.1 ebgp-multihop 5
   neighbor 192.168.0.1 send-community extended
   neighbor 192.168.0.1 maximum-routes 12000
   neighbor 192.168.0.2 remote-as 65001
   neighbor 192.168.0.2 update-source Loopback0
   neighbor 192.168.0.2 ebgp-multihop 5
   neighbor 192.168.0.2 send-community extended
   neighbor 192.168.0.2 maximum-routes 12000
   !
   vlan 100
      rd 192.168.1.1:10100
      route-target both 65000:10100
      redistribute learned
   !
   address-family evpn
      neighbor 192.168.0.1 activate
      neighbor 192.168.0.2 activate
   !
   address-family ipv4
      neighbor 10.0.0.0 activate
      neighbor 10.0.0.4 activate
      network 192.168.1.1/32
!
end



+++++++++++++++++++




leaf2#sh run
! Command: show running-config
! device: leaf2 (vEOS, EOS-4.24.5M)
!
! boot system flash:/vEOS-lab.swi
!
transceiver qsfp default-mode 4x10G
!
service routing protocols model multi-agent
!
hostname leaf2
!
spanning-tree mode mstp
!
no aaa root
!
username admin role network-admin secret sha512 $6$R2.dxqkNYXJRv6jF$jKXMTAMAVydwOZZQ1tYmd.ZdX4jhHylTUaQnGxVWF282i6LRqAdUIFXyildJ3KLXzyZK3ITB2ndyRZkKtrVtJ1
!
vlan 100
   name Servers
!
interface Ethernet1
   description to-spine1-eth2
   no switchport
   ip address 10.0.0.3/31
!
interface Ethernet2
   description to-spine2-eth2
   no switchport
   ip address 10.0.0.7/31
!
interface Ethernet3
   description Host2
   switchport access vlan 100
   spanning-tree portfast
!
interface Ethernet4
!
interface Ethernet5
!
interface Ethernet6
!
interface Ethernet7
!
interface Ethernet8
!
interface Loopback0
   ip address 192.168.1.2/32
!
interface Management1
   ip address 192.168.133.112/24
!
interface Vlan100
   description Anycast-Gateway
   ip address 192.168.100.1/24
!
interface Vxlan1
   vxlan source-interface Loopback0
   vxlan udp-port 4789
   vxlan vlan 100 vni 10100
   vxlan learn-restrict any
!
ip routing
!
router bgp 65101
   router-id 192.168.1.2
   maximum-paths 4
   neighbor 10.0.0.2 remote-as 65000
   neighbor 10.0.0.2 description spine1
   neighbor 10.0.0.2 maximum-routes 12000
   neighbor 10.0.0.6 remote-as 65001
   neighbor 10.0.0.6 description spine2
   neighbor 10.0.0.6 maximum-routes 12000
   neighbor 192.168.0.1 remote-as 65000
   neighbor 192.168.0.1 update-source Loopback0
   neighbor 192.168.0.1 ebgp-multihop 5
   neighbor 192.168.0.1 send-community extended
   neighbor 192.168.0.1 maximum-routes 12000
   neighbor 192.168.0.2 remote-as 65001
   neighbor 192.168.0.2 update-source Loopback0
   neighbor 192.168.0.2 ebgp-multihop 5
   neighbor 192.168.0.2 send-community extended
   neighbor 192.168.0.2 maximum-routes 12000
   !
   vlan 100
      rd 192.168.1.2:10100
      route-target both 65000:10100
      redistribute learned
   !
   address-family evpn
      neighbor 192.168.0.1 activate
      neighbor 192.168.0.2 activate
   !
   address-family ipv4
      neighbor 10.0.0.2 activate
      neighbor 10.0.0.6 activate
      network 192.168.1.2/32
!
end










