# Installing from sources

## Released packages

This page describes downloading and verifying `apache-airflow-providers-common-ai` provider version
`1.3.0` using officially released packages.
You can also install the provider package - as most Python packages - via
[PyPI](https://pypi.org/project/apache-airflow-providers-common-ai/1.3.0) .
You can choose different version of the provider by selecting different version from the drop-down at
the top-left of the page.

The Source packages are official packages of the Apache Software Foundation - and the ones that you
can use is you want to build the packages yourself from the source code and be sure that the
provenance of the packages is verified and matches the source code from the repository and you can verify
the checksums and signatures of the packages.

The `sdist` and `whl` packages released are the convenience packages - of installation also installed from
the same sources and you can still verify the origin of the packages and want to verify checksums
and signatures of the packages. The packages are available via the
[Official Apache Software Foundations Downloads](https://dlcdn.apache.org/)

The downloads are available at:

* [Sources package for providers](https://www.apache.org/dyn/closer.lua/airflow/providers/apache_airflow_providers-2026-12-01-source.tar.gz) ([asc](https://downloads.apache.org/airflow/providers/apache_airflow_providers-2026-12-01-source.tar.gz.asc), [sha512](https://downloads.apache.org/airflow/providers/apache_airflow_providers-2026-12-01-source.tar.gz.sha512))
* [Sdist package](https://www.apache.org/dyn/closer.lua/airflow/providers/apache-airflow-providers-common-ai-1.3.0.tar.gz) ([asc](https://downloads.apache.org/airflow/providers/apache-airflow-providers-common-ai-1.3.0.tar.gz.asc), [sha512](https://downloads.apache.org/airflow/providers/apache-airflow-providers-common-ai-1.3.0.tar.gz.sha512))
* [Whl package](https://www.apache.org/dyn/closer.lua/airflow/providers/apache_airflow_providers_common_ai-1.3.0-py3-none-any.whl) ([asc](https://downloads.apache.org/airflow/providers/apache_airflow_providers_common_ai-1.3.0-py3-none-any.whl.asc), [sha512](https://downloads.apache.org/airflow/providers/apache_airflow_providers_common_ai-1.3.0-py3-none-any.whl.sha512))

If you want to install from the source code, you can download from the sources link above, it will contain
a `INSTALL` file containing details on how you can build and install the provider.

## Release integrity

[PGP signatures KEYS](https://downloads.apache.org/airflow/KEYS)

It is essential that you verify the integrity of the downloaded files using the PGP or SHA signatures.
The PGP signatures can be verified using GPG or PGP. Please download the KEYS as well as the asc
signature files for relevant distribution. It is recommended to get these files from the
main distribution directory and not from the mirrors.

```bash
gpg -i KEYS
```

or

```bash
pgpk -a KEYS
```

or

```bash
pgp -ka KEYS
```

To verify the binaries/sources you can download the relevant asc files for it from main
distribution directory and follow the below guide.

```bash
gpg --verify apache-airflow-providers-********.asc apache-airflow-*********
```

or

```bash
pgpv apache-airflow-providers-********.asc
```

or

```bash
pgp apache-airflow-providers-********.asc
```

Example:

```console
$ gpg --verify apache-airflow-providers-common-ai-1.3.0.tar.gz.asc apache-airflow-providers-common-ai-1.3.0.tar.gz
  gpg: Signature made Sat 11 Sep 12:49:54 2021 BST
  gpg:                using RSA key CDE15C6E4D3A8EC4ECF4BA4B6674E08AD7DE406F
  gpg:                issuer "kaxilnaik@apache.org"
  gpg: Good signature from "Kaxil Naik <kaxilnaik@apache.org>" [unknown]
  gpg:                 aka "Kaxil Naik <kaxilnaik@gmail.com>" [unknown]
  gpg: WARNING: The key's User ID is not certified with a trusted signature!
  gpg:          There is no indication that the signature belongs to the owner.
  Primary key fingerprint: CDE1 5C6E 4D3A 8EC4 ECF4  BA4B 6674 E08A D7DE 406F
```

The "Good signature from ..." is indication that the signatures are correct.
Do not worry about the "not certified with a trusted signature" warning. Most of the certificates used
by release managers are self signed, that's why you get this warning. By importing the server in the
previous step and importing it via ID from `KEYS` page, you know that this is a valid Key already.

For SHA512 sum check, download the relevant `sha512` and run the following:

```bash
shasum -a 512 apache-airflow-providers-********  | diff - apache-airflow-providers-********.sha512
```

The `SHASUM` of the file should match the one provided in `.sha512` file.

Example:

```bash
shasum -a 512 apache-airflow-providers-common-ai-1.3.0.tar.gz  | diff - apache-airflow-providers-common-ai-1.3.0.tar.gz.sha512
```

## Verifying PyPI releases

You can verify the Provider `.whl` packages from PyPI by locally downloading the package and signature
and SHA sum files with the script below:

```bash
#!/bin/bash
PACKAGE_VERSION=1.3.0
PACKAGE_NAME=apache-airflow-providers-common-ai
provider_download_dir=$(mktemp -d)
pip download --no-deps "${PACKAGE_NAME}==${PACKAGE_VERSION}" --dest "${provider_download_dir}"
curl "https://downloads.apache.org/airflow/providers/apache_airflow_providers_common_ai-1.3.0-py3-none-any.whl.asc" \
    -L -o "${provider_download_dir}/apache_airflow_providers_common_ai-1.3.0-py3-none-any.whl.asc"
curl "https://downloads.apache.org/airflow/providers/apache_airflow_providers_common_ai-1.3.0-py3-none-any.whl.sha512" \
    -L -o "${provider_download_dir}/apache_airflow_providers_common_ai-1.3.0-py3-none-any.whl.sha512"
echo
echo "Please verify files downloaded to ${provider_download_dir}"
ls -la "${provider_download_dir}"
echo
```

Once you verify the files following the instructions from previous chapter you can remove the temporary
folder created.
