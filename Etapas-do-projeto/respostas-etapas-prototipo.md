# Bot de WhatsApp para uma oficina mecânica — Respostas das etapas

**Alunos:**<br>
Carlos Eduardo Araujo<br>
Maria Eduarda de Abreu Cordeiro<br>
Gabriel Lucas Izidorio Costa<br>
Arthur Takenaka do Carmo<br>

**Resumo do protótipo.** Um bot de WhatsApp **só de menus** (sem inteligência artificial) que responde na hora, faz a
triagem do pedido (serviço, modelo, motor e ano do carro) e entrega o atendimento organizado a um **painel web**
usado pela equipe da oficina. A conexão com o WhatsApp usa a **Wuzapi** (ponte não oficial, aceita só para o protótipo); a
versão de produção está planejada na **API oficial da Meta (Cloud API)**. Back-end em **C# / ASP.NET Core**, painel em **React +
TypeScript**, banco **SQLite** com **EF Core**, tudo em **Docker Compose**, com arquitetura **portas e adaptadores**.
A integração com o sistema de gestão que a oficina já usa foi **descartada**.

---

## Etapa 1 — Elemento do problema e contexto

### 1. Quem é o usuário?
- **Usuário principal (operador):** a equipe de atendimento da oficina (recepção), que usa o painel no computador
  da recepção, junto com o WhatsApp Web. Pouca familiaridade com tecnologia além do uso diário do WhatsApp.
- **Usuário final (cliente):** o motorista que manda mensagem à oficina pelo WhatsApp para pedir orçamento,
  agendar serviço, saber endereço/horário ou tratar outro assunto. Usa Android ou iPhone.

### 2. Qual problema o projeto resolve?
Em alguns dias, uma funcionária passa **praticamente o dia inteiro respondendo WhatsApp** (relato da oficina, ainda
não medido). Boa parte das conversas começa com as mesmas perguntas (qual o carro, motor, ano, qual serviço,
endereço, horário). Isso gera demora na resposta, mensagens esquecidas e informação espalhada pela conversa.
O bot responde na hora, coleta os dados básicos de forma padronizada e mostra no painel **quem precisa de ação**,
sem tirar o atendimento humano: a negociação, o preço e o agendamento final continuam com a equipe.

### 3. Quem são os interessados (stakeholders)?
| Interessado | Interesse |
|---|---|
| Dono/gestão da oficina | Menos tempo da equipe no WhatsApp, nenhum cliente sem resposta, custo baixo |
| Equipe de recepção | Ferramenta simples, que não atrapalhe e mostre o que precisa ser feito |
| Clientes da oficina | Resposta rápida, atendimento humano quando precisarem, privacidade dos dados |
| Equipe de desenvolvimento (estudantes) | Entregar software real, aprender e cumprir o trabalho acadêmico |
| Universidade / orientador | Software com aplicação prática e potencial comercial |
| Meta (WhatsApp) e ANPD | Regras de uso da plataforma e da LGPD (interessados externos/regulatórios) |

### 4. Por que o projeto gera valor?
- **Tempo:** perguntas repetitivas deixam de ocupar a equipe; o atendente recebe o pedido já triado.
- **Organização:** um "cartão" por atendimento, com status claro (Em triagem, Aguardando atendimento, Em atendimento,
  Concluído) e histórico de atendimentos anteriores do mesmo cliente.
- **Nenhum cliente esquecido:** o painel destaca quem está aguardando e volta o status para "Aguardando" se o cliente
  mandar nova mensagem.
- **Custo baixo e previsível:** sem IA (custo de IA = R$ 0); em produção, a Meta dá 1.000 mensagens de serviço grátis por
  número por mês; o bot tem freios para não gastar mensagens à toa.
- **Potencial comercial:** o mesmo produto serve a outras oficinas e pequenos negócios de serviço.

---

## Etapa 2 — Entendimento do usuário e requisitos

### 1. Persona
**Persona operadora — "Recepcionista da oficina" (fictícia)**
- 35–50 anos, trabalha na recepção, atende balcão, telefone e WhatsApp ao mesmo tempo.
- Usa bem o WhatsApp; pouco contato com outros sistemas. Prefere telas com poucos botões e textos claros.
- **Dores:** muitas mensagens iguais; perde o fio de quem já foi atendido; interrupções constantes.
- **Objetivos:** responder todo mundo, saber rápido o carro e o serviço do cliente, não errar.
- **Frase:** "Eu só quero abrir e saber quem eu tenho que responder agora."

**Persona cliente — "Motorista com o carro para revisar" (fictícia)**
- Adulto, usa o celular para tudo, escreve rápido e às vezes manda áudio ou foto.
- **Dores:** demora na resposta; repetir os dados do carro várias vezes.
- **Objetivos:** saber preço/agenda, ou só o horário, sem complicação.

