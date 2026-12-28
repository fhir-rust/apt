# apt repository for `fhir` and `fhir-axum`

On Debian or Ubuntu, amd64 or arm64:

```sh
sudo install -d /etc/apt/keyrings
curl -fsSL https://fhir-rust.github.io/apt/fhir.asc | sudo tee /etc/apt/keyrings/fhir.asc >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/fhir.asc] https://fhir-rust.github.io/apt stable main" |
  sudo tee /etc/apt/sources.list.d/fhir.list
sudo apt update
sudo apt install fhir        # CLI for fake FHIR test data
sudo apt install fhir-axum   # FHIR RESTful API server and schema initializer
```

The signing key fingerprint is:

`82BF 111F 4470 42D1 4B08  AF68 D272 4C1A 0E31 53FD`

Packages hold statically linked `musl` builds of the published
[`fhir-cli`](https://crates.io/crates/fhir-cli) and
[`fhir-axum`](https://crates.io/crates/fhir-axum) crates (with the 18
relational map assets installed to `/usr/share/fhir-axum/assets`). Because
`fhir-axum` is linked statically against `musl`, `FHIR_AXUM_BACKEND=oracle`
(which dynamically loads Oracle Instant Client) requires a `glibc` build.
Packages are written and signed by
[`scripts/release-apt.py`](https://github.com/fhir-rust/fhir-rust/blob/main/scripts/release-apt.py).

## Trademarks

HL7®, and FHIR® are the registered trademarks of Health Level Seven
International and their use of these trademarks does not constitute an
endorsement by HL7.
