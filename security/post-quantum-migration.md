# Post-quantum migration

Use hybrid post-quantum key exchange first on links that carry credentials,
unpublished tournament data, or private archives. For TLS 1.3, use
X25519MLKEM768. For SSH, prefer mlkem768x25519-sha256, with the OpenSSH
sntrup761/X25519 hybrid available during rollout. Track certificate, host-key
and account-key signatures independently. ML-KEM establishes keys and ML-DSA
signs data. [NIST standards](https://csrc.nist.gov/projects/post-quantum-cryptography)

| Project | Connection to verify | Where to change it |
| --- | --- | --- |
| Black Rod | Results HTTPS, deployment SSH, outbound API, database and SMTP | Public HTTPS edge, Linode OpenSSH, Rust clients and service endpoints |
| APDA Forum | Forum HTTPS and deployment SSH | Public HTTPS edge, WordPress origin, OpenSSH |
| MIT-Tab | Tournament HTTPS, backup storage, outbound API and database | DigitalOcean App Platform or self-hosted edge, application runtime and service endpoints |
| NU-TAB Deployer | Deployer and generated site HTTPS, provisioning API and shared MySQL | App Platform, deployer runtime and DigitalOcean endpoints |
| Committee Blog | Browser HTTPS, frontend-to-API HTTPS and database | Cloud Run or Google Cloud load balancer, frontend NGINX and database endpoint |
| Results Matcher | Optional HTTPS capture of published cards | Operator's Python/OpenSSL runtime and source endpoint |
| DebateArchiveTools | Local file conversion and external archive transfer | Operator's transport tools |
| APDABylaws and this repository | GitHub browsing, clone, push and repository signatures | GitHub and contributor tooling |
| mittab-terraform | Experimental SSH provisioning | Replace the obsolete VM image and verify the provisioner client before reuse |

The archived APDA-Tech-Committee Black Rod fork follows the maintained MIT-Tab
repository.

## Verify before enforcing

Run the following with OpenSSL 3.5 or later. Use a trusted certificate and the
actual hostname for each leg. A successful handshake with this single allowed
group verifies hybrid key exchange for the connection tested.

```sh
host=results.apda.online
timeout 15 openssl s_client -connect "$host:443" -servername "$host" \
  -verify_hostname "$host" -verify_return_error -tls1_3 \
  -groups X25519MLKEM768 -brief </dev/null
```

Check the negotiated group and certificate or peer signature separately. Run
the probe from the actual client network where possible. A public-edge test
covers the edge only. Independently verify TLS from the edge to the origin and
from the application to databases, storage and external APIs. Check a classical
client against public sites while compatibility is required.

For deployment SSH, verify the KEX reported by the workflow and the pinned
server host key. Enable hybrid-only mode after a successful staging deployment
with the same server policy, then confirm it on production. Retain operator
access while making server changes. Revert the hybrid-only toggle if an
incompatible host needs to be restored, and record the fallback.

Record the date, connection endpoints, negotiated algorithm, authentication
algorithm and owner in the rollout record. Use protocol and vendor support to
plan signature rotation. Existing Ed25519 and RSA authentication keys are
classical. Test issuance, verification, trust distribution, rollback and
renewal before switching a production certificate or SSH authentication method.
[OpenSSH post-quantum guidance](https://www.openssh.org/pq.html)

## Public handshake baseline

On December 3, 2026, certificate-verified TLS 1.3 probes negotiated
X25519MLKEM768 at results.apda.online, apda.online, nu-tab.com, the committee
blog's Cloud Run frontend, and api.digitalocean.com. Each used an ECDSA
handshake signature. This establishes the public-edge baseline.

api.stripe.com and nyc3.digitaloceanspaces.com rejected a hybrid-only offer
during the same probes. Both accepted a classical X25519 offer and used RSA-PSS
handshake signatures. Keep compatible client settings for those services
and recheck vendor support before requiring hybrid key exchange on those links.
