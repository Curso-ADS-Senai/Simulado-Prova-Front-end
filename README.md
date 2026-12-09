# Simulado — Frameworks Front-end (Vue 3, Vue Router, Pinia, Axios, Tailwind)

Simulado interativo para a **avaliação formativa conceitual** da unidade curricular
Frameworks Front-end (Tecnologia em ADS · SENAI "Roberto Mange" · Profa. Tatiana Almeida ·
projeto de referência: Sistema CTI Insights).

**138 questões** — 125 de múltipla escolha e 13 discursivas com resposta modelo —
cobrindo Vue 3, Vue Router, Pinia, Axios, Tailwind CSS, responsividade, Vite e a
integração entre eles. Inclui as **16 questões do guia de estudo da professora**
(12 objetivas + 4 discursivas) com o gabarito oficial dela, marcadas com o tema
"Da professora".

---

## Como usar

É um arquivo HTML único, sem instalação e sem internet. **Dê dois cliques no
`index.html`** e ele abre no navegador. Pronto.

### Se preferir rodar em `localhost`

Opcional — serve para quem quer a página em `http://localhost` (por exemplo para
abrir pelo celular na mesma rede). Dentro desta pasta:

```bash
# Python (já vem instalado na maioria das máquinas)
python -m http.server 8000
# depois abra http://localhost:8000

# ou Node.js
npx serve .

# ou, no VS Code: extensão "Live Server" → botão "Go Live"
```

Para parar o servidor: `Ctrl+C` no terminal.

---

## Os três modos

| Modo | Para quê |
|---|---|
| **Estudo** | Corrige a cada questão e explica o porquê, sem cronômetro. É o modo onde se aprende — comece por aqui. |
| **Prova** | 1min30 por questão, correção só no final. Simula a avaliação. |
| **Relâmpago** | 10 questões sorteadas, correção imediata. Revisão de 5 minutos. |

Antes de começar dá para escolher os temas, a quantidade de questões e o tipo
(só objetivas, só discursivas ou as duas).

No fim aparece o placar, um gráfico de acertos **por tema** (para saber o que
estudar) e a revisão de cada questão errada com a explicação. O botão
**"Refazer só as que errei"** repete apenas essas, em modo Estudo.

### Atalhos de teclado

- `1`–`5` — escolhem a alternativa
- `Enter` — avança
- `Esc` — sai do simulado

### Sobre as discursivas

Não há correção automática: você escreve sua resposta, clica em
**"Ver resposta modelo"**, compara e se autoavalia em *errei / parcialmente /
acertei* (que vale 0, 0,5 ou 1 ponto). Escrever antes de ver o gabarito é o
ponto do exercício — ler a resposta pronta dá a sensação de saber sem o treino
de formular.

---

## Temas e quantidade de questões

| Tema | Questões | Observação |
|---|---|---|
| Da professora | 16 | As do guia, com o gabarito oficial |
| Vue 3 | 24 | Reatividade, diretivas, props/eventos, ciclo de vida |
| Axios | 19 | Instância, interceptors, erros, os 4 estados da tela |
| Pinia | 17 | state/getters/actions, `storeToRefs`, Options vs Setup Store |
| Responsividade | 17 | Mobile first, breakpoints, viewport, padrões de layout |
| Vue Router | 13 | SPA, params/query, guardas, lazy loading, histórico |
| Vite | 11 | Dev server, build, `import.meta.env`, plugins |
| Integração | 11 | Como as peças se encaixam na aplicação |
| Tailwind CSS | 10 | Utility-first, escala, estados, erros comuns |

---

## Dois avisos sobre o conteúdo

1. **Vue Router é cobrado.** O e-mail da professora lista cinco tecnologias e não
   cita o Router, mas o guia em PDF tem uma seção inteira sobre ele (páginas 4–6)
   e 2 das 12 questões objetivas. Não deixe de estudar.
2. As listas de **"erros comuns"** no fim de cada seção do guia são praticamente
   um roteiro de questões conceituais: esquecer o `.value`, `v-if` e `v-for` no
   mesmo elemento, `<a href>` em vez de `<RouterLink>`, desestruturar a store sem
   `storeToRefs`, classe Tailwind montada por concatenação (`bg-${cor}-500`),
   achar que `md:` significa "só no tablet", usar `resposta` em vez de
   `resposta.data`. Várias questões daqui saíram delas.

Parte das questões cita arquivos de um projeto Vue real do curso
(`services/api.js`, `stores/auth.js`, `router/index.js`, `vite.config.js`) como
exemplo concreto. O conceito vale para qualquer projeto — não é preciso ter esse
código em mãos para responder.

---

## Como adicionar ou corrigir questões

Todas as questões estão em um único array `BANCO`, dentro do `<script>` no fim do
`index.html`. Procure por `const BANCO = [` e acrescente objetos no formato:

```js
// Múltipla escolha
{tema:'vue', tipo:'mc',
 pergunta:'Qual diretiva cria ligação de mão dupla com um campo de formulário?',
 opcoes:['`v-bind`','`v-model`','`v-for`','`v-on`'],
 correta:1,                       // índice da alternativa certa (começa em 0)
 explicacao:'`v-model` é açúcar de `:value` + `@input`.'},

// Discursiva
{tema:'pinia', tipo:'aberta',
 pergunta:'Quando usar store em vez de estado local?',
 gabarito:'Quando o dado é compartilhado por mais de um componente ou rota...'},
```

Detalhes úteis:

- `tema` precisa ser uma das chaves do objeto `TEMAS` (logo abaixo do banco):
  `oficial`, `vue`, `router`, `pinia`, `axios`, `tailwind`, `responsivo`, `vite`,
  `integracao`. Para criar um tema novo, acrescente a chave em `TEMAS` e, se
  quiser cor própria no selo, uma regra `.pill.seutema` no CSS.
- Trechos entre `` `acentos graves` `` são renderizados como código.
- A ordem das alternativas é **sorteada** a cada execução, então não escreva
  "todas as anteriores" nem se refira a letras (a, b, c).
- Para apóstrofo dentro de uma string com aspas simples, escape com `\'`.

---

## Licença e origem

Material de estudo feito por aluno, para uso livre entre colegas. As 16 questões
do tema "Da professora" são transcrição do guia oficial da unidade curricular
(`Formativa_Front_end.pdf`) e os créditos são dela; o restante foi escrito a
partir desse mesmo guia e da documentação oficial de cada tecnologia:

- Vue 3 — <https://vuejs.org/guide/introduction.html>
- Vue Router — <https://router.vuejs.org/guide/>
- Pinia — <https://pinia.vuejs.org/core-concepts/>
- Axios — <https://axios-http.com/docs/intro>
- Tailwind CSS — <https://tailwindcss.com/docs/styling-with-utility-classes>
- Responsividade — <https://tailwindcss.com/docs/responsive-design>

Bons estudos.
