# GOULM - PROPRIETARY LICENSE AND TERMS OF USE (EULA)

Copyright (c) 2026 Luis Rondón (LRGolden). All rights reserved.

Goulm ("the Software") is a software engineering Agent Integrated Environment (AIE)
capable of operating in interactive mode (TUI/GUI), non-interactive headless mode
(`goulm run`), as a protocol server via the Model Context Protocol (MCP), or as an
engine invoked by other agents and workflows, utilizing both cloud-based and local
large language models.

The source code of the Software is PROPRIETARY and PRIVATE. No rights of copying,
redistribution, modification, or reverse engineering of the source code are granted.

===============================================================================
1. GRANT OF LICENSE
===============================================================================

You are granted a limited, revocable, non-exclusive, non-transferable, and personal
license to download, install, and execute official binaries of the Software,
strictly subject to the terms, conditions, and limits of this agreement.

===============================================================================
2. PERMITTED FREE USE (INDIE DEVELOPERS, FREELANCERS, AND ACADEMIC USE)
===============================================================================

Free use without license fees is EXCLUSIVELY reserved for:

a) Individual and independent developers ("Indies") using the Software for learning,
   personal projects, hobbies, or open-source software development.
b) Individual freelancers and self-employed professionals acting strictly in an
   individual capacity (natural persons without an incorporated entity), even when
   charging clients for their engineering time or code produced.
c) Students, educators, and researchers in public or non-profit educational
   institutions for strictly academic or non-commercial research purposes.
d) Any operational mode of Goulm (interactive terminal, headless `goulm run` pipelines,
   MCP server, or local models such as Ollama), provided the user meets the individual
   criteria above.

===============================================================================
3. COMMERCIAL USE AND ENTERPRISES (MANDATORY COMMERCIAL LICENSE)
===============================================================================

a) A COMMERCIAL LICENSE is mandatory for:
   - Any legal entity, commercial corporation, company, agency, consultancy,
     startup, or legally incorporated business.
   - ONE-PERSON COMPANIES: This obligation expressly includes single-person
     companies ("one-person companies", single-member LLCs, or registered corporate
     entities). An individual operating under an incorporated business entity DOES NOT
     qualify as a free individual developer.
   - Any user, employee, or contractor using the Software on behalf of, or for the
     direct benefit of, a commercial company or legal entity.

b) CURRENT STATUS OF COMMERCIAL LICENSES:
   - Commercial licensing infrastructure is currently under active development and
     is not yet available for automated purchasing.
   - Until commercial licensing is publicly launched, companies and legal entities
     are permitted to use Goulm solely for TEMPORARY INTERNAL EVALUATION AND TECHNICAL
     PROTOTYPING (maximum 30 days). For corporate arrangements, contact the author (LRGolden).

===============================================================================
4. OPERATIONAL RESTRICTIONS AND ANTI-WRAPPING
===============================================================================

a) You may not bundle, resell, rent, sublicense, expose as a public API, or
   commercialize Goulm (or its automated structured outputs) as a paid derivative
   service or SaaS platform for third parties without an explicit commercial contract
   issued by LRGolden.
b) Running Goulm with local inference models (e.g., Ollama, llama.cpp, vLLM) does not
   exempt the user from this license. Terms apply to the Goulm software regardless of
   the underlying model.
c) Reverse engineering, decompilation, disassembly, or circumvention of licensing or
   integrity checks is strictly prohibited.

===============================================================================
5. ARTIFICIAL INTELLIGENCE, SUPERVISION ("HUMAN IN THE LOOP"), AND API COSTS
===============================================================================

a) Goulm utilizes generative AI models to provide diagnostics, generate code, execute
   terminal commands (`run_command`), create, edit, or delete files, and make Git commits.
b) AI models are probabilistic and may produce hallucinations, logical errors, security
   vulnerabilities, or destructive commands.
c) MANDATORY SUPERVISION: The user is solely and entirely responsible for inspecting,
   verifying, and approving all actions, commands, and code changes prior to execution.
   LRGolden assumes no liability for data loss, code corruption, repository deletion,
   or system downtime.
d) API COSTS AND BILLING: The user is solely responsible for all token consumption, API
   fees, and terms of service associated with third-party LLM providers connected by
   the user (OpenAI, Anthropic, OpenRouter, DeepSeek, etc.). LRGolden is not liable
   for unexpected third-party charges.
e) OWNERSHIP OF GENERATED CODE: The user retains 100% of all intellectual property
   rights in the code and projects created using Goulm. LRGolden claims no ownership
   over user creations, but makes no warranty that AI outputs are free of third-party
   copyrights.

===============================================================================
6. DISCLAIMER OF WARRANTIES ("AS IS") AND HIGH-RISK ACTIVITIES
===============================================================================

a) THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTIES OF ANY
   KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO WARRANTIES OF MERCHANTABILITY,
   FITNESS FOR A PARTICULAR PURPOSE, OR NON-INFRINGEMENT.
b) IN NO EVENT SHALL LRGOLDEN BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
   CONSEQUENTIAL, OR PUNITIVE DAMAGES (INCLUDING LOSS OF PROFITS, BUSINESS INTERRUPTION,
   OR DATA LOSS).
c) HIGH-RISK ACTIVITIES: The Software is not fault-tolerant and is not designed for
   hazardous environments requiring fail-safe performance (such as life-support
   systems, air traffic control, nuclear facilities, or critical infrastructure).
   Use in such environments is strictly prohibited.

===============================================================================
7. INDEMNIFICATION AND HOLD HARMLESS
===============================================================================

The user agrees to defend, indemnify, and hold harmless LRGolden from and against
any claims, damages, liabilities, losses, costs, or expenses (including legal fees)
arising directly or indirectly from:
a) The user's use or misuse of the Software.
b) The execution of AI-generated commands on user or third-party systems.
c) Any violation of law, intellectual property rights, or third-party terms of service.

===============================================================================
8. DONATIONS AND COMMUNITY CHANNELS
===============================================================================

Donations are voluntary gratuitous contributions to support project maintenance.
They do not grant intellectual property rights, do not exempt companies from commercial
licensing requirements, and do not alter this agreement.

===============================================================================
9. CONTROLLING LANGUAGE, GOVERNING LAW, AND JURISDICTION
===============================================================================

a) CONTROLLING LANGUAGE: This agreement may be translated into multiple languages for
   convenience. In the event of any conflict, discrepancy, or ambiguity between
   translated versions, the SPANISH version (`legal/LICENSE`) shall govern and control
   in all legal respects.
b) GOVERNING LAW: This agreement is governed by the laws applicable in the jurisdiction
   of residence of the author (LRGolden). Any disputes shall be submitted to the
   competent courts of said jurisdiction.
