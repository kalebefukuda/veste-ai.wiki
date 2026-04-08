# RFC — VesteAí
**Request for Comments — Projeto de Portfólio**
Católica SC — Engenharia de Software — 8º Semestre

---

# Identificação

- **Título do Projeto:**  
  VesteAí

- **Linha de Projeto (Direction):**  
  Web

- **Autor:**  
  Kalebe Fukuda de Oliveira

- **Data da Proposta:**  
  08/04/2026

- **Versão:**  
  1.0

---

## Abstract

O VesteAí é uma plataforma web de inspiração de moda que conecta a descoberta de looks à compra das peças em um único lugar. A solução resolve uma dor real e frequente: consumidores encontram looks interessantes na internet mas não sabem onde adquirir cada peça individualmente, o que resulta em abandono da intenção de compra. A plataforma atende dois perfis de usuário — consumidores, que navegam por looks completos e acessam todos os links de compra de uma só vez, e criadores de conteúdo de moda, que montam e publicam looks usando links de afiliado e monetizam seu gosto por moda. O produto integra um feed curado, um editor de looks assistido por IA (Google Gemini), um sistema de links de afiliado, um modelo de monetização freemium com pagamento via Stripe e um painel de métricas para criadores. A arquitetura é baseada em Next.js no front-end, Python (FastAPI) no back-end e PostgreSQL como banco de dados principal, com deploy em nuvem pública e pipeline CI/CD configurado.

---

## 1. Problema

## 1.1 Contexto e Problema

A moda é um dos maiores mercados de consumo online do Brasil. Plataformas
como Instagram, Pinterest e TikTok são amplamente utilizadas para inspiração
de moda, gerando alto engajamento com looks e combinações de peças. No
entanto, existe uma lacuna estrutural entre o momento de inspiração e o
momento de compra — e uma oportunidade de monetização ignorada para quem
cria conteúdo de moda de forma amadora.

**Quem sofre com esse problema**

Dois perfis distintos enfrentam barreiras hoje:

- **Consumidores** que encontram looks interessantes nas redes sociais mas
  não conseguem comprar as peças com facilidade — seja o look completo ou
  cada item individualmente.
- **Pessoas com interesse em moda** que gostariam de montar e divulgar looks
  usando peças de diferentes lojas e ganhar uma renda extra através de links
  de afiliado, mas não têm uma plataforma própria para isso.

**Em que contexto ocorre**

Ao encontrar um look interessante em qualquer rede social, o fluxo típico
do consumidor é:

1. Ver o look e se interessar
2. Tentar identificar cada peça manualmente (marca, modelo, loja)
3. Buscar cada peça em sites diferentes
4. Frequentemente não encontrar exatamente o que viu
5. Desistir da compra

Do lado de quem quer criar conteúdo de moda, o problema é diferente:
não existe uma plataforma dedicada para montar looks com peças de múltiplas
lojas, associar links de afiliado a cada peça e publicar tudo em um único
lugar para gerar renda com as vendas que esse conteúdo influencia.

**Como é resolvido atualmente**

Não existe uma solução centralizada para nenhum dos dois lados. O consumidor
depende de buscas manuais em múltiplos e-commerces. Quem quer monetizar
curadoria de moda recorre a ferramentas genéricas como o Linktree ou
depende de comentários e stories nas redes sociais — sem controle sobre
métricas, sem organização por look e sem uma experiência dedicada para
o consumidor final.

**Limitações das soluções atuais**

As redes sociais entregam inspiração mas não oferecem links de compra
organizados por look. Os e-commerces oferecem compra mas não curadoria.
Ferramentas de link em bio são genéricas e não foram feitas para composição
de looks com múltiplas peças. O resultado é uma fricção alta na jornada
do consumidor e uma oportunidade de renda desperdiçada para quem tem
gosto por moda mas não tem onde canalizar isso.

### 1.2 A Dor

Quando um usuário encontra um look interessante em qualquer rede social, o fluxo típico é:

1. Ver o look e se interessar
2. Tentar identificar cada peça manualmente (marca, modelo, loja)
3. Buscar cada peça em sites diferentes
4. Frequentemente não encontrar exatamente o que viu
5. Desistir da compra

Esse processo é longo, fragmentado e frustrante. A fricção entre a inspiração e a conversão em compra é o problema central que o VesteAí se propõe a resolver.

### 1.3 Oportunidade

