shadcn/ui is configured with Base UI, not Radix — check the generated component source before using APIs.

Server state via TanStack Query (useQuery/useMutation); live updates via SignalR pushing into the query cache. Added in the first slice that calls the API.

## Deployment (Azure App Service)

Redeployed on 2 Dec 2026 to https://fxsandbox.sophistyx.net after being taken down on 2 Nov 2026. DNS for `fxsandbox.sophistyx.net` (CNAME to `fxsandbox-sophistyx.azurewebsites.net` plus the `asuid` TXT record) was left in place, so reusing the same app name in the same subscription rebinds the domain with no DNS changes.

1. Create the resource group:
   `az group create -n rg-fxsandbox -l uksouth`
2. Create the plan. The subscription has no B1 quota in UK South (and F1 also failed there), so the plan is in UK West:
   `az appservice plan create -g rg-fxsandbox -n plan-fxsandbox --sku B1 --is-linux -l ukwest`
3. Create the web app and configure it. WebSockets are for SignalR; Always On keeps the tick loop running:
   `az webapp create -g rg-fxsandbox -p plan-fxsandbox -n fxsandbox-sophistyx --runtime "DOTNETCORE:10.0"`
   `az webapp config set -g rg-fxsandbox -n fxsandbox-sophistyx --web-sockets-enabled true --always-on true --min-tls-version 1.2`
   `az webapp update -g rg-fxsandbox -n fxsandbox-sophistyx --https-only true`
4. Build the UI (writes into `src/FxSandbox.Api/wwwroot`), from `src/fx-sandbox-ui`:
   `npm ci && npm run build`
5. Publish the API (includes `wwwroot`) and zip it, from the repo root:
   `dotnet publish src/FxSandbox.Api -c Release -o publish`
   `(cd publish && zip -qr ../app.zip .)`
6. Deploy (takes a few minutes; the site started in about 78 s):
   `az webapp deploy -g rg-fxsandbox -n fxsandbox-sophistyx --src-path app.zip --type zip`
7. Smoke-test `https://fxsandbox-sophistyx.azurewebsites.net/` and `/api/state`.
8. Bind the custom domain:
   `az webapp config hostname add -g rg-fxsandbox --webapp-name fxsandbox-sophistyx --hostname fxsandbox.sophistyx.net`
9. Create the free managed certificate, then poll `az webapp config ssl show -g rg-fxsandbox --certificate-name fxsandbox.sophistyx.net` until it has a thumbprint:
   `az webapp config ssl create -g rg-fxsandbox -n fxsandbox-sophistyx --hostname fxsandbox.sophistyx.net`
10. Bind the certificate (SNI). `az webapp config ssl bind` crashed with an Azure CLI bug (`TypeError: object of type 'NoneType' has no len()`), so set the binding through ARM instead:
    `az rest --method put --url "https://management.azure.com/subscriptions/<sub-id>/resourceGroups/rg-fxsandbox/providers/Microsoft.Web/sites/fxsandbox-sophistyx/hostNameBindings/fxsandbox.sophistyx.net?api-version=2023-12-01" --body '{"properties":{"sslState":"SniEnabled","thumbprint":"<thumbprint>"}}'`
11. Verify: HTTP redirects to HTTPS, `POST /hubs/sandbox/negotiate?negotiateVersion=1` offers WebSockets, and `openssl s_client -servername fxsandbox.sophistyx.net` shows `CN=fxsandbox.sophistyx.net`. The certificate took a few minutes to reach every front end; until then some connections still got the default `*.azurewebsites.net` one.

To redeploy code only, repeat steps 4 to 6. To take it down (and stop the B1 cost, about £10 a month), delete `rg-fxsandbox`; keep the DNS records so it can be restored this way.
