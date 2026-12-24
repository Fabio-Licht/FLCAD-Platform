# FLCAD PLATFORM

# Roadmap

Versão: 1.1 (24/12/2026)

Status: Oficial

Documento: 02_Roadmap.md

---

# Objetivo

Este documento apresenta o planejamento estratégico de evolução da plataforma FLCAD.

Seu propósito é orientar o desenvolvimento técnico e funcional da plataforma durante as próximas versões.

---

# Filosofia

O desenvolvimento da plataforma seguirá ciclos incrementais.

Cada versão deverá entregar valor real ao usuário.

Não serão desenvolvidas funcionalidades apenas por quantidade.

Cada Sprint deverá melhorar pelo menos um destes pontos:

- produtividade;
- qualidade;
- precisão;
- experiência do usuário.

---

## Revisão estratégica de 24/12/2026 — agentes de IA (Reverse AI)

Esta revisão orienta o desenvolvimento de Reverse AI de 2026 a 2028; os marcos Genesis abaixo são históricos/planejados para outros domínios, não uma promessa de entrega conjunta. Consulte [ADR-085](adr/ADR-085-agent-ready-reverse-ai.md). O objetivo comercial é vender produtividade, geometria editável e confiança metrológica, não simplesmente acesso a comandos. Manter o nome FLCAD Reverse AI.

### Prioridades revisadas

| Ordem | Frente | Resultado esperado |
|---|---|---|
| P0 | Baseline, Kernel Reliability e Precision Oracle | preservar OCCT 8.0.1, recuperar e congelar checkpoints; comparação CAD⇄STL independente, BREP válido, Save/Open, Undo/Redo, STEP |
| P1 | CAD Agent G001 / execução compartilhada | catálogo tipado, queries, plano, Preview/Cancel, sandbox, replay e logs; Apply somente depois de gate |
| P1 | Reconhecimento e reconstrução | delimitar planos/cilindros/esferas/toros/raios; seções, fitting robusto, candidatos, automação progressiva e verificação |
| P1 | Sketch e operações CAD essenciais | manter Sketch Professional, Extrude/Revolve, booleanos e referências; priorizar operações reutilizáveis por humano e agente; evoluir Loft/Sweep/fillets/NURBS quando necessário |
| P2 | Adaptive Workspace | manter usabilidade, foco, painel agente, seleção sincronizada, múltiplos monitores e layouts persistentes; priorizar revisão/erro/legibilidade sobre cosmética |
| P2 | FLCAD 2D | homologar 3D→2D isoladamente; pesquisa Drawing-to-CAD em etapa posterior, reaproveitar operações e validadores; fotos não equivalem a desenho cotado |
| P3 | Pesquisa e expansão | Scan/Mobile, Scan-to-BIM, CAM/Cloud e superfícies avançadas conforme evidência; não desviar o foco do Alpha |

Distribuição de esforço proposta para as primeiras 4 semanas de 2027 (reavaliar semanalmente, preservando 70/20/10 já definido): 25% Precision Oracle/kernel, 20% CAD Agent/contratos, 20% reconhecimento/Sketch e reconstrução, 5% Adaptive Workspace/integração de revisão, 20% serviços/comercial, 10% arquitetura futura/laboratório. Não é medida de horas realizadas nem compromisso rígido.

### Sequência de marcos (metas, não entregas confirmadas)

