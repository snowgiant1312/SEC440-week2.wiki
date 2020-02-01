VYOS modifications:

OPT address added on both vyos and vrrp: 10.0.6.1 (vrrp) 10.0.6.2 (vyos1) 10.0.6.3 (vyos2) 10.0.6.10 (vrrp for ha)

NAT source rule 15 added for OPT interface

NAT SOURCE RULE 15

    outbound-interface eth0
    
    source {
        
        address 10.0.6.0/24

        }

        translation {
       
            address masquerade

        }

NAT Destination rule 10: changed port forwarding on routers to point to ha vrrp address 10.0.6.10


HA servers config:

netstat to set ip, gateway

HAproxy and keepalive used for load balancing and high availability

10.0.6.1 - gateway for opt and ha servers
10.0.6.10 - vrrp on routers for ha servers
10.0.6.11 - ha1
10.0.6.12 - ha2

**haproxy conf:**

frontend http_front

   bind *:80

   stats uri /haproxy?stats

   default_backend http_back

backend http_back
   
   balance roundrobin

   server web02-rob 10.0.5.110:80 check

   server web03-rob 10.0.5.111:80 check




**keepalive conf:**

global_defs {

   smtp_server localhost

   smtp_connect_timeout 30

}
 
vrrp_instance VI_1 {

    state MASTER

    interface ens160

    virtual_router_id 101

    priority 101

    advert_int 1

    authentication {

        auth_type PASS

        auth_pass 1111

    }

    virtual_ipaddress {

        10.0.6.10

    }

}

(config is similar on ha2 with a slightly different priority)


WEB server changes:
firewall disabled on web03 to enable traffic through and httpd added 