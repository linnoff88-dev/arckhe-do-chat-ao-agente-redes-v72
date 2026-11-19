# Redes no automÃ¡tico, com fonte na tela â€” curso (INEMA Learning v7.2)

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Curso completo do **degrau 4** da formaÃ§Ã£o [Do chat ao agente](https://inematds.github.io/do-chat-ao-agente-v72/): desenhar o canal do seu nicho com regras, base com fonte, roteiro conferido, agenda e portÃ£o antes de publicar.

**Abrir o curso:** https://inematds.github.io/do-chat-ao-agente-redes-v72/

**Other languages / Otros idiomas:** [English](https://inematds.github.io/do-chat-ao-agente-redes-v72/en/) Â· [EspaÃ±ol](https://inematds.github.io/do-chat-ao-agente-redes-v72/es/)

## As 8 aulas

1. A esteira de um canal com fonte na tela
2. O reel em 7 etapas: plano antes da fala (r7e / r7ex)
3. Os 5 do seu nicho e as regras que nunca se quebram
4. A base com fonte: cada nÃºmero com o trecho literal
5. Roteiro de 60 s com fonte na tela
6. Um assunto, vÃ¡rios pÃºblicos: promoavatar e promoavatar3
7. Agenda com portÃ£o: o canal roda sozinho, vocÃª decide
8. O seu canal, na ordem certa (plano com datas)

Cada aula: objetivo em uma linha, diagrama clicÃ¡vel, texto curto, modelos com botÃ£o copiar, prÃ¡tica com "pronto quando" e teste comentado. A prÃ¡tica segue os exercÃ­cios de [jornada-agentes/exercicios/04-redes.md](https://github.com/inematds/jornada-agentes/blob/main/exercicios/04-redes.md).

Fontes: [reel7etapas](https://inematds.github.io/reel7etapas/guia/), [r7ex](https://inematds.github.io/r7ex/guia/), [promoavatar](https://inematds.github.io/promoavatar/guia/), [promoavatar3](https://inematds.github.io/promoavatar3/guia/), [finviral](https://inematds.github.io/finviral/guia/), [saudeviral](https://inematds.github.io/saudeviral/guia/) e [advviral](https://inematds.github.io/advviral/guia/).

## Como funciona

| Arquivo | O que Ã© |
|---|---|
| `conteudo/pt/curso.json` | nome, vÃ­deos, pÃ¡gina inicial e textos da interface |
| `conteudo/pt/aulas/*.json` | uma aula por arquivo |
| `gerar.py` | monta `index.html` e `aulas/<slug>/index.html` |
| `validar.py` | portÃ£o de qualidade (`--links` confere os links externos) |
| `assets/` | CSS, JS, imagens e legendas |

```bash
python3 gerar.py && python3 validar.py --links
```

HTML estÃ¡tico, sem build e sem backend. O progresso fica sÃ³ no navegador de quem estuda. VÃ­deos da sÃ©rie *Do chat ao agente* ([jornada-agentes](https://github.com/inematds/jornada-agentes), release `video-v2.0.0`).

ConteÃºdo aberto e gratuito Â· [INEMA.CLUB](https://inema.club)

## Mais no INEMA.CLUB

- [Ficha completa deste curso](https://www.inema.club/cursos/327-do-chat-ao-agente-degrau-4-redes-no-automatico-com-fonte-na-tela/)
- [Guia: como aprender inteligÃªncia artificial](https://www.inema.club/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.inema.club/cursos/)

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>