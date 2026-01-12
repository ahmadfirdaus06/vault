### Hashicorp Vault

#### Production Setup

1. Generate self-signed TLS certificates:

```bash
openssl req -newkey rsa:2048 -nodes -keyout config/ssl/vault.key -x509 -days 365 -out config/ssl/vault.crt -subj "/C=US/ST=State/L=City/O=Organization/OU=OrgUnit/CN=localhost"
```

2. Start the vault container `docker compose up -d`

3. Go to https://localhost:8200 web UI and generate keys for root token and unseal the vault using the keys.