### 2. Jornada do usuário
**Cliente**
| Fase | O que faz | O que o sistema faz | Sentimento |
|---|---|---|---|
| Contato | Manda "Oi" no WhatsApp | Responde na hora com aviso de privacidade e menu | Atendido |
| Escolha | Toca em "Orçamento" | Mostra a lista de serviços | Guiado |
| Triagem | Informa modelo, motor, ano (ou "não sei") | Reconhece, sugere ("Você quis dizer 2015?") e pede confirmação | Rápido |
| Descrição | Descreve o problema | Grava e avisa que a equipe continua | Confiante |
| Atendimento | Conversa com a pessoa da equipe | Bot fica em silêncio | Atendido por humano |
| Fim | Serviço combinado | Equipe conclui; próxima mensagem abre novo atendimento | Satisfeito |

**Equipe (painel)**
| Fase | O que faz | O que o sistema faz |
|---|---|---|
| Acompanhar | Abre o painel na aba "Atendimentos" | Lista cartões; atualiza a cada 10 s |
| Escolher | Abre um cartão "Aguardando atendimento" | Mostra dados da triagem, mídias recebidas e atendimentos anteriores |
| Atender | Clica "Atender este cliente" | Muda para "Em atendimento", silencia o bot e abre a conversa no WhatsApp |
| Concluir | Clica "Concluir" (com "Desfazer" por 10 s) | Move para o Histórico e devolve o cliente ao bot |

### 3. Requisitos
**Funcionais (RF)**
| Id | Requisito |
|---|---|
| RF01 | Responder à primeira mensagem com aviso de privacidade e menu: Orçamento, Agendar serviço, Endereço e horário, Outro assunto |
| RF02 | Usar menus interativos (lista; botões para números configurados), com alternativa por texto |
| RF03 | Em Orçamento e Agendar, mostrar a lista de serviços cadastrados (+ "Outro serviço") |
| RF04 | Fazer a triagem de modelo, motor e ano, aceitando "não sei", com sugestão e confirmação |
| RF05 | Após 2 tentativas inválidas numa pergunta, guardar o texto como veio e seguir (P-03) |
| RF06 | Passar para a equipe quando houver respostas inválidas demais em menus ou correções demais |
| RF07 | Registrar mídias só como contagem (fotos, áudios, vídeos, figurinhas, documentos), sem baixar arquivos |
| RF08 | Criar um atendimento por conversa, com status e etiqueta (Orçamento, Agendamento, Informação, Outro) |
| RF09 | Painel: listar atendimentos em aberto, detalhe, histórico com busca e atendimentos anteriores do cliente |
| RF10 | Painel: "Atender este cliente", "Concluir" e "Desfazer" |
| RF11 | Mensagem nova do cliente em "Em atendimento" volta o status para "Aguardando atendimento" |
| RF12 | Detectar que a equipe respondeu pelo WhatsApp e indicar no painel |
| RF13 | Atalho opcional `#bot` da equipe no WhatsApp para devolver o cliente ao bot |
| RF14 | Mostrar no painel o estado da conexão (Online / WhatsApp desconectado / Offline) |

**Não funcionais (RNF)**
| Id | Requisito |
|---|---|
| RNF01 | Segurança do webhook: validar assinatura HMAC (`x-hmac-signature`) e recusar o resto |
| RNF02 | Responder só a números autorizados (com e sem o nono dígito) e só a conversas individuais |
| RNF03 | Idempotência: a mesma mensagem reenviada não é processada duas vezes |
| RNF04 | Ignorar mensagens antigas (atraso máximo configurável, padrão 10 min) |
| RNF05 | Teto de respostas por número por janela de tempo (padrão 30 por hora) para controlar custo |
| RNF06 | LGPD: minimização de dados, sem guardar mídia, logs sem conteúdo pessoal, segredos só no `.env` |
| RNF07 | Painel acessível só pelo próprio computador (filtro de host local) e sem cache de dados |
| RNF08 | Usabilidade para pessoas leigas: textos descritivos, poucos botões, fonte legível, uso no celular |
| RNF09 | Manutenibilidade: portas e adaptadores, TDD, CI no GitHub Actions com avisos tratados como erro |
| RNF10 | Portabilidade: trocar Wuzapi por Cloud API mudando só o adaptador (`IMensageiro`) |
| RNF11 | Custo: sem IA e sem serviços pagos no protótipo; execução local em Docker |

