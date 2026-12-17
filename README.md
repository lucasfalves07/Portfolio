# Portfólio · Lucas Francisco Alves

```bash
lucas@maua:~$ whoami
Estudante de Sistemas de Informação no Instituto Mauá de Tecnologia
Foco em dados, IA e segurança · procurando estágio em TI
```

**Acesse:** [lucasfalves07.github.io/Portfolio](https://lucasfalves07.github.io/Portfolio)

Portfólio pessoal com visual de terminal Linux, feito em HTML, CSS e JavaScript puro, sem frameworks. É um único arquivo estático que roda direto no navegador.

---

## Seções

Cada seção abre com um comando de terminal que é digitado quando ela aparece na tela.

| Comando | Seção |
|---|---|
| `whoami` | Apresentação, foto e janela de código `lucas.py` |
| `cat sobre.txt` | Formação, localidade e idiomas |
| `ls projetos/` | Principais projetos: Resgata, Fisga e BridgeBI, com site e repositório |
| `git log --oneline` | Experiência: Defensoria Pública de SP e Guardian (cibersegurança, IMT) |
| `pip list` | Habilidades técnicas |
| `ls -l certificados/` | Cursos e certificados, com a logo de cada instituição |
| `ping lucas` | Contato: e-mail, telefone, LinkedIn e GitHub |

## Efeitos

- Fundo animado de placa de circuito, com pulsos de dados que aceleram conforme a rolagem
- Elementos que aparecem e somem ao rolar, nos dois sentidos
- Títulos com efeito de decodificação e barra de progresso de leitura no topo
- Painel de "jogador" com nível e barra de XP do curso
- Foto com inclinação 3D que acompanha o mouse
- Versão em português e inglês (botão EN/PT no menu ou `?lang=en` no link)
- Botão para baixar o currículo em PDF
- Um easter egg escondido (dica: é um código clássico de videogame)

As animações ficam desligadas para quem ativa "reduzir movimento" no sistema.

## Tecnologias

- **HTML5** semântico
- **CSS3:** variáveis, grid, flexbox, `backdrop-filter` e media queries
- **JavaScript:** Canvas API, IntersectionObserver e `requestAnimationFrame`
- **Fontes:** JetBrains Mono e IBM Plex Sans (Google Fonts)

A foto, as logos e o currículo em PDF estão embutidos no próprio HTML em base64. O único arquivo à parte é o `og.png`, a imagem que aparece quando o link é compartilhado.

## Como rodar

Não precisa instalar nada.

```bash
git clone https://github.com/lucasfalves07/Portfolio.git
```

Depois, abra o `index.html` no navegador.

## Estrutura

```
Portfolio/
├── index.html   # HTML, CSS, JS, imagens e currículo em um único arquivo
├── og.png       # imagem de prévia do link (LinkedIn, WhatsApp)
└── README.md
```

## Contato

- **E-mail:** lucasfalves07@gmail.com
- **LinkedIn:** [lucas-francisco-alves](https://www.linkedin.com/in/lucas-francisco-alves/)
- **GitHub:** [lucasfalves07](https://github.com/lucasfalves07)
