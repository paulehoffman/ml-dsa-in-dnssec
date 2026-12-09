This repo is an informal place to list implementations of DNSSEC (authoritative servers, validating resolvers, signers, ...) that support ML-DSA using codepoint 18 from [the IANA registry](https://www.iana.org/assignments/dns-sec-alg-numbers#dns-sec-alg-numbers-1) using the brief definition in [this draft](https://www.iana.org/go/draft-westerbaan-dnssec-mldsa-03).

Pull requests are welcome. This repo will probably become useless around March 2027 and may be frozen around then.

# Authoritative Servers

- [PowerDNS Auth](https://www.powerdns.com/). Supported on [master](https://github.com/PowerDNS/pdns/pull/17773), expected to be released for 5.2.0

- [Loop](https://akira.org/loop/): Supported in versions 1.99.22 and above (there were no algorithm related changes necessary for authoritiative service, but some buffer sizes had to be updated in DNS UPDATE and inline signing codepaths).

# Validating Resolvers

- [Cloudflare 1.1.1.1](https://blog.cloudflare.com/post-quantum-dnssec-1111/)

- [PowerDNS Rec](https://www.powerdns.com/). Supported on [master](https://github.com/PowerDNS/pdns/pull/17773), expected to be released for 5.5.0

- [dnspython](https://www.dnspython.org/) (starting in 2.9)

- [Hark](https://github.com/jackboykin/hark) (on master)

- [Loop](https://akira.org/loop/): Supported in versions 1.99.22 and above. PQ downgrade protection is enabled by default and can be configured using the `dnssec-pq-lenient-validation` view-level config option.

# Signers

- [dnspython](https://www.dnspython.org/) (starting in 2.9)

- [Loop](https://akira.org/loop/): Supported in versions 1.99.22 and above. Implements hedged ML-DSA-44 signing currently. Support is also implemented for MLDSA44 in encrypted DNSKEY private-key files and PKCS#11 HSMs. [Article on simple manual signing](https://akira.org/blog/eeecfa96-bba4-11f1-9653-d83adda33030/).

- [jdnssec-tools](https://github.com/dblacka/jdnssec-tools) (starting in 0.22.1) 

- [Sigillum](https://github.com/ptudor/sigillum-dnssec) (starting in [1.3.0](https://github.com/ptudor/sigillum-dnssec/releases/tag/v1.3.0)). Supports ML-DSA-44-only zones and permanent parallel signing with a classical algorithm. [Announcement and deployment notes](https://lnkd.in/p/gu9MGiYW).

# Test zones

- mldsa.huque.com (signed by Shumon Huque, alg 18, compact denial of existence)

- mldsan3.huque.com (signed by Shumon Huque, alg 18, pre-computed NSEC3)

- [dnstest.dev](https://dnstest.dev) by Cloudflare includes among others

  - `valid.mldsa44.dnstest.dev` signed only by 18
  - `dual-valid.mldsa44.dnstest.dev` signed by 13 and 18
  - `downgrade.mldsa44.dnstest.dev` is like dual, but alg 18 RRsigs are stripped to test downgrade protection of validator

- `mldsa44.frankenmodel.com` signed using Loop, alg 18, following the [article on simple manual signing](https://akira.org/blog/eeecfa96-bba4-11f1-9653-d83adda33030/)

- `mldsa44.ptudor.net` signed using Sigillum, alg 18

# Libraries

<https://codeberg.org/miekg/dns> supports ML-DSA-44 since 0.6.98.

# Testing software

- <https://codeberg.org/pawal/gonemaster> supports ML-DSA-44 since 1.7.1.

- <https://github.com/shuque/adns_server> An authoritative DNS server for testing and prototyping

- [Sigillum Validator](https://github.com/ptudor/sigillum-dnssec/tree/v1.3.0/validator) supports ML-DSA-44 starting in 1.3.0 and reports the classical and ML-DSA-44 validation paths separately. [Live instance](https://www.any53.com/dnssec/?domain=mldsa44.ptudor.net&mode=extended&type=TXT).

# Future