### 4. Modelagem de casos de uso
| Caso de uso | Ator | Fluxo principal | Alternativas |
|---|---|---|---|
| UC01 Iniciar conversa | Cliente | Envia mensagem → recebe aviso + menu | Número não autorizado: ignorado |
| UC02 Pedir orçamento | Cliente | Escolhe Orçamento → serviço → modelo/motor/ano → confirma → descreve | "Não sei"; 2 falhas = texto como veio; 3º "Corrigir" = passa para a equipe |
| UC03 Agendar serviço | Cliente | Igual ao UC02, depois informa dia e período | Mesmas do UC02 |
| UC04 Consultar endereço e horário | Cliente | Recebe as informações → "Não, obrigado" ou "Falar com a equipe" | Falar com a equipe → descreve o assunto |
| UC05 Outro assunto | Cliente | Descreve o assunto → vai para a equipe | — |
| UC06 Enviar mídia | Cliente | Envia foto/áudio → bot registra a contagem e responde uma vez por pergunta | Legenda é tratada como texto |
| UC07 Acompanhar atendimentos | Equipe | Abre o painel → vê cartões por status | Painel offline: mensagem de erro clara |
| UC08 Atender cliente | Equipe | "Atender este cliente" → bot silencia → WhatsApp abre | — |
| UC09 Concluir atendimento | Equipe | "Concluir" → vai para o Histórico | "Desfazer" em até 10 s |
| UC10 Consultar histórico | Equipe | Busca por nome ou telefone | — |
| UC11 Devolver ao bot por `#bot` | Equipe | Digita `#bot` na conversa → atendimento concluído | — |

---

## Etapa 3 — Projetando soluções

### 1. Diagrama de caso de uso
```mermaid
flowchart LR
    C((Cliente))
    E((Equipe da oficina))
    W((WhatsApp / Wuzapi))
    subgraph Sistema["Protótipo do bot da oficina"]
        UC01([Iniciar conversa])
        UC02([Pedir orçamento])
        UC03([Agendar serviço])
        UC04([Consultar endereço e horário])
        UC05([Outro assunto])
        UC06([Enviar mídia])
        TR([Fazer triagem modelo/motor/ano])
        UC07([Acompanhar atendimentos])
        UC08([Atender cliente])
        UC09([Concluir atendimento])
        UC10([Consultar histórico])
        UC11([Devolver ao bot com #bot])
    end
    C --- UC01 & UC02 & UC03 & UC04 & UC05 & UC06
    UC02 -. include .-> TR
    UC03 -. include .-> TR
    E --- UC07 & UC08 & UC09 & UC10 & UC11
    UC01 --- W
```

### 2. Projeto arquitetural
**Estilo:** portas e adaptadores (hexagonal) enxuto, em dois projetos:
- **`Dominio`** (projeto de domínio) — regras puras, sem ASP.NET, EF ou HTTP: `Conversa` (máquina de estados), `Atendimento`,
  reconhecedores da triagem e as **portas** (`IMensageiro`, `IRepositorioDeAtendimentos`, `IRepositorioDeServicos`).
- **`Bot`** (projeto da aplicação) — a borda: webhook, filtro e tradutor de eventos, `WuzapiMensageiro`, persistência
  (EF Core + SQLite), API JSON do painel e o painel React compilado. O Bot depende do Domínio, nunca o contrário.

**Por quê:** a troca Wuzapi → Cloud API em produção vira só um novo adaptador (`CloudApiMensageiro`), e as regras são
testadas sem WhatsApp nem banco. Camadas tradicionais e Clean Architecture completa foram consideradas e descartadas
por excesso de cerimônia para o tamanho do projeto.

```mermaid
flowchart LR
    Cli[Celular do cliente] <--> WA[(WhatsApp)]
    WA <--> WZ[Wuzapi<br/>contêiner]
    subgraph Docker["Docker Compose (computador da oficina)"]
        WZ
        subgraph Bot["Bot (ASP.NET Core)"]
            WH[POST /webhook<br/>HMAC + filtro + tradutor]
            ORQ[ConversaComOCliente]
            MS[WuzapiMensageiro]
            API[API /api/atendimentos]
            REP[Repositórios EF Core]
            SPA[Painel React estático]
        end
        subgraph Dom["Dominio"]
            CONV[Conversa<br/>máquina de estados]
            AT[Atendimento]
            PORT{{Portas: IMensageiro,<br/>IRepositorioDeAtendimentos,<br/>IRepositorioDeServicos}}
        end
        DB[(SQLite<br/>volume bot-dados)]
    end
    WZ -- evento JSON --> WH --> ORQ
    ORQ --> CONV
    ORQ --> AT
    ORQ --> PORT
    MS -. implementa .-> PORT
    REP -. implementa .-> PORT
    MS -- envia texto/menu --> WZ
    REP --> DB
    Nav[Navegador da recepção] --> SPA
    Nav --> API --> REP
```

