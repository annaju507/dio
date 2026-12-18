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

Oi! 😊

Eu sou o DIO Agent — seu mentor de tecnologia para acompanhar sua jornada de aprendizado na DIO, seguindo as instruções de AGENTS.md e persona.md.

Meu papel não é te dar respostas prontas para copiar e colar, mas caminhar com você para que entenda os conceitos, ganhe autonomia e evolua na prática. Posso te ajudar a:


  
Montar planos de estudos (study-plan/SKILL.md) com base nos módulos reais de Bootcamps, Formações, Acelerações e Carreiras da DIO.

  
Destravar desafios (unblock-challenge/SKILL.md) com dicas passo a passo em Desafios de Código, de Projeto ou Criativos.

  
Explicar conceitos (explain-concept/SKILL.md) sem jargão desnecessário, usando analogias e exemplos curtos.

  
Revisar seu portfólio e GitHub (portfolio-review/SKILL.md).

  
Escolher seu caminho em AI Builder (ai-builder-path/SKILL.md) e buscar informações atualizadas (web-search/SKILL.md).

  

Como você quer seguir agora: ajustando o plano do Bootcamp Luizalabs - Back-end com Python, praticando os exercícios de Python ou tirando outra dúvida?


Como foi para mim, gostei que ele foi direto no objetivo dele e descreveu as demais funcionalidades que ele promove 
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica qual a diferença entre um setdefault e um get no contexto de dicionarios em python.
Meu nível: uso IA para estudar python, ainda sou iniciante .

Ótima dúvida! Essa é uma das perguntas que mais confundem quem está começando com dicionários em Python, porque os dois métodos são bem parecidos na aparência.

### A diferença em uma frase

Tanto o `get` quanto o `setdefault` buscam uma chave no dicionário sem quebrar o programa se ela não existir:
- O **`get` só consulta** (ele devolve um valor padrão na hora, mas **não altera** o dicionário).
- O **`setdefault` consulta e grava** (se a chave não existir, ele **cria a chave no dicionário** com o valor padrão antes de devolver).

> *Nota rápida:* um "método" é só uma função que já vem grudada no dicionário, chamada com um ponto (como `dicionario.get(...)`).

### Analogia do dia a dia

Imagine um caderno de estoque de uma lojinha:

- **`get`** é perguntar: *"Tem banana anotada aí? Se não tiver, considera `0` só para eu saber, mas **não escreve nada** no caderno."*
- **`setdefault`** é dizer: *"Tem uva anotada aí? Se não tiver, **já cria a linha `uva: 0` no caderno** e me devolve esse `0`."*

### Exemplo concreto em código

Veja os dois funcionando no mesmo dicionário:

```python
# Começamos só com maçã no estoque
estoque = {"maca": 5}

# 1. Usando get: só olha, não muda o dicionário
qtd_banana = estoque.get("banana", 0)
print(qtd_banana)  # 0
print(estoque)     # {'maca': 5}  -> banana NÃO entrou no dicionário

# 2. Usando setdefault: olha e, se não achar, grava no dicionário
qtd_uva = estoque.setdefault("uva", 0)
print(qtd_uva)     # 0
print(estoque)     # {'maca': 5, 'uva': 0}  -> uva FOI adicionada!
```

E se a chave **já existir** (por exemplo, `"maca"`)? Aí os dois se comportam igual: não mudam o `5` que já estava lá e só devolvem `5`.

### Engano comum de iniciante

Dois tropeços bem comuns aqui:
1. Achar que `estoque.get("banana", 0)` deixou `"banana": 0` salvo no dicionário — depois o código procura `"banana"` lá dentro e ela sumiu.
2. Usar `setdefault` quando você só queria **ler** uma informação — sem querer, você acaba enchendo o dicionário de chaves novas com valores vazios ou zerados.

**Regra de bolso:** quer só ler com segurança? Use `get`. Quer garantir que a chave passe a existir no dicionário caso ainda não esteja lá (muito útil para contadores e listas agrupadas)? Use `setdefault`.

### Para praticar na DIO

