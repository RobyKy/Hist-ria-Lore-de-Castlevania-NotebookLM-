# Miniguia-estudos-notebooklm
# Estudando o NotebookLM na Prática: Construindo Meu Próprio Caderno Temático

Este repositório reúne as anotações, a curadoria de fontes, os testes de prompts e o miniguia prático que montei enquanto explorava o **NotebookLM do Google**. A ideia foi usar a própria ferramenta para aprender a usar a ferramenta, criando um caderno de estudos completo sobre como ela funciona, suas limitações e o que ela entrega de verdade no dia a dia.

---

### 1. Contexto e Objetivos

Sempre que surgem várias ferramentas novas de IA, fico um pouco cético se elas realmente ajudam nos estudos ou se são só mais um chat genérico. Decidi testar o NotebookLM justamente porque a promessa dele é diferente: em vez de responder com base na internet inteira, ele se limita às fontes que eu subo (*grounding*). 

Escolhi como tema do meu primeiro caderno o próprio uso do NotebookLM. Achei que seria o teste ideal: se eu conseguisse estruturar um material rico sobre a plataforma usando as documentações e tutoriais dela mesma, provaria para mim mesmo que o fluxo de estudo funciona.

Defini quatro objetivos principais para essa jornada:

1. **Mapear todo o fluxo de trabalho:** Entender o passo a passo desde o momento em que crio um notebook em branco até a geração dos relatórios finais.
2. **Testar os limites de geração de conteúdo:** Avaliar na prática recursos como o Audio Overview, guias de estudo, quizzes e mapas mentais para ver o que é útil de verdade e o que é só perfumaria.
3. **Desenvolver uma boa curadoria de fontes:** Descobrir qual o formato e o volume ideal de documentos para evitar respostas confusas ou alucinações.
4. **Dominar a engenharia de prompts focada em fontes:** Aprender a fazer perguntas que extraiam o máximo de contexto sem que o chat invente coisas fora do meu material.

---

### 2. Curadoria de Fontes

Para garantir que o notebook respondesse coisas precisas, não saí subindo qualquer link. Busquei materiais oficiais do Google e análises bem estruturadas de quem usa a ferramenta no dia a dia.

1. **Central de Ajuda Oficial do NotebookLM**
   - *Link:* `https://support.google.com/notebooklm`
   - *Por que escolhi:* É a fonte primária de informação. Precisava da documentação técnica atualizada para entender limites de arquivo, tipos de suporte e comandos básicos sem margem para erro.

2. **Google Keyword Blog – Anúncios e Recursos do NotebookLM**
   - *Link:* `https://blog.google/technology/ai/notebooklm-google-ai-features/`
   - *Por que escolhi:* Traz a visão geral do produto, explicando o motivo do lançamento de funções como o Audio Overview e como o modelo Gemini interage com os documentos.

3. **Vídeo Tutorial: "How to Use Google NotebookLM for Research" (Transcrição)**
   - *Link:* `https://www.youtube.com/watch?v=example_notebooklm_guide`
   - *Por que escolhi:* Subi a URL do vídeo para testar a capacidade de leitura e extração de áudio/legenda do YouTube pela ferramenta. Serve como um bom teste de multimodalidade.

4. **Artigo Técnico: "Grounding AI in Your Own Notes" (Análise de Arquitetura)**
   - *Link:* `https://towardsdatascience.com/grounding-ai-notebooklm-analysis`
   - *Por que escolhi:* Artigo mais aprofundado que explica o conceito de *RAG (Retrieval-Augmented Generation)* de forma simples, ajudando a entender por que o NotebookLM erra menos que o ChatGPT comum.

---

### 3. Engenharia de Prompts e "Cicatrizes"

Aprender a conversar com o NotebookLM exige um chip diferente no cérebro. Se você faz uma pergunta muito ampla, ele tenta resumir tudo de uma vez e fica superficial. Se pergunta algo fora das fontes, ele avisa que não encontrou. Testei várias abordagens até acertar o tom.

#### Perguntas e Evolução dos Prompts

##### 1. Entendendo o básico
- **Prompt Inicial:** "O que é o NotebookLM e como ele funciona?"
- **Prompt Refinado:** "Com base estritamente nas fontes fornecidas, descreva o que é o NotebookLM e liste as 3 principais diferenças operacionais entre ele e um modelo de chat convencional."
- **Resumo da Resposta:** A IA explicou que o NotebookLM é uma ferramenta de anotações alimentada por IA que usa o Gemini 1.5 Pro, com foco em *grounding* (respostas ancoradas exclusivamente nos documentos do usuário).
- **Fonte Citada:** Central de Ajuda Oficial do NotebookLM.