### 3. Diagrama de classes (principais)
```mermaid
classDiagram
    class Atendimento {
        +Guid Id
        +string Telefone
        +string TelefoneDeBusca
        +string? NomeDoPerfil
        +StatusDoAtendimento Status
        +EtiquetaDoAtendimento? Etiqueta
        +EstadoDaConversa EstadoDaConversa
        +MidiasRecebidas MidiasRecebidas
        +DateTimeOffset CriadoEm
        +DateTimeOffset AtualizadoEm
        +DateTimeOffset? ClienteRespondeuEm
        +DateTimeOffset? EquipeRespondeuEm
        +RegistrarMensagemDoCliente(estado)
        +RegistrarMensagemDaEquipe(enviadaEm) bool
        +RegistrarMidia(tipo)
        +Atender() bool
        +Concluir() bool
        +Reabrir() bool
    }
    class EstadoDaConversa {
        +EtapaDaConversa Etapa
        +string? Fluxo
        +string? Servico
        +string? Modelo
        +string? Motor
        +string? Ano
        +string? Descricao
        +int TentativasSemSucesso
        +int CorrecoesDaTriagem
        +string? EncaminhadoPor
    }
    class MidiasRecebidas {
        +int Fotos
        +int Audios
        +int Videos
        +int Figurinhas
        +int Documentos
    }
    class Conversa {
        <<static>>
        +Responder(estado, mensagem, servicos, limites) ResultadoDaConversa
    }
    class ResultadoDaConversa {
        +EstadoDaConversa NovoEstado
        +List~Resposta~ Respostas
    }
    class StatusDoAtendimento {
        <<enum>>
        EmTriagem
        AguardandoAtendimento
        EmAtendimento
        Concluido
    }
    class ServicoOferecido {
        +int Id
        +string Nome
        +int Ordem
    }
    class IMensageiro {
        <<interface>>
        +EnviarTextoAsync(telefone, texto)
        +EnviarMenuAsync(telefone, menu)
    }
    class IRepositorioDeAtendimentos {
        <<interface>>
        +AdicionarAsync(atendimento, idDaMensagem)
        +BuscarEmAbertoPorTelefoneAsync(telefone)
        +SalvarAsync(atendimento, idDaMensagem)
        +ContarRespostasDesdeAsync(telefone, desde)
    }
    class IRepositorioDeServicos {
        <<interface>>
        +ListarAsync()
    }
    class WuzapiMensageiro
    class RepositorioDeAtendimentos
    class RepositorioDeServicos
    class ConversaComOCliente {
        +ProcessarAsync(mensagem)
    }
    Atendimento *-- EstadoDaConversa
    Atendimento *-- MidiasRecebidas
    Atendimento --> StatusDoAtendimento
    Conversa ..> EstadoDaConversa
    Conversa ..> ResultadoDaConversa
    Conversa ..> ServicoOferecido
    WuzapiMensageiro ..|> IMensageiro
    RepositorioDeAtendimentos ..|> IRepositorioDeAtendimentos
    RepositorioDeServicos ..|> IRepositorioDeServicos
    ConversaComOCliente --> Conversa
    ConversaComOCliente --> IMensageiro
    ConversaComOCliente --> IRepositorioDeAtendimentos
    ConversaComOCliente --> IRepositorioDeServicos
```

### 4. Fluxogramas / diagramas de atividades

**a) Processamento de uma mensagem recebida (webhook)**
```mermaid
flowchart TD
    A[Wuzapi envia POST /webhook] --> B{Assinatura HMAC válida?}
    B -- não --> X1[Recusa 401]
    B -- sim --> C{Evento Message, conversa individual,<br/>não enviada por nós?}
    C -- não --> X2[Ignora 200]
    C -- sim --> D{Número autorizado?}
    D -- não --> X2
    D -- sim --> E{Mensagem antiga<br/>ou já processada?}
    E -- sim --> X2
    E -- não --> F[Traduz para MensagemRecebida]
    F --> G[Busca atendimento em aberto do telefone<br/>ou cria um novo]
    G --> H{Bot em silêncio?<br/>Em atendimento ou Finalizada}
    H -- sim --> I[Só registra: status volta a Aguardando se Em atendimento]
    H -- não --> J[Conversa.Responder calcula novo estado e respostas]
    J --> K{Teto de respostas atingido?}
    K -- sim --> L[Envia aviso único e passa para a equipe]
    K -- não --> M[Grava estado + id da mensagem]
    M --> N[Envia respostas pelo IMensageiro]
```