| Período | Entrega alvo | Gate |
|---|---|---|
| 24–31/12/2026 | Inventário de branches/worktrees, hashes, evidências, checkpoints; mapa de operações atuais; definir protocolo do benchmark e próximos tickets | nenhuma substituição de kernel, nenhuma alteração produtiva sem autorização; separar PASS experimental, NO-GO e não avaliado |
| Jan/2027 | Regressões; matriz de comandos manual/agente; consultas de documento, regiões, seções e medidas; ampliar G001 em modo leitura/Preview | testes unitários/integração, Cancel sem alteração, hash e replay preservados |
| Fev/2027 | PoC isolada: instruções cotadas→CAD; CAD editável e exportação STEP; ciclo de avaliação e correção em sandbox; comparar provedores com mesma entrada | verificação de parâmetros/BREP, replay, STEP reimportado, sem escrita externa; custo e tempo registrados |
| Mar/2027 | PoC Scan-to-CAD de peças analíticas, inicialmente regiões/planos/cilindros e referências; validar ambos os sentidos CAD⇄STL; ensaiar Apply com consentimento | máximo amostrado ≤0,10 mm, validação de features e regressões; casos insuficientes NO-GO ou NOT_VALIDATED |
| Abr–Mai/2027 | Integração controlada dos casos aprovados, revisão visual com mapa de desvios, UX assistida e testes com digitalizações reais autorizadas; correções de reconhecimento e superfícies | critérios dimensionais, topológicos, editabilidade, segurança, estabilidade e homologação manual; sem prometer universalidade |
| 01/06/2027 | Alpha profissional demonstrável em escopo validado e meta de receita própria de serviços FLCAD TECH | demonstração reprodutível; exibir limites e casos que falham; nenhuma falsa aprovação |
| Jul–Dez/2027 | Piloto com cerca de 5 empresas; meta proposta de 30 casos de teste e redução inicial de 30% no tempo total humano+IA versus baseline manual; expandir tipos de peças somente após gates | documentação de uso, satisfação, custo, privacidade, pass rate e correções; não publicar resultados de clientes sem autorização |
| Jan–Mai/2028 | Preparar beta/RC comercial: estabilidade, suporte, interoperabilidade, custos de modelos, modelos substituíveis, operação local sem IA e licenciamento | matriz de requisitos, homologação industrial no escopo anunciado, segurança e regressões; GO/NO-GO de lançamento |
| 01/06/2028 | Meta de versão comercial | lançamento condicionado às evidências e critérios de aceite; sem relaxar precisão ou afirmar capacidades não comprovadas |

### Backlog imediato (próxima semana; auditoria e desenho antes de implementar)
1. AGENT-READY-01: inventariar código G001, serviços CAD, pontos de dependência de interface e comandos já existentes (WCS, consultas, Sketch, Extrude/Revolve); localizar branches locais/remotas e hashes. Saída: matriz com implementado, experimental, ausente, risco/dep. Não duplicar G001.
2. AGENT-READY-02: contrato mínimo versionado de consulta/planejamento/preview/cancel, unidade mm, ID/revisão de documento, precondições, evidências e autorização explícita. Saída: especificação + testes propostos, sem liberar Apply ou rede.
3. ORACLE-BASELINE: revisar RECOVERY-02 (0,099908 mm de interpolação, não desvio global), Modelo C (CAD→STL 0,118024 mm; STL→CAD 0,187583 mm; NO-GO) e caso de reconhecimento que inclui raios. Manter logs separados, não reclassificar por mera mudança de estratégia.
4. BENCH-AGENT-01: três casos isolados: peça cotada simples própria, peça com transições/raios, STL industrial próprio/autorizado. Registrar baseline manual e execução iterativa com ferramentas CAD versus execução sem feedback; comparação de Astra/alternativa se acesso e custo forem autorizados. Saída: protocolo e critérios antes de rodar, não execução automática de APIs.
5. Planejar retomada de Adaptive Workspace orientada à revisão do agente e preservar homologação FLCAD 2D independente. Limitar a quantidade de frentes simultâneas.

### Gates e indicadores

- Gate metrológico: desvio máximo amostrado bidirecional ≤0,10 mm (futuro 0,05 → 0,02 mm), RMS, P95/P99, mapa de desvios, amostragem/coverage e incerteza. Sem flexibilizar, arredondar ou excluir regiões para forçar PASS; declarar áreas sem dados.
- Gate geométrico: BREP válido, furos/cavidades/transições/dimensões funcionais, editabilidade nativa quando prevista e STEP reimportável. STEP não comprova histórico paramétrico.
- Gate operacional: determinismo/replay, Undo/Redo, Save/Open, cancelamento, não alteração do original, regressões; timeouts configuráveis (5 s é orçamento ajustável, não critério dimensional). Ausência de evidência = NOT_VALIDATED.
- Gate de IA: evidência rastreável, planos auditáveis, erros tratados, dados mínimos, provedor substituível, custo/tempo por caso e métricas de intervenções humanas; nenhuma ação irreversível sem autorização.
- Benchmark: medir tempo total (inclui revisão/retrabalho), tempo ativo humano, intervenções, taxa PASS/NO-GO por família, custo, validade BREP, presença de features e editabilidade. Comparar com procedimento manual/Geomagic quando licitamente disponível e mesmo dado/tolerância. Resultado visual ou IoU não substitui medição dimensional.
- Limitar pesquisa: triagem rápida de utilidade, licença, ambiente e maturidade; pequenas PoCs com orçamento de tempo aprovado, STOP se não houver ganho verificável. NO-GO anteriores (Forma, stl2step) não são revertidos automaticamente por novidade de modelo.

