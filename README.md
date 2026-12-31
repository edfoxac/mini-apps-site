# Páginas dos aplicativos

Política de privacidade e ajuda dos aplicativos, publicadas em `https://suite-apps.com.br/<app>/`.

| Pasta | Aplicativo |
|---|---|
| `lampada` | Lâmpada |
| `sobrou` | Sobrou |
| `noponto` | No Ponto |
| `focinho` | Focinho |
| `anotadinho` | Anotadinho |
| `horinha` | Horinha |
| `combinadinho` | Combinadinho |

- São arquivos estáticos em `/var/www/paginas-apps/<app>/` no servidor da Suite APPs.
- A regra do nginx de cada app está em `servidor/nginx-<app>.conf` e faz parte do site `suite-apps.com.br`.
- Para atualizar uma página, copie a pasta do app para o servidor. Não é preciso recarregar o nginx, a não ser para um app novo, que precisa da sua regra.

Os endereços estão nas fichas das lojas e dentro dos aplicativos já instalados, então não podem mudar.

O Anotadinho e o Horinha saem primeiro sem a cópia na nuvem, então as páginas dizem que nada é coletado. As versões com a cópia (com a página `apagar-conta`, que a Google Play exige de apps com conta) estão prontas no commit `c84a643`. Publique-as antes de lançar a atualização que ligar a cópia.

O Combinadinho já sai com conta e nuvem, então tem a página `apagar-conta`. O servidor dele fica em Nova York (DigitalOcean) e o código vai pelo Brevo; as cópias diárias duram 14 dias. O app se chamou Combinado até 31/12/2026: as versões de teste daquele dia abrem `/combinado/...`, que redireciona para `/combinadinho/...`.
