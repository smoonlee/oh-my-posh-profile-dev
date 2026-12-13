# PwshProfile.EndOfLife changelog

All notable changes to the independently released module are documented here.

## [1.1.0] - 2026-12-13

- Refresh the supported product catalog and tab completion from endoflife.date.
- Added products: `bind-9`, `ceph`, `chromecast`, `dapr`, `external-dns`, `geoserver`, `git`, `jfrog-xray`, `jira-service-management`, `kiali`, `liquibase-secure`, `livewire`, `nestjs`, `nura`, `pgadmin`, `samba`, `varnish`.
- Lifecycle dates continue to be fetched live when queried.

## [1.0.1] - 2026-09-07

- Refresh the supported product catalog and tab completion from endoflife.date.
- Fix `-ListProducts` so it uses the generated product list and does not require
  `-ProductName`.

## [1.0.0] - 2026-08-26

- Initial release with `Get-EolInfo`, lifecycle filters, and generated product
  validation.
