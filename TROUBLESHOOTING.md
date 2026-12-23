# Troubleshooting Notes

A few problems that were interesting to solve.

[Overview](README.md) · [Network](docs/network-and-access.md)

## Internet drops during backups

**Symptom.** The internet connection dropped several times over two months. The DSL modem froze and had to be restarted by hand. A backup limit of `30M` was supposed to keep upload capacity free.

**The clue.** The log showed a failure fourteen minutes after a cloud backup had started.

**Cause.** In rclone, `30M` means 30 MiB (megabytes) per second, not megabits. That is about 250 Mbps on a line with 47 Mbps of upload, so the limit did nothing. [rclone documentation](https://rclone.org/docs/#bwlimit-bwtimetable)

**Fix.** The limit was set to `3.5M`, about 60% of the upload, and no further drops were recorded during the follow-up. As a safety net, a smart plug now restarts a frozen modem automatically.

This supports an overloaded line as the explanation, but does not prove why the modem froze.

## An access point that answered but would not join

**Symptom.** A new UniFi access point had power and an address and answered pings. The controller, in another VLAN, showed it as an ordinary client.

**Cause.** A shell on the access point showed that it was looking for its controller under the name `unifi`, which did not exist in DNS.

**Fix.** Pointing it to the controller solved the problem at once, and a DNS entry for the name was added:

```sh
set-inform http://192.168.40.18:8080/inform
```

## A proxy that changed the caller's address

**Symptom.** The calendar on the private website stopped updating. The last saved copy stayed visible, so it took about a week to notice.

**Cause.** Node-RED answered calendar requests only if they came from the web proxy. When traffic behind the proxy was encrypted, a small local Caddy proxy was placed in front of it. Node-RED now saw that proxy as the caller and refused with HTTP 403.

**Fix.** The local proxy checks the original caller and passes the address on; Node-RED accepts only this combination. Requests from elsewhere are still refused.

## A backup that left a service stopped

**Symptom.** Immich was offline for most of a day after its daily backup had failed.

**Cause.** The container is stopped for its backup. This time the shutdown hung, and the backup job gave up after 20 minutes. The container was still running at that point, so the job left it alone. Ten minutes later the delayed shutdown was forced through, and nothing started the container again.

**Fix.** It was started by hand, and the next backup ran normally. Why the shutdown hung is unknown; it was the only case in 206 backup logs.

## More cases

- [Remote VR access: three hidden faults behind one failed connection](docs/virtual-desktop-remote-access.md)
- [Caddy: lost certificates, a lost module and a skipped check](Caddy/Caddy.md#what-went-wrong)