Existe espaço para uma plataforma que centralize inspiração e compra no mesmo ambiente, eliminando a necessidade de o consumidor "caçar" cada peça separadamente. Ao mesmo tempo, há uma camada de criadores de conteúdo que poderiam monetizar diretamente sua curadoria de moda através de comissões sobre vendas geradas pelos seus looks publicados.

---

## 2. Solução Proposta

### 2.1 Visão Geral

O VesteAí é uma plataforma web onde:

- **Criadores** montam looks visuais com peças de múltiplas lojas, associam links de afiliado a cada peça e publicam no feed da plataforma.
- **Consumidores** navegam pelo feed de looks, exploram composições completas e acessam todos os links de compra de um look com um único clique.

A plataforma funciona como um marketplace de inspiração, onde o valor entregue ao consumidor é a curadoria + centralização, e o valor entregue ao criador é a monetização do seu gosto por moda.

### 2.2 Funcionalidades Principais

#### Feed de Looks
Feed navegável com looks organizados por estilo, ocasião e tendência. O consumidor pode filtrar por categoria e salvar looks favoritos. Cada card de look exibe as peças que o compõem e um botão de acesso rápido a todos os links de compra.

#### Editor de Looks com IA
Ferramenta de composição visual onde o criador seleciona peças de múltiplas lojas, informa as URLs de cada produto e usa o Google Gemini para gerar uma imagem composta do look completo a partir das peças selecionadas. Esse é o diferencial técnico central da plataforma.

#### Sistema de Afiliados
Cada peça de um look publicado carrega seu link de afiliado cadastrado pelo criador. Quando um consumidor clica, é direcionado diretamente à loja parceira. A responsabilidade pela validade e pela comissão de cada link é inteiramente do criador — a plataforma atua como ponte entre quem busca inspiração e quem publica looks. O sistema suporta links das principais plataformas: Shopee, Amazon, Mercado Livre, Shein, Renner e C&A.

#### Modelo Freemium e Pagamento
A plataforma adota um modelo freemium para criadores: o plano gratuito permite publicar looks e usar a geração de imagem com IA até um limite definido; o plano pago remove essas restrições. Os limites exatos (número de looks e de gerações por período) serão calibrados com base em testes de uso e no custo da API do Gemini. Pagamentos são processados via **Stripe**, que gerencia assinaturas, cobranças recorrentes e controle de acesso por plano.

#### Perfil de Criador
Painel com looks publicados, métricas de engajamento (visualizações, cliques) e status do plano atual.

#### Experiência de Compra Centralizada
Ao abrir um look, o consumidor vê todas as peças listadas com seus links diretos — sem precisar sair da plataforma para buscar cada item separadamente.

---

## 3. Público-Alvo

### 3.1 Consumidores

Pessoas entre 18 e 35 anos com interesse em moda, que buscam inspiração online e têm dificuldade em encontrar onde comprar os looks que veem. Usam redes sociais com frequência e fazem compras online habitualmente.

**Dor principal:** Não conseguem comprar os looks que encontram por falta de referência centralizada das peças.

### 3.2 Criadores

Pessoas com senso estético desenvolvido e interesse em moda, que já curariam looks por prazer mas hoje não têm uma plataforma própria para monetizar essa curadoria. Podem ou não ter audiência prévia em outras redes.

**Motivação principal:** Transformar o gosto por montar looks em fonte de renda através de comissões de afiliado.

---

## 4. Escopo

### 4.1 Dentro do Escopo (MVP)

- Cadastro e autenticação de usuários (consumidor e criador)
- Feed de looks com filtros básicos (estilo, categoria)
- Editor de looks: upload de peças, composição e publicação
- Integração com Google Gemini para geração de imagem do look
- Cadastro de links de afiliado por peça
- Visualização de look com todos os links centralizados
- Modelo freemium com controle de limites por plano
- Integração com Stripe para assinatura e upgrade de plano
- Perfil de criador com looks publicados e métricas básicas
- Favoritar looks (consumidor)

### 4.2 Fora do Escopo (versões futuras)

- Aplicativo mobile nativo
- Funcionalidades sociais avançadas (seguir criadores, comentários)
- Integração automática com APIs das lojas para atualização de preço/estoque em tempo real
- Sistema de repasse de comissão próprio (gerenciado pelas plataformas de afiliado externas)

---

## 5. Arquitetura Técnica

### 5.1 Visão Geral da Arquitetura

A aplicação segue uma arquitetura cliente-servidor desacoplada em camadas, com separação clara entre front-end, back-end e banco de dados. O sistema é projetado para ser stateless no back-end, facilitando escalabilidade horizontal.

