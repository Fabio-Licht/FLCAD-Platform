# ADR-085 — FLCAD Reverse AI: plataforma de engenharia reversa preparada para agentes

Data: 24/12/2026  
Status: Diretriz estratégica autorizada por Fabio; integração documental em revisão; implementação sujeita aos gates técnicos.  
Escopo: FLCAD Platform / FLCAD Reverse AI / FLCAD AI. Preserva os limites do ADR-084 e a nomenclatura do ADR-065.

## Contexto
A evolução de modelos multimodais e agentes capazes de construir sólidos via código CAD altera o risco competitivo: a operação manual de CAD pode se tornar menos central. Em testes externos, agentes com ferramentas CAD e medição tiveram melhores resultados que scripts sem feedback; isso não demonstra reconstrução de malhas industriais com erro máximo ≤ 0,10 mm. Referências contextuais: https://techdrawai.com/blog/gpt-astra-cad e https://mit-cdfg.github.io/Survey-AI-for-3D-modeling-Robotics/. Não são validação do FLCAD.

## Alternativas
1. CAD desktop tradicional e IA adicionada posteriormente: baixo risco imediato, alto risco de duplicação de operações e dependência da interface.
2. Substituir kernel por um modelo generativo: rejeitado; não há comprovação dimensional, topológica, de persistência ou independência.
3. Núcleo geométrico determinístico + contratos de operações compartilhados + agentes substituíveis + verificação independente: escolhido.

## Decisão
- Manter OCCT 8.0.1, reconhecimento, Sketch, superfícies, sólidos, referências, persistência, Undo/Redo, STEP e viewport. Evoluir incrementalmente; não reescrever componentes validados.
- Interface manual e agentes internos/externos consomem os mesmos serviços de aplicação e comandos tipados. Operações novas devem ter contrato, pré/pós-condições, unidades, IDs estáveis, erros, testes e replay; evitar automação por cliques e duplicação do motor CAD.
- Introduzir fachada de execução local (sem interface gráfica quando viável) e catálogo versionado; MCP ou API é adaptador, não autoridade geométrica. Não obrigar cloud, modelo único ou troca de kernel.
- Planejamento por IA recebe evidências autorizadas e retorna um plano estruturado, operações permitidas, alternativas, lacunas e evidências. Kernel e fitting executam deterministicamente; IA não inventa medidas, tolerâncias ou superfícies ausentes.
- Ciclo: consultar → propor → Preview em cópia/estado isolado → medir → corrigir dentro de orçamento configurável → apresentar diffs e evidências → confirmação explícita → Apply transacional → replay/Undo/Redo/Save/Open. Cancel, falha, timeout, falta de autorização ou versão divergente não alteram o documento original.
- Evoluir G001 existente (Preview/Cancel WCS experimental, Apply não habilitado) sem liberar escrita autônoma. Inicialmente leitura e operações simuladas; Apply só após testes e homologação manual, com consentimento e rollback. Nunca executar arbitrariamente código/shell emitido pelo modelo, alterar arquivos, chamar rede ou exportar sem autorização.
- Precision Oracle permanece autoridade independente: CAD ⇄ STL, máximo amostrado ≤ 0,10 mm em ambas as direções, RMS, percentis, mapas e cobertura/amostragem, validade BREP, características, cavidades e dimensões críticas. Distinguir erro de interpolação de desvio dimensional. Metas progressivas 0,05 e 0,02 mm; tempo ajustável, precisão não. PASS computacional não substitui decisão/homologação profissional.
- Contexto multimodal: múltiplas vistas com IDs de regiões/triângulos, seções, medições, vizinhança e confiança. Fitting geométrico verifica hipóteses; regiões desconhecidas permanecem desconhecidas.
- Proteção industrial: malhas, desenhos, imagens e CAD ficam locais por padrão; uso de provedor externo só com autorização específica e minimização de dados, inicialmente sintéticos/próprios. Nunca enviar dados de cliente por padrão; registrar provedor/modelo, custo, versão e hash das entradas/saídas, sem expor segredos. Seleção de provedor por qualidade/custo/privacidade; testar substituição em sandbox.
- Nenhuma mudança de nomenclatura, divisão de repositórios, contrato .flscan ou integração externa é autorizada por este ADR isoladamente.

## Consequências
Prioridade de engenharia passa a ser confiabilidade + automação verificável, não quantidade de botões. Adaptive Workspace continua necessário para revisão, intervenção e correção; novos recursos visuais devem justificar produtividade. Capacidades avançadas passam por PoC isolada, comparação com baseline, regressões e GO/NO-GO. O roadmap datado está em [02_Roadmap.md](../02_Roadmap.md). Não afirma funcionalidades entregues. Não autoriza despesas, alteração de branch produtiva ou divulgação a terceiros.