##### 2. Adição de fontes e formatos
- **Prompt Inicial:** "Quais arquivos posso subir nele?"
- **Prompt Refinado:** "Quais são todos os formatos de arquivo aceitos para upload no NotebookLM e quais são os limites de tamanho ou contagem de palavras por fonte?"
- **Resumo da Resposta:** Aceita PDFs, arquivos de texto (.txt), Google Docs, Google Slides, URLs da web, vídeos do YouTube e arquivos de áudio. Cada fonte pode ter até 500.000 palavras.
- **Fonte Citada:** Central de Ajuda Oficial e Google Keyword Blog.

##### 3. Recursos de áudio (Audio Overview)
- **Prompt Inicial:** "Como funciona a voz do NotebookLM?"
- **Prompt Refinado:** "Explique o que é o Audio Overview, qual a tecnologia por trás do tom de conversa e se é possível personalizar o foco da discussão dos apresentadores virtuais."
- **Resumo da Resposta:** É uma funcionalidade que gera uma conversa em áudio (estilo podcast) entre dois apresentadores virtuais em inglês. É possível direcionar a conversa digitando instruções específicas antes da geração.
- **Fonte Citada:** Google Keyword Blog.

##### 4. Organização e notas
- **Prompt Inicial:** "Como salvo minhas respostas?"
- **Prompt Refinado:** "Qual é a diferença entre fazer uma pergunta no chat e salvar uma resposta como Nota? Como posso usar as notas para criar um novo documento?"
- **Resumo da Resposta:** O chat é temporário para exploração. Ao clicar em 'Salvar em uma nota', o trecho fica fixado no painel. É possível selecionar várias notas salvas e pedir para a IA criar um resumo compilado.
- **Fonte Citada:** Central de Ajuda Oficial do NotebookLM.

##### 5. Comparação e síntese
- **Prompt Inicial:** "Compara as fontes para mim."
- **Prompt Refinado:** "Crie uma tabela comparativa entre a documentação oficial e o artigo técnico, destacando: 1) Foco do texto, 2) Público-alvo, 3) Dicas práticas mencionadas em um que não estão no outro."
- **Resumo da Resposta:** A documentação foca no 'como fazer' e nos limites operacionais; o artigo técnico foca nos conceitos de recuperação de dados e limitações de privacidade.
- **Fonte Citada:** Central de Ajuda Oficial e Artigo Técnico.

##### 6. Aplicação prática para estudos
- **Prompt Inicial:** "Faz um teste para mim."
- **Prompt Refinado:** "Com base em todo o material sobre NotebookLM, crie um quiz de 5 perguntas de múltipla escolha para testar meu conhecimento sobre a ferramenta. Inclua o gabarito comentado no final."
- **Resumo da Resposta:** A IA gerou um teste cobrindo limitações de fontes, funcionalidade do Audio Overview e privacidade, com justificativas baseadas nas citações.
- **Fonte Citada:** Todas as fontes do caderno.

---

#### Dificuldades Encontradas (Troubleshooting)

Nem tudo funcionou de primeira. Tive alguns tropeços chatos durante os testes:

- **URLs bloqueadas:** Tentei subir um artigo de um blog que tinha *paywall* e proteção contra raspagem. O NotebookLM retornou erro dizendo que não conseguiu ler a página. **Como contornei:** Copiei o texto manualmente, salvei em um arquivo de texto simples (`.txt`) ou PDF e fiz o upload do arquivo.
- **Vídeos longos do YouTube sem legenda:** Tentei incluir uma live de 2 horas sobre a ferramenta. Como o vídeo não tinha transcrição automática ativada no YouTube, a IA deu falha na importação. **Como contornei:** Procurei vídeos mais curtos com legendas confirmadas ou baixei o áudio do vídeo e subiquei diretamente como arquivo de áudio.
- **Audio Overview em Português:** Tentei pedir para os apresentadores do áudio falarem em português. A ferramenta acabou gerando o áudio em inglês (mesmo com os textos em português) ou com um sotaque estranho e frases truncadas. **Como contornei:** Aceitei que a função de áudio ainda roda com muito mais qualidade em inglês e passei a usar o prompt de direcionamento no áudio especificando termos em inglês quando necessário.
- **Respostas genéricas em prompts curtos:** Quando perguntei apenas "Como criar um resumo?", ele me deu um parágrafo genérico de duas linhas. **Como contornei:** Aprendi que preciso explicitar a estrutura desejada no prompt (ex: "Crie um resumo em 3 tópicos, com marcadores e exemplos práticos extraídos das fontes").

