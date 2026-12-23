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
Trilha: Carreira AI Builder da DIO (https://www.dio.me/#careers)
Objetivo: concluir em 4 semanas.
Meu nível: iniciante.
Tempo: 1 hora por dia, de segunda a sexta.
```

**Resposta do DIO Agent (no Hermes):**

```
Boa escolha. Vamos montar em cima do conteúdo real da DIO, não em uma ideia genérica.

Sua base é a Carreira AI Builder → Formação Inteligência Artificial na Prática. É a porta de entrada da carreira e a certa para iniciante agora; as outras três (Aplicada a Negócios, SaaS com Claude Code e Orquestração de Agentes) são caminhos que você escolhe depois. A formação tem 3 módulos, com 3 atividades em cada, e um projeto final: configurar o DIO Agent e usá-lo para montar plano de estudos, destravar desafios e planejar carreira. A página fala em "poucas horas" e não exige pré-requisito. Como você tem 20 horas no total (1 hora, 5 dias por semana, 4 semanas), sobra tempo para prática e revisão — e é isso que transforma assistir em aprender.

Semana 1 — Módulo 1: Entendendo a IA que você já usa
Segunda a quarta: as 3 atividades do módulo, uma por dia.
Quinta: revisar anotações e listar 3 situações do dia a dia em que você usa IA e o que gostaria de melhorar.
Sexta: observar uma resposta de IA e anotar o que funcionou e o que limitou.

Semana 2 — Módulo 2: Prompt e Contexto: Pedindo Bem à IA
Segunda a quarta: as 3 atividades do módulo.
Quinta: pegar dois prompts seus reais (um para estudar, um para uma tarefa) e reescrever com mais contexto; comparar as respostas.
Sexta: revisar e anotar 3 padrões que melhoraram o resultado.

Semana 3 — Módulo 3: Seu Primeiro Assistente e o Próximo Passo
Segunda a quarta: as 3 atividades do módulo.
Quinta: começar o projeto final, configurando o DIO Agent na máquina seguindo o passo a passo da formação.
Sexta: usar o agente numa tarefa simples e anotar o que funcionou e o que não funcionou.

Semana 4 — Projeto final e próximos passos
Segunda: refinar o plano de estudos que você montou — o que você fez aqui pode ser o primeiro uso do agente.
Terça: usar o agente para destravar um desafio de código; você tem um em andamento.
Quarta: criar um plano estratégico de carreira com apoio da IA.
Quinta: organizar as evidências (anotações, prints, o que construiu) para o portfólio.
Sexta: escrever uma síntese do que aprendeu e escolher qual caminho seguir: produto, SaaS ou agentes.

Marcos:
Fim da semana 1: explicar com suas palavras como os modelos respondem e quando usar chatbot, copiloto ou agente.
Fim da semana 2: montar um prompt com contexto e comparar antes e depois.
Fim da semana 3: agente configurado e usado em uma tarefa real.
Fim da semana 4: projeto final entregue e próximo caminho definido.

Uma dica: depois de se inscrever, registre essa rotina na ferramenta Meta de Estudo da DIO, definindo dias e horário, para acompanhar o progresso e receber lembretes por e-mail.

Esse ritmo de 1 hora por dia, de segunda a sexta, parece possível para você?
```

### Como foi para você

Fiz o desafio no Linux, no terminal, usando o **Hermes** como harness (em vez do Antigravity, que é um app gráfico e não rodava no meu ambiente), com o DIO Agent clonado direto do GitHub.

Duas adaptações que valem registrar:

- **Troca de modelo:** comecei com um modelo grátis que estourou o limite diário no meio do caminho. Troquei para outro modelo grátis (`nous/upstage/solar-mini4:free`) e recomecei a sessão, porque o Hermes não deixa trocar o modelo ao retomar uma conversa.
- **Sem prints:** em vez de imagens, colei os textos dos prompts e das respostas, como o desafio permite.

O passo mais legal foi o **Praticar**: o agente não entregou a resposta, foi conduzindo até eu perceber que `soma = i` substitui o valor a cada volta em vez de acumular. Mesmo sem print, dá para ver o raciocínio acontecendo.
