# GOULM - LICENÇA PROPRIETÁRIA E TERMOS DE USO (EULA)

Copyright (c) 2026 Luis Rondón (LRGolden). Todos os direitos reservados.

O Goulm ("o Software") é um Ambiente Integrado de Agente (AIE - Agent Integrated
Environment) de engenharia de software capaz de operar em modo interativo (TUI/GUI),
modo não interativo em scripts e pipelines (`goulm run`), como servidor de ferramentas
via Model Context Protocol (MCP), ou como motor integrado por outros agentes e fluxos
de trabalho, utilizando tanto modelos em nuvem quanto modelos locais de linguagem.

O código-fonte do Software é PROPRIETÁRIO e PRIVADO. Nenhum direito de cópia,
redistribuição, modificação ou engenharia reversa do código-fonte é concedido.

===============================================================================
1. CONCESSÃO DE LICENÇA DE USO
===============================================================================

É concedida uma licença limitada, revogável, não exclusiva, intransferível e pessoal
para baixar, instalar e executar os binários oficiais do Software, estritamente
sujeita aos termos, condições e limites deste documento.

===============================================================================
2. USO GRATUITO PERMITIDO (INDIVIDUAIS, FREELANCERS E ACADÊMICOS)
===============================================================================

O uso gratuito sem custos de licença é EXCLUSIVAMENTE reservado para:

a) Desenvolvedores individuais e independentes ("Indies") que utilizem o Software
   para aprendizado, projetos pessoais, hobbies ou software de código aberto.
b) Freelancers e profissionais autônomos que atuem estritamente em caráter individual
   (pessoa física sem estrutura societária), mesmo ao cobrar honorários de clientes
   por suas horas de engenharia ou pelo código desenvolvido.
c) Estudantes, professores e pesquisadores em instituições de ensino públicas ou
   sem fins lucrativos para fins estritamente acadêmicos.
d) Qualquer modalidade de operação do Goulm (terminal interativo, pipelines
   `goulm run`, servidor MCP ou modelos locais como Ollama), desde que o usuário
   atenda aos critérios individuais acima.

===============================================================================
3. USO COMERCIAL E EMPRESAS (LICENÇA COMERCIAL OBRIGATÓRIA)
===============================================================================

a) Uma LICENÇA COMERCIAL é obrigatória para:
   - Qualquer pessoa jurídica, sociedade mercantil, corporação, empresa, agência,
     consultoria, startup ou entidade comercial legalmente constituída.
   - EMPRESAS UNIPESSOAIS: Esta obrigação inclui expressamente empresas de uma
     única pessoa ("one-person companies", empresas individuais de responsabilidade
     limitada, LLCs unipessoais ou qualquer pessoa jurídica registrada). Um indivíduo
     operando sob uma pessoa jurídica NÃO se qualifica como desenvolvedor individual gratuito.
   - Qualquer usuário, funcionário ou terceiro que utilize o Software em nome ou
     em benefício direto de uma empresa ou pessoa jurídica.

b) SITUAÇÃO ATUAL DAS LICENÇAS COMERCIAIS:
   - A infraestrutura de comercialização de licenças encontra-se em desenvolvimento
     ativo e não está disponível para aquisição automatizada no momento.
   - Enquanto as licenças comerciais não forem disponibilizadas, empresas e pessoas
     jurídicas estão autorizadas a utilizar o Goulm exclusivamente para AVALIAÇÃO
     INTERNA E PROTOTIPAGEM TÉCNICA TEMPORÁRIA (máximo 30 dias). Para acordos
     corporativos, contatar o autor (LRGolden).

===============================================================================
4. RESTRIÇÕES OPERACIONAIS E PROTEÇÃO CONTRA REVENDA ("ANTI-WRAPPING")
===============================================================================

