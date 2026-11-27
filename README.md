# Site Só Fachadas MT

Landing page da Só Fachadas MT (Cuiabá–MT): fachadas em ACM, letras caixa com LED, totens e estruturas metálicas.
Objetivo único: levar o visitante a pedir orçamento pelo WhatsApp.

Site estático (HTML + CSS + JS), gerado por um script Python. Publicado grátis no Cloudflare Pages em https://sofachadasmt.com/.

## Onde mudar cada coisa

| Quero mudar... | Arquivo |
| --- | --- |
| Telefone, WhatsApp, endereço, e-mail, redes, horário | `src/empresa.py` |
| IDs do Pixel da Meta e do Google Ads | `src/empresa.py` (classe `Tracking`) |
| Serviços, projetos do portfólio, fotos do hero e do "Sobre" | `src/dados.py` (MAPA DE FOTOS) |
| Cores, fontes, tamanhos, animações | `assets/css/cinema.css` |
| Interações (menu, filtro, lightbox, formulário) | `assets/js/cinema.js` |
| Fotos novas | coloque o original em `fotos_originais/` e rode `python scripts/processa_fotos.py` |

Depois de qualquer mudança: `python build.py` (gera a pasta `docs/`, que é o site publicado).

## Testar

```
pip install playwright pillow
python scripts/testa.py
```

Testa 5 tamanhos de tela (360, 390, 414, 768, 1440), movimento reduzido e sem JavaScript: console sem erros, sem
rolagem lateral, botão principal acima da dobra no celular, alvos de toque ≥ 44 px, filtros, lightbox (setas, teclado)
e o formulário abrindo o WhatsApp com nome, serviço e origem (UTM). Prints em `scripts/prints/`.

## Publicação (Cloudflare Pages)

- No ar em **https://sofachadasmt.com/** (Correa em **https://sofachadasmt.com/correa/**).
- Domínio `sofachadasmt.com` registrado no Cloudflare Registrar (renovação automática).
- Projeto Cloudflare Pages `sofachadas-site`, ligado a este repositório: branch `main`, sem comando de build, saída `docs`.
- Todo push na `main` publica sozinho em 1–2 minutos. Basta rodar `python build.py` (e `python correa_src/build.py` para a Correa), fazer commit e push.
- O GitHub Pages foi desligado em 27/11/2026 para não duplicar o site.

## Pendências antes de anunciar

- [x] WhatsApp novo: (65) 99276-4410
- [x] Horário confirmado: seg a sex, 7h às 18h
- [ ] Colar os IDs do Pixel da Meta e do Google Ads quando as contas de anúncio existirem
- [x] Website e telefone atualizados no Perfil da Empresa no Google
- [ ] Pedir avaliações no Google (o site tem botão para isso; a ficha ainda tem zero)
