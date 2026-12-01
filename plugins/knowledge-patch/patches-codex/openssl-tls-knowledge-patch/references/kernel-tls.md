# Linux Kernel TLS

## Record I/O and payload limits

### Transmit record boundaries and allocation failure

*Source: `kernel-tls`.*

A `send()` normally closes the record, while `MSG_MORE` holds plaintext until a send without the flag or until the record fills. An `ENOMEM` failure rejects the entire call and preserves data buffered by earlier `MSG_MORE` calls.

### Receive error codes

*Source: `kernel-tls`.*

The kernel waits for a complete TLS record before decrypting it. A read fails with `EINVAL` for a TLS version mismatch, `EMSGSIZE` for an oversized record, or `EBADMSG` for other decryption failures.

### Receiving TLS control records

*Source: `kernel-tls`.*

Use `recvmsg()` with ancillary buffer space for the one-byte type in a `SOL_TLS` / `TLS_GET_RECORD_TYPE` message. A control record causes an error without an ancillary buffer, and a single receive returns bytes of only one record type.

```c
#include <linux/tls.h>
#include <sys/socket.h>

ssize_t recv_tls_record_data(int fd, void *buf, size_t len, unsigned char *type)
{
    _Alignas(struct cmsghdr) unsigned char control[CMSG_SPACE(sizeof(*type))];
    struct iovec iov = { .iov_base = buf, .iov_len = len };
    struct msghdr msg = {
        .msg_iov = &iov,
        .msg_iovlen = 1,
        .msg_control = control,
        .msg_controllen = sizeof(control),
    };

    ssize_t n = recvmsg(fd, &msg, 0);
    if (n > 0) {
        *type = 23; /* Application data */
        struct cmsghdr *cmsg = CMSG_FIRSTHDR(&msg);
        if (cmsg && cmsg->cmsg_level == SOL_TLS &&
            cmsg->cmsg_type == TLS_GET_RECORD_TYPE) {
            *type = *CMSG_DATA(cmsg);
        }
    }
    return n;
}
```

### Outgoing plaintext record limit

*Source: `kernel-tls`.*

Use `TLS_TX_MAX_PAYLOAD_LEN` to enforce the peer's advertised `record_size_limit` on outgoing plaintext fragments. For TLS 1.2 use `record_size_limit` (valid option range 64–16384 bytes), and for TLS 1.3 use `record_size_limit - 1` (63–16384 bytes) to allow for the inner content-type byte.

## TLS key updates

### TLS 1.3 key-update handoff

*Source: `kernel-tls`.*

Install new crypto state after a TLS 1.3 KeyUpdate with `setsockopt()` at `SOL_TLS`, retaining the existing version and cipher and preventing key/nonce reuse in userspace. Set `TLS_TX` after sending KeyUpdate and before the next outgoing record, and set `TLS_RX` after reading a peer KeyUpdate to clear `EKEYEXPIRED` on reads and restore `poll()` read readiness.

## Offload and direct decryption

### Zero-copy file transmission with device offload

*Source: `kernel-tls`.*

With NIC offload, `TLS_TX_ZEROCOPY_RO` lets `sendfile()` transmit file data without a kernel copy. Keep the submitted file bytes immutable until transmission completes to preserve TLS authentication across TCP retransmissions.

### Direct receive with trusted TLS 1.3 peers

*Source: `kernel-tls`.*

Use `TLS_RX_EXPECT_NO_PAD` to enable direct decryption into application buffers with trusted TLS 1.3 peers. A padded or control record triggers a second decryption into a kernel buffer and increments `TlsDecryptRetry` (`TlsRxNoPadViolation` counts retries on application records only).

## Network namespace counters

### Per-namespace kTLS counters

*Source: `kernel-tls`.*

Read `/proc/net/tls_stat` in the socket's network namespace, where `TlsCurrTxDevice` counts active device-offloaded transmit sessions and `TlsTxDevice` counts all such sessions opened. For key updates, `TlsTxRekeyOk` and `TlsRxRekeyOk` count successes, `TlsTxRekeyError` and `TlsRxRekeyError` count failures, and `TlsRxRekeyReceived` counts peer KeyUpdate messages that require a new receive key.
