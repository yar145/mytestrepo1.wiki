[HP Switch Software - Using the CLI](https://support.hpe.com/hpesc/public/docDisplay?docId=c04725125&docLocale=en_US)

[HP 5820 Switch Series - BGP Configuration: Controlling Route Distribution and Reception](https://support.hpe.com/hpesc/public/docDisplay?docId=emr_na-c03212539#N10011)

Enter system view.

Command: system-view

Enter BGP view.

Command: bgp as-number

Configure manual route summarization.

Command: aggregate ip-address { mask | mask-length } [ as-set | attribute-policy route-policy-name | detail-suppressed | origin-policy route-policy-name | suppress-policy route-policy-name ]*


[HPE FlexNetwork 5510 HI Switch Series Layer 3—IP Routing Configuration Guide](https://techhub.hpe.com/eginfolib/networking/docs/switches/5510hi/5200-0077b_l3-ip-rtng_cg/content/index.htm)

[HP 5820 Switch Series - BGP Configuration: BGP Configuration Examples](https://support.hpe.com/hpesc/public/docDisplay?docId=c03212598&docLocale=en_US)

## Upgrade

<hpl1>boot-loader file flash:/5520HI-CMW710-R6530P03.ipe  slot 1 main
