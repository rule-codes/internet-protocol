# internet-protocol

Use this package for the `InternetProtocol` namespace that the Internet Protocol packages share, also named `IP`. It declares `InternetProtocol`, its acronym `IP`, and nothing else. For an address of either version, use swift-ip-address (`IP.Address`). Version 4 of the protocol is IETF RFC 791, in swift-ietf-rfc-791; the addresses of version 6 are RFC 4291, in swift-ietf-rfc-4291.

## Laws

- `InternetProtocol` is an uninhabited namespace, and `IP` is its typealias. A package that names a part of the Internet Protocol declares it beneath this namespace and depends on this package.