```
[Usuário]
    |
    v
[Next.js — Front-end]  <-->  [FastAPI — Back-end]  <-->  [PostgreSQL]
                                      |
                              [Google Gemini API]
                                      |
                                 [Stripe API]
```

### 5.2 Stack Tecnológica

| Camada | Tecnologia | Justificativa |
|---|---|---|
| Front-end | Next.js (React) | SSR para SEO de looks, roteamento nativo, ecossistema maduro |
| Back-end | Python com FastAPI | Performance assíncrona, tipagem com Pydantic, facilidade de integração com APIs de IA |
| Banco de Dados | PostgreSQL | Robustez, suporte a JSON nativo, confiabilidade em produção |
| IA | Google Gemini API | Geração de imagem composta do look a partir das peças selecionadas |
| Pagamento | Stripe | Gestão de assinaturas, planos e cobranças recorrentes; SDKs oficiais para Python e Next.js |
| Autenticação | JWT com refresh token | Stateless, compatível com a arquitetura desacoplada |
| Armazenamento de imagens | AWS S3 ou equivalente | Persistência de imagens de looks e peças |
| Deploy | Docker + Cloud (AWS/GCP/Azure) | Containerização para consistência entre ambientes |
| CI/CD | GitHub Actions | Automação de testes e deploy a cada push na branch principal |
| Monitoramento | Grafana + logs estruturados | Observabilidade de performance e erros em produção |
| Qualidade de código | SonarCloud | Análise estática contínua integrada ao pipeline |

### 5.3 Modelo de Dados (Conceitual)

**Entidades principais:**

- `User` — dados do usuário, tipo (consumer/creator), credenciais, plano atual
- `Subscription` — plano ativo, status, datas de cobrança (gerenciado via Stripe)
- `Look` — composição publicada, criador, imagem gerada, estilo, data
- `LookItem` — peça de um look: nome, imagem, link afiliado, loja de origem
- `Favorite` — relação usuário × look salvo
- `Metric` — cliques por look e por item

### 5.4 Princípios de Arquitetura

O projeto seguirá os pilares de **software maduro** definidos no Portfolio Playbook:

- **Robustez:** Tratamento de erros em todas as chamadas às APIs externas (Gemini, Stripe). Fallbacks para falhas parciais.
- **Escalabilidade:** Back-end stateless. Banco de dados com índices otimizados para consultas de feed.
- **Disponibilidade:** Deploy em cloud com uptime garantido pelo provedor. Ambientes de produção e staging separados.
- **Desempenho:** SSR no Next.js para carregamento inicial rápido. Consultas otimizadas no PostgreSQL.
- **Extensibilidade:** Arquitetura desacoplada que permite adicionar novos módulos (mobile, social) sem reescrita do core.

---

## 6. Requisitos Funcionais

| ID | Requisito | Prioridade |
|---|---|---|
| RF01 | O sistema deve permitir cadastro e login de usuários com dois perfis: consumidor e criador | Alta |
| RF02 | O consumidor deve conseguir navegar por um feed de looks com filtros por estilo | Alta |
| RF03 | O consumidor deve conseguir salvar looks como favoritos | Média |
| RF04 | Ao abrir um look, o consumidor deve ver todas as peças com seus links de compra centralizados | Alta |
| RF05 | O criador deve conseguir criar um look adicionando peças com nome, imagem e link de afiliado | Alta |
| RF06 | O criador deve conseguir acionar a geração de imagem do look via Google Gemini | Alta |
| RF07 | O criador deve conseguir publicar o look no feed da plataforma | Alta |
| RF08 | O sistema deve aplicar os limites do plano gratuito (looks publicados e gerações de imagem) | Alta |
| RF09 | O criador deve conseguir fazer upgrade para o plano pago via Stripe | Alta |
| RF10 | O sistema deve desbloquear limites automaticamente após confirmação de pagamento pelo Stripe | Alta |
| RF11 | O criador deve visualizar métricas básicas dos seus looks (visualizações, cliques) | Média |
| RF12 | O sistema deve registrar cliques em links de afiliado para rastreamento | Alta |
| RF13 | O sistema deve suportar links de afiliado das plataformas: Shopee, Amazon, Mercado Livre, Shein, Renner e C&A | Alta |

---

## 7. Requisitos Não Funcionais

