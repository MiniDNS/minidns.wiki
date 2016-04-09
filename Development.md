Roadmap
-------

- Improve IPv6 support
- Support TLSA rollover. [Issue #31](https://github.com/rtreffer/minidns/issues/31)
- Document ExtendedLRUCAche
- Get rid of `toLowerCase()`, i.e. toLowerCase without `Locale.US`


- Make DNSClient return the first non-error response message
- Introduce higher level API which returns e.g. RRSet for a given query (e.g. "foo.bar.com", TYPE.A)
- Maybe even allowing querying for TYPE.A and TYPE.AAAA