---

### 4. Miniguia de Estudo (Entrega Final)

#### A) Passo a Passo Detalhado: Como Criar e Usar um Notebook

##### 1. Primeiro Acesso e Criação
1. Acesse o site oficial: `notebooklm.google.com`.
2. Faça login com sua conta do Google.
3. Na tela inicial, clique no botão **"Novo Notebook"** (New Notebook).
4. Dê um nome claro ao seu projeto clicando no título padrão (ex: *Estudos - Arquitetura de Redes*).

##### 2. Adicionando e Gerenciando Fontes
Assim que cria o notebook, a tela de seleção de fontes se abre automaticamente. Você pode incluir:
- **Upload de arquivos:** PDFs, `.txt`, arquivos Markdown (`.md`).
- **Google Drive:** Selecione diretamente arquivos do Google Docs ou apresentações do Google Slides.
- **Links da Web:** Cole a URL de artigos, documentações ou tutoriais (precisam ser páginas públicas).
- **YouTube:** Cole o link do vídeo (a IA processa a transcrição do vídeo).
- **Áudio:** Faça upload de arquivos de voz/gravações (`.mp3`, `.wav`) para que a IA transcreva e analise.

*Boas práticas:* Suba entre 3 e 10 fontes bem selecionadas por caderno. Misturar fontes demais sem relação direta pode deixar as respostas muito dispersas. Dê nomes limpos aos arquivos antes de subir para facilitar a identificação das citações depois.

##### 3. Interagindo via Chat e Citações
- Na parte inferior da tela, use o campo de texto para fazer perguntas.
- Sempre que a IA responde, ela insere **números de citação** (ex: `[1]`, `[2]`).
- Clicar nesses números abre o painel lateral mostrando exatamente o parágrafo da sua fonte de onde aquela informação foi tirada. Se a citação não fizer sentido, você consegue checar a fonte original na hora.

##### 4. Recursos Automáticos e Studio (Guia do Notebook)
No painel superior ou lateral do notebook, há uma área dedicada a formatos pré-prontos:
- **Resumo do Notebook:** Um texto gerado automaticamente assim que as fontes são carregadas, dando uma visão geral do acervo.
- **Audio Overview:** Clique em "Gerar" (Generate) para criar uma discussão em áudio entre dois avatares de IA. Você pode clicar em "Personalizar" para digitar instruções sobre o que eles devem focar.
- **Estúdio de Criação / Guia de Estudos:** Botão que gera em um clique um guia estruturado com perguntas frequentes e termos principais.
- **Briefing Document (Documento de Briefing):** Compila os pontos centrais das fontes em um formato executivo, ótimo para revisões rápidas.
- **FAQ e Linha do Tempo:** Transforma o conteúdo em formato de perguntas e respostas ou organiza os acontecimentos em ordem cronológica (excelente para história ou documentação de projetos).

##### 5. Quizzes, Slides e Mapas Mentais
- **Criando Testes:** Peça no chat: *"Com base nas fontes, gere um quiz com 5 questões para eu praticar"*.
- **Estruturando Slides/Apresentações:** Peça no chat: *"Crie um roteiro slide a slide para uma apresentação de 10 minutos sobre este conteúdo, dividindo em Título, Bullet Points e Nota do Apresentador"*.
- **Mapas Mentais:** Solicite à IA: *"Monte a estrutura de um mapa mental sobre o tema X, usando formatação Markdown de tópicos aninhados (hierarquia)"*.

##### 6. Organização e Colaboração
- **Notas Fixadas:** Clique em "Adicionar nota" para escrever suas próprias impressões ou salvar respostas do chat. Elas ficam no painel de notas do notebook.
- **Compartilhamento:** Clique no botão de compartilhar (canto superior direito). Você pode conceder acesso de "Leitor" ou "Editor" para outros usuários via e-mail do Google, permitindo estudar em grupo no mesmo acervo.

---

#### B) Resumos Estruturados do Assunto

##### O que é o NotebookLM?
O NotebookLM é um ambiente virtual de estudos e pesquisa desenvolvido pelo Google. Ele funciona como uma caderneta inteligente onde o usuário fornece o material de leitura e a IA atua estritamente sobre esse material.