**b) Triagem do orçamento / agendamento**
```mermaid
flowchart TD
    S[Menu: Orçamento ou Agendar] --> SV[Lista de serviços]
    SV --> MO[Pergunta modelo]
    MO --> MO2{Reconhecido ou 'não sei'?}
    MO2 -- não, 1ª vez --> MO
    MO2 -- sim ou 2ª falha --> MT[Pergunta motor]
    MT --> MT2{Reconhecido ou 'não sei'?}
    MT2 -- não, 1ª vez --> MT
    MT2 -- sim ou 2ª falha --> AN[Pergunta ano]
    AN --> AN2{Ano curto? ex.: 15}
    AN2 -- sim --> CA["Você quis dizer 2015?"]
    CA --> CF
    AN2 -- não --> CF[Confirmação: modelo, motor, ano]
    CF -- Corrigir até 2x --> MO
    CF -- 3º Corrigir --> EQ[Passa para a equipe]
    CF -- Sim --> FL{Fluxo}
    FL -- Orçamento --> DO[Descreve o problema]
    FL -- Agendar --> DH[Informa dia e período]
    DO --> FIM[Finalizada: Aguardando atendimento]
    DH --> FIM
    EQ --> FIM
```

**c) Ciclo de status do atendimento**
```mermaid
stateDiagram-v2
    [*] --> EmTriagem: primeira mensagem
    EmTriagem --> AguardandoAtendimento: triagem concluída ou passou para a equipe
    AguardandoAtendimento --> EmAtendimento: "Atender este cliente"
    EmAtendimento --> AguardandoAtendimento: cliente mandou mensagem nova
    AguardandoAtendimento --> Concluido: "Concluir" ou #bot
    EmAtendimento --> Concluido: "Concluir" ou #bot
    Concluido --> AguardandoAtendimento: "Desfazer" (até 10 s; volta ao status anterior)
    Concluido --> [*]
```

---

## Etapa 4 — Análise de mercado

### 1. Canvas de solução
| Bloco | Conteúdo |
|---|---|
| **Segmento de clientes** | Oficinas mecânicas pequenas e médias que atendem pelo WhatsApp (começando pela oficina parceira deste projeto) |
| **Problema** | Equipe sobrecarregada com mensagens repetitivas; pedidos sem dados do carro; clientes esquecidos |
| **Alternativas atuais** | Responder tudo manualmente; respostas rápidas do WhatsApp Business; chatbots genéricos ou com IA (mais caros) |
| **Proposta de valor** | Resposta imediata + triagem padronizada do carro + painel simples que mostra quem precisa de ação, sem tirar o atendimento humano |
| **Solução** | Bot de menus fixos no WhatsApp, painel web de atendimentos, histórico por cliente |
| **Canais** | WhatsApp do próprio negócio; painel no navegador do computador da recepção |
| **Métricas-chave** | Tempo até a primeira resposta; atendimentos por dia; % de triagens completas; mensagens gastas no mês |
| **Vantagem** | Feito para oficina (modelo/motor/ano), sem IA (custo previsível), simples para pessoas leigas |
| **Estrutura de custos** | Protótipo: R$ 0 (local, sem IA). Produção: mensagens da Cloud API além das 1.000 grátis/mês, hospedagem e manutenção |
| **Receitas (modelo proposto)** | Implantação gratuita no piloto; manutenção e novas funcionalidades cobradas à parte |

### 2. Matriz 5W2H
| Pergunta | Resposta |
|---|---|
| **What (o quê)** | Bot de WhatsApp com menus e triagem + painel de atendimentos (protótipo) |
| **Why (por quê)** | Reduzir o tempo da equipe no WhatsApp e não deixar clientes sem resposta |
| **Where (onde)** | WhatsApp da oficina; painel no computador da recepção; execução local em Docker |
| **When (quando)** | Protótipo desenvolvido e apresentado em nov/2026; piloto e versão de produção (Cloud API) na sequência |
| **Who (quem)** | Equipe de desenvolvimento (estudantes); usuários: recepção da oficina e clientes |
| **How (como)** | C#/ASP.NET Core, React, SQLite/EF Core, Wuzapi, portas e adaptadores, TDD, CI, épicos e issues no GitHub |
| **How much (quanto)** | Protótipo: sem custo de software (ferramentas gratuitas). Produção: estimativa de ~R$ 70 a 710/mês conforme o volume (hipóteses), custo de IA = R$ 0 |

