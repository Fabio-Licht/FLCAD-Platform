# FLCAD PLATFORM

> **Engineering Intelligence Platform**

Versão: 1.1 (24/12/2026)  
Status: Oficial  
Documento: 00_Vision.md

---

# Visão

A FLCAD é uma plataforma de engenharia inteligente dedicada à captura, reconstrução, análise e preparação de modelos digitais para manufatura, inspeção e engenharia reversa.

Nosso objetivo não é apenas desenvolver softwares.

Nosso objetivo é transformar a forma como profissionais capturam conhecimento do mundo físico e o convertem em engenharia digital.

---

# Missão

Reduzir drasticamente o tempo necessário para transformar um objeto físico em um modelo digital confiável.

---

# Nossa Filosofia

O profissional não compra software.

O profissional compra:

- produtividade;
- segurança;
- confiança;
- velocidade.

Toda decisão dentro da plataforma deverá contribuir para pelo menos um desses objetivos.

---

# Nossa Visão de Futuro

Construir o ecossistema de Engenharia Reversa mais inteligente do mercado.

Uma plataforma integrada capaz de acompanhar todo o ciclo de vida da informação:

Objeto físico

↓

Captura Inteligente

↓

Reconstrução

↓

CAD

↓

CAM

↓

Fabricação

↓

Inspeção

↓

Histórico

---

# Produtos e domínios da Plataforma

Os nomes e limites canônicos estão definidos em
[`PRODUCT_ARCHITECTURE.md`](PRODUCT_ARCHITECTURE.md).

## FLCAD Capture

Aplicativo móvel responsável pela aquisição inteligente de dados.

Principais recursos:

- Projetos
- Sessões
- Captura
- Organização
- IA de Captura
- Smart Measurements
- Exportação do contrato `.flscan` (nome histórico FLSCAN)

---

## FLCAD Scan

Responsável por transformar evidências em reconstruções auditáveis, incluindo
nuvens, malhas, escala e diagnóstico. É um domínio/produto planejado e ainda não
deve ser apresentado como aplicativo separado já entregue.

---

## FLCAD Reverse AI

Responsável pela engenharia reversa profissional.

Principais recursos:

- Processamento de malhas
- Reconhecimento geométrico
- Construção CAD
- Superfícies
- Preparação CAM
- Inteligência Artificial

---

## FLCAD AI

Capacidade/engine compartilhada de orientação, análise e automação
supervisionada. Não é produto substituto do FLCAD Reverse AI. A IA auxilia; o
profissional valida e decide.

---

## FLCAD Cloud

Serviço e infraestrutura planejados, ainda não entregues.

Escopo planejado:

- sincronização;
- colaboração;
- equipes;
- armazenamento;
- histórico;
- integração entre dispositivos.

---

# Princípios da Plataforma

## 1. O usuário nunca fica perdido.

A plataforma sempre orienta o próximo passo.

---

## 2. Cada clique deve gerar valor.

Não existem funcionalidades apenas para preencher interface.

Cada recurso deve economizar tempo.

---

## 3. IA é um agente de engenharia supervisionado.

A IA poderá planejar e executar operações geométricas permitidas sob controle do profissional; o modo manual continua disponível. Resultados são hipóteses até validação determinística e aprovação humana. A interface poderá mudar sem substituir o núcleo. Ver [ADR-085](adr/ADR-085-agent-ready-reverse-ai.md).

---

## 4. Conhecimento vale mais que dados.

Fotos possuem valor.

Conhecimento gerado a partir delas possui muito mais.

---

## 5. Capture registra evidências.

Scan reconstrói. Reverse transforma em CAD.

Cada produto deve ser excelente naquilo que faz.

---

## 6. Produtividade acima de funcionalidades.

A pergunta não será:

"Quantas funções existem?"

A pergunta será:

"Quanto tempo o usuário economizou?"

---

## 7. Nada deve ser perdido.

Toda informação capturada deve poder ser:

- salva;
- sincronizada;
- compartilhada;
- recuperada.

---

## 8. A plataforma aprende continuamente.

A cada evolução:

- melhora a captura;
- melhora a reconstrução;
- melhora a produtividade.

---

# Objetivo Comercial

A plataforma será organizada em três níveis.

## Basic

Aquisição de dados.

---

## Pro

Reconstrução inteligente.

---

## Enterprise

Integração corporativa.

---

# Nossa Cultura

A FLCAD será desenvolvida seguindo princípios de engenharia de software moderna.

Toda funcionalidade deverá possuir:

- documentação;
- arquitetura definida;
- critérios de aceite;
- histórico de alterações.

---

# Definição de Sucesso

Consideramos uma funcionalidade concluída quando:

- funciona;
- é simples de utilizar;
- reduz tempo de trabalho;
- melhora a experiência do usuário;
- está documentada.

---

## Visão estratégica revisada — 24/12/2026

O FLCAD será uma plataforma de engenharia preparada para agentes, não somente um CAD tradicional com chatbot. Clientes procuram resultados confiáveis e redução de tempo de reconstrução. Agentes externos e internos poderão utilizar contratos controlados do mesmo núcleo; Precision Oracle e OCCT permanecem independentes de fornecedores de IA. A visão de automação não equivale a capacidade atual provada.

---

# Nosso Compromisso

Construiremos uma plataforma capaz de evoluir durante muitos anos sem perder consistência arquitetural.

Cada Sprint deverá aproximar a plataforma deste objetivo.

---

# FLCAD Productivity First

A principal métrica da plataforma será sempre a produtividade entregue ao usuário.

Toda decisão técnica deverá responder à pergunta:

> **"Isso torna o trabalho do usuário mais rápido, mais seguro ou mais simples?"**

Se a resposta for **sim**, estamos no caminho correto.

---

**Fim do documento**