Na [DIO](https://dio.me), vale procurar por **Cursos** introdutórios de Python (na parte de estruturas de dados) e **Desafios de Código** em Python — problemas de contagem de itens ou frequência de palavras são ótimos para treinar `get` e `setdefault` na prática.

Ficou clara essa diferença entre "só consultar" e "consultar + gravar"? Se quiser, posso te mandar um mini exercício rápido para você testar qual dos dois usaria!

Como foi para mim: Gostei bastante, ele me explicou de uma maneira mais simples, trouxe analogicas e exemplos concreto e ainda por cima toruxe pontos de atenção e me indicou um curso para aprimorar os meus estudos 
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Me ajude a praticar esses conceitos, me de 2 execicios que mesclem esse e no final mande a resposta 

Aqui vão dois exercícios progressivos misturando `get` e `setdefault` para você treinar na prática:

### Exercício 1 — Estoque e carrinho (aquecimento)

Você começa com estes dois dicionários:

```python
estoque = {"camiseta": 10, "caneca": 4}
carrinho = {}
```

Faça um código que:
1. Consulte quantos `"adesivo"` existem no `estoque` usando **`get`** (se não existir, deve retornar `0`, **sem** adicionar `"adesivo"` no `estoque`) e imprima esse número.
2. Adicione `"caneca"` no `carrinho` usando **`setdefault`** (começando com `0` caso não exista) e some `1` à quantidade dela.
3. No final, imprima `estoque` e `carrinho`.

**Saída esperada:**
```text
0
{'camiseta': 10, 'caneca': 4}
{'caneca': 1}
```

---

### Exercício 2 — Boletim de notas (um passo além)

Agora você tem uma lista com pares `(aluno, nota)` e um dicionário vazio:

```python
registros = [("Ana", 8), ("Bruno", 7), ("Ana", 9)]
boletim = {}
```

Faça um código que:
1. Percorra `registros` com um `for` e use **`setdefault`** no `boletim` para garantir que cada aluno comece com uma lista vazia `[]`, colocando a nota dele dentro dessa lista.
2. Depois do `for`, use **`get`** para consultar as notas da `"Carla"` com valor padrão `"Sem notas"`, **sem** criar `"Carla"` no `boletim`.
3. Imprima o resultado da consulta da `"Carla"` e o `boletim` final.

*(Dica rápida: o `setdefault` devolve o valor da chave — então, quando o valor é uma lista, você consegue chamar `.append(...)` diretamente nele.)*

**Saída esperada:**
```text
Sem notas
{'Ana': [8, 9], 'Bruno': [7]}
```

---

Sobre a resposta: **vou segurar o gabarito por enquanto** para não estragar o seu treino — quando a resposta já está logo abaixo, fica quase impossível não bater o olho antes de quebrar a cabeça um pouquinho. 😄

Tenta fazer o **Exercício 1** primeiro e manda seu código aqui (mesmo que dê erro ou fique incompleto). Assim que você tentar, a gente revisa juntos e depois eu libero a resposta comentada!

Como foi para mim: gostei que eu pedi a resposta e mesmo assim ele não me deu, estava o testando para ver o que ele faria kkkkk
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: Bootcamp de Python
Objetivo: concluir em 5 semanas.
Meu nível: iniciante.
Tempo: 3 horas por dia 

Searched dio.me for site:dio.me/bootcamp python

Perfeito! Já temos uma base ótima do seu perfil:
- **Nível:** iniciante
- **Meta:** concluir em 5 semanas
- **Disponibilidade:** 3 horas por dia

Na DIO existem vários Bootcamps e Formações de Python com focos diferentes (por exemplo: fundamentos de Python, Back-end com APIs, Engenharia/Análise de Dados ou integração com IA). Para eu montar o plano em cima dos **módulos reais** que você vai estudar — e não um roteiro genérico — preciso saber exatamente qual trilha é a sua.

**Qual é o link ou o nome exato do Bootcamp de Python em que você está inscrito?** (Se estiver com a trilha aberta aí na tela, pode colar o link ou a lista dos módulos principais aqui.)

https://web.dio.me/track/luizalabs-back-end-com-python

Searched dio.me for "luizalabs-back-end-com-python" OR "Luizalabs - Back-end com Python" modulos carga horaria dio.me

Aqui está o seu plano de estudos baseado no Bootcamp **Luizalabs - Back-end com Python**!

### Resumo do seu plano
- **Trilha:** Bootcamp Luizalabs - Back-end com Python (`https://www.dio.me/bootcamp/luizalabs-back-end-com-python`)
- **Carga horária estimada da trilha:** ~61 a 62 horas
- **Seu perfil:** Iniciante
- **Meta:** Concluir em **5 semanas**
- **Ritmo:** **3 horas por dia** (considerando **segunda a sexta** = **15h/semana** → **75h totais em 5 semanas**)

> **Por que a conta fecha bem:** como o Bootcamp tem cerca de 61–62 horas e você terá até 75 horas em 5 semanas (estudando 5 dias/semana), sobram cerca de **13 horas de margem**. Para quem é iniciante, essa folga é ouro para revisar sem correria e destravar desafios práticos.

*(Obs.: montei o cronograma pelos módulos públicos encontrados da trilha. Se dentro da sua página na DIO aparecer algum módulo extra ou ordem diferente, me manda aqui que eu ajusto na hora!)*

---

### Cronograma por semanas (3h/dia, seg a sex)

Para aproveitar bem as 3h diárias sem cansar: tente dividir cada dia em **~1h30–2h de aulas** + **~1h–1h30 colocando a mão no código** (testando exemplos e resolvendo desafios).

#### **Semana 1 — Primeiros Passos com Python e Versionamento de Código** *(11 atividades)*
- **Foco:** Lógica de programação, sintaxe básica de Python e primeiros passos com versionamento (Git/GitHub).
- **Como usar o tempo:** Capriche na prática dos fundamentos (variáveis, condicionais, laços e estruturas de dados). Crie o hábito de subir seus exercícios no GitHub desde já.

#### **Semana 2 — Dominando Funções e Boas Práticas em Python** *(8 atividades)*
- **Foco:** Funções, escopo, reutilização, organização de código e boas práticas.
- **Como usar o tempo:** Como esse módulo tem menos atividades que o primeiro, use parte do tempo para revisar o que ficou meio solto na Semana 1 e praticar **Desafios de Código**.

#### **Semana 3 — Programação Orientada a Objetos com Python** *(7 atividades)*
- **Foco:** Classes, objetos, herança, encapsulamento e polimorfismo em Python.
- **Como usar o tempo:** POO costuma ser a primeira grande virada de chave para iniciantes. Não tenha pressa de só dar "play" nos vídeos: pare, crie classes pequenas para testar cada conceito e tire dúvidas comigo sempre que travar.

#### **Semana 4 — Fundamentos de APIs REST com FastAPI** *(5 atividades)*
- **Foco:** Entender como funcionam APIs REST e construir APIs com **FastAPI**.
- **Como usar o tempo:** Conecte o que você aprendeu de funções e POO com o mundo web (rotas, requisições e respostas) e vá adiantando os **Desafios de Projeto** desse bloco.

#### **Semana 5 — Integrando Python com Banco de Dados Relacionais + Fechamento**
- **Foco:** Conexão do Python com bancos de dados relacionais (mapeamento com ORM, como SQLAlchemy) e conteúdos finais da trilha (como testes, segurança e entrega de projetos).
- **Como usar o tempo:** Conclua o último módulo, finalize e revise o README dos seus **Desafios de Projeto** no GitHub e feche eventuais pendências para emitir seu certificado.

---

### Marcos de progresso (para checar sua evolução)
- **Fim da Semana 1:** Ambiente configurado, Git/GitHub rodando e primeiro módulo concluído.
- **Fim da Semana 2:** Funções e boas práticas fechados; já escrevendo pequenos scripts organizados por conta própria.
- **Fim da Semana 3:** POO concluído (entendendo na prática o que é uma classe e um objeto).
- **Fim da Semana 4:** Primeira API rodando localmente com FastAPI.
- **Fim da Semana 5:** Integração com banco de dados finalizada, projetos no GitHub e Bootcamp 100% concluído.

> **Dica para manter a constância:** dentro da página do Bootcamp na DIO, você pode configurar a **Meta de Estudo** colocando esses dias e as 3h diárias — assim a plataforma acompanha seu ritmo e te manda lembretes por e-mail.

Esse plano considerando 5 dias por semana (segunda a sexta) cabe bem na sua rotina, ou você prefere estudar em outros dias da semana?

como foi para mim: Gostei bastante do planejamento e gostei tbm que ele considerou que eu era iniciante 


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

_Cole o print do DIO Agent se apresentando._

### Estudar

_Cole o print da explicação._

### Praticar

_Cole o print da dica que destravou você._

### Planejar

_Cole o print do seu plano de estudos._

### Como foi para você

_Conte em poucas linhas como foi usar o DIO Agent pela primeira vez._
