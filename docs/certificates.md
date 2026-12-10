# REQ23 – Certificate Management and Automatic Renewal

## Certificate Management

UniDeal uses cert-manager and Let’s Encrypt to manage TLS certificates in the K3s cluster.

The certificate issuer is specified in the Kubernetes Ingress resources through Helm configuration. Certificates and their private keys are stored in Kubernetes TLS Secrets.

Traefik uses these certificates to provide HTTPS and encrypt communication between the user’s browser and the application.

## Automatic Renewal

Cert-manager monitors the validity of the certificates and automatically requests new certificates before they expire. The renewed certificates are stored in the corresponding Kubernetes TLS Secrets, which are used by Traefik.

This reduces the need for manual certificate management and helps maintain secure HTTPS communication.

## Staging and Production

The development and staging environments are configured to use the Let’s Encrypt staging issuer for testing. The production environment is configured to use the production issuer, which provides certificates trusted by web browsers.
