# apt repository for the `fhir` command

On Debian or Ubuntu, amd64 or arm64:

```sh
sudo install -d /etc/apt/keyrings
curl -fsSL https://fhir-rust.github.io/apt/fhir.asc | sudo tee /etc/apt/keyrings/fhir.asc >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/fhir.asc] https://fhir-rust.github.io/apt stable main" |
  sudo tee /etc/apt/sources.list.d/fhir.list
sudo apt update
sudo apt install fhir
```

The package holds a statically linked build of the published
[`fhir-cli`](https://crates.io/crates/fhir-cli) crate. It is written by
[`scripts/release-apt.py`](https://github.com/fhir-rust/fhir-rust/blob/main/scripts/release-apt.py).

HL7®, and FHIR® are the registered trademarks of Health Level Seven International and their use of these trademarks does not constitute an endorsement by HL7.
