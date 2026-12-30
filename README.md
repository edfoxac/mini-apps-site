# Páginas dos aplicativos

Política de privacidade e ajuda dos aplicativos, publicadas em `https://suite-apps.com.br/<app>/`.

| Pasta | Aplicativo |
|---|---|
| `lampada` | Lâmpada |
| `sobrou` | Sobrou |
| `noponto` | No Ponto |
| `focinho` | Focinho |

- São arquivos estáticos em `/var/www/paginas-apps/<app>/` no servidor da Suite APPs.
- A regra do nginx de cada app está em `servidor/nginx-<app>.conf` e faz parte do site `suite-apps.com.br`.
- Para atualizar uma página, copie a pasta do app para o servidor. Não é preciso recarregar o nginx, a não ser para um app novo, que precisa da sua regra.

Os endereços estão nas fichas das lojas e dentro dos aplicativos já instalados, então não podem mudar.
