# L2 Degeneration — landing page de pré-inauguração

Landing page estática para o lançamento de um servidor privado de Lineage II (crônica Interlude), com contador regressivo, rates do servidor, classes em destaque e área de downloads. Todo o conteúdo vem de um único arquivo de configuração.

**Demo:** https://gsklukao.github.io/Lineage2/

![Prévia da página](docs/preview.png)

## Destaques

- **Conteúdo 100% configurável:** nome, crônica, data de lançamento, links, rates, classes e downloads ficam em [`config.js`](config.js). O HTML não precisa ser editado.
- **Contador regressivo** com fuso horário explícito. Depois da data, a página troca automaticamente para "Servidor online" e para de atualizar.
- **Visual temático:** tipografia Cinzel, gradientes dourados, luzes ambientes e animações de entrada com `IntersectionObserver` (cada elemento anima uma vez só).
- **Responsivo:** o título escala com a largura da tela e não há rolagem lateral no celular.
- **Sem build:** HTML, JavaScript puro e Tailwind via CDN. Basta abrir o `index.html`.

## Configuração

Edite [`config.js`](config.js):

```js
const SERVER_CONFIG = {
    serverName: "L2 DEGENERATION",
    chronicle: "Interlude (C6)",
    launchAt: "2026-03-20T20:00:00-03:00", // ISO 8601 com fuso (-03:00 = Brasília)
    links: { register: "#register", download: "#download", discord: "https://discord.gg/..." },
    features: [
        { title: "Exp Rate", value: "50x", icon: "zap" }, // icon = nome de ícone do Lucide
        // ...
    ],
    preInauguration: { /* título, descrição e destaques do evento */ },
    downloads: [ /* cliente e updater */ ],
    classes: [ /* nome, descrição, cor, tag e ícone */ ]
};
```

Os ícones usam os nomes de [lucide.dev/icons](https://lucide.dev/icons). Se `launchAt` for inválido, o contador é ocultado e o erro aparece no console.

## Rodando localmente

Abra o `index.html` no navegador ou sirva a pasta:

```bash
python -m http.server 8000
# http://localhost:8000
```

## Estrutura

```
index.html   layout, tema do Tailwind e estilos da página
script.js    renderização a partir do config, contador e animações de scroll
config.js    todo o conteúdo editável
assets/      imagens de fundo, chefes e texturas
cursor/      cursores personalizados
```

## Limitações conhecidas

- O Tailwind via CDN é prático para uma página estática, mas gera CSS no navegador. Para produção com muito tráfego, o ideal é compilar com o Tailwind CLI.

## Aviso

Projeto de fã, sem vínculo com a NCSOFT. Lineage II é marca registrada da NCSOFT Corporation.
