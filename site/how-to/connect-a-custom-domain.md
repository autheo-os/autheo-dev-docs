# Connect a custom domain

Serve a project from your own domain instead of its default address, `https://<project>.couchflare.app`.

**You need:** a deployed [project](./deploy-a-project.md), a domain you control, and access to its DNS at your registrar or DNS host.

## In the dashboard

1. Open **Domains** in the top navigation.
2. Choose the add-domain button at the top right. The **Set up a custom domain** dialog opens.
3. Type the domain (for example `example.com` or `app.example.com`) and pick the project it should serve from the **Project** list.
4. Choose **Next**. DevHub checks the domain's current DNS, then walks you through exactly what to change at your registrar for where the domain lives today.
5. Make those DNS changes, then return to the Domains page and wait for the domain to show as active.

![The Set up a custom domain dialog on the Domains page, with a domain field and a project picker.](../assets/devhub-domains.png)

## With the API

```bash
# attach
curl -s -X POST https://dev.autheo.com/cloud/v1/projects/my-site/domains \
  -H "Authorization: Bearer $AUTHEO_KEY" -H "Content-Type: application/json" \
  -d '{"domain":"example.com"}'

# inspect records, nameservers and the certificate
curl -s https://dev.autheo.com/cloud/v1/domains/example.com -H "Authorization: Bearer $AUTHEO_KEY"
```

Related calls: `GET /v1/domains/{domain}/scan` reads the domain's current public DNS so you can migrate it, `PUT /v1/domains/{domain}/nameservers` delegates the whole zone to DevHub, and `POST /v1/domains/{domain}/ssl/renew` reissues the managed certificate. See [Domains and DNS](../devhub/api.md).

## Check it worked

- The domain shows as active on the Domains page.
- `https://<your-domain>` loads the project and the certificate is valid.
- DNS changes can take time to spread. If the domain does not verify, re-read the records the dialog showed and compare them with what your registrar holds.

## Tips

- Use a subdomain (`app.example.com`) first if the root domain serves something else.
- Do not remove existing mail (`MX`) or verification (`TXT`) records when you change DNS.
