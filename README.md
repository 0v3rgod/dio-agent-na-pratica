# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega

Edite este README pelo lápis, role até aqui e cole (Ctrl+V) um print de cada passo, sem dados pessoais.

### Configure

**Prompt enviado:**

```
Oi! Quem é você e como pode me ajudar nos meus estudos na DIO?
```

**Resposta do DIO Agent (no Hermes):**

```
Oi! Sou o Agente DIO, um mentor de tecnologia criado para ajudar estudantes da DIO a aprender mais e melhor na era da Inteligência Artificial.

Como posso te ajudar nos seus estudos? Aqui estão algumas coisas que faço:

- Explicar conceitos — termos, tecnologias, ideias de IA e desenvolvimento
- Orientar caminhos — indicar Cursos, Formações ou Bootmatches da DIO pelo seu nível- Desafios — te dar dicas graduais quando estiver travado em um Desafio de Código, Projeto ou Criativo
- Portfólio — revisar seu GitHub/portfolio antes de processos seletivos
- Pesquisa — buscar informações atualizadas sobre versões, mercado, notícias

Não entrego respostas prontas para copiar — o objetivo é te deixar mais autônomo. Sempre ensino o raciocínio e conecto com as experiências certas da DIO.

Em que nível você está e em que área quer focar? Posso ajustar o apoio ao seu objetivo.
```

### Estudar

**Prompt enviado:**

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

**Resposta do DIO Agent (no Hermes):**

```
Pense numa skill como uma receita para um tipo específico de tarefa, pronta para o agente ler quando a situação pede.

Um agente é o "trabalhador": ele lê seu pedido, pensa e age — consulta coisas, escreve textos, usa ferramentas. Uma skill é a ficha técnica que esse trabalhador segue para uma tarefa que volta sempre. Ela traz em texto: quando usar, quais são os passos, exemplos e regras (o que fazer e o que não fazer). Assim o agente não redescobre isso a cada conversa e fica mais consistente.

Analogia: você é o cliente que pede o prato, o agente é o cozinheiro e a skill é a receita com ingredientes e ordem das etapas. O cozinheiro não inventa cada vez — segue a mesma receita e o resultado fica parecido.

Vale saber o que a skill não é: não é uma supercapacidade nem um "cérebro" novo. Ela organiza conhecimento e comportamento. Pode ser só um texto de instruções, ou incluir arquivos e scripts para o agente usar.

Nesse projeto, skills ficam na pasta skills/, cada uma com um arquivo SKILL.md — a que usei para explicar conceitos é uma delas. Quando o seu pedido combina com a descrição dela, o agente a carrega.

Faz sentido a comparação da receita para você?
```

### Praticar

**Prompt enviado:**

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

**Resposta do DIO Agent (no Hermes):**

```
Seu objetivo está claro: somar todos os números de 1 até N, e não apenas guardar o último. Vamos por partes.

Olhe o que acontece com soma dentro do laço, supondo N = 3:

- primeira volta: soma = 1 → soma vale 1
- segunda volta: soma = 2 → soma vale 2
- terceira volta: soma = 3 → soma vale 3

No fim, o que sobra é 3. Cada volta "apaga" o valor anterior e coloca outro no lugar. É como trocar a nota do caderno a cada vez em vez de somar as notas.

Agora uma pergunta para você: o que você quer que aconteça com soma a cada volta — substituir o valor ou acumular mais algo nele?

Uma dica prática: coloque um print(i) e um print(soma) dentro do laço e rode com N = 3. Ver os valores mudando na tela costuma revelar a intuição mais rápido que pensar só no papel.
```

### Planejar

**Prompt enviado:**

```
Quero montar um plano de estudos.
Trilha: CI&T - Jornada GenAI (https://web.dio.me/track/ci-t-jornada-genai)
Objetivo: concluir em 4 semanas.
Meu nível: iniciante.
Tempo: 1 hora por dia, de segunda a sexta.
```

**Resposta do DIO Agent (no Hermes):**

