 | First Header  | Second Header |
| ------------- | ------------- |
| firewall { |
    name DMZ-to-LAN { |
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
                related enable
            }
        }
        rule 15 {
            action accept
            description "wazuh communication from web01"
            destination {
                address 172.16.200.10
                port 1514,1515
            }
            protocol tcp
            source {
                address 0.0.0.0/0
            }
        }
    }
    name DMZ-to-WAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
    }
    name LAN-to-DMZ {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            description "allow wazuh to communicate with established connection"
            state {
                established enable
                related enable
            }
        }
        rule 10 {
            action accept
            description "allow http from lan to web01"
            destination {
                address 172.16.50.3
                port 80,443
            }
            protocol tcp
            source {
                address 172.16.150.10
            }
        }
        rule 11 {
            action accept
            description "allow ssh frommgmt01 to DMZ"
            destination {
                address 172.16.50.3
                port 22
            }
            protocol tcp
            source {
                address 172.16.150.10
            }
        }
        rule 15 {
            action accept
            description "allow DNS from LAN to DMZ"
            destination {
                port 53
            }
            protocol udp
        }
    }
    name LAN-to-WAN {
        default-action drop
        rule 1 {
            action accept
            description "allow outbound traffic from LAN to WAN"
            protocol all
        }
        rule 10 {
            action accept
            description "allow and log HTTP/HTTPS"
            destination {
                port 80,443
            }
            log enable
            protocol tcp
        }
    }
    name WAN-to-DMZ {
        default-action drop
        enable-default-log
        rule 10 {
            action accept
            destination {
                address 172.16.50.3
                port 80
            }
            protocol tcp
            source {
                address 0.0.0.0/0
            }
        }
    }
    name WAN-to-LAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            description "allow established connections to return"
            state {
                established enable
                related enable
            }
        }
    }
}
interfaces {
    ethernet eth0 {
        address 10.0.17.126/24
        description SEC350-WAN
        hw-id 00:50:56:a1:e1:51
    }
    ethernet eth1 {
        address 172.16.50.2/29
        description SEC350-DMZ
        hw-id 00:50:56:a1:29:d8
    }
    ethernet eth2 {
        address 172.16.150.2/24
        description SEC350-LAN
        hw-id 00:50:56:a1:24:e8
    }
    loopback lo {
    }
}
nat {
    source {
        rule 10 {
            description "NAT from DMZ to WAN"
            outbound-interface eth0
            source {
                address 0.0.0.0
            }
            translation {
                address masquerade
            }
        }
        rule 11 {
            description "NAT FROM LAN TO WAN"
            outbound-interface eth0
            source {
                address 172.16.150.0/24
            }
            translation {
                address masquerade
            }
        }
        rule 12 {
            description "NAT FROM MGMT TO WAN"
            outbound-interface eth0
            source {
                address 172.16.200.0/28
            }
            translation {
                address masquerade
            }
        }
    }
}
protocols {
    rip {
        interface eth2 {
        }
        network 172.16.50.0/29
    }
    static {
        route 0.0.0.0/0 {
            next-hop 10.0.17.2 {
            }
        }
        route 172.16.50.0/29 {
            next-hop 172.16.50.2 {
            }
        }
    }
}
service {
    dns {
        forwarding {
            allow-from 172.16.50.0/29
            allow-from 172.16.150.0/24
            listen-address 172.16.20.2
            listen-address 172.16.50.2
            listen-address 172.16.150.2
            system
        }
    }
    ssh {
        listen-address 0.0.0.0
    }
}
system {
    config-management {
        commit-revisions 100
    }
    conntrack {
        modules {
            ftp
            h323
            nfs
            pptp
            sip
            sqlnet
            tftp
        }
    }
    console {
        device ttyS0 {
            speed 115200
        }
    }
    host-name fw1-charlie
    login {
        user vyos {
            authentication {
                encrypted-password ****************
                plaintext-password ****************
            }
        }
    }
    name-server 10.0.17.2
    ntp {
        server time1.vyos.net {
        }
        server time2.vyos.net {
        }
        server time3.vyos.net {
        }
    }
    syslog {
        global {
            facility all {
                level info
            }
            facility protocols {
                level debug
            }
        }
    }
}
zone-policy {
    zone DMZ {
        from LAN {
            firewall {
                name LAN-to-DMZ
            }
        }
        from WAN {
            firewall {
                name WAN-to-DMZ
            }
        }
        interface eth1
    }
    zone LAN {
        from DMZ {
            firewall {
                name DMZ-to-LAN
            }
        }
        from WAN {
            firewall {
                name WAN-to-LAN
            }
        }
        interface eth2
    }
    zone WAN {
        from DMZ {
            firewall {
                name DMZ-to-WAN
            }
        }
        from LAN {
            firewall {
                name LAN-to-WAN
            }
        }
        interface eth0
    }
} | woe|