| ID | Requisito | Critério de Aceitação |
|---|---|---|
| RNF01 | Performance | Tempo de carregamento do feed inferior a 2 segundos em conexão 4G |
| RNF02 | Disponibilidade | Uptime mínimo de 99% em ambiente de produção na nuvem |
| RNF03 | Segurança | Autenticação via JWT com expiração e refresh token. Senhas com hashing bcrypt. Webhooks do Stripe validados por assinatura |
| RNF04 | Escalabilidade | Arquitetura stateless no back-end que permita escalamento horizontal |
| RNF05 | Manutenibilidade | Cobertura mínima de 70% de testes unitários no back-end (TDD) |
| RNF06 | Portabilidade | Aplicação containerizada com Docker, executável em qualquer provedor de nuvem |
| RNF07 | Observabilidade | Logs estruturados e monitoramento de latência e erros via Grafana |
| RNF08 | Qualidade de código | Score mínimo A no SonarCloud para o repositório principal |

---

## 8. Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| API do Google Gemini com latência alta ou indisponibilidade | Média | Alto | Implementar geração assíncrona e exibir feedback visual ao usuário enquanto processa |
| Custo da API do Gemini crescer além do esperado | Média | Alto | Limites do plano gratuito calibrados para cobrir o custo por usuário; monitorar consumo desde o início |
| Links de afiliado quebrados prejudicando a experiência do consumidor | Média | Médio | Responsabilidade é do criador; a plataforma pode sinalizar visualmente links potencialmente inativos sem validá-los ativamente |
| Dificuldade de adesão de criadores no lançamento | Alta | Alto | Iniciar com conteúdo seed criado pelo próprio desenvolvedor para popular o feed antes do lançamento público |
| Escopo muito amplo para o prazo do semestre | Alta | Alto | MVP enxuto com funcionalidades core; Stripe e Gemini integrados em ciclos separados e bem delimitados |

---

## 9. Estratégia de Desenvolvimento

### 9.1 Metodologia

O projeto utilizará **Kanban** como processo de gestão, com tarefas gerenciadas no GitHub Projects. O desenvolvimento será incremental, com entregas funcionais a cada ciclo de duas semanas.

### 9.2 Práticas de Engenharia

- **TDD:** Testes unitários escritos antes da implementação para todas as regras de negócio do back-end
- **SOLID e Clean Architecture:** Separação clara de responsabilidades entre camadas (controller, service, repository)
- **Code Review:** Pull Requests obrigatórios revisados pelos colegas do squad de validação
- **CI/CD:** GitHub Actions configurado para rodar testes automaticamente e fazer deploy em produção após aprovação
- **Documentação:** Wiki do repositório GitHub como fonte única de verdade sobre arquitetura e decisões técnicas

### 9.3 Ambientes

| Ambiente | Propósito |
|---|---|
| Local (Docker Compose) | Desenvolvimento diário |
| Staging (cloud) | Testes de integração e validação com parceiro |
| Produção (cloud) | Versão pública e estável para o Demo Day |

---

## 10. Extensão Universitária

O VesteAí se enquadra na modalidade de **projeto voltado à comunidade**. O público-alvo (consumidores de moda online e criadores de conteúdo) representa uma necessidade real e recorrente, validada por observação do comportamento de usuários em redes sociais e relatos de frustração com a fragmentação entre inspiração e compra.

**Validação prevista:** Entrevistas com potenciais usuários consumidores e criadores durante o desenvolvimento, coleta de feedback sobre o MVP e ajuste de funcionalidades com base nas respostas obtidas. Os resultados dessas validações serão formalizados como relatório de extensão.

O projeto será disponibilizado com **licença de software livre** (MIT) e repositório público no GitHub.

---

## 11. Critérios de Sucesso

- MVP funcional com feed, editor, links de afiliado e modelo freemium publicado em produção até a metade do semestre
- Pelo menos 5 looks publicados no feed para validação com usuários reais
- Integração com Stripe funcionando (upgrade de plano end-to-end)
- Cobertura de testes ≥ 70% no back-end
- Pipeline CI/CD funcionando com deploy automático
- Aplicação acessível publicamente via URL estável (sem localhost)
- Documentação de arquitetura completa na Wiki do repositório

---

## 12. Referências

- Portfolio Playbook — Católica SC: https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook
- Google Gemini API Documentation: https://ai.google.dev/docs
- Next.js Documentation: https://nextjs.org/docs
- FastAPI Documentation: https://fastapi.tiangolo.com
- Stripe Documentation: https://stripe.com/docs
- Princípios SOLID: https://bit.ly/3tbawbD
- Clean Code: https://bit.ly/3E7AaDx
- Modelo C4 de Arquitetura: https://c4model.com

---

*Este documento está sujeito a revisão com base no feedback dos professores avaliadores e nas validações com o público-alvo durante o semestre.*