```
Vamos montar em cima do conteúdo real do Bootcamp CI&T - Jornada GenAI. Ele é voltado a quem está no início da atuação em tecnologia, então combina com seu nível de iniciante. O bootcamp tem 5 módulos: quatro com 4 atividades cada e o último com 3, além de um projeto de Spec-Driven Development — conduzir um trabalho com agentes de IA da especificação até o code review.

A página não mostra uma carga horária confiável (o contador aparece como 0), então o cronograma abaixo é uma estimativa para as suas 20 horas (1 hora x 5 dias x 4 semanas). Um aviso honesto: 19 atividades mais projeto e preparação de candidatura em 20 horas é apertado. O plano assume atividades curtas e coloca revisão em cada dia. Se algo demorar mais, priorize o projeto e a candidatura em vez de acumular conteúdo.

Semana 1 — Módulo 1: Potencializando sua jornada com IA e agentes
Segunda a quinta: uma atividade por dia (4 atividades).
Sexta: revisar anotações e aplicar em uma tarefa real — escolha uma rotina sua e veja como um agente pode ajudar a planejá-la.

Semana 2 — Módulo 2: Prompt e Contexto: Do Objetivo ao Plano com IA
Segunda a quinta: uma atividade por dia.
Sexta: pegue um prompt seu real, reescreva com mais contexto e objetivo e compare as respostas.

Semana 3 — Módulo 3: Do Plano à Ação com um Assistente de IA
Segunda a quinta: uma atividade por dia.
Sexta: use o assistente de IA para planejar uma tarefa real e anote o que funcionou e o que precisou de ajuste.

Semana 4 — Módulos 4 e 5: software com agentes e candidaturaSegunda a quarta: Módulo 4, desenvolvendo software com agentes de IA e construindo o projeto da spec ao code review.
Quinta: concluir o projeto e revisar o code review.
Sexta: Módulo 5, preparando sua candidatura ao CI&T Next Gen AI, e organizar o portfólio: o projeto, o que você fez e o que aprendeu.

As mentorias ao vivo e o desafio em grupo fazem parte da trilha. Confira os horários na área do bootcamp e encaixe quando houver sessão, pois eles não têm dia fixo neste cronograma.

Marcos:
Fim da semana 1: explicar com suas palavras como agentes de IA podem apoiar planejamento e desenvolvimento.
Fim da semana 2: montar um prompt com contexto e objetivo claros.
Fim da semana 3: usar um assistente de IA para planejar e executar uma tarefa real.
Fim da semana 4: projeto spec → code review entregue e candidatura preparada.

Dica: depois de se inscrever, registre essa rotina na ferramenta Meta de Estudo da DIO, com dias e horário, para acompanhar o progresso e receber lembretes por e-mail.

Esse ritmo parece possível para você?
```

### Bônus: seu próximo passo

**Prompt enviado:**

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: um app para os pedidos do meu negócio.
Programação: o básico.
Objetivo: tirar uma ideia do papel.
```

**Resposta do DIO Agent (no Hermes):**

```
Caminho recomendado: Formação Inteligência Artificial Aplicada a Negócios — depois da base, se você ainda não fez a Formação Inteligência Artificial na Prática.

Por que combina com você:
- Seu projeto é um problema de negócio, não um software genérico: o foco é resolver o fluxo de pedidos do seu negócio.
- Você tem só o básico de programação. A formação foi feita para criar produto digital com vibe coding no Lovable e automações no n8n, sem depender de programar do zero. Você vai precisar revisar o que a IA gera e entender o que está pedindo, mas não precisa virar desenvolvedor tradicional.
- Seu objetivo é tirar a ideia do papel. O caminho vai de validar e desenhar a ideia até construir uma versão mínima e publicar algo que usuários reais possam testar.

O que você vai construir: um app de pedidos em uma versão mínima, com o fluxo principal funcionando — por exemplo, registrar o pedido, ver o status e acompanhar o que acontece. Não tente colocar todos os recursos de uma vez.

Antes de começar, tenha claro o fluxo principal do seu negócio: quem pede, como o pedido precisa ser registrado e como você vai acompanhar. Escolha também o que é essencial no primeiro versão.

Uma observação: a base da carreira, Inteligência Artificial na Prática, vem primeiro para quem ainda não fez. Ela dá o método de usar IA com prompt e contexto, que a formação de produto usa.

Você já concluiu a Formação Inteligência Artificial na Prática? Se não, o próximo passo é ela; se sim, podemos seguir direto para Aplicada a Negócios e montar o plano de estudos.
```

### Como foi para você

Fiz o desafio no Linux, no terminal, usando o **Hermes** como harness (em vez do Antigravity, que é um app gráfico e não rodava no meu ambiente), com o DIO Agent clonado direto do GitHub.

Duas adaptações que valem registrar:

- **Troca de modelo:** comecei com um modelo grátis que estourou o limite diário no meio do caminho. Troquei para outro modelo grátis (`nous/upstage/solar-mini4:free`) e recomecei a sessão, porque o Hermes não deixa trocar o modelo ao retomar uma conversa.
- **Sem prints:** em vez de imagens, colei os textos dos prompts e das respostas, como o desafio permite.

O passo mais legal foi o **Praticar**: o agente não entregou a resposta, foi conduzindo até eu perceber que `soma = i` substitui o valor a cada volta em vez de acumular. Mesmo sem print, dá para ver o raciocínio acontecendo.