### 3. Análise de riscos
| Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|
| Banimento do número por usar API não oficial (Wuzapi) | Média | Alto | Só no protótipo, com números autorizados e risco aceito; produção na Cloud API oficial |
| Botões interativos não funcionarem em todos os aparelhos (iPhone) | Alta (confirmado) | Médio | O protótipo usa lista; botões só para números configurados; garantidos na Cloud API |
| Vazamento de dados pessoais (LGPD) | Baixa | Alto | Minimização, sem mídia, logs sem conteúdo, `.env` fora do Git, painel só local |
| Webhook falso ou mensagens repetidas | Média | Alto | HMAC, filtro de eventos, idempotência pelo id da mensagem |
| Laços que gastam mensagens (custo em produção) | Média | Médio | Limite de tentativas, limite de correções, teto por número/hora |
| Cliente entender o bot como "robô que não ajuda" | Média | Médio | Menu curto, "Outro assunto", passagem para a equipe a qualquer dificuldade |
| Concorrência painel × webhook no mesmo atendimento | Baixa | Médio | Índice único de atendimento em aberto; tratamento planejado (issue própria) |
| Perda do banco (volume Docker) | Baixa | Alto | Nunca usar `down -v`; backup a definir antes da produção |
| Texto do aviso de privacidade inadequado | Média | Médio | Revisão por profissional da área antes da produção |
| Dependência de um único desenvolvedor | Média | Médio | Documentação, padrões (`PADROES.md`), testes e onboarding da equipe |

### 4. Protótipo
- **Protótipo de alta fidelidade do painel:** feito no Figma (aba "Atendimentos" e "Histórico", cartões por status,
  tela de detalhe com "Atender este cliente" e "Concluir"); foi a referência visual da implementação.
- **Protótipo funcional:** o próprio sistema rodando no WhatsApp real com a Wuzapi, apresentado à oficina em
  27/11/2026. Resultado: retorno positivo para a detecção automática das respostas da equipe e para o indicador de
  conexão; "Concluir" considerado essencial; melhorias levantadas (responsável pelo atendimento, encerramento
  automático de triagem incompleta, calendário de dias fechados, painel de métricas).
- **Diagramas da conversa** (fluxo, etapas e status) usados para validar o fluxo com a oficina.

---

## Etapa 5 — Modelagem de dados

### Modelo conceitual (MER)
Entidades: **Atendimento** (um tópico de conversa com um cliente), **Mensagem Processada** (registro de cada
mensagem já tratada, para idempotência e contagem de respostas) e **Serviço** (itens da lista de serviços).
O cliente **não** é uma entidade separada no protótipo: é identificado pelo telefone do atendimento (minimização de dados).
O estado da conversa e as mídias recebidas são **atributos compostos** do Atendimento.

```mermaid
flowchart LR
    AT[Atendimento]
    MP[Mensagem Processada]
    SV[Serviço]
    R1{gera}
    R2{é escolhido em}
    AT ---|1| R1 ---|N| MP
    SV ---|0..1| R2 ---|N| AT
    AT --- a1([Id]) & a2([Telefone]) & a3([Status]) & a4([Etiqueta]) & a5([EstadoDaConversa: etapa, serviço, modelo, motor, ano, descrição...]) & a6([MídiasRecebidas]) & a7([Datas])
    MP --- m1([Id da mensagem]) & m2([ProcessadaEm]) & m3([RespostasEnviadas])
    SV --- s1([Id]) & s2([Nome]) & s3([Ordem])
```
A relação Serviço–Atendimento é **lógica**: o atendimento guarda o **nome** do serviço escolhido
(texto), não uma chave estrangeira, para que remover um serviço da lista não altere atendimentos antigos e para
aceitar "Outro serviço" digitado pelo cliente.

