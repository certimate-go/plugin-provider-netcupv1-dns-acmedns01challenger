# Netcup v1 ACME DNS-01 provider for Certimate

Creates and cleans up TXT records for DNS-01 using [Netcup v1](https://www.netcup.eu/).
See the [lego configuration reference](https://go-acme.github.io/lego/dns/netcupv1/).

The plugin uses [lego](https://github.com/go-acme/lego/tree/ba18f5cf9c5b693056453d2b3e6344b1870ebe53/providers/dns/netcupv1) as a Go dependency.

[Brand artwork](https://www.netcup.com/favicon.ico)

The Netcup v1 challenge endpoint requires the effective TXT name to start with `_acme-challenge.`.
