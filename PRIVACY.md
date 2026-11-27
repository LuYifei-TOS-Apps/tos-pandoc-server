# Pandoc Server on TOS privacy policy

The NAS administrator operates Pandoc Server and controls network access, proxy settings, clients and logs.

## Processing and storage

Pandoc Server receives document content, conversion options and optional virtual input files. It returns converted content and any conversion messages to the requesting client. The package uses the built-in pure conversion service and defines no data volume. Clients and configured proxies can retain copies or operational metadata.

## Sharing and external services

The API binds to NAS loopback. An administrator can configure access through a separate proxy. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub.

## Retention and data requests

Clients manage documents and outputs they save. The administrator controls log access and retention. Omit private documents, conversion contents and credentials from public issue reports.