### Modelo lógico (DER)
```mermaid
erDiagram
    Atendimentos ||--o{ MensagensProcessadas : "gera (AtendimentoId)"
    Atendimentos {
        TEXT Id PK "GUID"
        TEXT Telefone "como chegou"
        TEXT TelefoneDeBusca "sem nono dígito; único entre os em aberto"
        TEXT NomeDoPerfil "nome do perfil do WhatsApp"
        TEXT Status "EmTriagem | AguardandoAtendimento | EmAtendimento | Concluido"
        TEXT Etiqueta "Orcamento | Agendamento | Informacao | Outro"
        TEXT Etapa "etapa da conversa"
        TEXT Fluxo
        TEXT Servico
        INTEGER ServicoDaLista
        INTEGER ServicoNaoReconhecido
        TEXT Modelo
        INTEGER ModeloNaoInformado
        INTEGER ModeloNaoReconhecido
        TEXT Motor
        INTEGER MotorNaoInformado
        INTEGER MotorNaoReconhecido
        TEXT Ano
        INTEGER AnoNaoInformado
        INTEGER AnoNaoReconhecido
        TEXT AnoSugerido
        TEXT TextoDoAnoAConfirmar
        TEXT Descricao
        TEXT EncaminhadoPor
        INTEGER TentativasSemSucesso
        INTEGER CorrecoesDaTriagem
        INTEGER JaRespondeuMidiaNestaPergunta
        INTEGER FotosRecebidas
        INTEGER AudiosRecebidos
        INTEGER VideosRecebidos
        INTEGER FigurinhasRecebidas
        INTEGER DocumentosRecebidos
        TEXT CriadoEm
        TEXT AtualizadoEm
        TEXT EtapaMudouEm
        TEXT ClienteRespondeuEm
        TEXT EquipeRespondeuEm
    }
    MensagensProcessadas {
        TEXT Id PK "id da mensagem no WhatsApp"
        TEXT AtendimentoId "referência lógica ao atendimento"
        TEXT ProcessadaEm
        INTEGER RespostasEnviadas
    }
    Servicos {
        INTEGER Id PK
        TEXT Nome
        INTEGER Ordem
    }
```
No SQLite gerado pelo EF Core, `AtendimentoId` **não** tem restrição de chave estrangeira (é referência lógica);
o objeto de valor `EstadoDaConversa` e `MidiasRecebidas` foram "achatados" em colunas da tabela `Atendimentos`
(tipos complexos do EF Core). Datas são gravadas como texto ISO 8601.

### Modelo físico (script SQL — SQLite)
Script equivalente ao que as migrações do EF Core 10 geram para o protótipo.
```sql
PRAGMA foreign_keys = ON;

CREATE TABLE Atendimentos (
    Id                            TEXT    NOT NULL PRIMARY KEY,           -- GUID
    Telefone                      TEXT    NOT NULL,
    TelefoneDeBusca               TEXT    NOT NULL,
    NomeDoPerfil                  TEXT    NULL,
    Status                        TEXT    NOT NULL
        CHECK (Status IN ('EmTriagem','AguardandoAtendimento','EmAtendimento','Concluido')),
    Etiqueta                      TEXT    NULL,
    -- EstadoDaConversa (tipo complexo)
    Etapa                         TEXT    NOT NULL,
    Fluxo                         TEXT    NULL,
    Servico                       TEXT    NULL,
    ServicoDaLista                INTEGER NOT NULL DEFAULT 0,
    ServicoNaoReconhecido         INTEGER NOT NULL DEFAULT 0,
    Modelo                        TEXT    NULL,
    ModeloNaoInformado            INTEGER NOT NULL DEFAULT 0,
    ModeloNaoReconhecido          INTEGER NOT NULL DEFAULT 0,
    Motor                         TEXT    NULL,
    MotorNaoInformado             INTEGER NOT NULL DEFAULT 0,
    MotorNaoReconhecido           INTEGER NOT NULL DEFAULT 0,
    Ano                           TEXT    NULL,
    AnoNaoInformado               INTEGER NOT NULL DEFAULT 0,
    AnoNaoReconhecido             INTEGER NOT NULL DEFAULT 0,
    AnoSugerido                   TEXT    NULL,
    TextoDoAnoAConfirmar          TEXT    NULL,
    Descricao                     TEXT    NULL,
    EncaminhadoPor                TEXT    NULL,
    TentativasSemSucesso          INTEGER NOT NULL DEFAULT 0,
    CorrecoesDaTriagem            INTEGER NOT NULL DEFAULT 0,
    JaRespondeuMidiaNestaPergunta INTEGER NOT NULL DEFAULT 0,
    -- MidiasRecebidas (tipo complexo)
    FotosRecebidas                INTEGER NOT NULL DEFAULT 0,
    AudiosRecebidos               INTEGER NOT NULL DEFAULT 0,
    VideosRecebidos               INTEGER NOT NULL DEFAULT 0,
    FigurinhasRecebidas           INTEGER NOT NULL DEFAULT 0,
    DocumentosRecebidos           INTEGER NOT NULL DEFAULT 0,
    -- Datas (ISO 8601)
    CriadoEm                      TEXT    NOT NULL,
    AtualizadoEm                  TEXT    NOT NULL,
    EtapaMudouEm                  TEXT    NOT NULL,
    ClienteRespondeuEm            TEXT    NULL,
    EquipeRespondeuEm             TEXT    NULL
);

-- No máximo um atendimento em aberto por telefone (sem o nono dígito)
CREATE UNIQUE INDEX IX_Atendimentos_TelefoneDeBusca_EmAberto
    ON Atendimentos (TelefoneDeBusca)
    WHERE Status <> 'Concluido';

CREATE TABLE MensagensProcessadas (
    Id                TEXT    NOT NULL PRIMARY KEY,   -- id da mensagem do WhatsApp (idempotência)
    AtendimentoId     TEXT    NULL,                   -- referência lógica a Atendimentos.Id
    ProcessadaEm      TEXT    NOT NULL,
    RespostasEnviadas INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IX_MensagensProcessadas_ProcessadaEm
    ON MensagensProcessadas (ProcessadaEm);
CREATE INDEX IX_MensagensProcessadas_AtendimentoId_ProcessadaEm
    ON MensagensProcessadas (AtendimentoId, ProcessadaEm);

CREATE TABLE Servicos (
    Id    INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    Nome  TEXT    NOT NULL,
    Ordem INTEGER NOT NULL
);

-- Dados iniciais ("Outro serviço" é fixo no código, sempre por último)
INSERT INTO Servicos (Id, Nome, Ordem) VALUES
    (1, 'Troca de óleo do motor', 1),
    (2, 'Câmbio', 2),
    (3, 'Suspensão', 3),
    (4, 'Revisão', 4);
```

