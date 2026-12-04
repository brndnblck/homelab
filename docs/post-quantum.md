# Post-quantum access

SSH requires the hybrid key exchange `mlkem768x25519-sha256`. Password and
public-key authentication remain available. No client keys need replacing.
Clients without this key exchange cannot connect.

Nginx Proxy Manager requires TLS 1.3 with `X25519MLKEM768` on its HTTPS
listeners. TLS 1.2 and classical-only TLS 1.3 clients are rejected. Existing
Let's Encrypt certificates and renewals remain in use: certificate signatures
and key exchange are separate. This policy protects key establishment; it does
not make the existing certificate or SSH host-key signatures post-quantum.

The policy covers connections terminating at this host. It does not configure
Cloudflare's public edge, Tunnel transport, application upstreams, or direct
HTTP application ports. Port 80 remains available for redirects and ACME HTTP
validation; the NPM administration interface on port 81 remains unchanged.

## Configuration

- `security/sshd-pq-kex.conf.template` is provisioned as
  `/etc/ssh/sshd_config.d/35-post-quantum.conf`, before Fedora's
  `40-redhat-crypto-policies.conf`. Check the effective policy after OS updates.
- `security/nginx-pq-http.conf.template` is provisioned as
  `/etc/homelab/nginx-pq-http.conf`. The Nginx unit mounts it read-only at that
  same path inside the container, and creates a symlink from NPM's
  [custom HTTP hook](https://nginxproxymanager.com/advanced-config/#custom-nginx-configurations),
  `/data/nginx/custom/http_top.conf`. The hook is owned by this policy.
- NPM is pinned to the image digest that supplies the required hybrid TLS group.
  Test a replacement image before updating that digest.

The HTTP hook uses OpenSSL's `MinProtocol`, `MaxProtocol`, and `Groups`
configuration commands. These constrain the SSL contexts even though NPM's
generated includes still name TLS 1.2. It also disables `AllowNoDHEKEX` and
`PreferNoDHEKEX` so TLS 1.3 resumption requires fresh key exchange, and disables
early data. See the [OpenSSL configuration command reference](https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/).

Keep the read-only mount outside `/data/nginx` and `/etc/nginx/conf.d`. NPM's
startup scripts recursively change ownership in those directories and fail on a
read-only mounted file. Their configuration rewrite skips symlinks, allowing the
custom hook to reference the protected file. The unit recreates that link before
every start, including after restoring application state.

Do not add a server-level `ssl_conf_command` in NPM Advanced configuration:
[Nginx inherits the entire command list only when the child has none](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_conf_command).
After changing proxy hosts or upgrading NPM, test every HTTPS name for rejection
of TLS 1.2 and classical TLS 1.3. Do not edit NPM's generated host files.

## Existing-host rollout

Ignition only applies at first boot. These repo changes do not update an installed
host through `make build`. Run local validation with
`make lint-yaml lint-shell lint-python validate-butane validate-templates test`;
native systemd validation also needs Linux.

Keep a password-authenticated LAN SSH connection open throughout the rollout.
Use its existing trusted host key. Before changing anything, save the current
Nginx unit, custom hook (preserving symlinks), and any existing policy files in a
root-only rollback directory. Record which files were absent. Compare the deployed
unit with the repo version before replacing it, preserving unrelated live settings.

1. Install the reviewed SSH policy as root, mode `0644`, at the path above.
   Run `sudo sshd -t` and inspect `sudo sshd -T` for exactly
   `KexAlgorithms mlkem768x25519-sha256` and `PasswordAuthentication yes`.
   Reload `sshd`, then make fresh connections for the tests below. A reused SSH
   control connection does not test the new negotiation policy.
2. Install the reviewed Nginx policy as root, mode `0644`, at its source path.
   Confirm NPM has no pre-existing custom hook that would be replaced by the symlink.
   Test the candidate with the installed Nginx/OpenSSL before activation. Include
   all existing generated proxy hosts and the default TLS listener in that test.
3. Install the reviewed Nginx unit, verify it with `systemd-analyze verify`, and
   run `sudo systemctl daemon-reload`. Restart `container-nginx.service` to
   activate the mount and discard pre-policy connections, cached sessions, and
   ephemeral ticket keys. This briefly interrupts proxied applications.
4. Verify NPM startup, `nginx -t`, the read-only mount, and the effective
   `nginx -T` policy. Run all positive and negative checks below. Verify port 80
   ACME handling and certificate settings were preserved. Do not force a renewal
   just to test key exchange.

If SSH checks fail, use the retained LAN connection to restore the previous
drop-in (or remove it if previously absent), validate, and reload `sshd`.
If NPM fails startup or any HTTPS policy test, restore its saved unit and custom
hook before restarting: remove the managed symlink if the hook was previously
absent. The old unit lacks the mount needed by that symlink. Restore any prior
policy files, reload systemd, and restart NPM. This returns HTTPS to the old
compatibility policy.
Keep the recovery connection until fresh SSH and HTTPS checks have passed.

## SSH checks

These commands make new connections without changing local SSH configuration:

```sh
ssh -S none -o StrictHostKeyChecking=yes \
  -o KexAlgorithms=mlkem768x25519-sha256 core@server.lan true

ssh -S none -o StrictHostKeyChecking=yes \
  -o KexAlgorithms=curve25519-sha256 core@server.lan true

ssh -S none -o StrictHostKeyChecking=yes \
  -o KexAlgorithms=ecdh-sha2-nistp256 core@server.lan true
```

The hybrid connection must succeed. Both classical connections must fail during
key exchange with `no matching key exchange method found`, before authentication.
An authentication failure or timeout is not proof of enforcement. Verify password
login with a fresh hybrid connection using `-o PubkeyAuthentication=no
-o PreferredAuthentications=password`; enter the password at the terminal's hidden
prompt, never as a command argument or in a saved file.

## HTTPS checks

Use OpenSSL 3.5 or newer. Run from the server against `127.0.0.1:443` to test the
origin, then repeat from the intended client network against the actual public
endpoint. Test each configured name, currently `index`, `storage`, `download`,
`tv`, `movies`, `music`, `subs`, `books`, and `home` under `brblck.com`.

```sh
name=index.brblck.com
openssl s_client -connect 127.0.0.1:443 -servername "$name" \
  -verify_hostname "$name" -verify_return_error \
  -groups X25519MLKEM768 -tls1_3 -brief </dev/null

openssl s_client -connect 127.0.0.1:443 -servername "$name" \
  -groups X25519 -tls1_3 -brief </dev/null

openssl s_client -connect 127.0.0.1:443 -servername "$name" \
  -groups P-256 -tls1_3 -brief </dev/null

openssl s_client -connect 127.0.0.1:443 -servername "$name" \
  -tls1_2 -brief </dev/null
```

The hybrid check must show TLS 1.3, `X25519MLKEM768`, and valid hostname/certificate
verification. All three negative checks must fail at the TLS handshake. Test
unknown SNI and no SNI too: the default listener must continue rejecting them.
Finally request each site's normal HTTP path over the successful hybrid TLS
connection and compare its response with the site's baseline.

For resumption, obtain a TLS 1.3 ticket with a hybrid connection, then supply it
to `openssl s_client -sess_in` with `-allow_no_dhe_kex` and only classical groups.
The resumed attempt must fail; the same ticket with the hybrid group should work.
Keep ticket files root-only and remove them afterwards. A reported negotiated
group alone is insufficient evidence for fresh key exchange on resumed sessions.
