# Changelog

All notable changes to `pushinbr/pam-contracts` are documented here. The
package follows Semantic Versioning.

## 1.2.0 - 2026-12-02

- Add the transport contracts under `Pam\Contracts\Transport`:
  `TransportProviderInterface`, `TransportApplicationInterface`,
  `TransportDescriptor`, `TransportKind`, `TransportCapability`,
  `TransportContext`, `TransportMessage`, `MessageResult`,
  `MessageDisposition`, `TransportEventCode`, and `TransportWorker`. They were
  documented and used by `pushinbr/nimbus` (`App::transport()`), but were
  missing from the published 1.1.0 package.

## 1.1.0 - 2026-08-21

- Release published with PAM 2: HTTP, package, and runtime compatibility
  contracts. Earlier changes are in the root PAM CHANGELOG.md.