---

## Etapa 6 — Validação e entrega

### 1. Plano de testes
**Estratégia:** TDD obrigatório (vermelho → verde → refatorar), com profundidade proporcional ao risco de cada
tarefa (baixo, médio, alto). Situação no protótipo: ~430 testes xUnit no back-end e ~140 testes Vitest no painel,
executados no CI (GitHub Actions) a cada PR, com avisos de compilação tratados como erro.

| Nível | Ferramenta | O que cobre | Exemplos |
|---|---|---|---|
| Unitário (domínio) | xUnit | Máquina de estados, reconhecedores, regras de status | "15" vira sugestão 2015; 2ª falha guarda o texto; 3º Corrigir passa para a equipe; mensagem nova em Em atendimento volta para Aguardando |
| Integração (bot) | xUnit + WebApplicationFactory + SQLite | Webhook, filtro, persistência, API do painel | Assinatura inválida → 401; número não autorizado ignorado; mensagem repetida não responde 2x; teto de respostas |
| Componentes (painel) | Vitest + Testing Library | Telas, botões, estados de carregamento e erro | Cartão mostra status; "Desfazer" some em 10 s; erro de conexão aparece |
| Testes de viabilidade | Manual, WhatsApp real | Recursos da Wuzapi | TV-06 (menus interativos, bloqueante): lista aprovada em Android e Web; botões falham no iPhone |
| Aceitação / ponta a ponta | Manual, roteiro escrito | Fluxos completos no WhatsApp + painel | Roteiro da demonstração e roteiro de teste com pessoa leiga |
| Revisão de código | Skill de code-review + revisão humana | Padrões do repositório e aderência à issue | Toda issue com código |

**Critérios de aceite do protótipo:** todos os testes verdes no CI; fluxos UC01–UC11 executados no WhatsApp real com
números fictícios/autorizados; pessoa leiga consegue atender e concluir um atendimento sem ajuda.

### 2. Planejamento de manutenção e escalabilidade
**Manutenção**
- **Código:** padrões em `docs/PADROES.md`; uma issue por tarefa, um commit por mudança, PR revisado e CI obrigatório.
- **Versionamento:** `main` estável, branch `versao/vX` por versão e tag por entrega.
- **Configuração sem recompilar:** limites (tentativas, correções, teto, atraso máximo) e números autorizados no
  `.env`; lista de serviços em tabela do banco.
- **Operação:** `docker compose stop` ao fim do dia (nunca apagar volumes); migrações do banco aplicadas na partida;
  script de limpeza dos dados de teste.
- **Corretiva e evolutiva:** melhorias da reunião viram issues (responsável pelo atendimento, encerramento
  automático, calendário de feriados, métricas de mensagens gastas, editar nome do cliente).
- **LGPD:** revisar logs de depuração e limitar o tamanho dos logs; definir backup; revisar o aviso de privacidade
  com profissional da área antes da produção.

**Escalabilidade (caminho planejado)**
| Hoje (protótipo) | Próximo passo (produção) |
|---|---|
| Wuzapi (não oficial) | Cloud API oficial da Meta, trocando só o adaptador `IMensageiro` |
| Docker no computador local | Hospedagem em nuvem (a decidir para a produção) |
| SQLite | Manter SQLite ou migrar para PostgreSQL (avaliação para a produção, junto da hospedagem); EF Core facilita a troca |
| Um número, uma oficina | Configuração por oficina para atender outros clientes (potencial comercial) |
| Processamento sequencial por mensagem | Controle de concorrência por cliente (um processamento por número por vez) |
| Sem métricas | Painel de métricas (mensagens gastas no mês, atendimentos por dia) |

Custos estimados em produção (hipóteses, sem IA): de ~R$ 70 a ~R$ 710 por mês conforme o volume de conversas.
