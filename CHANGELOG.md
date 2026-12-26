# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Added the network requests, carved out of io-free's `net` module: streams (`NetRead`, `NetWrite`, `NetClose`, `NetConnect`, `NetOpen`), TLS (`NetTlsUpgrade`, `NetTlsAccept`), datagram sockets (`NetBind`, `NetSendTo`) and the wait (`NetWait`), with the `Net` group, its `net_group!` macro and the `NetSlot` slot.

  Paths `io_free::net::*` become `io_net::*`. The `Io` methods come with the `NetAsk` trait, the host's `filled`, `received`, `streamed` and `woken` with the `NetAnswer` trait, and the write chunk is `NET_WRITE_CHUNK`.

- Added `NetTimeoutRefused`, the source of the `NetError::Failed` a host answers to a read asking a timeout when it takes none, so that a coroutine can tell it from a stream that failed.
