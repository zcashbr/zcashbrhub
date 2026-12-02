<div align="center">

<img src="public/avatar.png" alt="Zcash Brasil" width="120" />

# Zcash Brasil Hub

**Privacidade é normal.** Todos os links da Zcash Brasil em uma página: projetos, carteiras, vídeos e o ecossistema Zcash.

🌐 **[zcashbrasil.com.br](https://zcashbrasil.com.br)**

</div>

## O que tem no hub

- **Projetos Zcash Brasil:** Paper Wallet, Zcash Metro, PFP Generator, ZECA, newsletter e artigos.
- **Carteiras:** ZODL, Zingo, Ywallet e Zkool.
- **Vídeos:** tutoriais em português sobre endereços unificados, swaps e privacidade.
- **Ecossistema:** fórum da comunidade, ZecFaucet, ZecHub e Zebra.
- Português e inglês, tema claro e escuro, e QR code do site.

## Rodar localmente

Requer Node.js 20 ou mais recente.

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # gera o site estático em ./out
```

## Como editar

| O que mudar | Onde |
|---|---|
| Links, títulos e descrições (PT e EN) | `components/LanguageContext.tsx` |
| Redes sociais | `data/links.ts` |
| Título e descrição da página | `app/layout.tsx` |
| Logo | `public/avatar.png` |

O projeto usa Next.js com `output: "export"`, então o build é um site estático que pode ser publicado em qualquer hospedagem.

## Stack

Next.js · React · Tailwind CSS · Framer Motion

## Licença

[MIT](LICENSE).

---

Feito pela [Zcash Brasil](https://github.com/zcashbr).