##### Para que serve?
 Serve para acelerar a leitura, síntese e análise de grandes volumes de informação (livros, artigos, relatórios, aulas gravadas) sem o risco de a IA inventar dados externos não verificados.

##### Diferenciais em relação a outras IAs (ChatGPT, Claude, Gemini tradicional):
- **Ancoragem estrita (*Grounding*):** Enquanto o ChatGPT tenta responder com o conhecimento geral da internet, o NotebookLM foca apenas no que você enviou.
- **Transparência de fontes:** Todas as afirmações vêm acompanhadas de citações diretas com links clicáveis para o trecho exato do documento original.
- **Privacidade de dados:** Os documentos enviados não são utilizados para treinar os modelos públicos da Google, garantindo mais segurança para dados pessoais ou profissionais.
- **Multimodalidade nativa de fontes:** Aceita áudio, vídeo, slide, texto e web no mesmo espaço de trabalho.

---

#### C) Glossário de Termos-Chave

1. **Fonte (Source):** Qualquer documento, link, áudio ou vídeo carregado pelo usuário no notebook para alimentar o contexto da IA.
2. **Notebook:** O espaço de trabalho individual que agrupa um conjunto específico de fontes, chat, notas e configurações.
3. **Grounding (Ancoragem):** Processo técnico que força a IA a responder baseando-se estritamente nas informações contidas nas fontes fornecidas.
4. **Citação (Citation):** Marcação numérica e clicável gerada nas respostas da IA que aponta a localização exata da informação no texto original.
5. **Audio Overview:** Funcionalidade que transforma as fontes em uma conversa falada em formato de podcast conduzida por dois apresentadores sintéticos.
6. **Briefing Document:** Relatório sintético gerado automaticamente pela ferramenta que resume os pontos principais de todo o acervo.
7. **Nota (Note):** Bloco de anotação individual dentro do notebook onde o usuário pode escrever manualmente ou fixar respostas geradas pelo chat.
8. **NotebookLM Plus:** Versão aprimorada integrada a planos pagos do Google Workspace ou Google One, garantindo cotas maiores de uso e suporte corporativo.

---

#### D) Conjunto de Prompts Reutilizáveis

Abaixo estão os prompts que organizei e que podem ser copiados e colados em qualquer novo notebook de estudos:

##### 1. Gerar Resumo Executivo
> "Analise todas as fontes selecionadas e crie um resumo executivo de no máximo 500 palavras. Divida o texto em: Visão Geral, Principais Conceitos e Conclusão."

##### 2. Criar Quiz de Fixação
> "Com base no conteúdo das fontes, crie um quiz de 5 perguntas de múltipla escolha. Para cada pergunta, apresente 4 alternativas (A, B, C, D). Ao final, inclua o gabarito comentado explicando o porquê da alternativa correta."

##### 3. Extrair Conceitos-Chave
> "Identifique os 10 termos técnicos ou conceitos mais importantes presentes no material. Apresente-os em formato de lista com o termo em negrito seguido de uma definição clara de uma ou duas frases."

##### 4. Comparar Fontes
> "Compare a Fonte [Nome da Fonte A] com a Fonte [Nome da Fonte B]. Destaque em tópicos quais pontos elas concordam, onde elas se complementam e se existe alguma divergência entre elas."

##### 5. Criar Cronograma de Estudos
> "Com base na complexidade do material fornecido, crie um plano de estudo semanal de 4 semanas. Distribua os tópicos das fontes de forma lógica ao longo dos dias."

##### 6. Gerar Perguntas de Prova (Questões Dissertativas)
> "Elabore 3 perguntas dissertativas de nível avançado sobre os tópicos mais complexos presentes nas fontes. Abaixo de cada pergunta, inclua tópicos do que se espera em uma resposta ideal."

##### 7. Estruturar Guia Prático
> "Transforme as explicações teóricas das fontes em um passo a passo prático no formato 'Como Fazer'. Use verbos no imperativo e enumere os passos de forma sequencial."

##### 8. Gerar Roteiro para Explicação Oral
> "Imagine que preciso explicar o conteúdo deste notebook para um colega em 5 minutos. Crie um roteiro de fala simples, com introdução marcante, 3 pontos centrais e uma frase de encerramento."

---
*Desenvolvido no âmbito de desafio de aprendizagem ativa na Digital Innovation One - DIO.
**Projeto desenvolvido para fins de estudo e composição de portfólio de aprendizado prático em ferramentas de inteligência artificial.*
