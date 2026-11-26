# Funil Vital Reset — deploy (GitHub + Cloudflare Pages)

Site 100% estático (HTML puro). Não precisa de build.

## Estrutura

| Pasta | O que é | Página real (o que o visitante vê) |
|---|---|---|
| `offer-vr/` | Oferta principal | `offer-vr/v2/` |
| `up1-vr/` `up2-vr/` `up3-vr/` | Upsells 1, 2 e 3 | `upX-vr/v2/` |
| `down-vr/` | Downsell da oferta principal | `down-vr/v2/` |
| `down1-vr/` `down2-vr/` `down3-vr/` | Downsells dos upsells | `downX-vr/v2/` |
| `thanks/` | Página de obrigado | `thanks/` |
| `terms/` | Termos, privacidade, reembolso etc. | `terms/` |
| `assets/img/` | Imagens usadas pelas páginas (compartilhadas) | — |
| `_headers` | Cabeçalhos de segurança e cache (Cloudflare) | — |
| `404.html` | Página de "não encontrado" | — |

O `index.html` que fica direto em cada pasta (fora da `v2`) não foi alterado.

## IDs Digistore

| Página | ID |
|---|---|
| offer-vr | 775077 |
| up1-vr | 775078 |
| up2-vr | 775080 |
| up3-vr | 775081 |
| down-vr | 775082 |
| down1-vr | 775084 |
| down2-vr | 775085 |
| down3-vr | 775087 |

## Deploy

1. Crie um repositório no GitHub e envie **o conteúdo desta pasta** (a pasta `_backup-original` é ignorada pelo `.gitignore`).
2. Cloudflare → Workers & Pages → Create → Pages → Connect to Git → escolha o repositório.
3. Configuração:
   - Framework preset: **None**
   - Build command: *(deixe vazio)*
   - Build output directory: **/** (raiz)
4. Save and Deploy. Depois, em Custom domains, aponte o domínio.

Cada novo `git push` na branch principal publica automaticamente.

## URLs finais (exemplo)

`https://SEU-DOMINIO/offer-vr/v2/` · `https://SEU-DOMINIO/up1-vr/v2/` · `https://SEU-DOMINIO/thanks/` · `https://SEU-DOMINIO/terms/`