a) É proibido empacotar, revender, alugar, sublicenciar, expor como API pública ou
   comercializar o Goulm (ou suas saídas processadas) como um serviço comercial
   derivado ou plataforma SaaS para terceiros sem autorização expressa da LRGolden.
b) A execução com modelos de inferência locais (ex.: Ollama, llama.cpp, vLLM) não
   isenta o usuário desta licença. Os termos aplicam-se ao software Goulm.
c) É terminantemente proibida a engenharia reversa, descompilação ou desmontagem
   dos binários, bem como a evasão de mecanismos de segurança.

===============================================================================
5. INTELIGÊNCIA ARTIFICIAL, SUPERVISÃO ("HUMAN IN THE LOOP") E CUSTOS DE API
===============================================================================

a) O Goulm utiliza modelos de IA generativa para gerar diagnósticos, produzir código,
   executar comandos de terminal (`run_command`), criar, editar ou excluir arquivos
   e realizar commits em repositórios Git.
b) Os modelos de IA são probabilísticos e podem gerar erros lógicos, alucinações,
   vulnerabilidades ou comandos destrutivos.
c) SUPERVISÃO OBRIGATÓRIA: O usuário é o único e total responsável por inspecionar,
   validar e aprovar cada ação, comando e código antes da execução. A LRGolden não
   assume responsabilidade por perdas de dados, corrupção de código ou indisponibilidade.
d) CUSTOS DE API: O usuário é o único responsável pelos custos e consumo de tokens
   dos provedores de LLM que conectar (OpenAI, Anthropic, OpenRouter, DeepSeek, etc.).
e) TITULARIDADE DO CÓDIGO: O usuário retém 100% dos direitos autorais sobre o código
   e projetos desenvolvidos com o Goulm. A LRGolden não reivindica direitos sobre o
   trabalho do usuário.

===============================================================================
6. EXCLUSÃO TOTAL DE GARANTIAS ("AS IS") E ATIVIDADES DE ALTO RISCO
===============================================================================

a) O SOFTWARE É FORNECIDO "COMO ESTÁ" E "CONFORME DISPONÍVEL", SEM GARANTIAS DE
   QUALQUER NATUREZA, EXPRESSAS OU IMPLÍCITAS.
b) EM HIPÓTESE ALGUMA A LRGOLDEN SERÁ RESPONSÁVEL POR DANOS DIRETOS, INDIRETOS,
   INCIDENTAIS, ESPECIAIS OU CONSEQUENCIAIS (INCLUINDO LUCROS CESSANTES OU PERDA DE DADOS).
c) ATIVIDADES DE ALTO RISCO: O Software não é tolerante a falhas e não foi projetado
   para operação em ambientes críticos de alto risco (suporte à vida, controle de
   tráfego aéreo, instalações nucleares). O uso nesses ambientes é estritamente proibido.

===============================================================================
7. INDENIZAÇÃO E ISENÇÃO DE RESPONSABILIDADE ("HOLD HARMLESS")
===============================================================================

O usuário concorda em defender, indenizar e isentar a LRGolden de qualquer
reivindicação, dano, responsabilidade, custo ou despesa (incluindo honorários advocatícios)
decorrente do uso do Software ou de violações deste acordo.

===============================================================================
8. DOAÇÕES E CANAL COMUNITÁRIO
===============================================================================

As doações são contribuições voluntárias a título gratuito para apoiar a manutenção
do projeto. Não conferem direitos de propriedade intelectual nem isentam empresas
da aquisição de licença comercial.

===============================================================================
9. IDIOMA PREVALECENTE E JURISDIÇÃO
===============================================================================

a) IDIOMA CONTROLADOR: Este documento pode ser traduzido para conveniência do usuário.
   Em caso de discrepância ou divergência de interpretação, a versão em ESPANHOL
   (`legal/LICENSE`) prevalecerá para todos os efeitos legais.
b) LEI APLICÁVEL: Este acordo é regido pelas leis aplicáveis no domicílio do autor
   (LRGolden).