### Governança semanal
Planejamento segunda às 9h: 3–5 prioridades dependentes de gates e evidências; radar examina agentes CAD, APIs/MCP, benchmarks de sólidos e malhas separadamente, open tooling e tecnologias geométricas transversais; usar a nova diretriz desde 24/12. Registros de sexta preservam PASS/NO-GO/NOT_VALIDATED. Não misturar plano com integração, nem pressupor commits locais ausentes. PR documental não autoriza merge de branches técnicas, custos de API, treinamento ou envio de arquivos industriais.

---

# Roadmap Geral

```text
Genesis

↓

v0.5

↓

v0.6

↓

v0.7

↓

Beta

↓

Release Candidate

↓

v1.0
```

---

# Genesis

Objetivo:

Construção da arquitetura.

---

## Concluído

- Estrutura do projeto
- Organização das Features
- Home
- Projetos
- Sessões
- Repositories
- Storage
- Scanner Foundation
- Camera Service
- Capture Manager
- Documentação Oficial

---

## Em Desenvolvimento

- Camera Preview
- Captura de Fotos
- Galeria
- Persistência
- Exportação

---

# Genesis v0.4

Objetivo:

Primeiro MVP funcional.

---

## Entregas

### Projetos

- Criar
- Abrir
- Salvar

---

### Sessões

- Criar
- Organização
- Persistência

---

### Scanner

- Preview
- Captura
- Organização

---

### Galeria

- Fotos
- Miniaturas
- Seleção

---

### Exportação

- FLSCAN

---

Resultado esperado:

Primeiro aplicativo utilizável.

---

# Genesis v0.5

Objetivo:

Adicionar Inteligência.

---

## IA

- Capture Coach
- Smart Capture
- Cobertura
- Qualidade
- Distância
- Iluminação

---

## Smart Measurements

- Distância
- Raio
- Diâmetro
- Espessura
- Altura

---

## Reconstrução

- STL MVP

---

Resultado esperado:

Primeira reconstrução completa.

---

# Genesis v0.6

Objetivo:

Ecossistema.

---

## Cloud

- Login
- Sincronização
- Backup

---

## Equipes

- Compartilhamento
- Histórico

---

## Reverse AI

Integração inicial.

---

Resultado esperado:

Primeira integração Mobile/Desktop.

---

# Genesis v0.7

Objetivo:

Automação.

---

## IA

- Reconhecimento automático
- Sugestão de captura
- Sugestão de medições

---

## STL

- Melhor qualidade
- Reconstrução incremental

---

Resultado esperado:

Fluxo quase totalmente automatizado.

---

# Beta

Objetivo:

Primeiros usuários externos.

---

Entregas

- Correções
- Estabilidade
- Performance

---

# Release Candidate

Objetivo:

Preparação para lançamento.

---

Entregas

- Documentação
- Testes
- Ajustes finais

---

# Versão 1.0

Primeira versão comercial.

---

## Mobile

- Captura
- IA
- Smart Measurements
- STL
- OBJ
- GLB
- PLY

---

## Reverse AI

- CAD
- STEP
- IGES
- Parasolid
- CAM

---

## Cloud

- Sincronização
- Colaboração
- Equipes

---

# Roadmap da IA

```text
Capture AI

↓

Coverage AI

↓

Measurement AI

↓

Recognition AI

↓

Surface AI

↓

CAD AI

↓

CAM AI

↓

Productivity AI
```

---

# Roadmap Mobile

```text
Projetos

↓

Sessões

↓

Captura

↓

Galeria

↓

IA

↓

Reconstrução

↓

Exportação
```

---

# Roadmap Reverse AI

```text
Malha

↓

Reconhecimento

↓

Referências

↓

CAD

↓

Superfícies

↓

CAM
```

---

# Roadmap Comercial

Basic

↓

Pro

↓

Enterprise

↓

Cloud

↓

Marketplace

---

# Critérios para Evolução

Uma funcionalidade somente poderá entrar no Roadmap caso atenda pelo menos um dos objetivos abaixo:

- aumentar produtividade;
- melhorar precisão;
- reduzir tempo de trabalho;
- simplificar o fluxo do usuário;
- fortalecer a integração da plataforma.

---

# Meta Final

Permitir que um usuário consiga transformar um objeto físico em um modelo CAD pronto para fabricação utilizando exclusivamente a plataforma FLCAD.

---

# Indicadores de Sucesso

O sucesso da plataforma será medido por:

- tempo economizado;
- qualidade da reconstrução;
- facilidade de uso;
- adoção pelos usuários;
- evolução contínua da arquitetura.

---

Fim do Documento