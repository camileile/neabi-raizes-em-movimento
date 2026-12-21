# Raízes em Movimento · NEABI IFPE Campus Garanhuns

Site oficial do NEABI do IFPE Campus Garanhuns sobre a ação **Raízes em Movimento**, pelo Dia da Consciência Negra: personalidades negras, filmes, a exposição da biblioteca, acervos digitais e a playlist Sons do NEABI.

**Acesse:** https://neabi-raizes-em-movimento.vercel.app

**Contato:** neabi@garanhuns.ifpe.edu.br

![O varal de retratos na abertura de Raízes em Movimento.](docs/capturas/desktop-1440.png)

## Do varal do campus à página

O [varal da abertura](src/components/HeroVaral.tsx) organiza até quatro retratos sobre uma curva. Cada posição tem inclinação e comprimento de fio próprios. Os nomes em destaque vêm do [catálogo editorial](src/data/site-content.ts), que também reúne o conteúdo das seções.

[Ver a página em tela grande](docs/capturas/desktop-1440.png) · [Ver a página no celular](docs/capturas/mobile-390.png)

## Atualizar a seleção

1. Edite o catálogo e confira a grafia dos nomes usados em `featuredPersonalities`.
2. Verifique a foto. Registros sem imagem ficam fora da montagem do varal.
3. Confira os links das coleções e a leitura dos perfis no celular.

## Desenvolvimento local

```sh
npm ci
npm run dev
```

Abra [localhost:3000](http://localhost:3000). Antes de publicar, execute `npm run lint`, `npm run typecheck` e `npm run build`.
